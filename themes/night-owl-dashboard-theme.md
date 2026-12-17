# 밤 올빼미 브리핑룸 — 대시보드 테마 스펙

개인 대시보드를 만들 때 쓰는 테마 정의서입니다. 이 파일만 읽고도 같은 분위기를
재현할 수 있도록 색상·폰트·캐릭터·컴포넌트·애니메이션 수치를 모두 적어뒀습니다.
Claude에게 대시보드 생성을 맡길 때 이 파일을 함께 첨부하거나, 맨 아래
"복붙용 프롬프트"를 그대로 붙여넣으세요.

## 1. 컨셉

- **한 줄 요약**: 진한 네이비 밤하늘 아래, 귀여운 올빼미 마스코트가 둥실둥실
  떠다니며 브리핑해주는 개인 대시보드.
- **분위기**: 밤·별·달 + 따뜻한 크림색 글자. 딱딱한 관리자 화면이 아니라
  "밤새 공시 읽고 아침에 브리핑하는 올빼미"(@dail2.kr) 세계관의 연장선.
- **핵심 원칙**:
  - 애니메이션 효과가 많아야 한다. 정적인 화면 금지.
  - 캐릭터가 계속 움직인다(둥실둥실, 고개 갸웃, 클릭하면 폴짝).
  - 숫자는 카운트업, 카드는 차례로 팝업, 진행바는 차오르는 애니메이션.
  - 그래도 정보 가독성은 지킨다. 움직임은 장식이지 방해가 아니다.

## 2. 색상 팔레트

카드뉴스 네이비 테마와 같은 팔레트를 씁니다. 강조색은 세 가지만 씁니다.

| 역할 | 색상 | HEX | 용도 |
| --- | --- | --- | --- |
| 배경(밤하늘) | 딥 네이비 | `#0B1437` | 페이지 전체 배경 |
| 배경 그라데이션 끝 | 더 진한 네이비 | `#060B24` | 하단으로 갈수록 어둡게 |
| 카드 배경 | 네이비 패널 | `#16225C` | 카드/패널 (반투명 `rgba(22,34,92,.72)` + blur도 가능) |
| 카드 테두리 | 연한 네이비 | `#2A3A8F` | 1px 테두리, 구분선 |
| 본문 글자 | 크림 | `#FFF6E3` | 제목·본문 기본 글자 |
| 보조 글자 | 연한 크림/회청 | `#B9C4E8` | 라벨, 캡션, 흐린 정보 |
| 상승/완료 | 초록 | `#3DDC84` | 증가 수치, 완료 상태, 진행바 |
| 하락/경고 | 빨강(코랄) | `#FF5A5A` | 감소 수치, 마감 임박, 경고 |
| 포인트 | 금색 | `#FFC94D` | 별, 핵심 숫자, 배지, 강조 밑줄 |

```css
:root {
  --bg: #0B1437;
  --bg-deep: #060B24;
  --panel: #16225C;
  --panel-line: #2A3A8F;
  --cream: #FFF6E3;
  --muted: #B9C4E8;
  --up: #3DDC84;
  --down: #FF5A5A;
  --gold: #FFC94D;
}
body {
  background: linear-gradient(180deg, var(--bg) 0%, var(--bg-deep) 100%);
  color: var(--cream);
  min-height: 100vh;
}
```

## 3. 타이포그래피

전부 SIL Open Font License 1.1 폰트라 상업적 사용·임베딩 모두 가능합니다.
Google Fonts에서 바로 불러올 수 있습니다.

| 용도 | 폰트 | 비고 |
| --- | --- | --- |
| 제목·버튼·귀여운 UI | **주아 (Jua)** | 둥글둥글한 마스코트 톤의 핵심 |
| 거대한 숫자·헤드라인 | **Black Han Sans (검은고딕)** | 통계 숫자, 큰 제목 |
| 손글씨 포인트 | **Gaegu (개구)** 또는 Gowun Dodum | 말풍선, 메모, 효과음 글자 |
| 본문 보조 | Pretendard / Noto Sans KR | 긴 문장이 필요할 때만 |

```html
<link href="https://fonts.googleapis.com/css2?family=Jua&family=Black+Han+Sans&family=Gaegu:wght@400;700&display=swap" rel="stylesheet">
```

```css
h1, h2, .card-title, button { font-family: 'Jua', sans-serif; }
.big-number { font-family: 'Black Han Sans', sans-serif; }
.speech, .handwritten { font-family: 'Gaegu', cursive; }
```

- 큰 숫자는 화면에서 제일 크게. 통계 카드 숫자는 최소 40px, 히어로 숫자는 64px+.
- 자막/라벨은 주아 14~16px, 보조 글자는 `--muted` 색으로 한 단계 낮춘다.

## 4. 배경 연출

배경은 고정 레이어(`position: fixed; inset: 0; pointer-events: none`)로 깔고
콘텐츠는 그 위에 올립니다.

- **별**: 작은 점 60~120개를 무작위 위치에 뿌리고 각각 다른 주기로 반짝인다.
  크기는 1~3px, 색은 크림/금색, 일부는 십자 반짝임(✦ 모양)도 좋다.
- **별똥별**: 6~10초에 한 번, 대각선으로 빠르게 지나가는 빛줄기 1개.
- **달**: 우상단에 크림색 초승달 또는 둥근 달. 은은한 글로우(`box-shadow`)와
  아주 느린 둥실거림.
- **구름/안개**: 하단에 반투명 네이비 구름이 천천히 흘러가면 깊이감이 생긴다(선택).

```css
@keyframes twinkle {
  0%, 100% { opacity: .25; transform: scale(.8); }
  50%      { opacity: 1;   transform: scale(1.15); }
}
.star {
  position: absolute; border-radius: 50%;
  background: var(--cream);
  animation: twinkle 2.4s ease-in-out infinite;
}
/* 별마다 animation-delay와 duration을 조금씩 다르게 줄 것 */

@keyframes shooting {
  0%   { transform: translate(0,0) rotate(-35deg); opacity: 0; }
  5%   { opacity: 1; }
  15%  { transform: translate(-420px, 300px) rotate(-35deg); opacity: 0; }
  100% { opacity: 0; }
}
.shooting-star {
  position: absolute; width: 90px; height: 2px;
  background: linear-gradient(90deg, #fff, transparent);
  animation: shooting 8s linear infinite;
}
```

## 5. 캐릭터 (올빼미)

저장소 `images/` 폴더의 기준 이미지를 씁니다. 새로 그리지 말고 이 파일들을
참조하세요. 캐릭터가 매번 달라지는 것을 막기 위함입니다.

| 파일 | 캐릭터 | 용도 |
| --- | --- | --- |
| `images/owl-character-v3.png` | 3D 올빼미 v3 | 메인 마스코트. 히어로 영역, 말풍선 옆 |
| `images/owl-profile-pic.png` | 플랫 올빼미 v1 | 작은 아이콘, 카드 모서리, 로딩 표시 |

**캐릭터 고정 규칙** (이미지를 다시 생성할 때도 반드시 지킬 것):

- 부드러운 갈색 털, 큰 반짝이는 갈색 눈, 작은 둥근 안경, 작은 부리.
- 매끈한 둥근 머리, **귀털(귀처럼 솟은 깃털) 절대 없음**.
- 진한 네이비 정장.
- 귀엽지만 유치하지 않게. 현명하고 친근한 브리핑 담당자 느낌.

**캐릭터 움직임**:

- 평소: 위아래로 둥실둥실 떠다니고(`bobbing`), 가끔 고개를 갸웃한다(`tilt`).
- 클릭/탭: 폴짝 뛰고(`hop`) 말풍선 대사가 바뀐다.
- 말풍선: 올빼미 바로 옆에 붙이고, 꼬리는 짧게 올빼미 쪽만 가리킨다.
  꼬리가 캐릭터 몸을 관통하거나 길게 늘어지면 안 된다.
- 말풍선 대사 예시: "밤새 다 읽어뒀어요 🦉", "오늘 일정은 3개예요",
  "숫자만 봅니다. 감정은 빼고요", "다 했으면 도장 쾅!"

```css
@keyframes bobbing {
  0%, 100% { transform: translateY(0) rotate(-1.5deg); }
  50%      { transform: translateY(-12px) rotate(1.5deg); }
}
.owl-main {
  animation: bobbing 3.2s ease-in-out infinite;
  cursor: pointer;
  filter: drop-shadow(0 14px 24px rgba(0,0,0,.45));
}
@keyframes hop {
  0% { transform: translateY(0) scale(1,1); }
  35% { transform: translateY(-26px) scale(.96,1.05); }
  70% { transform: translateY(0) scale(1.06,.92); }
  100% { transform: translateY(0) scale(1,1); }
}
.owl-main.hop { animation: hop .55s ease; }
```

## 6. 컴포넌트

### 6-1. 대시보드 카드

- 둥근 모서리(`border-radius: 20px`), 네이비 패널 배경, 연한 테두리,
  부드러운 그림자.
- 등장할 때 아래에서 살짝 튀어오르며 차례로 나타난다(스태거 팝인).
- hover 시 4px 떠오르고 테두리가 금색으로 은은하게 빛난다.

```css
@keyframes pop-in {
  from { opacity: 0; transform: translateY(18px) scale(.96); }
  to   { opacity: 1; transform: translateY(0) scale(1); }
}
.card {
  background: var(--panel);
  border: 1px solid var(--panel-line);
  border-radius: 20px;
  padding: 20px;
  box-shadow: 0 10px 30px rgba(0,0,0,.35);
  animation: pop-in .55s cubic-bezier(.2,1.4,.4,1) both;
  transition: transform .25s ease, border-color .25s ease;
}
.card:hover { transform: translateY(-4px); border-color: var(--gold); }
/* 카드마다 animation-delay를 0.06s씩 늘려 차례로 등장시킬 것 */
```

### 6-2. 숫자 카운트업

- 통계 숫자는 0에서 목표값까지 0.8~1.2초 동안 세어 올라간다.
- 천 단위 콤마 유지, 소수점은 자릿수 고정.
- 증가는 초록, 감소는 빨강, 핵심 지표는 금색.

### 6-3. 진행바 (게이지)

- 둥근 트랙(`#0E1A4A`) 위에 초록→금색 그라데이션 바가 차오른다.
- 끝에 작은 별(✦)이나 플랫 올빼미 아이콘이 붙어 따라 움직이면 좋다.
- 너비 애니메이션 1초, `cubic-bezier(.2,.9,.3,1)`.

### 6-4. 할 일 / 퀘스트 목록

- 항목을 누르면 완료 처리: 취소선 + "완료!" 도장이 쾅 찍히는 애니메이션
  (크게 나타났다가 살짝 기울어지며 안착, 빨강/금색 도장 느낌).
- 진행률 바와 연동해 완료 비율이 실시간으로 움직인다.

```css
@keyframes stamp {
  0% { opacity: 0; transform: scale(2.2) rotate(-18deg); }
  60% { opacity: 1; transform: scale(.94) rotate(-10deg); }
  100% { opacity: 1; transform: scale(1) rotate(-12deg); }
}
.stamp {
  font-family: 'Jua', sans-serif; color: var(--down);
  border: 3px solid var(--down); border-radius: 10px;
  padding: 2px 10px; animation: stamp .4s ease both;
}
```

### 6-5. 말풍선

- 크림색 배경, 네이비 글자, 둥근 모서리 16px, Gaegu 폰트.
- 꼬리는 짧은 삼각형으로 올빼미 머리 쪽을 가리킨다.
- 대사가 바뀔 때 살짝 팝(`scale .9 → 1`) 애니메이션.

### 6-6. 배지 / 칩

- 금색 배경 + 네이비 글자, 주아 폰트, 알약 모양.
- 새 소식 배지는 가볍게 통통 튀는 애니메이션(`bounce` 1.6s).

## 7. 애니메이션 스펙 요약

| 요소 | 애니메이션 | 시간 | 이징/반복 |
| --- | --- | --- | --- |
| 별 반짝임 | opacity + scale | 1.8~3.4s (개별) | ease-in-out, 무한 |
| 별똥별 | 대각선 이동 + 페이드 | 8s 주기 중 1.2s | linear, 무한 |
| 올빼미 둥실 | translateY -12px + rotate ±1.5° | 3.2s | ease-in-out, 무한 |
| 올빼미 클릭 | hop(폴짝 + 찌그러짐) | 0.55s | ease, 1회 |
| 카드 등장 | pop-in 스태거 0.06s 간격 | 0.55s | cubic-bezier(.2,1.4,.4,1) |
| 카드 hover | translateY -4px + 테두리 금색 | 0.25s | ease |
| 숫자 카운트업 | 0 → 목표값 | 0.8~1.2s | ease-out |
| 진행바 | width 0 → 비율 | 1s | cubic-bezier(.2,.9,.3,1) |
| 완료 도장 | stamp 쾅 | 0.4s | ease |
| 말풍선 교체 | scale .9 → 1 팝 | 0.25s | ease |

- `prefers-reduced-motion` 사용자를 위해 과한 움직임은 끌 수 있게 한다.
- 애니메이션은 `transform`과 `opacity` 위주로 써서 버벅임을 막는다.

## 8. 레이아웃

- **모바일 우선** 반응형 그리드. 카드 최소 너비 260px,
  `grid-template-columns: repeat(auto-fit, minmax(260px, 1fr))`.
- 상단 히어로: 왼쪽에 큰 제목(주아/Black Han Sans) + 날짜·인사말,
  오른쪽에 3D 올빼미 + 말풍선. 모바일에서는 올빼미가 제목 아래로.
- 본문 카드 순서 예시: 오늘 일정 → 할 일(퀘스트) → 주간 목표 게이지 →
  숫자 통계 카드 → 습관 출석 도장.
- 여백은 넉넉하게(카드 간격 16~20px, 페이지 패딩 20~32px).
- 하단 고정 내비게이션이 있으면 올빼미 얼굴이 가려지지 않게 안전 영역 확보.

## 9. 하지 말 것

- 밝은 배경, 흰 카드, 회색 관리자 테마로 바꾸지 말 것. 밤하늘이 정체성이다.
- 강조색을 초록/빨강/금색 외로 늘리지 말 것(보라·핑크 그라데이션 금지).
- 올빼미에 귀털을 붙이거나 안경을 빼지 말 것.
- 정적인 화면으로 만들지 말 것. 최소한 별 반짝임 + 올빼미 둥실 + 카드 팝인은 필수.
- 말풍선 꼬리를 길게 늘이거나 캐릭터를 관통시키지 말 것.
- 숫자를 지어내지 말 것. 실제 데이터가 없으면 "예시"임을 화면에 표시할 것.

## 10. 복붙용 프롬프트

Claude에게 대시보드 생성을 맡길 때 아래 블록을 그대로 붙여넣으세요.
대괄호 부분만 원하는 내용으로 바꾸면 됩니다.

```text
개인 대시보드를 "밤 올빼미 브리핑룸" 테마로 만들어줘.

테마 규칙:
- 배경: 딥 네이비 밤하늘(#0B1437 → #060B24 그라데이션), 반짝이는 별 60~120개,
  8초에 한 번 별똥별, 우상단에 은은하게 빛나는 달.
- 색상: 크림 글자(#FFF6E3), 네이비 패널 카드(#16225C, 테두리 #2A3A8F,
  둥근 모서리 20px). 강조색은 초록(#3DDC84, 상승/완료), 빨강(#FF5A5A, 하락/경고),
  금색(#FFC94D, 포인트) 세 가지만.
- 폰트: 제목·UI는 주아(Jua), 거대한 숫자는 Black Han Sans,
  말풍선·손글씨는 Gaegu. 전부 Google Fonts, SIL OFL.
- 캐릭터: 귀여운 3D 올빼미 마스코트(갈색 털, 큰 갈색 눈, 작은 둥근 안경,
  작은 부리, 매끈한 둥근 머리, 귀털 없음, 네이비 정장)가 히어로 영역에서
  둥실둥실 떠다니고(3.2s bobbing), 클릭하면 폴짝 뛰며 말풍선 대사가 바뀐다.
  말풍선은 크림 배경 + 짧은 꼬리. 작은 아이콘 자리에는 플랫 올빼미를 쓴다.
- 애니메이션 필수: 카드가 0.06s 간격으로 차례로 팝인, 통계 숫자 카운트업(1초),
  진행바 차오르기, 할 일 클릭 시 "완료!" 도장이 쾅 찍히는 효과,
  카드 hover 시 살짝 떠오르고 테두리가 금색으로 빛남.
- 레이아웃: 모바일 우선 반응형 그리드(카드 최소 260px). 상단 히어로에
  제목+날짜+올빼미+말풍선, 아래에 카드들.

대시보드 내용:
- [여기에 보여줄 것: 예) 오늘 일정, 할 일 목록, 주간 목표, 통계 숫자 등]

데이터가 예시면 화면에 "예시 데이터"라고 표시해줘.
```

---

*이 테마는 @dail2.kr 카드뉴스 네이비 테마(진한 네이비 + 크림 타이포 +
초록/빨강/금색 강조)와 같은 팔레트를 공유합니다. 캐릭터 기준 이미지는
`images/owl-character-v3.png`(3D, 메인)와 `images/owl-profile-pic.png`
(플랫, 아이콘)를 사용하세요.*
