# 카카오 지도 API 연동 시 발생할 수 있는 오류와 Fallback을 활용한 대응 방법

**Category: Tip & Debugging**

## 1. 개발 배경 (Context)

우리 팀은 이화여자대학교 학생들을 대상으로 자취방 정보와 거주 후기, 생활용품 물려주기 정보를 제공하는 웹 서비스인 '이음방(Ieumbang)'을 개발하고 있다.

이음방의 주요 기능 중 하나는 지도 기반의 방 찾기와 동네 지도 서비스이다. 사용자는 지도를 통해 자취방의 위치를 확인하고, 학교 정문과의 거리 및 주변 생활시설 정보를 살펴볼 수 있다.

프로젝트에서는 HTML, CSS, JavaScript를 활용하여 기본 지도 화면을 구성하고, 실제 지도 서비스를 제공하기 위해 카카오 지도 API를 연동하였다.

그러나 외부 API를 활용하는 기능은 API 키 설정, 네트워크 연결 상태, 외부 서비스의 응답 여부 등 다양한 환경적 요인에 영향을 받는다. 이에 따라 외부 지도 API를 사용할 수 없는 상황에서도 기본 화면을 제공할 수 있도록 Fallback 방식을 적용하였다.

## 2. 문제 상황 및 목표 (Problem or Goal)

외부 지도 API를 사용하는 웹페이지에서는 다음과 같은 문제가 발생할 수 있다.

- JavaScript API 키가 설정되지 않은 경우
- API 사용이 허용되지 않은 도메인에서 접근하는 경우
- 네트워크 문제로 지도 SDK를 불러오지 못하는 경우
- 지도 객체를 생성하는 초기화 과정에서 오류가 발생하는 경우

이러한 상황에 대한 대응이 없다면 지도 영역이 비어 있거나 사용자가 지도 기능을 이용하지 못할 수 있다.

이음방에서는 카카오 지도 API의 사용 가능 여부에 따라 실제 지도와 기존에 구현한 기본 그림 지도를 선택적으로 표시하도록 구성하였다.

이처럼 특정 기능을 정상적으로 사용할 수 없을 때 대체 기능을 제공하는 방식을 Fallback이라고 한다. 이번 글에서는 이음방 프로젝트에서 Fallback을 구현한 방법과 지도 연동 과정에서 문제가 발생했을 때 확인해야 할 사항을 설명하고자 한다.

## 3. 구현 과정 (Steps)

### 3-1. API 설정 파일 분리

먼저 카카오 지도 API의 JavaScript 키를 `kakao-config.js`라는 별도의 파일에서 관리하도록 구성하였다.

```javascript
window.KAKAO_MAP_KEY = 'YOUR_JAVASCRIPT_KEY';
```

위 코드는 실제 프로젝트에서 사용한 API 키를 예시 값으로 대체한 것이다.

API 설정과 지도 기능을 서로 다른 파일로 분리하면 API 키를 변경해야 할 때 지도 구현 코드 전체를 수정할 필요가 없다. 또한 설정과 기능의 역할을 구분할 수 있어 코드의 유지보수가 편리해진다.

다만 JavaScript 설정 파일은 브라우저에서 접근할 수 있으므로, 파일을 분리한다고 해서 API 키가 외부에 노출되지 않는 것은 아니다. 따라서 카카오 개발자 설정에서 API 사용을 허용할 사이트 도메인을 적절하게 관리해야 한다.

### 3-2. 스크립트 실행 순서 관리

`map.html`에서는 지도 관련 JavaScript 파일을 다음과 같은 순서로 불러온다.

```html
<script src="auth.js"></script>
<script src="common.js"></script>
<script src="map.js"></script>
<script src="kakao-config.js"></script>
<script src="kakao-map.js"></script>
```

`map.js`는 기본 지도와 방 목록, 필터링, 검색 등의 화면 동작을 담당한다. `kakao-config.js`는 카카오 지도 API 키를 설정하며, `kakao-map.js`는 해당 설정을 읽어 외부 지도 API를 연동한다.

특히 `kakao-config.js`는 `kakao-map.js`보다 먼저 실행되어야 한다. 실행 순서가 반대로 되어 있다면 실제 API 키가 설정되어 있더라도 지도 연동 코드가 이를 읽지 못할 수 있기 때문이다.

JavaScript 파일을 기능별로 분리할 때에는 각 파일의 역할뿐만 아니라 파일 사이의 의존 관계와 실행 순서도 고려해야 한다.

### 3-3. API 키가 없는 경우 처리

`kakao-map.js`에서는 외부 API를 불러오기 전에 JavaScript 키가 존재하는지 확인한다.

```javascript
var KEY = window.KAKAO_MAP_KEY;

if (!KEY) {
    console.info(
        '[이음방] kakao-config.js 에 카카오 JavaScript 키를 넣으면 카카오 지도가 표시됩니다. (지금은 기본 지도)'
    );
    return;
}
```

API 키가 존재하지 않는 경우에는 콘솔에 안내 메시지를 출력하고 `return`을 통해 지도 API 연동 함수의 실행을 종료한다.

이때 기존 HTML과 CSS로 구성된 기본 지도는 그대로 유지된다. 따라서 API 키가 없는 개발 환경에서도 기본적인 지도 화면과 데모 기능을 확인할 수 있다.

이러한 방식은 필요한 설정이 준비되었는지 미리 확인하고, 조건을 충족하지 못했을 때 이후 작업을 실행하지 않는다는 점에서 유용하다.

### 3-4. SDK의 비동기 로딩과 오류 처리

카카오 지도 SDK를 불러오기 위해 JavaScript에서 동적으로 `script` 요소를 생성하였다.

```javascript
var s = document.createElement('script');

s.src = 'https://dapi.kakao.com/v2/maps/sdk.js?appkey='
    + encodeURIComponent(KEY)
    + '&autoload=false';
```

`document.createElement()`는 새로운 HTML 요소를 생성하는 메서드이다. 이를 활용하여 카카오 지도 SDK의 주소를 설정하고 외부 JavaScript 파일을 불러올 수 있다.

또한 `autoload=false` 옵션을 사용하여 SDK가 로드된 이후 지도 초기화 시점을 직접 제어하도록 구성하였다.

```javascript
s.onload = function () {
    try {
        kakao.maps.load(init);
    } catch (e) {
        fail(e);
    }
};

s.onerror = function () {
    fail(new Error(
        '카카오 지도 SDK 를 불러오지 못했어요. (키/네트워크 확인)'
    ));
};

document.head.appendChild(s);
```

`onload`는 스크립트가 정상적으로 로드되었을 때 실행되는 이벤트이다. SDK가 로드되면 `kakao.maps.load(init)`을 호출하여 지도 초기화를 진행한다.

반면 `onerror`는 스크립트를 불러오는 과정에서 오류가 발생했을 때 실행된다. 이 경우 `fail()` 함수를 호출하여 대체 화면을 유지하도록 구성하였다.

또한 `try-catch`를 활용하여 API 초기화 호출 과정에서 예외가 발생했을 때도 오류를 처리할 수 있도록 하였다. 지도 객체를 생성하고 초기 화면을 구성하는 `init()` 함수 내부에도 별도의 `try-catch`가 적용되어 있다.

외부 API는 항상 정상적으로 응답한다는 보장이 없으므로, 성공했을 때의 동작뿐만 아니라 실패했을 때의 동작도 함께 정의하는 것이 중요하다.

### 3-5. Fallback 함수 구현

외부 지도 API를 사용할 수 없는 경우 다음 함수가 실행된다.

```javascript
function fail(e) {
    console.error(
        '[이음방] 카카오 지도를 사용할 수 없어 기본 지도를 표시합니다.',
        e
    );

    document.body.classList.remove('kakao-on');
}
```

`console.error()`는 개발자 도구의 콘솔에 오류 메시지와 관련 정보를 출력한다. 이를 통해 개발자는 문제가 발생한 상황을 확인하고 오류의 원인을 추적할 수 있다.

`classList.remove()`는 HTML 요소에 적용된 특정 클래스를 제거하는 메서드이다. 위 코드에서는 `body` 요소에서 `kakao-on` 클래스를 제거하여 기본 지도가 표시되는 상태로 돌아가도록 한다.

오류 처리 코드를 하나의 함수로 관리하면 여러 위치에서 발생하는 오류에 대해 동일한 대체 동작을 적용할 수 있다. 또한 이후 오류 처리 방식을 수정해야 할 때 중복된 코드를 각각 변경할 필요가 없다.

### 3-6. CSS 클래스를 활용한 지도 전환

카카오 지도 객체를 생성한 이후에는 다음 코드를 통해 `body` 요소에 `kakao-on` 클래스를 추가한다.

```javascript
document.body.classList.add('kakao-on');
```

이 클래스는 카카오 지도와 기본 그림 지도 중 어떤 화면을 표시할지 결정하는 역할을 한다.

`map.css`에는 다음과 같은 코드가 작성되어 있다.

```css
.kakao-canvas {
    position: absolute;
    inset: 0;
    z-index: 0;
}

body:not(.kakao-on) .kakao-canvas {
    display: none;
}

body.kakao-on .map-inner {
    display: none;
}
```

`kakao-on` 클래스가 존재하지 않으면 카카오 지도 영역인 `kakao-canvas`가 숨겨지고 기존 기본 지도가 표시된다.

반대로 `kakao-on` 클래스가 존재하면 기존 지도 영역인 `map-inner`가 숨겨지고 카카오 지도가 표시된다.

이러한 방식은 JavaScript가 지도 연동 상태를 관리하고 CSS가 실제 화면 표시를 담당하도록 역할을 분리한다는 장점이 있다.

또한 기본 지도 요소를 삭제하지 않고 숨기는 방식이므로, 초기화 과정에서 문제가 발생했을 때 해당 클래스를 제거하여 다시 기본 지도를 표시할 수 있다.

## 4. 지도 API 오류 발생 시 확인할 사항 (Debugging)

카카오 지도가 정상적으로 표시되지 않을 경우에는 코드 전체를 수정하기보다 오류의 발생 원인을 단계적으로 확인하는 것이 효율적이다.

### 4-1. API 키 및 도메인 설정 확인

먼저 `kakao-config.js`에 올바른 JavaScript 키가 설정되어 있는지 확인한다.

또한 카카오 개발자 사이트에서 현재 웹페이지의 주소가 API 사용을 허용하는 사이트 도메인으로 등록되어 있는지 확인해야 한다.

로컬 환경에서 테스트하는 경우 프로젝트 설정에서는 다음 주소를 사용하는 방법을 안내하고 있다.

```text
http://localhost:8000
```

GitHub Pages에서 서비스를 실행하는 경우에도 실제 배포 사이트의 도메인이 허용되어 있는지 확인해야 한다.

### 4-2. 로컬 웹 서버를 통한 실행

HTML 파일을 직접 열면 브라우저에서 `file://` 주소를 사용하게 된다. 이 경우 외부 지도 API를 이용하기 위한 환경 설정이 맞지 않을 수 있다.

프로젝트의 설정 파일에서는 Python의 간단한 HTTP 서버를 활용하는 방법을 안내하고 있다.

```bash
python -m http.server 8000
```

프로젝트 최상위 폴더에서 위 명령어를 실행하면 로컬 웹 서버를 사용할 수 있다.

이후 브라우저에서 다음 주소에 접속한다.

```text
http://localhost:8000/ieumbang/map.html
```

이를 통해 웹 서버 환경에서 지도 API 연동 여부를 확인할 수 있다.

### 4-3. 브라우저 개발자 도구 확인

지도가 표시되지 않는다면 브라우저에서 F12를 눌러 개발자 도구를 실행하고 Console 탭을 확인한다.

이음방에서는 API 키가 없는 경우 `console.info()`를, SDK 로딩이나 초기화 과정에서 오류가 발생한 경우 `console.error()`를 활용하도록 구성하였다.

또한 Network 탭에서 외부 SDK 요청이 정상적으로 처리되었는지 확인할 수 있다.

이를 통해 문제가 API 설정에서 발생한 것인지, 네트워크 연결에서 발생한 것인지, JavaScript 실행 과정에서 발생한 것인지 범위를 좁힐 수 있다.

## 5. 구현 결과 (Result)

이음방의 지도 기능은 카카오 지도 API의 사용 가능 여부에 따라 두 가지 화면을 제공하도록 구성되어 있다.

**API를 정상적으로 사용할 수 있는 경우**

카카오 지도를 표시하고, 방 목록의 선택 및 필터링 상태에 따라 지도 위의 가격 마커와 관련 정보를 갱신하도록 구성하였다.

**API를 사용할 수 없는 경우**

외부 지도를 불러오지 않고 기존에 HTML과 CSS로 구현한 기본 그림 지도를 표시하도록 구성하였다.
![ ](../assets/kakao-map-success.png)


*Figure 1. Map displayed using the Kakao Maps API.*
![ ](../assets/kakao-map-fallback.png)



*Figure 2. Fallback map displayed without the Kakao Maps API.*

Fallback을 통해 외부 서비스에 대한 의존성을 줄이고, API 설정이 완료되지 않은 환경에서도 지도 화면의 기본적인 구성을 확인할 수 있다.

다만 현재 프로젝트에서는 방의 위치와 지도 위의 거리 정보를 표시하기 위해 샘플 좌표를 사용하고 있다. 따라서 기본 지도는 실제 지리 정보를 완전히 대체하는 기능이 아니라 개발 및 시연을 위한 대체 화면이다.

또한 현재 오류 처리는 API 키 누락, SDK 로딩 실패 및 초기화 과정의 예외를 중심으로 구현되어 있다. 지도 초기화 이후 발생할 수 있는 모든 네트워크 오류나 실행 오류까지 처리하는 것은 아니므로, 향후에는 오류 대응 범위를 확대할 필요가 있다.

## 6. 배운 점 (What I Learned)

이번 프로젝트의 지도 연동 구조를 통해 외부 API를 활용할 때에는 기능을 정상적으로 구현하는 것뿐만 아니라 해당 기능을 사용할 수 없는 상황도 고려해야 한다는 점을 알 수 있었다.

Fallback을 활용하면 외부 서비스의 문제로 인해 웹페이지의 주요 화면 전체가 영향을 받는 상황을 줄일 수 있다. 특히 팀 프로젝트에서는 팀원마다 개발 환경과 API 설정이 다를 수 있으므로 이러한 대체 기능이 개발과 테스트 과정에서도 유용하다.

또한 API 설정 파일과 실제 기능 구현 파일을 분리하고, JavaScript와 CSS의 역할을 구분하는 방식이 코드의 유지보수성을 높이는 데 도움이 된다는 점을 이해할 수 있었다.

오류가 발생했을 때에는 무조건 코드를 수정하기보다 API 키, 사이트 도메인, 스크립트 로딩 상태, 콘솔 메시지를 순서대로 확인하는 것이 효율적이다.

앞으로 외부 API를 사용하는 기능을 개발할 때에도 정상적인 실행 환경뿐만 아니라 예외적인 상황을 고려하여 더욱 안정적인 서비스를 구현하고자 한다.

## 7. 참고 자료 (References)

- Kakao Developers: https://developers.kakao.com/
- Kakao Maps API Guide: https://apis.map.kakao.com/web/guide/
- MDN Web Docs – Element.classList: https://developer.mozilla.org/en-US/docs/Web/API/Element/classList
- MDN Web Docs – Document.createElement(): https://developer.mozilla.org/en-US/docs/Web/API/Document/createElement
- MDN Web Docs – try...catch: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch
- 이음방 프로젝트 소스 코드: `map.html`, `map.js`, `map.css`, `kakao-config.js`, `kakao-map.js`
