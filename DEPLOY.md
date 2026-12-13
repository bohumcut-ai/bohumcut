# 보험컷AI 웹 배포 — 현재 상태와 남은 1단계 (2026-12-13 17:08)

## 상태
- 배포용 페이지 완성: `work/bohumcut-web/` (index.html, 아이콘 3종, og-image.png, .nojekyll, README.md)
- 구글 폼 연동 검증 완료: 실제 POST 1건으로 8개 항목이 폼에 정확히 들어가는 것을 확인하고, 그 테스트 응답은 폼에서 삭제함(현재 응답 0건).
- **막힌 곳**: GitHub 앱 토큰으로 저장소 생성 불가 → `gh repo create bohumcut --public` 이 403
  `Resource not accessible by integration (createRepository)`. Pages API도 403(앱에 pages 권한 없음), gist도 403.
  계정에는 `mimh0332/business-automation`(private) 1개뿐이고 org 없음.

## 남은 1단계 (사용자)
https://github.com/new → name `bohumcut` → **Public** → Create repository
(앱이 '선택 저장소만' 접근이면 https://github.com/apps/pickle/installations/new 에서 `bohumcut` 추가)

## 저장소가 생긴 뒤 실행할 순서
```bash
cd /workspace/work/bohumcut-web
git init -b main
git add -A
git -c user.name="mimh0332" -c user.email="mimh0332@gmail.com" commit -m "보험컷AI 30초 보험 스캔 공개 페이지"
git remote add origin https://github.com/mimh0332/bohumcut.git
git push -u origin main
```
1) Pages 자동 활성화 시도(앱 권한 밖이면 실패):
   `gh api -X POST repos/mimh0332/bohumcut/pages -f 'source[branch]=main' -f 'source[path]=/'`
2) 실패 시 Actions 우회: `mkdir -p .github/workflows && cp _workflow/pages.yml .github/workflows/pages.yml` 후 push
   (`actions/configure-pages@v5` 의 `enablement: true` 가 Pages 사이트를 자동 생성)
3) 그래도 안 되면 사용자에게 1회 부탁: Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save
4) `curl -I https://mimh0332.github.io/bohumcut/` 가 200 인지 확인 → `browser_navigate` 로 열어 화면 확인,
   스크린샷 `downloads/bohumcut/web_live.png` 저장 → 실제 폼 제출은 테스트 응답 1건 후 폼에서 삭제(응답 탭 → 모든 응답 삭제)

## 구글 폼 entry 매핑 (검증됨)
| 항목 | entry ID | 비고 |
|---|---|---|
| 성함/닉네임 | entry.2068462420 | 필수 |
| 연락처 | entry.2015099621 | 필수 |
| 출생연도·성별 | entry.946938409 | `30대 / 남성` 형식으로 전송 |
| 직업군 | entry.647683232 | 필수 라디오: 사무직/현장·운전직/자영업/프리랜서/학생·주부/기타 |
| 병력 이력 | entry.1679224307 | 빈 값이면 `없음` |
| 월 보험료대 | entry.1369079206 | 없음/5~10만 원/10~20만 원/20만 원 이상 |
| 관심담보 | entry.188722140 | 체크박스, 복수 전송 가능 |
| 추가 말씀 | entry.2144093613 | 플랜·진단점수·가입내역을 함께 기록 |
formResponse: https://docs.google.com/forms/d/e/1FAIpQLSdGx03wfSc1b4wklc9wj4MVhXuXrwa4VunE4CjxpkrackFhtg/formResponse
(fvv=1, pageHistory=0 함께 전송)
