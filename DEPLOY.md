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
