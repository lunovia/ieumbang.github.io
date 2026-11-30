---
title: "Flask와 Firebase로 구현한 이음방 방 상세 페이지의 동작 과정"
date: 2026-11-29
---

**Category:** Explanation

## 1. 개발 배경 (Context)

우리 팀은 수업에서 개발한 중고거래 서비스 EwhaMarket을 바탕으로, 이화인이 살던 자취방을 다음 이화인에게 이어 주는 웹 서비스인 이음방(EumBang)을 개발하고 있다. 이음방은 Flask와 Firebase Realtime Database를 활용하여 방을 등록하고, 목록에서 방을 검색하며, 각 방의 상세 정보를 확인할 수 있도록 구성하였다.

이음방에서 사용자가 가장 오래 머무는 화면은 방 상세 페이지이다. 방 목록에서 하나의 방을 선택하면 월세, 보증금, 관리비, 크기와 층, 입주 가능일, 세부 시설, 그리고 실제로 살아 본 학생이 남긴 "전 세입자 한마디"를 한 화면에서 확인할 수 있어야 한다.

처음에는 EwhaMarket의 상품 상세 페이지(`/products/<name>`)를 수정하여 사용하는 방법을 고려하였다. 그러나 방 데이터는 상품 데이터보다 항목이 훨씬 많고, 크기나 층처럼 입력하지 않아도 되는 선택 항목도 많았다. 이에 따라 저장소를 `EwhaMarket/`과 `EumBang/`으로 분리하고, 방 기능만 담당하는 Flask Blueprint를 새로 구성하였다.

## 2. 문제 상황 및 목표 (Problem or Goal)

방 상세 페이지는 URL에 포함된 방 ID 하나로 Firebase에서 해당 방의 데이터를 조회하여 화면에 보여 주어야 한다. 단순히 데이터를 조회하여 출력하는 것은 어렵지 않지만, 실제 서비스에서는 다음과 같은 상황을 함께 고려해야 했다.

- 학교 인증을 마친 이화인만 방 정보를 볼 수 있어야 한다.
- 잘못된 ID나 이미 삭제된 방으로 접속하면 오류 화면 대신 안내 문구를 보여 주어야 한다.
- 같은 제목의 방이 여러 개 등록되어도 서로의 데이터를 덮어쓰지 않아야 한다.
- 사용자가 선택 항목을 입력하지 않아 데이터 일부가 비어 있어도 화면이 깨지지 않아야 한다.
- 이후 디자인 페이지에서 같은 데이터를 사용할 수 있도록 JSON 형식으로도 응답할 수 있어야 한다.

따라서 `/rooms/<room_id>` 주소로 들어온 요청 하나를 안전하게 처리하여, 어떤 상황에서도 사용자에게 알맞은 화면을 보여 주는 것을 목표로 하였다.

## 3. 방 상세 페이지의 동작 과정 (Explanation)

사용자가 방 상세 페이지에 접속하면 서버에서는 다음 순서로 요청이 처리된다.

1. Blueprint가 `/rooms/<room_id>` 주소를 `room_detail()` 함수에 연결한다.
2. 로그인 여부를 먼저 확인한다.
3. 방 ID의 형식을 검사한 뒤 Firebase에서 방 데이터를 조회한다.
4. 비어 있는 항목에 기본값을 채운다.
5. 상황에 따라 HTML, JSON, 안내 페이지 중 하나로 응답한다.

### 3-1. Blueprint와 동적 라우팅을 이용한 주소 설계

방과 관련된 주소는 모두 `/rooms`로 시작하도록 하나의 Blueprint로 묶었다.

```python
# EumBang/backend/routes/rooms.py
bp = Blueprint('rooms', __name__, url_prefix='/rooms')

@bp.get('/<room_id>')
def room_detail(room_id):
    ...
```

`url_prefix='/rooms'`를 지정하면 `@bp.get('/<room_id>')`의 실제 주소는 `/rooms/<room_id>`가 된다. `<room_id>`는 Flask의 동적 라우팅(Dynamic Routing)으로, URL에서 해당 위치의 값을 함수의 매개변수로 전달한다.

Blueprint를 사용하면 방 목록(`/rooms`), 방 등록(`/rooms/register`), 방 상세(`/rooms/<room_id>`) 기능을 하나의 파일에서 관리할 수 있다. 또한 EwhaMarket의 상품 관련 주소와 함수 이름이 섞이지 않아 두 프로젝트를 독립적으로 유지할 수 있다.

### 3-2. 로그인한 사용자만 접근하도록 제한

방 상세 함수가 실행되기 전에 Blueprint 전체에 적용되는 로그인 검사를 추가하였다.

```python
@bp.before_request
def require_login():
    if not session.get('id'):
        if json_requested():
            return jsonify(error='로그인이 필요해요.'), 401
        if request.method == 'GET':
            return redirect(url_for('login'))
        return render_template('rooms/error.html', message='로그인이 필요해요.'), 401
```

`before_request`로 등록한 함수는 해당 Blueprint의 모든 요청보다 먼저 실행된다. 이 함수가 응답을 반환하면 요청은 그 자리에서 끝나고, 실제 `room_detail()` 함수는 실행되지 않는다.

이 방식을 사용하면 방 목록, 등록, 상세 페이지마다 로그인 검사 코드를 반복해서 작성하지 않아도 된다. 로그인 정보는 EwhaMarket과 동일하게 세션의 `'id'` 값을 사용하여 기존 로그인 기능과 일관성을 유지하였다.

### 3-3. 방 ID 검사 후 Firebase에서 데이터 조회

방 데이터를 조회하기 전에 먼저 방 ID의 형식을 확인한다.

```python
# EumBang/backend/services/room_service.py
def valid_room_id(room_id):
    return (isinstance(room_id, str) and len(room_id) == 32
            and all(c in '0123456789abcdef' for c in room_id))

class RoomService:
    def get_room(self, room_id):
        if not valid_room_id(room_id):
            return None
        data = self.db.child('rooms').child(room_id).get().val()
        return normalize_room(room_id, data) if isinstance(data, dict) else None
```

`valid_room_id()`는 방 ID가 32자리 소문자 16진수인지 확인한다. 방을 등록할 때 `uuid.uuid4().hex`로 ID를 생성하기 때문에, 정상적인 방 ID는 항상 이 형식을 따른다. 형식이 맞지 않으면 Firebase에 요청하지 않고 바로 `None`을 반환한다. 이 검사를 통해 URL에 `/`나 특수 문자를 넣어 Firebase의 다른 경로에 접근하는 문제를 방지할 수 있다.

방 ID로 UUID를 사용한 데에는 또 다른 이유가 있다. EwhaMarket은 상품 이름을 데이터의 키로 사용하기 때문에, 같은 이름의 상품을 다시 등록하면 기존 데이터가 덮어써진다. 방은 "채광 좋은 원룸"처럼 제목이 겹치기 쉬우므로, 방을 등록할 때 제목 대신 UUID를 키로 사용하였다.

```python
def insert_room(self, data, images):
    room_id = uuid.uuid4().hex
    room = dict(data, images=list(images))
    self.db.child('rooms').child(room_id).set({k: v for k, v in room.items() if v is not None})
    return room_id
```

이렇게 저장된 데이터는 Firebase Realtime Database에서 다음과 같은 구조를 가진다.

```text
rooms
└── 3f2a...c9                  ← room_id (UUID)
    ├── title: "채광 좋은 남향 원룸"
    ├── address: "서대문구 대현동"
    ├── room_type: "원룸"
    ├── monthly_rent: 500000
    ├── deposit: 5000000
    ├── maintenance_fee: 50000
    ├── size: 6.5
    ├── floor: 2
    ├── available_date: "2026-12-20"
    ├── facilities: ["세탁기", "냉장고", ...]
    ├── images: ["a1b2...png", ...]
    ├── tenant_comment: "오후 2시 이후에 햇빛이 잘 들어요."
    ├── walk_minutes: 7
    ├── owner_id: "ewha_in"
    └── status: "available"
```

### 3-4. 비어 있는 항목에 기본값 채우기

Firebase에서 조회한 데이터를 바로 템플릿에 전달하지 않고, `normalize_room()` 함수로 한 번 정리하였다.

```python
def normalize_room(room_id, data):
    room = dict(data)
    room['room_id'] = room_id
    for key in ('facilities', 'images'):
        value = room.get(key) or []
        if isinstance(value, dict):
            value = list(value.values())
        room[key] = [v for v in value if isinstance(v, str)] if isinstance(value, list) else []
    for key in ('latitude', 'longitude', 'walk_minutes', 'size', 'floor'):
        room.setdefault(key, None)
    room.setdefault('tenant_comment', '')
    return room
```

이 과정이 필요한 이유는 Firebase의 저장 방식 때문이다. Firebase는 `None` 값이나 빈 리스트를 저장하지 않는다. 따라서 시설을 하나도 선택하지 않은 방에는 `facilities` 항목 자체가 존재하지 않는다. 이 상태로 템플릿에서 `room.facilities|join(', ')`을 실행하면 값이 없어 오류가 발생한다.

`normalize_room()`은 빠진 리스트는 빈 리스트(`[]`)로, 빠진 숫자 항목은 `None`으로 채운다. 또한 일부 환경에서 리스트가 `{0: ..., 1: ...}` 형태의 딕셔너리로 반환되는 경우도 리스트로 변환한다. 이를 통해 템플릿은 항상 동일한 구조의 데이터를 전달받게 된다.

### 3-5. 상황에 따른 응답 처리

방 상세 함수는 조회 결과에 따라 서로 다른 응답을 반환한다.

```python
@bp.get('/<room_id>')
def room_detail(room_id):
    try:
        room = service_factory().get_room(room_id)
    except Exception:
        current_app.logger.exception('Room detail failed')
        if json_requested():
            return jsonify(error='방 정보를 불러오지 못했어요.'), 503
        return render_template('rooms/error.html', message='방 정보를 불러오지 못했어요.'), 503
    if room is None:
        if json_requested():
            return jsonify(error='등록된 방이 없어요.'), 404
        return render_template('rooms/error.html', message='등록된 방이 없어요.'), 404
    if json_requested():
        return jsonify(room=room)
    return render_template('rooms/detail.html', room=room)
```

응답은 다음 네 가지 경우로 나뉜다.

- **Firebase 연결 오류:** 503 상태 코드와 함께 "방 정보를 불러오지 못했어요." 안내 페이지를 보여 준다.
- **잘못된 ID 또는 존재하지 않는 방:** 404 상태 코드와 함께 "등록된 방이 없어요." 안내 페이지를 보여 준다.
- **주소 끝에 `?format=json`을 붙인 요청:** 방 데이터를 JSON 형식으로 반환한다.
- **정상 요청:** `rooms/detail.html` 템플릿으로 방 상세 화면을 보여 준다.

`?format=json` 옵션은 디자인 담당 팀원이 제작한 화면에서 JavaScript의 `fetch()`로 같은 데이터를 가져다 사용할 수 있도록 추가하였다.

또한 `service_factory()`는 요청마다 데이터베이스 접근 객체를 새로 생성하는 함수이다. 실제 서버에서는 Firebase에 연결된 `RoomService`를 생성하고, 테스트에서는 가짜 데이터베이스를 연결한 `RoomService`를 생성한다. 이를 통해 실제 Firebase에 연결하지 않고도 방 상세 기능을 테스트할 수 있다.

### 3-6. 템플릿에서 방 정보 출력

조회한 방 데이터는 Jinja 템플릿을 통해 화면에 출력된다. Flask는 Jinja라는 템플릿 엔진을 사용한다. 서버가 조회한 방 데이터를 HTML 템플릿에 전달하면, 템플릿 안의 {{ room.title }} 같은 표현이 실제 값으로 바뀌어 완성된 페이지가 만들어진다.

{% raw %}
```html
<!-- EumBang/backend/templates/rooms/detail.html -->
<h1>{{ room.title }}</h1>
{% for name in room.images %}
  <img width="220" src="{{ url_for('static', filename='room_uploads/' ~ name) }}"
       alt="방 사진 {{ loop.index }}">
{% endfor %}
<p>{{ room.address }} · {{ room.room_type }} · {{ room.status }}</p>
<p>월세 {{ room.monthly_rent // 10000 }} / 보증금 {{ room.deposit // 10000 }}
   / 관리비 {{ room.maintenance_fee // 10000 }} (만원)</p>
<p>크기 {{ room.size if room.size is not none else '미입력' }}평
   · 층 {{ room.floor if room.floor is not none else '미입력' }}</p>
<p>시설: {{ room.facilities|join(', ') }}</p>
<h2>전 세입자 한마디</h2><p>{{ room.tenant_comment }}</p>
```
{% endraw %}

`for` 반복문은 저장된 사진 파일 이름을 하나씩 꺼내 `static/room_uploads/` 경로의 이미지로 보여 준다. 사진 파일은 등록 과정에서 원래 파일 이름 대신 UUID 기반의 이름으로 저장된다.

가격은 데이터베이스에 원 단위(예: 500000)로 저장하고, 화면에서는 `// 10000`으로 나누어 만원 단위(예: 50)로 보여 준다. 저장 단위를 원으로 통일하면 방 목록에서 가격으로 정렬하거나 필터링할 때 단위가 섞이는 문제를 방지할 수 있다.

크기나 층을 입력하지 않은 방은 값이 `None`으로 전달된다. 이를 그대로 출력하면 화면에 "None"이라는 글자가 표시되므로, `is not none` 조건을 이용하여 값이 없을 때는 "미입력"을 대신 출력하였다.

## 4. 구현 결과 (Result)

로그인한 사용자가 방 목록에서 방을 선택하면 `/rooms/<room_id>` 주소로 이동하여 해당 방의 상세 정보를 확인할 수 있다. 주소에 포함된 방 ID와 Firebase에 저장된 방 데이터의 키가 동일하여, 하나의 템플릿으로 모든 방의 상세 페이지를 제공할 수 있다.

![방 상세 페이지](/assets/room-detail.png)

아래는 Firebase Realtime Database에 저장된 방 데이터의 모습이다. `rooms` 경로 아래에 UUID 형식의 방 ID가 키로 생성되어 있으며, 각 방에는 제목, 주소, 가격, 시설, 사진 파일 이름, 전 세입자 한마디 등이 저장되어 있다.

![Firebase 방 데이터](/assets/firebase-room-data.png)

존재하지 않는 방 ID로 접속하면 오류 화면 대신 "등록된 방이 없어요."라는 안내 페이지가 표시된다.

![존재하지 않는 방 안내 페이지](/assets/room-detail-404.png)

또한 가짜 데이터베이스를 활용한 단위 테스트로 방 등록, 방 상세 조회, 존재하지 않는 방 접근 시의 404 응답을 포함한 방 기능 테스트 14개가 모두 통과하는 것을 확인하였다.

```text
$ python -m unittest tests.test_room_backend
Ran 14 tests in 0.165s
OK
```

다만 현재 방 상세 템플릿은 방 정보를 나열한 기본 화면이다. 디자인 담당 팀원이 제작한 화면(사진 갤러리, 시설 체크리스트, 항목별 점수)은 아직 예시 데이터로 동작하고 있다. 향후에는 `?format=json` 응답과 디자인 화면을 연결하고, 같은 방 ID를 기준으로 해당 방의 거주 후기와 물려주기 물건을 함께 보여 주도록 개선할 수 있다.

## 5. 배운 점 (What I Learned)

이번 방 상세 페이지 구현 과정에서 화면에 정보 한 줄을 보여 주는 데에도 여러 단계의 검사가 필요하다는 점을 배웠다. 템플릿에서는 단순히 `room.title`을 출력하지만, 그 앞에서 로그인 확인, 방 ID 형식 검사, 데이터베이스 조회, 빈 값 처리 과정이 순서대로 이루어져야 화면이 안정적으로 동작한다.

또한 데이터베이스의 저장 방식을 이해해야 안전한 템플릿을 작성할 수 있다는 사실을 알게 되었다. Firebase가 빈 리스트와 `None` 값을 저장하지 않는다는 점을 알지 못했다면, 시설을 선택하지 않은 방에서만 오류가 발생하는 원인을 찾기 어려웠을 것이다.

데이터의 키를 설계하는 것도 중요하다는 점을 배웠다. 이름을 키로 사용하면 구현은 간단하지만, 같은 이름의 데이터가 등록될 때 기존 데이터가 사라질 수 있다. UUID를 키로 사용함으로써 이러한 문제를 처음부터 방지할 수 있었다.

앞으로도 사용자가 마주할 수 있는 다양한 상황을 미리 고려하고, 데이터 구조와 예외 처리를 체계적으로 설계하여 안정적인 웹 서비스를 개발하고자 한다.

## 6. 참고 자료 (References)

- Flask Blueprints: [https://flask.palletsprojects.com/en/stable/blueprints/](https://flask.palletsprojects.com/en/stable/blueprints/)
- Flask Variable Rules: [https://flask.palletsprojects.com/en/stable/quickstart/#variable-rules](https://flask.palletsprojects.com/en/stable/quickstart/#variable-rules)
- Jinja Template Designer Documentation: [https://jinja.palletsprojects.com/en/stable/templates/](https://jinja.palletsprojects.com/en/stable/templates/)
- Firebase Realtime Database: [https://firebase.google.com/docs/database](https://firebase.google.com/docs/database)
- Pyrebase4: [https://github.com/nhorvath/Pyrebase4](https://github.com/nhorvath/Pyrebase4)
- EumBang Project: [https://github.com/lunovia/2026_osp_project\_-](https://github.com/lunovia/2026_osp_project_-)
