---
title: "AJAX를 활용한 좋아요 기능의 동작 원리"
date: 2026-11-30 01:00:00 +0900
categories: [Concept]
tags: [AJAX, Flask, JavaScript, Fetch API]
---

## 1. 개발 배경

우리 팀의 프로젝트 **이음방**(이화여대생 자취방 릴레이 서비스)은 수업에서 먼저 만든 중고거래 웹앱 **EwhaMarket**을 기반으로 시작했다. EwhaMarket은 Flask 서버와 Firebase Realtime Database로 만든 서비스이고, 이음방도 같은 구조(Flask + Firebase)를 이어받는다. 저장소에서는 `EwhaMarket/`과 `EumBang/` 폴더로 나뉘어 있다.

이 글에서 다루는 좋아요 기능은 그중 EwhaMarket의 상품 상세 페이지(`EwhaMarket/templates/product_detail.html`)와 Flask 서버(`EwhaMarket/app.py`)에 구현되어 있다. 이음방의 찜 버튼처럼 페이지 이동 없이 동작해야 하는 기능에 같은 방식을 적용할 수 있어서, 먼저 이 코드로 AJAX의 원리를 정리해 보았다.

HTML, CSS, JavaScript로 화면을 만드는 작업은 해보았지만 AJAX는 처음 접하는 개념이었다. 좋아요 버튼을 눌러도 페이지가 깜빡이지 않고 하트 모양만 바뀌는 것이 신기했고, 코드의 `fetch()`가 어떤 역할을 하는지 이해하기 어려웠다.

## 2. AJAX란?

AJAX(Asynchronous JavaScript and XML)는 **웹 페이지를 새로고침하지 않고 서버와 데이터를 주고받는 기술**이다.

### 2-1. 기존 방식과의 차이

기존 방식에서는 버튼을 누르거나 링크를 클릭하면 브라우저가 서버에 요청을 보내고, 서버는 **완성된 HTML 페이지 전체**를 다시 돌려준다. 하트 하나를 바꾸기 위해 페이지 전체를 다시 불러오는 셈이다. 화면이 깜빡이고 스크롤 위치도 초기화될 수 있다.

AJAX에서는 JavaScript가 백그라운드에서 서버에 요청을 보내고, 서버는 필요한 **데이터만(주로 JSON)** 돌려준다. JavaScript는 받은 데이터로 화면의 일부만 바꾼다.

### 2-2. "비동기"의 의미

비동기(Asynchronous)란 서버의 응답을 기다리는 동안 브라우저가 멈추지 않고 다른 일을 계속할 수 있다는 뜻이다. 코드에서는 `async`/`await`를 사용해 응답이 도착한 뒤에 다음 동작이 실행되도록 작성한다.

이름에는 XML이 들어가지만 요즘은 가볍고 JavaScript와 잘 맞는 JSON을 주로 사용하며, 요청은 `fetch()`로 보낸다.

### 2-3. 우리 프로젝트의 흐름

좋아요 버튼을 누르면 JavaScript가 Flask 서버에 요청을 보내고, 서버가 Firebase Realtime Database의 값을 확인하거나 변경한 뒤 JSON으로 결과를 돌려준다. JavaScript는 그 결과에 따라 버튼 모양을 바꾼다.

![AJAX 통신 흐름도](https://lunovia.github.io/ieumbang.github.io/assets/images/ajax-flow.png)

## 3. 프로젝트에서의 AJAX 활용

좋아요 기능은 하나의 주소 `/item_like/<name>`을 GET과 POST로 나누어 사용한다.

### 3-1. GET 요청: 저장된 상태 불러오기

상품 상세 페이지가 열리면 현재 사용자가 이 상품에 좋아요를 눌렀는지 확인하기 위해 GET 요청을 보낸다.

```javascript
const response = await fetch(likeUrl, options);
const data = await response.json();
```

`likeUrl`은 `"/item_like/" + encodeURIComponent(productName)`으로 만든 주소이며, 서버가 보낸 JSON은 `response.json()`으로 읽는다.

Flask에서는 GET 요청을 받으면 로그인한 사용자의 좋아요 상태를 DB에서 가져온다.

```python
if request.method == "GET":
    liked = DB.get_heart(user_id, name)
    return jsonify({"liked": liked})
```

받아온 `liked` 값에 따라 JavaScript가 버튼 모양을 바꾼다.

```javascript
function showLikeState(value) {
    liked = value;

    button.textContent = liked ? "♥ Liked" : "♡ Like";
    button.classList.toggle("liked", liked);
}
```

### 3-2. POST 요청: 변경된 상태 저장하기

사용자가 버튼을 클릭하면 현재 상태의 반대 값을 POST로 서버에 보낸다.

```javascript
const state = await sendLikeRequest(
    "POST", !liked
);
```

요청 본문에는 변경된 상태를 JSON으로 담는다.

```javascript
options.body = JSON.stringify({
    liked: nextState
});
```

Flask는 전달받은 값이 boolean인지 검사한 뒤 DB에 저장하고, 저장된 값을 다시 JSON으로 돌려준다.

```python
data = request.get_json(silent=True) or {}
liked = data.get("liked")

if not isinstance(liked, bool):
    return jsonify({"error": "Invalid liked value"}), 400

DB.set_heart(user_id, name, liked)

return jsonify({"liked": liked})
```

### 3-3. 로그인하지 않은 경우

좋아요는 사용자별로 저장되므로 로그인이 필요하다. 로그인하지 않은 상태로 요청하면 서버는 `{"error": "Login required"}`와 함께 **401 상태 코드**를 반환한다. JavaScript는 응답 코드를 확인해 로그인이 필요하다는 오류로 처리하고, 응답이 정상이 아니거나 `liked`가 boolean이 아닌 경우에도 오류로 처리한다. 이처럼 AJAX에서는 성공한 경우뿐 아니라 실패한 경우의 응답도 직접 확인해야 한다.

## 4. 동작 과정 정리

1. 상품 상세 페이지가 열리면 JavaScript가 GET 요청을 보낸다.
2. Flask 서버가 DB에서 현재 좋아요 상태를 확인한다.
3. 서버가 JSON으로 결과를 반환한다.
4. JavaScript가 버튼 상태(♡ Like / ♥ Liked)를 표시한다.
5. 사용자가 버튼을 클릭하면 POST 요청을 보낸다.
6. Flask 서버가 변경된 상태를 DB에 저장한다.
7. 서버가 저장된 상태를 JSON으로 반환한다.
8. JavaScript가 페이지를 새로고침하지 않고 버튼 상태를 바꾼다.

이처럼 AJAX를 쓰면 필요한 데이터만 주고받고 화면의 일부만 바꿀 수 있어 사용자 경험이 자연스러워진다.

## 5. 배운 점

AJAX는 단순히 화면을 바꾸는 기능이 아니라, 브라우저와 서버가 비동기적으로 JSON 데이터를 주고받는 방식이라는 것을 알게 되었다. 하나의 주소를 GET(조회)과 POST(저장)로 나누어 쓰는 구조, 서버에서 입력값을 검증하는 이유, 로그인 여부에 따른 오류 처리까지 직접 코드로 확인하면서 프론트엔드와 백엔드가 어떻게 연결되는지 이해할 수 있었다. 이음방의 방 상세 페이지에는 찜 버튼(♡/♥)이, 후기 상세 페이지에는 "도움이 됐어요" 버튼이 있다. 현재는 화면에서만 모양이 바뀌고 서버에 저장되지 않아 새로고침하면 사라진다. 이 글에서 살펴본 GET/POST 방식을 적용하면 사용자별로 찜 상태와 도움이 됐어요 수를 저장하고, 페이지를 새로고침하지 않고도 반영할 수 있을 것이다. 서버 쪽도 방 목록과 상세 요청에 `?format=json`을 붙이면 JSON을 반환하도록 되어 있어 `fetch()`와 연결하기 좋은 구조다.

## 참고 자료

- [MDN Web Docs, Using the Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [MDN Web Docs, AJAX](https://developer.mozilla.org/en-US/docs/Web/Guide/AJAX)
- [Flask Documentation](https://flask.palletsprojects.com/)
- [이음방 프로젝트 저장소](https://github.com/lunovia/2026_osp_project_-)
