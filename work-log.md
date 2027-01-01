## 2027-01-02 00:57 KST — 언어 전환 버튼 헤더 최상단 오른쪽 이동 (#17 · 배포·라이브 검증 완료)

- **작업 시간**: 약 11분 (`2027-01-02 00:45 KST 착수 ~ 00:56 KST 라이브 검증 완료` — 분석·구현·로컬 검증 약 8분, `main` 반영·자동 배포·라이브 검증 약 3분)
- **요청**: https://github.com/flow-tcg/flow-brand/issues/17 — `e-flow.co.kr` 한국어/영어 전환 버튼을 상단 헤더 영역 맨 오른쪽에 배치하고, 그다음 레이어에 로고 영역을 두며 ko/en 양쪽 및 모바일 겹침 없이 확인.
- **브랜치 / 커밋 / 배포**: `/Users/woonjjang/tcg/archivej/flow-brand` 클론 후 `agent/issue-17-lang-switch-header`에서 구현(`1efaad7`) → 소유자 승인 후 `main` fast-forward 병합·`origin/main` push(`1efaad7adc9d3c6b14a694a526968f5dabe1b651`, 원격 SHA 일치 확인) → Cloudflare Pages(`flow-brand`) 자동 배포 `success`(`c54c4821-4b57-4024-8672-7ada0560aa4f`).
- **변경 (`layouts/_default/baseof.html`)**:
  - `.site-nav` 내부에 있던 `.lang-switch`를 헤더 최상단 스트립(`.site-header-top`) 내부 `.site-header-top-right`의 맨 오른쪽으로 이동하고, 그다음 레이어(`.site-nav`)에 로고·내비게이션 링크·CTA만 유지.
  - `.site-header-top`의 `text-transform: uppercase`·`letter-spacing`이 언어 버튼에 상속되지 않도록 `.lang-switch` 스타일을 분리하고, `<= 860px` 및 `<= 640px`에서 `.header-tagline`만 숨겨 모바일(320~500px)에서 문구·버튼 겹침 및 가로 넘침이 없도록 반응형 정비(기존 `<= 640px`의 `.site-header-top span:last-child { display: none; }` 규칙 제거).
  - 모든 ko/en 페이지가 공유하는 `layouts/_default/baseof.html`에 적용(`google-site-verification` 메타·다국어 폴백 로직 유지).
- **로컬·라이브 검증 (전부 통과)**:
  - 로컬: `hugo --cleanDestinationDir --panicOnWarning --minify` EXIT 0(경고 0, KO 16 / EN 14), 14경로 200·`/nonexistent-xyz/` 404.
  - 라이브 HTTP·본문 검증: `https://e-flow.co.kr/` 및 `/en/` 포함 9개 공개 경로 전부 HTTP 200 + 제목·헤더 DOM 순서(`site-header-top > lang-switch` → `site-nav`)·`aria-current`·`google-site-verification` 유지 확인, 음수 경로 `https://e-flow.co.kr/nonexistent-xyz/`(`404 Page not found | (주)플로우`) 및 `/en/nonexistent-xyz/`(`404 Page not found | Flow Co., Ltd.`) HTTP 404 확인.
  - 라이브 Chrome CDP 실측: `https://e-flow.co.kr/`·`https://e-flow.co.kr/en/` × 7개 뷰포트(`320·375·390·500·768·900·1280px`) 전수 PASS(`.lang-switch`가 헤더 최상단 우측, `.site-nav` 미포함, 로고 영역 상단 위치, 겹침 0건, 가로 넘침 0건) 및 실제 클릭 이동 4건 통과(`/↔/en/`, `/about/→/en/about/`, `/en/clients/→/clients/`), 라이브 스크린샷 5장 육안 검수 완료.
- **후속**: 이슈 #17 검증 표·작업 시간 코멘트 등록 후 close 완료.

## 2026-12-31 — [다국어 3/3 최종 재요청] 라이브 배포 완료 및 최종 검증 (#16)

- **요청**: 이메일 접수 `req-20261231-224629-bf916f` — 소유자 Cloudflare 연결 완료 후 이슈 #16 검수·발행. 기존 진행분(번역·push 완료) 이어받아 잔여 작업 처리.
- **상태 확인**: `git fetch`/`pull` 후 `origin/main` = `a5a1bca` 클린(미커밋 잔여 없음). 번역 6페이지 `.en.md`·i18n·llms.txt en 섹션 모두 push 완료. open 이슈는 #16 단일.
- **배포 차단 원인 해소**: 프로젝트가 `flow` → **`flow-brand`로 개명되고 GitHub 연동**(flow-tcg/brand-home → flow-brand 리포 rename 연동, production branch `main`)된 것을 확인 — push 시 자동 빌드가 붙지만 **빌드 실패** 중이었다. 원인: 빌드 이미지 기본 Hugo **0.147.7**은 `.Language.Locale`(0.158+ 문법)을 지원하지 않음(`baseof.html:23` 실행 오류). `cf pages edit`으로 프로젝트 production 환경변수 **`HUGO_VERSION=0.172.2`** 설정(값 shape는 `{"value":…,"type":…}` 객체 형태여야 API 400 없이 저장됨) → 실패 배포 `f3569527` retry → **hugo extended_0.172.2 설치·빌드·배포 성공**(25 files, deployment `2db22480`).
- **검증(전부 통과)**: 로컬 `hugo --cleanDestinationDir --panicOnWarning --minify` EXIT 0(KO 16·EN 14) + 로컬 14경로 200. **라이브 `https://e-flow.co.kr`**: `/`·`/about/`·`/clients/`·`/services-dashboard/`·`/android/`·`/system-structure/`·`/404.html` + `/en/` 동일 7경로 **전부 HTTP 200** · `/en/` 전 페이지 `lang=en`·**비-라벨 한글 0건**(전환기 `한국어` 라벨만 의도적) · ko 페이지 국문 유지 · hreflang ko-KR/en-US + `google-site-verification` 메타 전 페이지 · 루트 `sitemap.xml` = sitemap index(`/ko/`+`/en/` 각 6 URL) · `llms.txt` `## English` + `/en/sitemap.xml` 링크 확인.
- **README**: 배포 절차 서술을 현행화(프로젝트 `flow-brand` GitHub 연동 자동 배포 + `HUGO_VERSION=0.172.2` 필수, 수동 retry 방법).
- **GSC**: 루트 `sitemap.xml`이 sitemap index로 전환됨 → 동일 URL `https://e-flow.co.kr/sitemap.xml` **재제출 권장**. 이 VM에 `plans/gsc/gsc_tool.py`·`token.json` 부재로 이번에는 재제출 못 함 — 별도 수행 필요.

## 2026-12-31 — [다국어 3/3 재요청] 최종 재검증 및 배포 재시도 (#16 · plans #442)

- **요청**: 이메일 접수 `req-20261231-191322-986e52` — 직전 재요청(`req-20261231-172739-c09832`)이 stalled로 종료(중단 기록 plans #442)된 뒤 재요청. 기존 진행분(`261e3de`까지 push)을 이어받아 잔여 작업만 처리 — 처음부터 재작업하지 않음.
- **상태 확인**: `git fetch` 후 `origin/main` = `261e3de` 클린. 번역 6페이지(`_index`·about·clients·services-dashboard·android·system-structure `.en.md`)·i18n·llms.txt `## English` 섹션 모두 이미 push 완료. 이슈 #16은 open, 라이브 `https://e-flow.co.kr/en/`은 404(구버전 2026-12-24 배포본) 유지.
- **재검증(전부 통과)**: `hugo --cleanDestinationDir --panicOnWarning --minify` **EXIT 0**(경고 0, KO 16 · EN 14) · 로컬 서빙 14경로(ko 7 + en 7) **전부 HTTP 200** · `/en/` 7개 HTML **비-라벨 한글 0건**(전환기 `한국어` 라벨만 의도적 유지) · hreflang ko-KR/en-US + 홈 x-default · `google-site-verification` 메타 양쪽 유지 · 루트 `sitemap.xml` = sitemap index → `/ko/sitemap.xml`(6 URL)·`/en/sitemap.xml`(6 URL) · `llms.txt` `## English` + `/en/sitemap.xml` 링크 확인.
- **배포 재시도(미완 — 소유자 로그인 필요)**: ① 저장 OAuth refresh_token 갱신 → `400 invalid_grant`(refresh 토큰 폐기 확인, client_id `cbca97e7-…`로 재시도 동일). ② `cf auth login --device` 재실행 → VM GUI(Hyprland + wayvnc)와 Chrome을 이용해 `/oauth2/device/verify`에 코드 입력·Continue까지 성공. ③ **dash.cloudflare.com 세션 만료로 로그인 페이지에서 차단** — 이메일/비밀번호는 소유자 몫이라 입력하지 않고 `omarchy agent computer ask`로 소유자에게 로그인·승인 요청(대기 중). ④ 미승인이라 direct upload 배포(애셋 업로드 → `cf pages deployments create`) 못 함 → **라이브 `/en/` 여전히 404**.
- **조치**: 이슈 #16에 검증 결과·배포 차단 사유 코멘트 후 **open 유지**(완료 조건 "라이브 URL 검증" 미충족). plans #442에는 stalled 원인 해소·재검증 결과를 코멘트.

## 2026-12-31 — [다국어 3/3] 나머지 페이지 영문 번역·최종 검증·배포 시도 (#16)

- **요청**: 이메일 접수 `req-20261231-155659-1b9f6b` — 남은 페이지(en) 번역, llms.txt·sitemap·hreflang 최종 확인, 빌드·push·배포·라이브 검증. 아이템 단위 커밋·push 지시.
- **번역**: `content/android.en.md`(신규)·`content/system-structure.en.md`(신규, 427행 전문 영문화 — 아키텍처 다이어그램·표·API 계약 포함). 내부 링크는 `/en/...` 경로. 제외 페이지 없음(전 페이지 en 번역 완료).
- **레이아웃 i18n**: `layouts/page/android.html` 하드코딩 한국어 4문구를 `T` 키(`android_latest`·`android_download_btn`·`android_download_note`·`android_footer`)로 분리, `i18n/ko.yaml`·`en.yaml` 동일 id로 추가.
- **llms.txt**: `## English` 섹션 신규 — 회사 요약 + `/en/` 6개 페이지 링크, Machine-readable에 `/en/sitemap.xml` 추가.
- **검증**: `hugo --cleanDestinationDir --panicOnWarning --minify` **EXIT 0**(경고 0, KO 16·EN 14) · 로컬 서빙 `/`·`/en/`·`/about/`·`/en/about/`·`/clients/`·`/en/clients/`·`/services-dashboard/`·`/en/services-dashboard/`·`/android/`·`/en/android/`·`/system-structure/`·`/en/system-structure/`·`404`·`/en/404.html` **14경로 전부 200** · `/en/` 전 페이지 `lang=en`·**비-라벨 한글 0건**(전환기 `한국어` 라벨만 의도적 유지) · hreflang ko-KR/en-US(홈 x-default)쌍 정상 · `google-site-verification` 메타 전 페이지 유지 · ko 페이지 국문 회귀 없음 · sitemap index → `/ko/sitemap.xml`(6 URL)·`/en/sitemap.xml`(6 URL) 확인.
- **push**: `1ccce95`(android)·`dd38745`(system-structure)·`84e4f57`(llms.txt) → `origin/main` 완료.
- **배포 차단(미해결)**: README상 배포는 CF Pages 프로젝트 `flow` direct upload 방식(push로 배포 안됨). `cf` CLI 저장 OAuth 토큰 갱신이 `https://dash.cloudflare.com/oauth2/token` **400**으로 실패(무효·만료) → `cf auth login` device flow는 dash.cloudflare.com `/oauth2/device/verify` 코드 승인 필요하나 이 VM에 GUI(Hyprland) 없어 승인 불가. **라이브 `e-flow.co.kr/en/`은 여전히 404**(라이브 빌드는 #13, 2026-12-24 시점). 이슈 #16은 라이브 검증 미충족으로 open 유지.
- **GSC**: 배포 후 루트 `sitemap.xml`이 sitemap index(`/ko/sitemap.xml`+`/en/sitemap.xml`)로 전환 — 동일 URL(`https://e-flow.co.kr/sitemap.xml`) 재제출로 갱신 인덱스 인식 권장. 이 VM에 `plans/gsc/gsc_tool.py` 없어 재제출은 배포 완료 후 별도 수행 필요.

## 2026-12-29 — [다국어 2/3] 주요 페이지 영어 번역 (#15)

- **요청**: 이메일 접수 `req-20261229-183108-c3afd0` — flow-brand 주요 페이지(메인·소개·고객사·서비스 현황) 영문 번역 및 레이아웃 i18n 추출. 범위: `content/_index`·`about`·`clients`·`services-dashboard` (android·system-structure는 #16).
- **콘텐츠 번역**: `content/_index.en.md`·`about.en.md`·`clients.en.md`·`services-dashboard.en.md` 신규 — SEO 프론트매터(title/description/keywords)와 본문 전문 영문화. 내부 링크는 `/en/...` 경로. 회사명·제품명 영문 표기 통일(Flow Co., Ltd., Korea District Heating Corporation 등), 기술 용어는 업계 표준 영문.
- **i18n 추출**: `i18n/ko.yaml`·`en.yaml`을 각 165 키로 확장 — 홈 히어로/제품/기술 장점/고객사/FAQ/운영 지도, 소개·고객사·서비스 현황·404 레이아웃 하드코딩 문구를 `T` 키로 분리하고 en 번역 추가. `layouts/_default/index.html`·`layouts/page/{about,clients,services-dashboard}.html`·`layouts/404.html` 갱신, 내부 링크는 `page-url.html` 폴백 적용.
- **JSON-LD·메타 언어화**: `baseof.html`에 `$isEn` 조건 — Organization name/slogan/address/founder, knowsAbout·hasCredential, OfferCatalog 설명, FAQ 4문항, Breadcrumb, clients ItemList, WebSite name을 언어별 출력. `og:image:alt`는 i18n 키로 교체.
- **검증**: `hugo --cleanDestinationDir --panicOnWarning --minify` EXIT 0(경고 0, KO 16·EN 10) · 로컬 서빙 `/en/`·`/en/about/`·`/en/clients/`·`/en/services-dashboard/`·`/en/404.html` 전부 200·`lang=en`·GSC 메타 유지 · 주요 `/en/` HTML·markdown 비-라벨 한글 0건(전환기 `한국어` 라벨만 의도적 유지) · ko 페이지 국문 회귀 없음 · sitemap index에 `/en/` URL 포함.
- **push**: 본 커밋 push 시 Cloudflare Pages 자동 배포 대상 — 라이브 `/en/` 반영은 push 후 별도 확인(#16 최종 검증에서 라이브 URL 확인 예정).

## 2026-12-29 — [다국어 1/3] 영어(en) 언어 설정 추가 (#14)

- **요청**: 이메일 접수 `req-20261229-165441-aee3b9` — flow-brand에 국문+영문 2개 언어 기반 구축 (본문 번역은 #15·#16에서 처리).
- **설정**: `config/_default/config.yml`에 `en` 언어 추가(locale `en-US`, weight 2, `/en/` 경로). baseURL `https://e-flow.co.kr` 유지·`defaultContentLanguageInSubdir: false`(ko=루트, en=`/en/`)로 GSC sitemap 규칙 준수. 언어 설정 키는 `label`·`locale`만 사용 — Hugo 0.158+에서 `languageCode`/`languageName`은 deprecated라 `--panicOnWarning` 빌드가 실패함. en 전용 `params`(영문 title·description·keywords·author)와 `menus.main`(영문 라벨)로 메뉴·params 언어별 분리.
- **i18n**: `i18n/ko.yaml`·`i18n/en.yaml` 신규 생성(각 40개 키) — 헤더·푸터·전환기 등 레이아웃 하드코딩 문구를 키로 분리하는 기반. `layouts/_default/baseof.html`에서 `T`로 채용(홈 제목 `home_title`, 404 `not_found_title` 포함).
- **언어 전환기**: 헤더에 `.lang-switch` 추가 — 현재 페이지의 번역본(`AllTranslations`)으로 이동하고, 번역본이 없으면 해당 언어 홈으로 폴백. 내부 링크는 신규 `layouts/partials/page-url.html`로 현재 언어 페이지 → 없으면 ko URL 폴백(#15·#16 번역본이 생기면 자동 전환).
- **SEO**: `<html lang>`·`og:locale`·JSON-LD `inLanguage`를 언어별 출력, 전 페이지에 `<link rel="alternate" hreflang>`(ko-KR/en-US, 홈에 x-default) 추가. `google-site-verification` 메타는 그대로 유지. 멀티랭귀지 기본에 따라 루트 `sitemap.xml`은 sitemap index(`/ko/sitemap.xml` 6 URL + `/en/sitemap.xml`에 `/en/` URL·hreflang)로 구성.
- **검증**: `hugo --cleanDestinationDir --panicOnWarning --minify` EXIT 0(경고 0, KO 16·EN 4 페이지) · 로컬 서빙 실측 `/`·`/en/`·`/about/` 등 12경로 전부 HTTP 200 · `/en/` `<html lang=en>`·영문 헤더/푸터·전환기(`한국어→/`) 확인 · ko 페이지 국문 그대로(Regression 없음) · GSC 메타 9개 HTML 전부 유지.


## 2026-12-27 — Link Response Headers 라이브 검증 및 close (#7 · plans #330)

- **요청**: `req-20261227-165942-d87054` — RFC 8288 Link 헤더 라이브 실측 후 이미 반영돼 있으면 코드 수정·재배포 없이 검증 표 코멘트 후 close.
- **실측**: `curl -sSI https://e-flow.co.kr/`에서 `link: </.well-known/api-catalog>; rel="api-catalog", </llms.txt>; rel="service-desc", </llms.txt>; rel="service-doc", </about/>; rel="describedby"` 확인. 참조 리소스 3종(`/.well-known/api-catalog` 200 `application/linkset+json`, `/llms.txt` 200 `text/plain`, `/about/` 200) 전부 실존.
- **소스·빌드**: `static/_headers`·`static/llms.txt`·`static/.well-known/api-catalog` 유지, `hugo --minify` EXIT 0 및 `public/` 산출물 3종 포함 확인. **코드 수정·재배포 없음** (라이브 정상 반영).
- **조치**: flow-brand #7 및 plans #330에 검증 표 코멘트 후 close.

## 2026-12-27 — robots.txt AI 크롤러 규칙 라이브 재검증 및 #5 close (plans #329)

- **요청**: 이메일 접수 `req-20261227-165929-49c18b` — #5 라이브 실측 검증 후 close, 연계 버그 plans #329(이전 세션 empty_output) 정리.
- **실측**: `curl -sS https://e-flow.co.kr/robots.txt` HTTP 200 — AI 검색봇 6(OAI-SearchBot·Claude-SearchBot·PerplexityBot·Amzn-SearchBot·DuckAssistBot·Meta-WebIndexer)·학습봇 7(GPTBot·ClaudeBot·Google-Extended·Applebot-Extended·CCBot·Bytespider·Amazonbot)·사용자트리거 6(ChatGPT-User·Claude-User·Perplexity-User·Amzn-User·Meta-ExternalFetcher·MistralAI-User) 전부 `Allow: /` 명시, `Sitemap: https://e-flow.co.kr/sitemap.xml` 유지(`GET /sitemap.xml` 200).
- **완료 조건**: `layouts/robots.txt` 19종 규칙·Sitemap 유지 확인 · `hugo --cleanDestinationDir --panicOnWarning --minify` EXIT 0(경고 0) · isitagentready `POST /api/scan` → `checks.botAccessControl.robotsTxtAiRules.status = pass`(19 bots explicit) + `contentSignals: pass` · 소스·라이브 일치로 **코드 수정·재배포 없음**.
- **이슈**: flow-tcg/flow-brand#5 close · text-consulting-group/plans#329 close.

## 2026-12-24 — 푸터 메뉴 CLIENTS & PRODUCTS 전체 삭제 (#13)

- **요청**: 소유자 지시로 푸터의 `CLIENTS & PRODUCTS` 메뉴 블록 전체 삭제.
- **처리**: `layouts/_default/baseof.html`에서 `CLIENTS & PRODUCTS` 컬럼(고객사 6개 링크) 제거, `.footer-grid`를 2열(`EXPLORE` / `CONTACT & LINKS`)로 정돈. Hugo 클린 빌드 EXIT 0 확인 후 commit·push 및 Cloudflare Pages 배포.

## 2026-12-24 — 경쟁사 대비 기술 장점·21개 타깃 키워드·고객사 홈페이지 연결 SEO 전면 최적화 (#12)

- **요청**: 경쟁사(하우솔루션·지역난방안전)에 밀리지 않고 플로우의 기술 장점이 검색엔진에 잘 노출되도록 SEO 최적화, 고객사들의 홈페이지나 연결이 쉽게 노출되도록 점검·반영.
- **SEO·사이트 구조 개선**:
  - `config/_default/config.yml`: `disableKinds: [taxonomy, term, RSS]` 적용으로 빈 색인 페이지(`/categories/`, `/tags/`) 사이트맵 제거, `sitemap.xml` 정리 및 21개 타깃 키워드·영문 실제 명칭 확장.
  - `layouts/_default/baseof.html` / `index.html` / `about.html` / `404.html`: 전 페이지 `<title>`·`<h1>`·`<meta name="description">`·`<meta name="keywords">` 최적화(`google-site-verification` 유지, 404 `noindex`), JSON-LD `@graph` 확장(`Organization.knowsAbout` 39개·`hasCredential` 16개·`OfferCatalog` 6개 `Service`, `AboutPage`, `CollectionPage`+`ItemList` 15개사, `FAQPage` 4문항, `BreadcrumbList`, `Product=0`).
  - **경쟁사 대비 기술 장점 6종 반영**: 홈(`#why-flow`)·소개·`llms.txt`에 750g 초경량·16mA/h 초저전력 SLU, WLU 완벽 호환, LTE(SKT)+BLE 비개방 점검, SUS304·IP55 지주형 침수방어 판넬, OpenGIS SPM GIS, KCMVP 단독 인증·TP GUARD 특허 반영.
  - **고객사 노출·공식 홈페이지 연결**: 신규 `/clients/` 페이지(`content/clients.md`, `layouts/page/clients.html`, `layouts/page/clients.md`) 신설 — HTTP 200 실측 검증된 15개 고객사·기관(한국지역난방공사·인천공항에너지·청라에너지·GS파워·휴세스·지역난방안전·인천종합에너지·내포그린에너지·대륜발전·위드인천에너지·춘천에너지·무림파워텍·삼천리·부산환경공단·서울에너지공사) 공식 홈페이지 아웃바운드 링크 및 납품 실적 수록, 홈·소개·푸터·`llms.txt`·`_headers`·`api-catalog`·`auth.md` 일괄 연결, `about.md` 이메일 오타(`e-flow.co.kr`) 수정.
- **검증**: `mini`에서 `hugo --cleanDestinationDir --panicOnWarning --minify` EXIT 0(15페이지, 정적 10, 경고 0), `google-site-verification` 유지·`Product=0`·15개 고객사 링크 HTTP 200 확인 후 commit·push 및 Cloudflare Pages(`flow-brand`) 배포.

## 2026-12-24 — 프로젝트명 `brand-home` → `flow-brand` 교체

- **GitHub·로컬 경로 변경**: GitHub 저장소 `flow-tcg/brand-home` → `flow-tcg/flow-brand` 개명(기존 이슈·커밋 이력 및 GitHub 자동 리다이렉트 유지), 로컬 경로 `archivej/brand-home` → `archivej/flow-brand` 변경 및 `origin` URL(`https://github.com/flow-tcg/flow-brand.git`) 갱신 (`plans #295`).
- **프로젝트 내부 표기 교체**: `README.md`, `AGENTS.md`, `summary.md`, `content/_index.md`, `content/services-dashboard.md`, `content/system-structure.md`, `layouts/_default/baseof.html`(`sameAs` JSON-LD·푸터 GitHub 링크)의 `brand-home` 표기 및 GitHub URL을 `flow-brand` / `https://github.com/flow-tcg/flow-brand`로 교체.

## 2026-12-23 — Agent Readiness 표준 적용(RFC 9727 API Catalog·auth.md·OAuth PRM) 및 회사소개서 기반 기능 설명 보강 (#11)

- **가이드·원본**: `plans/2.archivej/1.3.1/2026-12-22-agent-readiness.md` + `flow-tcg/flow-context` 회사소개서 V2.0(국문·영문)·`system-structure-1.1.9.md` 기준 `e-flow.co.kr` 개선.
- **API Catalog (RFC 9727/9264) 정비**: `static/.well-known/api-catalog`를 `linkset` 배열(`anchor`, `service-desc`, `service-doc`, `describedby`)로 재작성하고, `static/_headers`에 `Content-Type: application/linkset+json` 지정.
- **Auth.md + OAuth PRM (RFC 9728) 신규 발행**: `static/auth.md`(WorkOS 등록 마커·익명 접근·실존 URL) 및 `static/.well-known/oauth-protected-resource`(`authorization_servers: []` 정직 선언) 생성. `static/_headers`에 `/auth.md`(`text/markdown; charset=utf-8`), `/.well-known/oauth-protected-resource`(`application/json; charset=utf-8`), `/*` `Content-Signal` 응답 헤더 추가.
- **회사소개서 기반 기능 설명 보강**: `static/llms.txt`(About·5대 제품 SPM GIS/SLU/SLU Panel/Pipe Guard FT-500/TP GUARD/WLU 호환/EFLOW·인증·고객·머신리더블·Citation), `content/_index.md`, `layouts/_default/index.html`(제품 라인업 섹션 추가), `content/about.md` 갱신.
- **검증·반영 범위**: `hugo --cleanDestinationDir --panicOnWarning --minify` EXIT 0·경고 0건 및 산출물·JSON-LD·RFC 9727/9728/auth.md 마커 전수 검증 후 **커밋·push 처리**(소유자 지시로 별도 배포 명령 미실행).

## 2026-12-23 — 브랜드 홈페이지 키워드 4종 추가 및 배포 (#10)

- **키워드 추가**: 소유자 지시에 따라 `열수송관 누수 감시장치`, `열배관 누수 감시장치`, `무선통신 열수송관 누수 감시장치`, `WLU` 4개 키워드를 `config/_default/config.yml`(`params.keywords`) 및 `content/_index.md`·`content/about.md`·`content/system-structure.md` `keywords` 프론트매터에 추가.
- **빌드·배포 검증**: `hugo --cleanDestinationDir --panicOnWarning --minify` EXIT 0(경고 0건), 커밋·push 후 라이브 `https://e-flow.co.kr/` 자동 배포 반영 실측 확인.

## 2026-12-23 — GSC Product snippets 구조화 데이터 오류 수정 및 Hugo 빌드 경고 정리 (#9)

- **GSC 오류 원인 수정**: `layouts/_default/baseof.html` `Organization.hasOfferCatalog.itemListElement` 내 5개 항목(`SPM GIS`, `SLU`, `SLU Panel`, `Pipe Guard`, `TP GUARD`)의 `itemOffered` `@type`을 `Product` → `Service`로 변경(B2B 산업용 장비 — `offers`/`review`/`aggregateRating` 부재로 GSC Product snippets 치명적 오류 해소), `Organization`/`WebSite`/`WebPage` JSON-LD 출력을 홈 페이지(`{{ if .IsHome }}`)로 한정해 404 포함 전 페이지 중복 출력 제거.
- **Hugo 빌드 경고 정리**: `baseof.html`의 `.Params.keywords` → `.Keywords`로 교체(Hugo 0.169+ deprecated 경고 5건 제거).
- **검증**: `hugo --cleanDestinationDir --panicOnWarning --minify` EXIT 0(경고 0건), 전 8개 HTML `google-site-verification` 유지·`Product` 0건·홈 JSON-LD `Service` 5건 확인.

## 2026-12-22 — Markdown for Agents 앱 레벨 구현 (#8)

- 존 기능(Pro+ 유료) 대신 앱 레벨로 콘텐츠 협상 구현(tcg 실증 방식 적용): Hugo MARKDOWN 출력 포맷으로 전 페이지 index.md 생성(6개) + `static/_worker.js`(Pages Advanced Mode)가 `Accept: text/markdown` 요청에 `text/markdown; charset=utf-8` + `Vary: Accept` 반환, HTML 기본 유지.
- **구성**: `config/_default/config.yml`(`outputFormats.MARKDOWN` + `outputs` home/page/section) · `layouts/_default/{index,list,single}.md` · `static/_worker.js`.
- **검증 (2026-12-27)**: `hugo --cleanDestinationDir --panicOnWarning --minify` EXIT 0(경고 0) · `public/**/index.md` 6개(/, /about/, /android/, /clients/, /services-dashboard/, /system-structure/) · 라이브 일반 요청 200 `text/html` + `Vary: Accept` · `Accept: text/markdown` 200 `text/markdown; charset=utf-8` + `Vary: Accept`(홈·서브페이지 실측) · isitagentready 스캔 `markdownNegotiation: pass`(level 5 Agent-Native).

## 2026-12-22 — Link Response Headers 추가 (#7)

- `static/_headers`에 홈(`/`) Link 헤더 4종 추가: `api-catalog`(→ /.well-known/api-catalog) · `service-desc`/`service-doc`(→ /llms.txt) · `describedby`(→ /about/).
- 머신리더블 리소스 신규 생성: `static/llms.txt`(사이트 개요·페이지·제품) · `static/.well-known/api-catalog`(JSON 카탈로그). Cloudflare Transform Rules는 존 접근 불가로 Pages `_headers` 파일 사용.

## 2026-12-22 — robots.txt AI 크롤러 규칙 + Content Signals 추가 (#5)

- AI 검색봇 6·학습봇 7·사용자트리거 6(총 19종) User-agent 그룹 전부 Allow로 명시, Sitemap 지시어 포함 — 라이브 반영 및 isitagentready 스캔 `robotsTxtAiRules: pass` 확인.
- Content Signals 추가: `Content-Signal: ai-train=yes, search=yes, ai-input=yes` (`User-agent: *` 그룹 — 공개 브랜드 사이트 전면 허용 정책).

## 2026-12-22 — 404 전용 페이지 추가 및 Cloudflare Pages 404 가드 적용 (#3)

- 미존재 경로(`/nonexistent-xyz/`)가 HTTP 200(홈 폴백)을 반환하던 문제 해결을 위해 `layouts/404.html` 추가(기존 모노크롬 헤더·푸터·문서 카드 스타일 적용, 홈/소개/Android 이동 링크 제공).
- `rm -rf public && hugo --cleanDestinationDir --minify` 클린 빌드 EXIT 0 및 `public/404.html` 생성 확인.
- `cf` CLI로 Pages(`flow`, `https://e-flow.co.kr`) 배포 후 라이브 음수 경로(`/nonexistent-xyz/` → 404) 및 실존 경로(`/`, `/about/`, `/android/` → 200) 검증 완료.

## 2026-12-22 — summary.md 갱신 (e-flow.co.kr 통일·GSC·미해결 반영)

- `summary.md` 기준일을 2026-12-22로 갱신: 사이트 주소 e-flow.co.kr 통일, 완료 11건(디자인 개편·QA·소개 개편·GSC 등록 등)과 미해결 2건(404 가드 #3, HTTP/HTTPS 혼선 재점검) 반영.

## 2026-12-22 — GSC e-flow.co.kr 등록 완료 및 flow-brand 속성 삭제 (#4)

- 기존 GSC 계정(plans/gsc)에 `https://e-flow.co.kr/` 속성 추가 → META 검증 완료(siteOwner) → sitemap.xml 제출(errors 0). 기존 `https://flow-brand.tcgc.uk/` 속성 삭제 — e-flow.co.kr 단일 통일. 절차는 AGENTS.md "GSC 운영" 절에 기록.

## 2026-12-22 — about 페이지 내용을 회사소개서 기반으로 전면 교체 (#4)

- 소유자 지시로 `content/about.md`를 비우고 회사소개서(`flow-context/docs/회사소개서/회사소개서_국문.md` V2.0) 기반으로 교체: **회사 정체성**(슬로건·개요 표·사업 도메인), **FLOW History**(2019–2025 연혁 2개 표), **제품 라인업**(SPM GIS·SLU·SLU Panel·Pipe Guard FT-500·TP GUARD), **기술 키워드**(기술 스택·시스템 네트워크·보유 인증).
- 레이아웃·CSS 변경 없음 — 기존 jydh 모노크롬 디자인 그대로, 마크다운 표·리스트·pre가 기존 콘텐츠 스타일로 렌더링.
- 검증: `hugo --cleanDestinationDir --minify` EXIT 0, 로컬 `/about/` 스크린샷으로 표·연혁·제품·기술 섹션 렌더 확인.

## 2026-12-22 — 디자인 QA·메뉴 조정·README·flow-brand.tcgc.uk 재배포·e-flow.co.kr 도메인 연결

- gstack `/qa`로 디자인 QA: **컨테이너 정렬 불일치**(본문 무제한 vs 헤더·푸터 1170 캡) 수정 — `<main>` 래핑 + 풀블리드 섹션 100vw 트릭 + 푸터 패딩 정리. 머신 리스트 상세 4rem 열 갇힘·`+/−` 마커 행 래핑 수정 ([issue #2](https://github.com/flow-tcg/brand-home/issues/2)).
- 헤더 상단 선 좌우 100% 적용, 메뉴를 **홈 / 소개 / 어플리케이션**으로 조정.
- **README.md 최초 작성** — 페이지 구성·기술 스택·로컬 빌드·배포 절차·운영 규칙.
- **CF direct upload 배포**: Pages 프로젝트 `flow`(flow-1cg.pages.dev = flow-brand.tcgc.uk)에 애셋 업로드 API(JWT upload-token → /pages/assets/upload) + `cf pages deployments create flow --manifest`로 production 배포(`910bbb7b`).
  - **장애·복구**: 첫 업로드에서 `base64: true` 플래그 누락으로 base64 문자열이 그대로 저장돼 라이브가 깨짐 → 플래그 추가 재업로드. 그래도 index.html은 첫 업로드(오염) 해시에 영구 바인딩돼 갱신 무시됨 → `theme-color` 메타 추가로 전 페이지 해시 갱신 후 정상화. **교훈: direct upload 시 `base64: true` 필수, 동일 키 재업로드는 덮어쓰지 않음.**
- **e-flow.co.kr 도메인 연결**: `cf pages domains create flow --name e-flow.co.kr` 완료 — 검증 대기(`CNAME record not set`). DNS(네임서버 chin/ashton.ns.cloudflare.com)가 **다른 Cloudflare 계정**에 있어 이 계정에서 레코드 추가 불가 — 해당 계정 존에 `CNAME e-flow.co.kr → flow-1cg.pages.dev` 설정 필요.
- 임시 배포용 API 토큰(`brand-home-deploy-temp-20261222`, 1시간 만료)은 배포 후 삭제.
- 검증: `rm -rf public && hugo --cleanDestinationDir --minify` EXIT 0 (13파일), 라이브 `flow-brand.tcgc.uk`에서 제목 `연결을 설계합니다`·`어플리케이션` 메뉴·신규 CSS 확인.
- **최종 대조**: 라이브 `flow-brand.tcgc.uk` ↔ `2444736d.flow-3rx.pages.dev` 정규화 비교 — generator meta·theme-color·CSS minifier 공백·CF 이메일 난독화 4가지만 차이(전부 비가시), **화면 디자인 동일**. `e-flow.co.kr`도 동일 디자인 서빙(200). 미존재 경로 404 가드 부재(200 반환)는 미해결로 이슈 #2에 기록.

## 2026-12-22 — jydh 디자인 벤치마킹 기반 디자인 전면 개선 + 반응형 보강

- 소유자 지시로 jydh(`text-consulting-group/jydh`, facwa 스타일) 디자인을 벤치마킹해 brand-home 전체 디자인을 개선 ([issue #2](https://github.com/flow-tcg/brand-home/issues/2)).
- 디자인 토큰 교체: 모노크롬(#111/#555/#777), 헤어라인 구분선(rgba(0,0,0,.12)), 8px 라운드, 화이트 서피스, 다크(#111) 푸터 — 기존 Blue Note(파랑/주황 그라데이션) 테마 폐기.
- `layouts/_default/baseof.html` 전면 교체: 헤더(화이트+헤어라인, pill 메뉴), 본문 타이포·콘텐츠 페이지 스타일, jydh `facwa-footer`형 푸터(브랜드+3열 네비+하단 바).
- `layouts/_default/index.html` 재스타일: 라이트 히어로(헤어라인 원형 아트), 헤어라인 섹션 구분, 화이트 카드(jydh hover: border+shadow+lift), 모노크롬 머신 리스트·플로우·컨택트.
- 페이지 로컬 스타일 정리: about/android/services-dashboard의 구 테마(다크/2px 블랙) `<style>` 제거하고 baseof 새 시스템으로 통일.
- 반응형 보강: 헤더 모바일 2줄 구성(브랜드+CTA / 가로 스크롤 메뉴), 푸터 900px 2열→640px 1열 폴백, 본문 이미지 max-width·테이블 가로 스크롤·다운로드 버튼 폭 등 body 영역 동기화.
- 검증: `rm -rf public && hugo --minify` EXIT 0 (12페이지, 경고 0건).

## 2026-12-22 — `cf` CLI로 `flow@textconsulting.io` 계정 Pages 배포

- `hugo --cleanDestinationDir --minify`로 클린 빌드 수행(산출물 12개 파일, `flow-android.apk` 6.6MB 포함).
- `cf` CLI(`flow@textconsulting.io`, Account ID `4250115c9e081b1ac73d9269dd58f6ff`)로 Cloudflare Pages 프로젝트 `flow` 생성(`flow-3rx.pages.dev`, production branch `main`).
- Pages Direct Upload 에셋 12개 업로드 후 `cf pages deployments create flow`로 프로덕션 배포 완료(`4af69435`, `https://4af69435.flow-3rx.pages.dev`).
- work-log 변경분 반영하여 재배포 완료(`da40226c`, `https://da40226c.flow-3rx.pages.dev`).
- 라이브 검증: `https://flow-3rx.pages.dev/` 및 `/services-dashboard/`, `/about/`, `/android/`, `/download/flow-android.apk` 모두 HTTP 200 확인, 원격 APK MD5(`d4e32d2100cd838876cd590e8373e47e`) 로컬 일치 확인.
- 참고: `content/system-structure.md`에 대응하는 `layout: "page"` 템플릿이 없어 Hugo 빌드 시 `/system-structure/` 페이지가 생성되지 않음(수정은 별도 확인 후 진행).

## 2026-10-16 — Android APK 디버그 키로 교체 배포

- JDK 11(Homebrew openjdk@11)로 `assembleDebug` clean 빌드 (Gradle 6.7.1 + Java 21 호환 문제).
- `local.properties`에 `sdk.dir` 추가.
- 신규 빌드 APK(6.6MB, MD5 d4e32d21)를 `static/download/flow-android.apk`에 교체하고 Pages 프로젝트 `flow`에 배포함.
- 라이브 MD5 일치 확인: `https://flow-brand.tcgc.uk/download/flow-android.apk`
- 남은 과제: 공유 키스토어 고정(옵션 4) 및 릴리즈 서명 전환 → [issue #1](https://github.com/flow-tcg/brand-home/issues/1)

## 2026-10-16 — iOS 앱 다운로드 페이지 추가 및 배포

- `/ios/` 다운로드 페이지를 추가하고 내비게이션에 `iOS` 항목을 넣음 (Android와 동일 디자인).
- 히어로 영역에 최신 버전(1.1.8)과 IPA 다운로드 버튼을 배치하고, TestFlight·AltStore 설치 안내를 정리함.
- IPA를 `static/download/flow-ios.ipa`에 배치해 Cloudflare Pages에서 직접 내려받을 수 있도록 함.
- Pages 프로젝트 `flow`에 배포함.
- 라이브 확인: `https://flow-brand.tcgc.uk/ios/` (200), `https://flow-brand.tcgc.uk/download/flow-ios.ipa` (200, 854KB).

## 2026-10-16 — Android 앱 다운로드 페이지 추가 및 배포

- `/android/` 전용 다운로드 페이지를 추가하고 내비게이션에 `ANDROID` 항목을 넣음.
- 히어로 영역에 최신 버전(1.1.4)과 다운로드 버튼을 배치하고, 설치 안내·시스템 요구사항·버전 기록을 정리함.
- APK를 `static/download/flow-android.apk`에 배치해 Cloudflare Pages에서 직접 내려받을 수 있도록 함.
- `flow-tcg/flow-android` GitHub 저장소에 `v1.1.4` 릴리즈 생성 (저장소가 private이라 비로그인 다운로드 불가).
- Pages 프로젝트 `flow`에 `hugo --minify` 산출물을 배포함.
- 라이브 확인: `https://flow-brand.tcgc.uk/android/` (200), `https://flow-brand.tcgc.uk/download/flow-android.apk` (200, application/vnd.android.package-archive, 6.6MB).

## 2026-08-24 — 서비스 현황을 메인 화면으로 변경

- 루트 Home 화면을 독립적으로 노출하지 않고 `/services-dashboard/`로 자동 연결하도록 변경함.
- 서비스 현황 페이지를 대표 진입 화면으로 지정함.
- 흰색 배경과 검정 텍스트를 중심으로 색상 체계를 재정렬하고, 큰 제목·본문과 굵은 검정 경계선으로 고대비 디자인을 통일함.
- 서비스 대시보드의 어두운 테마용 인라인 스타일을 흑백 테마에 맞게 수정함.
- `hugo --minify` 빌드 성공 확인.

## 2026-08-24 — 운영 시스템 링크 새 창 열기

- 서비스 대시보드의 `https://flow.tcgc.uk` 링크를 클릭하면 새 창에서 열리도록 설정함.
- 외부 링크 보안을 위해 `noopener noreferrer`를 함께 적용함.

## 2026-08-24 — 주요 인물 상태 명확화

- 서비스 대시보드의 한경수 주요 인물 상태를 `대표`로 변경함.

## 2026-08-24 — 공식 홈페이지 주소 업데이트

- 공식 홈페이지 주소를 `https://flow-brand.tcgc.uk`로 반영함.
- 서비스 위계와 현재 서비스 상태 표의 공식 홈페이지 항목을 실제 도메인으로 통일함.

## 2026-08-24 — Cloudflare Pages 배포

- `hugo --minify`로 정적 산출물을 생성하고 Pages 프로젝트 `flow-brand`에 배포함.
- 배포 URL: `https://1739c677.flow-brand.pages.dev`
- 커스텀 도메인 `https://flow-brand.tcgc.uk/`와 배포 URL 모두 HTTP 200 및 서비스 현황 콘텐츠를 확인함.

## 2026-08-24 — 백엔드 관리 화면·DB 분리 운영 반영

- 백엔드/API 구조에서 관리 화면과 DB를 별도 서비스로 분리해 운영하는 현재 상태를 기록함.
- 서비스 위계, 상태 표, 시스템 구성에 별도 관리 화면과 별도 DB를 반영함.
- 별도 관리 화면의 운영 URL을 `https://eflow.tcgc.uk/`로 추가하고 HTTP 200 응답을 확인함.
- 관리용 DB가 Cloudflare D1 `eflow-admin-test-db-new`로 구성되었음을 기록함.
- Cloudflare D1 Metrics 관리 링크를 서비스 대시보드에 추가함.
- D1 DB 상태를 `Cloudflare에서 작동 중`으로 명시함.

## 2026-08-24 — Twenty Twenty-Three 참고 디자인 적용

- WordPress 공식 Twenty Twenty-Three 테마의 clean/blank base, 넓은 여백, 큰 타이포그래피, wide layout 방향을 참고함.
- 기존 검정 배경·800px 고정 레이아웃을 중립적인 밝은 캔버스와 반응형 최대 폭 구조로 변경함.
- CSS 변수, 큰 제목, 얇은 구분선, 모바일 내비게이션 대응을 추가함.
- 모바일에서는 제목과 본문 글자 크기를 키우고 주요 영역을 중앙 정렬해 모바일 우선 노출로 조정함.
- 고대비 컬러 variation으로 제목은 코랄, 링크·소제목 포인트는 블루, 내비게이션은 코랄·블루·그린으로 구분함.
- `hugo --minify` 빌드 성공 확인.

## 2026-08-21

### 프로젝트 생성

- `archivej/flow` 폴더 생성
- (주)플로우 공식 홈페이지 프로젝트 시작
- AGENTS.md 및 work-log.md 생성
- 관련 폴더 경로 추가 (ai, dev, hell)
## 2026-12-22 — 메인 페이지 브랜드 랜딩 디자인 초안

- 루트 페이지의 `/services-dashboard/` 자동 리디렉션을 제거하고 독립적인 메인 화면으로 변경함.
- 아이보리 배경, 네이비 타이포그래피, 코발트 블루 포인트를 적용한 반응형 브랜드 랜딩 구조를 추가함.
- 히어로 메시지, 서비스 카드, 데이터 흐름, 소개 CTA 영역을 구성함.
- 외부 이미지 없이 CSS와 기존 콘텐츠 링크만 사용함.
- `hugo --minify` 빌드 성공 확인.

## 2026-12-22 — Cloudflare Connect 참고 헤더·푸터 정리

- Cloudflare Connect의 단순한 상단 내비게이션, 큰 선언형 타이포그래피, 구획형 정보 구조, 어두운 푸터 톤을 참고함.
- 공통 헤더에 브랜드 마크, 주요 메뉴, 소개 CTA, 상단 유틸리티 라인을 추가함.
- 공통 푸터를 어두운 네이비 배경의 큰 메시지와 Explore/About 링크 그룹으로 재구성함.
- 기존 메인 페이지의 아이보리·네이비·블루 시각 언어와 연결하고 모바일 내비게이션 대응을 유지함.

## 2026-12-22 — Dashboard 내용을 Machine 영역으로 재구성

- 헤더 메뉴에서 `서비스 현황` 항목을 제거하고 `Machine` 탭으로 변경함.
- 기존 dashboard의 웹 서비스, 모바일 서비스, 백엔드/API 상태를 메인 페이지의 Machine 영역으로 재구성함.
- Machine 항목은 `details` 기반의 펼침 영역으로 설계해 각 운영 단위를 클릭해 상세 내용을 확인하도록 함.
- dashboard 직접 페이지는 삭제하지 않고 직접 URL 접근만 유지함.

## 2026-12-22 — Cloudflare Connect 스타일 강화

- 메인 히어로를 짙은 네이비·퍼플·오렌지 그라디언트 블록으로 변경함.
- 큰 흰색 타이포그래피, 오렌지 CTA, 추상적인 네트워크 오브젝트를 추가함.
- 기존 코발트 블루 중심 카드와 오렌지 포인트 카드를 조합해 Connect 계열의 행사형 시각 밀도를 강화함.
- 모바일 화면에서 히어로 그래픽 크기와 위치를 조정함.
- `hugo --minify` 및 로컬 HTTP 200 응답 확인.

## 2026-12-22 — Header·Footer 전체 폭 정렬 수정

- 본문 여백을 `--page-gutter` 변수로 통일함.
- header와 footer를 viewport 전체 폭으로 확장하고, 내부 콘텐츠만 최대 1200px로 정렬함.
- 모바일에서는 1rem 여백을 사용해 본문과 header·footer의 좌우 기준을 일치시킴.
- `hugo --minify` 및 로컬 페이지 반영을 확인함.

## 2026-12-22 — Blue Note Light 공통 테마 및 한글 폰트 적용

- Blue Note Light의 밝은 배경, 잉크 블루 텍스트, 블루 포인트, 둥근 카드와 컬러 블록을 공통 레이아웃에 적용함.
- 소개, Android, 서비스 현황, 시스템 문서 페이지의 Markdown 내용은 유지하고 표현만 통일함.
- 모든 페이지에 `Noto Sans KR` 웹폰트와 시스템 폴백을 적용함.
- 기존 `page` 레이아웃 부재로 404였던 `/system-structure/`에 공통 문서 레이아웃을 추가함.
- 주요 페이지 로컬 응답과 Hugo 빌드를 확인함.
