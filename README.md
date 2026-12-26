# 바이오허브 BioHub (biohub)

생명과학·바이오 최신 소식(바이오동향 2,007건), 실험실 Q&A(실험Q&A 2,000건, 작성자 이름 없음), Bio물품 20,000개(항체 4,000 포함·가격 미표기·견적 문의)를 한 곳에서 찾아보는 생명과학 포털입니다. 래빗랩스(RabbitLabs)가 운영합니다.

- 라이브: https://biohub-three.vercel.app/
- GitHub: https://github.com/hubiolab-hue/biohub
- Vercel 프로젝트: https://vercel.com/kwaks-projects-af122c9e/biohub (Team: kwak's projects, Hobby)

## 구성

| 경로 | 설명 |
| --- | --- |
| `index.html` | 바이오허브 BioHub 단일 페이지 (홈·바이오동향·실험Q&A·Bio물품·북마크, 상세 시트, 통합 검색). 미니앱 `mini-apps/biohub/index.html`을 공개 웹용으로 변환한 배포본. Bio물품은 `data/market.json`을 비동기로 불러옵니다(로딩 스켈레톤·실패 시 재시도 버튼·`#m20000` 딥링크 지원) |
| `data/market.json` | Bio물품 카탈로그 전체 20,000건 (`m1`~`m20000`, 가격 미표기). 2026-12-27 항체 4,000건(`m10001`~`m14000`) + v0-sciencebio(사이언스바이오) 브랜드·제품 정리 6,000건(`m14001`~`m20000`) 추가 |
| `calc.html` | 실험실 필수 계산기 5종 (희석 C₁V₁=C₂V₂ · 몰농도/시약 질량 · 원심분리 RPM↔RCF · PCR 마스터믹스 · OD260 핵산 농도). 계산 결과 아래 랩프라우드 카탈로그·래빗랩스 견적 연결 |
| `favicon.svg` | 파비콘 (현미경 아이콘) |
| `robots.txt` | 크롤링 허용 + 사이트맵 위치 |
| `sitemap.xml` | 사이트맵 (`/`, `/calc.html`) |
| `vercel.json` | 보안 헤더(X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy), index.html 캐시 헤더 |
| `package.json` | Vercel 정적 배포용 메타 (빌드 없음) |

## 미니앱 원본과의 차이 (공개 웹용 변환 내용)

- SEO/공유 메타: `<title>`, `description`, `keywords`, `author`, `robots`, `canonical`, Open Graph(`og:title`, `og:description`, `og:url` 등), Twitter Card, JSON-LD(`WebSite`/`Organization`) 추가.
- Vercel Web Analytics(무료 Hobby): `window.va` 스텁 + `<script defer src="/_vercel/insights/script.js"></script>` (index.html, calc.html 공통).
- 3각 연결: 상단 탭·홈 퀵링크·Bio물품 상세 시트·하단 문의 카드에서 `실험실 계산기`(`/calc.html`)와 `랩프라우드 카탈로그`(`https://labproud-shop.vercel.app/`)로 이동합니다.
- 연락처 이메일은 웹에서 `mailto:`(`mailto:rabbitlabs808@gmail.com?subject=...`), 미니앱에서는 `tel:`·`https:`(랩프라우드 카탈로그) 링크만 사용합니다. 미니앱의 `prompt:` 링크는 바이오동향 상세 `관련 동향 더 보기`를 네이버 뉴스 검색(`https://search.naver.com/...`) 링크로, Bio물품 상세 `채팅 문의`를 `랩프라우드 카탈로그` 링크로 대체했습니다.
- 미니앱 전용 `_platform/...` 이미지를 인라인 SVG 아이콘과 CSS 그라디언트로 대체(공개 웹에서도 아이콘·히어로 배경이 그대로 표시됨).
- `navigator.clipboard`, `alert/confirm/prompt` 미사용 유지.

## 데이터·연락처

- 바이오동향 2,007건 / 실험Q&A 2,000건 / Bio물품 20,000개 (가격 미표기), NOW 하이라이트 4개
- Bio물품 데이터 분리: `index.html`에는 `NEWS`(2,007건)·`SEED_QA`(2,000건)만 인라인이고, `MARKET`(20,000건)은 `data/market.json`에서 불러옵니다. 미니앱은 오프라인 단일 파일 환경이라 m2001~m20000(18,000건)을 사전+행 컴팩트 팩 2개(`MARKET_PACK`, `MARKET_PACK2`)로 인라인해 20,000개 전량을 탑재합니다.
- Bio물품 분류 필터: 전체·프로모션·장비·시약·항체·소모품·서비스. 항체 4,000건은 Monoclonal/Polyclonal/Recombinant/Phospho-specific/Epitope Tag/Loading Control/Secondary/Isotype/Antibody Pair로 구성되며(재조합 단백질 200건 별도), 공급사는 v0-sciencebio.vercel.app의 제조사 디렉터리 197곳과 포스터 7곳(총 204곳) + 기존 지정 대리점 5곳입니다.
- 래빗랩스(RabbitLabs) — 전화 010-6610-2589 (`tel:01066102589`), 이메일 rabbitlabs808@gmail.com, 주소 경기도 성남시 수정구 고등동 603, B156호
- 원본(미니앱) 소스: `mini-apps/biohub/index.html` — 공개 웹용 변경은 이 저장소의 `index.html`·`calc.html`에만 적용
- 계산기 페이지: `https://biohub-three.vercel.app/calc.html` — SEO 메타·JSON-LD(WebApplication/Organization)·Vercel Web Analytics 포함

## 배포

`main` 브랜치에 푸시하면 Vercel이 자동으로 Production 배포합니다(Framework Preset: Other, Build Command·Output Directory 비움).
