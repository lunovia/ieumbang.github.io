---
title: "Review 기능 구현하기 – 거주 후기 페이지"
date: 2026-11-29 12:00:00 +0900
categories: [Explanation]
tags: [HTML, CSS, JavaScript, Review]
---

Explanation: 거주 후기

## Context

‘이음방’은 자취하는 학생들이 방에 관한 정보를 찾기 편하게 하는 서비스이다. 방을 내놓고, 거래하는 기능이 구현됐으니 더 솔직하고 자세한 정보를 위한 ‘거주 후기’ 기능 또한 필요했다. 

## Goals: 구현할 기능들

1. 거주 후기 페이지
- 매물의 후기들을 모아볼 수 있는 페이지
    - pagenation 기능으로 더 편한 사용
    - 최신순과 별점순 정렬 기능
    - 입주 후기만 모아보거나 물려주기 후기만 모아볼 수 있다

2. 후기 상세 페이지
- 거주 후기 페이지에서 특정 후기를 클릭 시 이 페이지로 넘어간다
    - 후기 제목, 전체 별점, 후기를 남긴 방의 정보, 후기 작성 날짜, 거주 기간, 작성자 아이디
    - 좋았던 점, 아쉬웠던 점, 사진, 항목별 별점 평가
    - ‘수정’을 누를 시 후기 쓰기 페이지가 된다
    - ‘삭제’를 누를시 거주 후기 페이지로 다시 넘어간다

3. 후기 쓰기 페이지
- 매물로 나온 방에 대한 후기를 작성하는 페이지
    - 제목, 장점, 단점, 방 위치 작성 기능
    - 사진 첨부 기능
    - 별점 선택 기능

## Steps

### CSS 스타일 시트 만들기

기능들을 깔끔하게 정렬하기 위한 CSS 문서를 만들었다. 기본 CSS 문서인 Style과 페이지 별 상세 css 문서인 review를 만들었고, 여기서는 페이지 별 폰트, 마진, 배경색, 콘텐츠 정렬 등을 설정했다. 아래는 예시로, 후기 상세 페이지의 css이다. 

```css
/* 후기 상세 */
.wrap.dv{width:100%;max-width:760px;margin:0 auto;padding:26px 0 30px;display:block}
.crumb{font-size:12px;color:var(--mu);margin-bottom:10px}
.dcard{background:#fff;border:1px solid var(--ln);border-radius:18px;padding:26px 30px}
.dcard .l1{display:flex;align-items:center;gap:10px}
.dcard .stl{color:var(--star);font-size:18px}.dcard .stl i{font-style:normal;color:#d5d3cc}
.dcard .sc{font-weight:800;font-size:16px}
.dcard h1{font-size:26px;font-weight:800;margin-top:10px;line-height:1.3}
.dcard .by{font-size:13px;color:var(--mu);margin:6px 0 16px;padding-bottom:16px;border-bottom:1px solid var(--ln)}
.room{display:flex;align-items:center;gap:14px;background:var(--bg);border-radius:12px;padding:10px 14px;cursor:pointer}
.room .th{width:64px;height:50px;border-radius:8px;background:#ddd center/cover;flex:none}
.room small{display:block;font-size:11px;color:var(--mu)}.room b{display:block;font-size:15px}.room span{font-size:12px;color:var(--mu)}
.room .go{margin-left:auto;font-size:20px;color:var(--mu)}
.dcard h4{font-size:14px;font-weight:700;margin:18px 0 8px}
.ig{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}
.ig div{border:1px solid var(--ln);border-radius:10px;padding:8px 12px;font-size:12px;color:var(--mu)}
.ig b{font-size:16px;color:var(--tx);margin-right:4px}.ig s{text-decoration:none;color:var(--star);font-size:12px}.ig s i{font-style:normal;color:#d5d3cc}
.dcard h5{font-size:14px;font-weight:700;margin:18px 0 6px;color:var(--g)}.dcard h5.bad{color:var(--pe-tx)}
.dcard p.tx{font-size:14px;line-height:1.75;color:#2a2f2c}
.ph3{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
.ph3 div{height:104px;border-radius:8px;background:#ddd center/cover}
.help{display:flex;justify-content:center;margin-top:22px}
.help button{height:36px;padding:0 20px;border:1px solid var(--ln);border-radius:99px;background:#fff;font-size:13px}
.help button.on{border-color:var(--g);color:var(--g);font-weight:700}
.dact{display:flex;justify-content:space-between;margin-top:14px}
.dact .r{display:flex;gap:8px}
.dact button{height:36px;padding:0 18px;border:1px solid var(--ln);border-radius:10px;background:#fff;font-size:13px}
.dact .del{color:#c0392b;border-color:#efc9c3}
```

### 거주 후기 페이지 구현

Header부터 맨 아래 pagenation 순서로 구현해두었다. 

```html
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>이음방 · 후기</title>
<link rel="stylesheet" href="../ieumbang/common.css">
<link rel="stylesheet" href="review.css">
</head>
```

우선 Head 부분이다. 이곳에는 브라우저 탭에 뜨는 페이지의 이름과 페이지 전체에 적용할 스타일, 기본 언어 등을 지정한다. 이 아래부터는 body로, 페이지의 내용을 본격적으로 구현하는 부분이다. 

```html
<div class="top"><div><h1>거주 후기</h1><p class="sub">살아본 이화인이 남긴 솔직한 후기예요</p></div>
    <a class="btn-write" href="ReviewWritingpg.html">후기 쓰기</a></div>
```

페이지 맨 위, 제목을 지정하는 `<h1>` 태그로 ‘거주 후기’ 내용을 강조하였고, 아래 페이지가 어떤 기능을 수행하는지에 대한 사용자용 설명을 달았다. 그 옆에는 후기 쓰기 문서를 연결하여 ‘후기 쓰기’ 버튼을 누르면 해당 페이지로 넘어가게 하였다. 

```html
<button class="fchip on" data-f="all">전체</button><button class="fchip" data-f="in">입주 후기</button><button class="fchip" data-f="give">물려주기 후기</button>
    <label class="sort">정렬 <select id="sort"><option value="new">최신순</option><option value="score">별점순</option></select></label>
```

입주 후기와 물려주기 후기를 따로 볼 수 있는 페이지 틀을 JS로 마련하였다. 정렬에서 최신순을 선택하면 글들의 날짜값에 따라 최신순으로 정렬되고, 별점순을 선택하면 별점값에 따라 별점순으로 정렬되는 기능을 넣었다. 

```html
<section class="rgrid" id="rgrid">
      <article class="rc" data-type="in" data-score="4" onclick="location.href='Reviewdetails.html'">
```

`section`은 후기 카드들이 들어가는 영역이고, `article` 이 해당 영역 속 후기를 의미한다. 

- `class="rc"`: CSS에서 후기 카드의 디자인을 지정.
- `data-type="in"`: 해당 후기가 입주 후기임을 표시.
- `data-score="4"`: 후기의 별점. 여기서는 4점임을 의미.

후기 하나를 클릭하면 후기 상세 페이지로 넘어가게 코드를 짰다. 

```html
<div class="hd"><div class="th" style="background-image:url(image/reviewimage1.png)"></div><div>
          <div class="l1"><span class="tg">입주 후기</span><span class="st">★★★★<i>★</i></span><span class="sc">4.0</span></div>
          <h3>남향이라 한겨울에도 가스비가 덜 나왔어요</h3><div class="mt">채광 좋은 남향 원룸 · 대현동 · 월세 50 / 보증금 500</div></div></div>
        <div class="pc"><p><b>장점</b>앞 건물이 낮아서 점심 지나면 방 안쪽까지 해가 들어와요. 정문까지 7분이라 9시 수업도 여유 있었어요.</p><p><b class="bad">단점</b>겨울엔 창문 결로가 심해서 아침마다 닦아야 해요. 안 닦으면 창틀에 곰팡이 생겨요ㅠ</p></div>
        <div class="ft">ewha_mint · 거주 1년 6개월 · 2026.10.05</div>
      </article>
```

위는 후기 하나의 내부 구조이다. 사진, 종류, 별점, 제목, 주거 정보, 장단점, 작성자 ID, 거주 기간, 작성 날짜 등이 표시된다. 

```html
<script src="../ieumbang/auth.js"></script>
<script src="../ieumbang/common.js"></script>
<script>
(function(){
  var PER=6, grid=document.getElementById('rgrid'), pg=document.getElementById('pg');
  var cards=[].slice.call(grid.children);
  // 2·3페이지용 추가 후기 (최신순으로 이어짐)
```

여기서부터는 후기 데이터를 관리하고, 화면에 표시되는 기능을 담당하는 JS 코드다. 

```jsx
 var EXTRA=[
    ['in',4,'ewha_dawn','채광 좋고 조용해서 과제하기 딱이에요','원룸 · 대현동 · 월세 52 / 보증금 500','거주 1년','2026.09.15','오전엔 해가 잘 들고 건물 자체가 조용해요. 도서관 대신 집에서 공부하는 날이 많았어요.','수압이 샤워할 때 살짝 약해요. 관리실에 말씀드리면 점검은 해주세요.',1],
    ['in',5,'ewha_sun','집주인분이 정말 친절하세요','투룸 · 신촌동 · 월세 70 / 보증금 1000','거주 2년','2026.09.12','보일러 고장 났을 때 당일에 사람을 불러 주셨어요. 계약 연장도 편하게 해주셨어요.','방음이 아주 좋은 편은 아니에요. 복도 소리가 가끔 들려요.',2],
    ['give',4,'min_ewha','전기밥솥 상태가 생각보다 좋았어요','전기밥솥 · 대현동','','2026.09.10','내솥이 깨끗하고 취사도 잘 돼요. 설명서까지 같이 주셨어요.','보온 기능은 오래 쓰면 밥이 조금 말라요.',3],
    ['in',3,'hill_walk','역까지 가깝지만 골목이 어두워요','원룸 · 아현동 · 월세 45 / 보증금 500','거주 1년','2026.09.05','지하철역까지 3분이라 출퇴근이 정말 편했어요. 가격도 이 동네에서는 저렴한 편이에요.','밤에 골목 가로등이 적어서 늦게 오면 조금 무서워요.',4],
    ['in',5,'spring_i','신축이라 풀옵션이 전부 새것이에요','풀옵션 원룸 · 신촌동 · 월세 65 / 보증금 1000','거주 6개월','2026.09.01','에어컨, 세탁기, 냉장고까지 전부 새것이라 따로 살 게 없었어요.','관리비가 따로 나와서 여름엔 부담이 있어요.',5],
    ['give',5,'bookworm_e','책장 조립까지 해서 주셨어요','5단 책장 · 대현동','','2026.08.28','튼튼하고 책이 많이 들어가요. 운반만 하면 되도록 조립해서 주셨어요.','크기가 커서 엘리베이터 없는 건물이면 옮기기 힘들어요.',6],
    ['in',4,'lemon_ewha','주변에 식당이 많아서 편해요','원룸 · 신촌동 · 월세 58 / 보증금 500','거주 1년 6개월','2026.08.25','집 앞에 식당과 편의점이 많아서 끼니 걱정이 없었어요.','주말 밤에는 술집 때문에 조금 시끄러워요.',1],
    ['in',3,'quiet_rain','오래된 건물이라 곰팡이는 감안하셔야 해요','원룸 · 북아현동 · 월세 40 / 보증금 300','거주 1년','2026.08.20','월세가 정말 저렴하고 집주인분이 방해하지 않으세요.','장마철에는 벽 쪽 곰팡이 관리를 꼭 해야 해요.',2],
    ['give',4,'cozy_ewha','전신 거울 + 행거 세트 만족해요','거울·행거 세트 · 아현동','','2026.08.15','흠집 없이 깨끗했고 설명도 친절하게 해주셨어요.','행거 조립 나사가 하나 부족해서 직접 구했어요.',3],
    ['in',5,'sunny_e','학교까지 걸어서 5분이라 아침이 여유로워요','원룸 · 대현동 · 월세 55 / 보증금 500','거주 2년','2026.08.10','수업 10분 전에 나가도 되고 점심에 집에 와서 쉬기도 좋았어요.','주변이 조용한 대신 늦게 여는 가게가 적어요.',4],
    ['in',4,'ewha_pine','복층이라 공간이 넉넉해요','복층 원룸 · 신촌동 · 월세 60 / 보증금 700','거주 1년','2026.08.05','침실과 생활 공간이 분리돼서 손님이 와도 부담이 없어요.','여름엔 위층이 더워서 에어컨을 오래 켜야 해요.',5],
    ['give',5,'ewha_oven','에어프라이어 거의 새것이에요','에어프라이어 · 신촌동','','2026.08.01','구성품이 다 있고 세척도 깨끗했어요. 요리가 훨씬 쉬워졌어요.','부피가 커서 작은 주방에는 놓을 곳이 애매해요.',6]
  ];
```

`EXTRA`는 HTML에 미리 작성하지 않은 추가 후기 데이터를 저장하는 배열이고, 위에서 작성해둔 후기 외에 12개의 후기를 추가하기 위해 사용했다. 이는 JS 배열을 사용해 같은 구조를 반복하기 때문에 HTML로 후기를 하나하나 작성하는 것보다 편리하고, 나중에 데이터가 추가돼도 같은 구조로 나타낼 수 있다는 장점이 있다. 

이후 `innerHTML` 로 만들어둔 문자열을 실제 후기 카드로 내보내고, `sort()`를 이용해 최신순과 별점순 정렬 기능이 실제로 수행되기 위한 코드를 추가했으며 `Math` 모듈을 이용해 pagenation까지 구현했다. 

### 후기 상세 페이지 구현

이제 거주 후기 페이지에서 후기의 제목이나 이미지를 클릭하면 넘어가게 되는 후기 상세 페이지의 기능들을 구현해둘 차례다. Head 부분은 거주 후기 페이지와 유사하게 문서를 작성했다. 

```html
<main class="wrap dv">
  <div class="crumb"><a href="ReviewList.html">거주 후기</a> › 후기 상세</div>
  <article class="dcard">
    <div class="l1"><span class="tg">입주 후기</span><span class="stl">★★★★<i>★</i></span><span class="sc">4.0</span></div>
    <h1>남향이라 한겨울에도 가스비가 덜 나왔어요</h1>
    <div class="by">ewha_mint · 거주 1년 6개월 · 2026.10.05</div>
    <div class="room" onclick="location.href='../files/detail.html'"><div class="th" style="background-image:url(../ieumbang/img/room1.jpg)"></div>
      <div><small>후기를 남긴 방</small><b>채광 좋은 남향 원룸</b><span>대현동 · 월세 50 / 보증금 500 · 정문 도보 7분</span></div><span class="go">›</span></div>
    <h4>항목별 평가</h4>
    <div class="ig"><div>채광<br><b>5</b><s>★★★★★<i></i></s></div><div>방음<br><b>3</b><s>★★★<i>★★</i></s></div><div>보안 · 방범<br><b>4</b><s>★★★★<i>★</i></s></div><div>설명과 일치<br><b>5</b><s>★★★★★<i></i></s></div></div>
    <h5>좋았던 점</h5>
    <p class="tx">작년 3월에 들어와서 1년 반 살았어요. 남향인 데다 앞 건물이 낮아서 점심 지나면 방 안쪽까지 해가 들어와요. 덕분에 한겨울에도 보일러를 오래 안 틀어도 가스비가 생각보다 적게 나왔어요. 정문까지 큰길 따라 7분이라 8시 수업도 7시 50분에 나가면 충분했고, 건물 옆에 편의점이랑 코인세탁소가 있어서 이불 빨래하기도 편했어요. 집주인분이 같은 건물에 사셔서 보일러가 고장 났을 때 다음 날 바로 고쳐 주신 것도 좋았어요.</p>
    <h5 class="bad">아쉬웠던 점</h5>
    <p class="tx">겨울에는 창문 결로가 심해서 아침마다 마른 수건으로 닦아야 했어요. 며칠 안 닦았더니 창틀에 곰팡이가 생기더라고요ㅠ 들어오실 분은 제습기 하나 있으면 좋아요. 그리고 1층이 카페라 주말 낮에는 손님 소리가 조금 올라오고, 엘리베이터가 없어서 2층이어도 이사할 때 짐 옮기기는 좀 힘들었어요. 관리비 5만 원에 인터넷은 포함인데 수도·전기는 따로 내요.</p>
    <h4>사진</h4>
    <div class="ph3"><div style="background-image:url(image/preview2.jpg)"></div><div style="background-image:url(image/preview3.jpg)"></div><div style="background-image:url(image/preview4.jpg)"></div></div>
    <div class="help"><button id="hp" type="button">👍 도움이 됐어요 <span id="hn">12</span></button></div>
  </article>
  <div class="dact"><button type="button" onclick="location.href='ReviewList.html'">‹ 목록으로</button>
    <div class="r"><button type="button" onclick="location.href='ReviewWritingpg.html'">수정</button><button type="button" class="del" onclick="if(confirm('이 후기를 삭제할까요?'))location.href='ReviewList.html'">삭제</button></div></div>
</main>
</div>
```

`article` 태그로 후기 내용을 하나로 묶었다. 작성자, 거주 기간, 작성 날짜, 방 후기, 항목별 평가 등이 이 부분에 들어간다. 방의 사진은 img 태그 대신 background-image를 사용했다. 사진의 크기나 배치 등은 위에서 작성해둔 css 문서에서 지정하도록 했다. 

아래 수정 버튼을 누르면 후기 쓰기 페이지로 넘어가고, 삭제 버튼을 누르고 뜨는 팝업 메시지에 확인을 누르면 거주 후기 페이지로 넘어간다. 

추가로 후기가 도움이 되었다면 클릭하는 ‘도움이 됐어요’ 버튼 기능과 방을 클릭하면 방 상세 정보로 이동하는 기능을 만들어두었다. 전자의 경우 버튼을 눌렀을 때 값이 바뀌는 효과를 위해 JS 코드를 이용했다. 

```html
<script src="../ieumbang/auth.js"></script>
<script src="../ieumbang/common.js"></script>
<script>
var hp=document.getElementById('hp'),hn=document.getElementById('hn'),on=false;
hp.addEventListener('click',function(){on=!on;hp.classList.toggle('on',on);hn.textContent=on?13:12;});
</script>
</body>
</html>
```

### 후기 쓰기 페이지 구현

후기 상세 페이지의 ‘수정 버튼’과 거주 후기 페이지에서 ‘후기 쓰기’ 버튼에 연결해둔 HTML이다. Head는 마찬가지로 위 페이지들과 유사하게 작성한다. 

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Write a Review</title>

    <link rel="stylesheet" href="../ieumbang/common.css">
    <link rel="stylesheet" href="style.css">
    <link rel="stylesheet" href="review.css">
</head>
```

방의 후기 사진 부분이다. 마우스가 사진 영역 위에 올라가면 사진을 삭제할 수 있는 x 버튼이 나타나게 했다. 

```html
       <!-- Photo Preview -->
                    <div class="write-photo-list">

                        <div class="write-image-card">
                            <img src="image/reviewimage1.png" alt="Room photo">

                            <button type="button" class="image-delete">
                                ×
                            </button>
                        </div>

                        <div class="write-image-card">
                            <img src="image/reviewimage2.jpg" alt="Room photo">

                            <button type="button" class="image-delete">
                                ×
                            </button>
                        </div>

```

방의 별점 부분이다, 

```html
            <!-- Rating -->
                        <div class="write-rating">

                            <input type="radio" name="rating" id="star5" value="5">
                            <label for="star5">★</label>

                            <input type="radio" name="rating" id="star4" value="4" checked>
                            <label for="star4">★</label>

                            <input type="radio" name="rating" id="star3" value="3">
                            <label for="star3">★</label>

                            <input type="radio" name="rating" id="star2" value="2">
                            <label for="star2">★</label>

                            <input type="radio" name="rating" id="star1" value="1">
                            <label for="star1">★</label>

                        </div>
```

자세한 후기를 위해 사진과 영상을 업로드할 수 있는 버튼이다. 

```html
                 <!-- Photo and Video Buttons -->
                        <div class="write-upload">

                            <label class="upload-btn photo-btn">
                                <img src="image/Cameraicon.png" alt="Photo icon">
                                <span>사진</span>
                                <input type="file" accept="image/*" hidden>
                            </label>

                            <label class="upload-btn video-btn">
                                <img src="image/VIDicon.png" alt="Video icon">
                                <span>영상</span>
                                <input type="file" accept="video/*" hidden>
                            </label>

                        </div>

                    </div>

                </div>
```

이제 작성 부분이다. 제목과 위치, 장점과 단점 버튼과 아래 후기란을 만들었다. 

```html
<!-- Title -->
                <div class="write-field">

                    <label for="review-title">제목:</label>

                    <input
                        type="text"
                        id="review-title"
                        placeholder="후기 제목을 입력해주세요."
                    >

                </div>

                <!-- Location -->
                <div class="write-field">

                    <label for="review-location">방 위치:</label>

                    <input
                        type="text"
                        id="review-location"
                        placeholder="거주했던 위치를 입력해주세요."
                    >

                </div>

                <!-- Review Editor -->
                <div class="write-editor">

                    <!-- Advantages and Disadvantages -->
                    <div class="write-tabs">

                        <button type="button" class="write-tab good-tab">
                            장점
                        </button>

                        <button type="button" class="write-tab bad-tab">
                            단점
                        </button>

                    </div>

                    <!-- Writing Area -->
                    <textarea
                        class="review-content"
                        placeholder="장점과 단점을 자유롭게 작성해주세요."
                    ></textarea>

                </div>

```

그리고 `<button>` 태그를 이용해 하단의 ‘리뷰 목록으로 돌아가기’, ‘리뷰 등록’, ‘수정’, ‘삭제’ 버튼을 만들었다. 

## Result

문서에 이미지 경로를 포함해둔 코드가 몇 줄 있었으나 먼저 페이지 틀 자체를 보기 위해 다른 폴더로 옮겨두었다 

<img width="2880" height="1800" alt="스크린샷 2026-11-29 185727" src="https://github.com/user-attachments/assets/fdbef8ad-b307-43ed-9531-73712eae131e" />
<img width="2880" height="1800" alt="스크린샷 2026-11-29 185805" src="https://github.com/user-attachments/assets/470b78bc-b5d3-41aa-a933-ab47fed24598" />
<img width="2880" height="1800" alt="스크린샷 2026-11-29 185835" src="https://github.com/user-attachments/assets/5e014e7b-aacd-465f-9135-12ffb643c10a" />
<img width="2880" height="1800" alt="스크린샷 2026-11-29 185851" src="https://github.com/user-attachments/assets/875104b3-612a-4652-9eac-ab5bb680a2bb" />

## Conclusion

거주 후기 페이지 세 개는 이렇게 완성이 됐다. 다만 벡엔드에 연결하지 않으면 후기에 써둔 내용이 새로고침 시 초기화되고, 이음방에 구현해둔 다른 서비스들과 연결하지 않았기에 이 부분은 추후 해결해야 할 부분이다. 또, 페이지들끼리 호환되지 않는 기능들이 꽤 있는 것 같아서 나중 수정 단계에서 통일성을 높이는 것도 좋을 것 같다.
