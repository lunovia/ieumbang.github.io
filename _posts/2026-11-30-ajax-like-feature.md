---
title: "AJAX를 활용한 좋아요 기능의 동작 원리"
date: 2026-11-30 01:00:00 +0900
categories: [Concept]
tags: [AJAX, Flask, JavaScript, Fetch API]
---
---
title: "AJAX를 활용한 좋아요 기능의 동작 원리"
date: 2026-11-30 01:00:00 +0900
categories: [Concept]
tags: [AJAX, JavaScript, Flask, Fetch API]
---

## 1. 개발 배경

이음방 프로젝트를 진행하면서 상품 상세 페이지의 좋아요 기능을 구현하는 과정을 살펴보게 되었다. 기존에 HTML, CSS, JavaScript를 사용한 프론트엔드 작업은 해보았지만 AJAX라는 개념은 처음 접했기 때문에 처음에는 `fetch()`가 어떤 역할을 하는지 이해하기 어려웠다.

이번 프로젝트에서 좋아요 기능이 서버와 데이터를 주고받는 과정을 확인하면서 AJAX의 기본적인 동작 원리를 알게 되었다.

## 2. AJAX란?

AJAX(Asynchronous JavaScript and XML)는 웹 페이지를 새로고침하지 않고 서버와 데이터를 주고받을 수 있도록 하는 기술이다. 현재는 XML 대신 JSON을 사용하는 경우가 많으며, JavaScript의 `fetch()`를 이용하여 서버에 요청을 보내고 응답을 받을 수 있다.

이음방의 좋아요 기능에서는 사용자가 좋아요 버튼을 누르면 JavaScript가 Flask 서버에 요청을 보내고, 서버에서 처리한 결과를 JSON 형태로 다시 전달한다. 전달받은 결과에 따라 화면의 좋아요 상태가 변경된다.

![AJAX 통신 흐름도]({{ site.baseurl }}/assets/img/ajax-flow.png)

위 흐름처럼 브라우저에서 `fetch()`를 통해 Flask 서버에 요청을 보내고, 서버는 데이터베이스의 좋아요 상태를 확인하거나 변경한다. 이후 JSON 응답을 브라우저에 전달하면 JavaScript가 그 결과를 화면에 반영한다.

## 3. 프로젝트에서의 AJAX 활용

### 3-1. GET 요청

상품 상세 페이지가 열리면 저장되어 있는 좋아요 상태를 확인하기 위해 GET 요청을 보낸다.

```javascript
const response = await fetch(likeUrl, options);
const data = await response.json();
```

`fetch()`를 사용하여 `/item_like/<name>` 주소로 요청을 보내고, 서버에서 전달한 JSON 데이터를 `response.json()`으로 확인한다.

Flask에서는 GET 요청을 받으면 현재 로그인한 사용자의 좋아요 상태를 데이터베이스에서 가져온다.

```python
if request.method == "GET":
    liked = DB.get_heart(user_id, name)
    return jsonify({"liked": liked})
```

받아온 `liked` 값에 따라 JavaScript에서 버튼의 상태를 변경한다.

```javascript
function showLikeState(value) {
    liked = value;

    button.textContent = liked ? "♥ Liked" : "♡ Like";
    button.classList.toggle("liked", liked);
}
```

### 3-2. POST 요청

사용자가 좋아요 버튼을 클릭하면 POST 요청을 통해 변경된 좋아요 상태를 서버에 전달한다.

```javascript
const state = await sendLikeRequest(
    "POST", !liked
);
```

POST 요청에서는 변경된 상태를 JSON으로 서버에 전달한다.

```javascript
options.body = JSON.stringify({
    liked: nextState
});
```

Flask에서는 전달받은 값이 올바른 boolean 값인지 확인한 후 데이터베이스에 저장한다.

```python
data = request.get_json(silent=True) or {}
liked = data.get("liked")

if not isinstance(liked, bool):
    return jsonify({"error": "Invalid liked value"}), 400

DB.set_heart(user_id, name, liked)

return jsonify({"liked": liked})
```

서버에서 처리된 결과가 다시 JSON으로 전달되면 JavaScript가 좋아요 버튼의 상태를 변경한다.

## 4. 동작 과정 정리

좋아요 기능의 전체적인 과정은 다음과 같다.

1. 상품 상세 페이지가 열리면 JavaScript가 GET 요청을 보낸다.
2. Flask 서버가 데이터베이스에서 현재 좋아요 상태를 확인한다.
3. 서버가 JSON 형태로 결과를 반환한다.
4. JavaScript가 결과를 받아 좋아요 버튼의 상태를 표시한다.
5. 사용자가 좋아요 버튼을 클릭하면 POST 요청을 보낸다.
6. Flask 서버가 변경된 좋아요 상태를 데이터베이스에 저장한다.
7. 서버가 변경된 상태를 JSON으로 반환한다.
8. JavaScript가 페이지를 새로고침하지 않고 버튼의 상태를 변경한다.

이처럼 AJAX를 사용하면 사용자의 동작에 따라 필요한 데이터만 서버와 주고받을 수 있고, 전체 페이지를 새로고침하지 않아도 화면의 일부를 변경할 수 있다.

## 5. 배운 점

이번 프로젝트를 통해 AJAX가 단순히 화면을 변경하는 기능이 아니라, 브라우저와 서버가 비동기적으로 데이터를 주고받을 수 있도록 하는 방법이라는 것을 알게 되었다. 특히 `fetch()`를 사용하여 요청을 보내고 JSON 응답을 받아 화면에 반영하는 과정을 직접 확인하면서 프론트엔드와 백엔드가 어떻게 연결되는지 이해하는 데 도움이 되었다.

처음 접한 개념이라 익숙하지 않았지만, 실제 프로젝트의 좋아요 기능을 통해 AJAX의 기본적인 흐름을 이해할 수 있었다.

## 참고 자료

- MDN Web Docs, Fetch API
- Flask Documentation
- 이음방 프로젝트 소스 코드
