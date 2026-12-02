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
- [ ] ops.support — 문의·오류 — 주 1회 점검: 미답변 리뷰·문의 0건, 새 크래시는 카드로 등록
- [x] ops.metrics — 유입·지표 — 출시 후 2·4·8주 검토 문서가 docs/portfolio.md에 연결됨
- [ ] ops.postmortem — 성과 회고 — 회고 문서(성과 수치, 잘된 점·안 된 점); 유지·확대·종료는 사용자가 정함
- [ ] ops.reusable-assets — 재사용 자산화 — 넘길 항목이 docs/platform/requests.md에 등록됨; 없으면 그 사실 기록
- [ ] ops.content-ops — 콘텐츠 갱신·보안 패치 — 업데이트마다 변경 내역과 릴리스 노트

## 진행

## 검토 대기

## 백로그
- WS-025 처리방침 페이지에서 해당 작품 소개 페이지로 연결(8주 검토 실험 1) · serves: ops.content-ops
- WS-022 콘텐츠 갱신·보안 패치 · serves: ops.content-ops
- WS-023 성과 회고 · serves: ops.postmortem
- WS-024 재사용 자산화 · serves: ops.reusable-assets

## 완료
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
- WS-010 페이지·컴포넌트 · serves: dev.pages · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
- WS-011 콘텐츠 작성·입력 · serves: dev.content · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
- WS-012 관리 기능·서버 · serves: dev.admin-backend · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
- WS-014 성능·SEO 기술 점검 · serves: dev.performance-seo · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
- WS-015 성능·기기·호환 · serves: dev.qa · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
- WS-009 CMS·호스팅·환경 · serves: ship.hosting · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
- WS-013 서비스 연동 · serves: ship.services · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
- WS-016 현지화·스토어 준비 · serves: ship.release-verify · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
- WS-017 데이터·URL 이전(301) · serves: ship.migration-redirects · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
- WS-018 심사·배포 · serves: ship.deploy · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
- WS-019 실서비스 확인 · serves: ship.live-check · 버림: board init 템플릿 카드, 사이트는 2026-10-09 출시 뒤 운영 중 · 2026-12-03
