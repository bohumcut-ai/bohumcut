# 보험컷AI 웹 배포 — 완료 기록 (2026-12-13 17:20)

## 결과
- 공개 URL: **https://bohumcut-ai.github.io/bohumcut/** (HTTP 200, text/html, 37,387B)
- 저장소: https://github.com/bohumcut-ai/bohumcut (Public, main)
  - `2299c36` 안내문 스타일 정리
  - `543bf97` 보험컷AI · 30초 내 보험 스캔 공개 페이지 (구글 폼 상담 접수 연동)
- GitHub Pages: main / (root) — 사용자가 UI에서 활성화(앱 토큰에는 pages 권한이 없어 API로 불가)
- 구글 폼 연동: 라이브 URL에서 실제 제출 → 8개 항목 정상 기록 확인 후 테스트 응답 삭제(현재 응답 0건)

## 구성 파일
- index.html — 단일 파일 페이지(외부 라이브러리 없음), 신청 모달에서 `URLSearchParams` + `fetch(..., {mode:'no-cors'})` 로 구글 폼 POST
- icon-192.png / icon-512.png / apple-touch-icon.png — `downloads/bohumcut_ai_profile.png` 축소
- og-image.png — 1200×630 (다크 배경 + 프로필 이미지)
- .nojekyll, README.md

## 구글 폼 entry 매핑 (검증됨)
| 항목 | entry ID | 비고 |
|---|---|---|
| 성함/닉네임 | entry.2068462420 | 필수 |
| 연락처 | entry.2015099621 | 필수 |
| 출생연도·성별 | entry.946938409 | `30대 / 남성` 형식 |
| 직업군 | entry.647683232 | 필수 라디오 |
| 병력 이력 | entry.1679224307 | 빈 값이면 `없음` |
| 월 보험료대 | entry.1369079206 | 없음/5~10만 원/10~20만 원/20만 원 이상 |
| 관심담보 | entry.188722140 | 체크박스(복수) |
| 추가 말씀 | entry.2144093613 | 플랜·진단점수·가입내역·첨부파일명 포함 |

formResponse: https://docs.google.com/forms/d/e/1FAIpQLSdGx03wfSc1b4wklc9wj4MVhXuXrwa4VunE4CjxpkrackFhtg/formResponse (fvv=1, pageHistory=0 동봉)

## 남은 선택 사항
- 저장소 설명·Website 필드: 앱 권한 밖(403). GitHub에서 직접 입력(선택).
- 앱 내 미니앱(`mini-apps/bohumcut/index.html`)은 여전히 localStorage만 사용 — 원하면 같은 폼 전송 코드로 맞출 수 있음.

---

# v3 — 디자인 업그레이드 (2026-12-14)

디자인 감사와 방향은 `DESIGN-v3.md`에 정리. 카피·점수 로직·구글 폼 연동은 그대로 두고 화면만 다시 지었다.

## 바뀐 것
- 팔레트: 다크+네온 시안 → 크림 종이(#F4F1E9) · 잉크(#1B1917) · 에메랄드(#0E6B4F) 한 가지 액센트
- 타이포: Pretendard 가변 웹폰트 실제 로드(이전엔 선언만 있고 시스템 폰트), 400/500/700 세 단계, tabular 숫자
- 레이아웃: 1280에서 440px 한 줄 → 좌(히어로·미리보기·조회) / 우(스캔 폼) 2단, 결과 화면은 660px 단일 컬럼
- 히어로: 이모지 배지·그라데이션 카드 제거, 형광펜 밑줄(시그니처)
- 새 비주얼: 아이소메트릭 선화(SVG) — 보장 막대 5개가 포인터를 따라 들리고, 권장선 아래 막대는 점선(빈 곳). JS 40줄, 라이브러리 없음
- 부품: 칩·체크행·게이지·플랜 카드·모달 전부 헤어라인/라운드 10~16 계층으로 재구성, 이모지 아이콘 → 선 아이콘
- 결과: 점수 + 도장(stamp), 충족률 게이지, 누수 진단 카드, TOP 3
- 접근성: user-scalable 해제, focus-visible 링, 본문 대비 4.5:1 이상(뮤트 텍스트 #6E675A), prefers-reduced-motion 대응

## 그대로인 것
- 현실 팩폭형 카피, `내보험찾아줌`/`내보험다보여` 링크
- 0~98점 계산·분기, 항목별 충족률, TOP 3 플랜, 신청 모달
- 구글 폼 POST(entry 8개 + fvv/pageHistory) — 라이브 폼 HTML에서 entry ID 8개 존재 확인, 테스트 제출 없음(응답 0건 유지)
