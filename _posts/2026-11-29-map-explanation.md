---
layout: post
title: "이음방의 지도 기능: 카카오 지도 위에 방과 동네를 올리는 방법"
date: 2026-11-29 10:00:00 +0900
categories: [Explanation]
---

## 들어가며

이음방은 이화여대 학생이 살던 방을 다음 학생에게 이어 주는 자취방 릴레이 서비스입니다. 방을 구하는 학생에게 가장 중요한 질문은 "이 방이 학교에서 얼마나 멀고, 주변에 뭐가 있나?"이고, 이 질문에 답하는 화면이 바로 **지도**입니다. 저는 팀 프로젝트에서 이 지도 부분을 맡았습니다.

이 글에서는 이음방의 지도가 어떤 화면으로 이루어져 있는지, 카카오 지도 API를 어떻게 연결했는지, 그리고 검색이나 필터를 바꿀 때 지도가 어떻게 따라 움직이는지를 설명합니다.

## 지도 화면은 두 가지입니다

![방 찾기 화면의 카카오 지도](https://lunovia.github.io/ieumbang.github.io/assets/images/map-find-kakao.png)

![동네 지도 화면](https://lunovia.github.io/ieumbang.github.io/assets/images/map-neighbor-kakao.png)


이음방의 지도는 `ieumbang/map.html` 한 페이지 안에서 두 가지 화면으로 나뉩니다.

- **방 찾기**: 왼쪽에는 방 목록이, 오른쪽에는 지도가 있습니다. 지도에는 방마다 월세 가격이 핀으로 찍혀 있고, 방을 선택하면 이화여대 정문에서 그 방까지 점선이 이어집니다.
- **동네 지도**: 한 방을 중심으로 도보 5분(400m), 10분(800m) 반경 원을 그리고, 그 안의 편의점, 카페, 세탁소 같은 시설을 핀으로 보여 줍니다.

상단 메뉴에서 두 화면을 눌러도 페이지가 새로고침되지 않고 `body`의 `data-view` 값(`find` 또는 `map`)만 바뀝니다. 그래서 같은 카카오 지도 객체를 화면마다 하나씩 미리 만들어 두고 보여 주기만 바꿉니다.

## 카카오 지도 API 연결하기

카카오 지도는 [카카오 개발자 사이트](https://developers.kakao.com)에서 앱을 만들고 **JavaScript 키**를 받아야 쓸 수 있습니다. 같은 앱의 플랫폼 설정에서 Web 사이트 도메인에 `http://localhost:8000`을 등록하고, 카카오맵 사용 설정을 켜야 합니다. 키는 따로 `kakao-config.js`에 넣어 두었습니다.

```javascript
window.KAKAO_MAP_KEY = '여기에 JavaScript 키';
```

SDK는 `kakao-map.js`가 직접 불러옵니다. 이때 `autoload=false`를 붙이고, SDK가 다 내려온 뒤에 `kakao.maps.load(init)`로 지도를 만듭니다.

```javascript
var s = document.createElement('script');
s.src = 'https://dapi.kakao.com/v2/maps/sdk.js?appkey=' + encodeURIComponent(KEY) + '&autoload=false';
s.onload = function () { kakao.maps.load(init); };
document.head.appendChild(s);
```

키가 비어 있거나 SDK 로딩에 실패하면 `fail()`이 호출되어 원래 만들어 둔 그림 지도(CSS로 만든 목업)가 그대로 보입니다. 키가 없는 팀원의 컴퓨터에서도 화면이 깨지지 않도록 한 안전장치입니다.

## 디자인 좌표를 위도·경도로 바꾸기

처음에는 Figma 디자인을 따라 HTML로 지도 화면을 만들었기 때문에, 핀의 위치가 `left: 920px; top: 485px` 같은 픽셀 값으로 들어 있었습니다. 카카오 지도는 위도와 경도를 쓰므로 둘을 이어 줄 변환이 필요했습니다.

기준은 이화여대 정문입니다. 정문의 픽셀 위치와 실제 위도·경도(`37.5596, 126.9468`)를 기준점으로 삼고, 디자인의 1px을 약 3.4m로 가정해서 거리를 환산합니다.

```javascript
function offset(ll, dxMeters, dyMetersSouth) {
  return {
    lat: ll.lat - dyMetersSouth / 111320,
    lng: ll.lng + dxMeters / (111320 * Math.cos(ll.lat * Math.PI / 180))
  };
}
function pxToLL(ref, refLL, x, y) {
  return offset(refLL, (x - ref.x) * M_PER_PX, (y - ref.y) * M_PER_PX);
}
```

위도 1도는 약 111,320m이고, 경도 1도의 길이는 위도의 코사인 값에 비례해서 줄어듭니다. 이 두 가지로 "정문에서 동쪽으로 100m, 남쪽으로 200m"를 위도·경도 차이로 바꿀 수 있습니다. 덕분에 HTML에 있는 핀 데이터를 그대로 읽어서 지도에 올릴 수 있었습니다.

## 카카오 지도에 무엇을 그리나

| 그리는 것 | 사용한 API | 용도 |
|---|---|---|
| 가격 핀, 정문, 학교 이름 | `CustomOverlay` | 디자인대로 꾸민 HTML을 지도 위에 올림 |
| 정문에서 선택한 방까지의 점선 | `Polyline` | 도보 거리를 눈으로 확인 |
| 400m, 800m 반경 | `Circle` | 도보 5분, 10분 범위 |
| 검색 결과에 맞춘 화면 | `LatLngBounds` | 보이는 핀이 모두 들어오도록 확대·이동 |

![방 찾기 화면의 카카오 지도: 가격 핀과 정문에서 선택한 방까지의 점선]({{ "/assets/images/map-find-kakao.png" | relative_url }})
*방 찾기 화면. 왼쪽 방 목록에서 고른 방이 지도에서 크게 표시되고(50 / 500), 이화여대 정문에서 그 방까지 점선이 이어집니다.*

![동네 지도 화면: 도보 5분, 10분 반경과 주변 시설 핀]({{ "/assets/images/map-neighbor-kakao.png" | relative_url }})
*동네 지도 화면. 선택한 방("내가 보는 방")을 중심으로 도보 5분 반경 원이 그려지고, 편의점, 세탁소, 마트, 안심 귀갓길 같은 주변 시설이 핀으로 표시됩니다.*


기본 마커 대신 `CustomOverlay`를 쓴 이유는 가격이 적힌 알약 모양 핀과 선택된 핀의 큰 모양을 Figma 디자인 그대로 유지하고 싶었기 때문입니다. 핀을 누르면 원래 HTML 요소의 `click()`을 대신 호출해서, 목록에서 방을 선택하는 기존 동작을 다시 쓸 수 있었습니다.

## 목록과 지도를 동기화하기

방 목록, 검색, 필터는 `map.js`가 담당하고, 카카오 지도는 `kakao-map.js`가 따로 담당합니다. 두 파일이 서로를 직접 호출하면 코드가 얽히기 쉬워서, 지도 쪽은 **HTML의 상태를 읽어서 다시 그리는 방식**으로 만들었습니다.

필터나 검색 결과에 해당하지 않는 핀에는 `is-off` 클래스가, 선택된 방에는 `is-selected` 클래스가 붙습니다. `MutationObserver`가 이 클래스와 위치 변화를 감지하면, 지도는 기존 도형을 모두 지우고 현재 상태대로 다시 그립니다.

```javascript
new MutationObserver(schedule).observe(target, {
  subtree: true, childList: true, attributes: true,
  attributeFilter: ['class', 'style']
});
```

한 번에 여러 변화가 생겨도 `requestAnimationFrame`으로 모아서 한 번만 다시 그립니다. 홈 화면의 검색창에서 "대현동"을 검색해 들어오면, 보이는 방이 하나라서 지도가 그 방을 중심으로 확대됩니다. "세탁기"처럼 여러 방이 걸리면 남은 핀이 모두 보이는 범위로 맞춰집니다. 다만 방을 선택만 했을 때는 지도가 움직이지 않도록, 보이는 핀 목록이 바뀐 경우에만 범위를 조정합니다.

## 돌아보며

이 구조 덕분에 지도 기능을 팀원들의 코드와 분리해서 만들 수 있었고, 카카오 키가 없어도 기본 화면이 동작합니다. 아쉬운 점도 있습니다. 지금 방의 좌표는 디자인 위치에서 환산한 **샘플 값**이라 실제 주소와 정확히 맞지 않습니다. 서비스로 이어 간다면 방을 등록할 때 주소를 입력받고, 카카오의 주소 검색(Geocoder)으로 실제 위도·경도를 저장해야 합니다. 또 지금은 방 4개만 있어서 상태를 통째로 다시 그려도 빠르지만, 방이 수백 개로 늘어나면 마커 클러스터링이나 화면 범위 안의 방만 불러오는 방식이 필요합니다.

그래도 Figma 디자인을 지도 API 위에 옮기면서 좌표계, 오버레이, 이벤트 동기화까지 한 번에 경험해 볼 수 있었습니다.

## 참고

- [Kakao Maps Web API 가이드](https://apis.map.kakao.com/web/guide/)
- 이음방 프로젝트 저장소의 `ieumbang/kakao-map.js`, `ieumbang/map.js`
