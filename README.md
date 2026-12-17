# MUSE — @dail2.kr 클로드 프롬프트 모음

@dail2.kr(밤새 공시 읽고 아침에 브리핑하는 올빼미) 카드뉴스와 릴스를 만드는
Claude 예약작업용 프롬프트 모음입니다. Notion "뮤즈 프롬프트" 페이지와 같은 내용입니다.

## 프롬프트

| 파일 | 용도 |
| --- | --- |
| `prompts/claude-cardnews-prompt-v2-toon-theme.md` | 매일 카드뉴스(8장) 제작용. 인스타툰 테마 적용. |
| `prompts/claude-reel-prompt.md` | 릴스 제작용. 공시 교실 날짜에는 반드시 릴스 제작. |

## 테마

| 파일 | 용도 |
| --- | --- |
| `themes/night-owl-dashboard-theme.md` | 개인 대시보드 "밤 올빼미 브리핑룸" 테마 스펙. 색상·폰트·캐릭터·애니메이션 수치와 복붙용 생성 프롬프트 포함. |

## 규칙 요약

- 숫자는 출처 문서에 있는 것만 사용하고, 없으면 만들지 말고 `[확인 필요]` 표시.
- 첫 문장은 결론/반전으로 시작. 투자 권유 금지, 면책 문구 필수.
- 카드뉴스 캐릭터: 플랫 프로필 올빼미(v1). 귀를 붙이지 말 것.
- 릴스 캐릭터: 3D 올빼미(v3). 움직이는 장면 + 큰 타이포 자막 + 한국어 내레이션 + 낮은 음악.
- 공시 교실은 릴스만 올린다. 카드뉴스 캐러셀로 올리지 않는다.

## 첨부 이미지

Claude 예약작업에 프롬프트와 함께 첨부해야 캐릭터가 매번 달라지지 않습니다.

- 카드뉴스 작업: `images/owl-profile-pic.png` + `images/cardnews-cover-sample-flat.webp`
- 릴스 작업: `images/owl-character-v3.png` + `images/cardnews-cover-sample-toon.webp`
- 인스타툰 4컷 참고: `images/owl-toon-ep1-panel1-v2.png` ~ `panel4-v2.png`

> 이미지 파일은 `images/` 폴더에 올라가 있습니다.

## 관련 링크

- Instagram: https://www.instagram.com/dail2.kr/
- Notion "뮤즈 프롬프트": https://app.notion.com/p/433952ebd6fc81c2bc6ef4fdaedd9e4c?pvs=204
