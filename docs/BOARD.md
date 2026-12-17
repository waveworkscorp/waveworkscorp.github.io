# BOARD
project: waveworks-corp
type: web
prefix: WS
milestone: 운영
since: 2026-12-03

## 마일스톤
- [x] 기획 2026-11-14~2026-12-03
- [x] 프로토타입
- [x] 개발
- [x] 출시
- [ ] 운영 2026-12-03~

## 체크리스트
- [x] ops.support — 문의·오류 — 주 1회 점검: 미답변 리뷰·문의 0건, 새 크래시는 카드로 등록
- [x] ops.metrics — 유입·지표 — 출시 후 2·4·8주 검토 문서가 docs/portfolio.md에 연결됨
- [x] ops.postmortem — 성과 회고 — 회고 문서(성과 수치, 잘된 점·안 된 점); 유지·확대·종료는 사용자가 정함
- [x] ops.reusable-assets — 재사용 자산화 — 넘길 항목이 docs/platform/requests.md에 등록됨; 없으면 그 사실 기록
- [x] ops.content-ops — 콘텐츠 갱신·보안 패치 — 업데이트마다 변경 내역과 릴리스 노트

## 진행

## 검토 대기

## 백로그
- WS-026 문의·오류(2026-12-10 주간 점검) · serves: ops.support · 대기: 외부 — 다음 주간 점검 · 재개: 2026-12-10
- WS-027 접근성 수정: axe 검사에서 27개 페이지·78개 요소의 색 대비가 WCAG AA 기준에 미달함. 최저는 2.6:1(about `.b3` 흰 글자/#ff7a1a)이고, babylog `small`(#7f859e) 3.65:1, 링크 색 #1e7bff 3.93:1이 포함됨. 또한 가로 목록 `.strip`·`ol.steps`가 있는 6개 페이지는 키보드로 스크롤할 수 없음(scrollable-region-focusable). 브랜드 색 변경이 필요하면 수정 전에 사용자 확인을 받음. 검사 스크립트: 루트 `docs/log/PF-676/web/axe-pages.mjs.txt` (루트 PF-676, 보고서 PF-RP171 v2, 사용자 승인 2026-12-17) · serves: ops.content-ops

## 완료
- WS-024 재사용 자산화: 후보 5건 점검, 요청 대장 등록 항목 없음(docs/metrics/2026-12-03-reusable-assets.md), 사용자 승인 · serves: ops.reusable-assets · 2026-12-03
- WS-023 성과 회고: docs/metrics/2026-12-03-retrospective.md, 사용자 결정 유지(법률 문서·작품 소개 역할, 월간 audit·주간 점검), 다음 측정 2027-01-07 · serves: ops.postmortem · 2026-12-03
- WS-022 콘텐츠 갱신·보안 패치: Astro 7.4.13(audit 0건), CHANGELOG.md 신설, 배포 전 기록·월간 audit 규칙, 사용자 승인·배포 · serves: ops.content-ops · 2026-12-03
- WS-025 처리방침 → 작품 소개 연결: 작품별 법률 문서 15종 본문 아래 작품 소개 카드, 사용자 승인·배포. 효과는 2027-01-07 검토에서 확인 · serves: ops.content-ops · 2026-12-03
- WS-021 유입·지표: 출시 8주 검토 docs/metrics/2026-12-03-launch-8week.md, portfolio.md 연결, 사용자 승인 · serves: ops.metrics · 2026-12-03
- WS-020 문의·오류 1차 점검: 빌드 95쪽 내부 링크 깨짐 0, 외부 링크 15개 정상(fonts.googleapis.com 루트 404는 preconnect용), 운영 주소 8개 200, 앱 5개 site:sync 법률 주소 검사 통과. 문의 메일함은 미확인(사용자 담당) · serves: ops.support · 2026-12-03
- WS-001 콘셉트·목표 · serves: plan.concept-brief · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
- WS-002 시장·레퍼런스·타당성 · serves: plan.market · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
- WS-003 최종 모습 시안·확인 · serves: plan.vision-mockup · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
- WS-004 정보 구조 · serves: plan.information-architecture · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
- WS-005 콘텐츠·발행 정책 · serves: plan.content-strategy · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
- WS-006 범위·수익 모델·릴리스 계획 · serves: plan.scope-roadmap · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
- WS-007 화면·컴포넌트 디자인 · serves: proto.device-demo · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
- WS-008 시스템·데이터 설계 · serves: dev.frame · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
