# CHANGELOG — VUUI Archive (sourcing-bot)


## v5.02 — 2026-12-22

- 텔레그램 봇 워커(sourcing-bot.noroovirus-dev.workers.dev) 모든 응답에 `X-Robots-Tag: noindex, nofollow` 헤더 추가 — 검색엔진 색인 차단(규칙 14), 주간 전체 점검에서 발견
- 푸터 버전 v5.01 → v5.02

## v5.01 — 2026-07-30

- 검색엔진 색인 차단(noindex 메타) 적용 — docs/index.html + reports/ 보고서 HTML 3건 전부 `<head>` 최상단에 `<meta name="robots" content="noindex, nofollow">` 삽입 (검색 노출 방지)
- 푸터 버전 표기 v5 → v5.01

## 2026-07-25 — 보고서 추가 2건째 (콘텐츠, 버전 변동 없음)
- Reports 탭에 "온라인 판매 세팅 & VUUI 전산 기획서" 등록, 수입 소싱 가이드는 관세 확정(FTA 0%) 반영본으로 갱신
- 검색 키워드: 판매가 계산기 전산 Supabase 조직 수수료 로켓그로스 관세 확정

## 2026-07-25 — 보고서 추가 (콘텐츠, 버전 변동 없음)
- Reports 탭에 "Walk 수입 소싱 가이드" 등록 (`docs/reports/import-sourcing-walk-2026.html`) — 원영·지영 조사, 노루군 직접 수입탐색용 참고서
- 검색 키워드: 수입 소싱 가이드 1688 HS코드 관세 하네스 리드줄

## v5 — 2026-07-20
- **VUUI Archive로 리브랜딩** — 타이틀 "VUUI 개발보드" → "VUUI Archive" (화면만; repo·워커 이름 sourcing-bot 유지, webhook 재등록 회피)
- **탭 UI 추가**: [Sourcing] / [Reports] 세그먼트 탭 (애플 세그먼트 컨트롤 스타일)
- **보고서(Reports) 탭 신설** — `docs/reports.json` 기반 보고서 목록: 요청일·생성일·제목·요약·태그·작성자, 카드 클릭 시 새 탭으로 열림
- VUUI Glow 무드등 기획서를 vuui-dashboard에서 소싱봇 `docs/reports/`로 가져와 첫 보고서로 등록 (앞으로 팀 보고서는 여기 통합 관리)
- 검색 키워드: VUUI Archive 탭 보고서 reports.json Sourcing Reports 리브랜딩 통합관리

## v4 — 2026-07-20
- URL 주소에서 제품명 자동 추출: 알리바바 product-detail 링크가 캡차로 본문이 막혀도 URL 경로의 제품명 slug를 뽑아 분류 (www.alibaba.com → "Multiple Colorful Round Rope Pet Dog" + 애견 자동, 실측 확인)
- Gemini 키 있으면 slug를 근거로 회사명·카테고리·한글설명 추론(코덱스식 URL 추론), 키 없어도 slug+키워드로 카테고리 자동 추정(confidence 0.4 → "확인 필요" 배지 유지, 노루군이 최종 확정)
- classifier: extractProductSlug()·guessCategory() 추가, /product-detail/<slug>_<id>.html + /p|pd|products/ 패턴, subject 같은 쓰레기 slug 필터. 단축링크(/x/)는 리다이렉트 최종 URL에서 slug 시도
- 한계: product-detail URL엔 공장명이 없어 제품명만 자동(공장명 자동은 스토어 서브도메인 링크일 때만). 정확한 회사명은 대시보드 [수정]으로 확정
- 검색 키워드: URL slug 제품명 자동분류 alibaba product-detail 캡차 우회 코덱스 extractProductSlug guessCategory

## v3 — 2026-07-20
- 대시보드 카드 직접 수정/삭제 기능 추가 — 카드에 마우스 올리면 [수정]/[삭제] 버튼(터치 기기는 항상 노출). 보드키(x-board-secret) 인증 재사용
- 수정 = 회사·공장명 + 카테고리 + 설명을 인라인 폼에서 편집 (텔레그램 /분류는 회사명을 못 고쳤음 — 이걸 해결). 카테고리는 기존 값 자동완성(datalist)
- 신뢰도 업데이트: 노루군이 수동 확정하면 confidence=1 → "확인 필요" 배지 사라짐. www.alibaba.com처럼 회사명 못 딴 미확정 카드는 왼쪽 빨간 힌트 + "확인 필요" 배지로 구분
- 워커 API 추가: POST /api/update {id, company?, category?, desc_ko?}, POST /api/delete {id} (둘 다 x-board-secret 인증, saveSource/putDataFile 패턴 재사용)
- hozi(주식회사 호지, hozi.co.kr) 브랜드 소싱함 등록 — 한국 반려견 워킹 액세서리 프리미엄, VUUI 벤치마크(러프웨어=아웃도어 / 호지=패션·감성)
- 검색 키워드: 카드 수정 삭제 편집 신뢰도 confidence api/update api/delete alibaba www.alibaba.com hozi 호지

## v2 — 2026-07-12
- 단축링크 리다이렉트 추적: x.alibaba.com/xxx 를 최종 도메인(스토어 주소)으로 풀어서 저장
- 알리바바 스토어명 자동 추출: 콘텐츠가 캡차로 막혀도 서브도메인(ivypet 등)을 회사명으로 사용
- 화면 버전 표기 시작 (푸터 v2)

## v1 — 2026-07-12
- 최초 구축: 텔레그램(@vuuui_bot)에 링크 보내면 자동 저장 → GitHub Pages 대시보드 표시
- asuka_bot(repos-dashboard) 구조 재사용: Cloudflare Worker + GitHub Contents API + docs/ 정적 대시보드
- AI 분류(Gemini)는 선택사항 — 키 없이도 페이지 제목/설명으로 저장 (알리바바 등 차단 사이트는 미분류+링크 저장)
- 애플 HIG 다크 테마 적용 (designs/apple-hig 토큰)
- 보드 입력창: 대시보드에서 링크 붙여넣고 Enter로 저장 (POST /api/add, /보드키로 기기 인증)
- 명령어: /list /search /분류 /delete /dashboard(/대쉬보드) /보드키 /알람끔 /알람켬 (알람은 asuka_bot과 KV 공유)
- 제목추출 버그 수정: head > title만 추출 (본문 SVG 아이콘 title 오염 방지) + HTML 엔티티 복원
- 시크릿 자동화: collect-secrets.sh(다이얼로그) / autofill-secrets.sh(gh 토큰 등 자동) / register-webhook.sh
