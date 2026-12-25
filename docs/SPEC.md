# KR Care SPEC

개발 사양. 비즈니스 요건(목적·독자·하지 말 것·우선순위)은 기획서
`Google Drive AI/krcare/krcare 기획서.html`, 화면은 Claude Design 캔버스
「krcare 화면 설계」(https://claude.ai/artifact/Frr9b1Tug6sDv53BW9w5Hp).

- 운영: https://krcare.net · 저장소 `starful/krcare` · 로컬 `/opt/work/krcare`
- 런타임: Python 3.10 · Flask + Gunicorn · flask-compress · Jinja · Vanilla JS · Google Maps JS
- 데이터베이스 없음: 마크다운 → `script/build_data.py` → `app/static/json/items_data.json`을 앱 시작 때 메모리에 캐시
- 반응(좋아요/싫어요)과 visitlog만 Firestore

## 1. 폴더 구조

```text
app/
  __init__.py            Flask 앱 · 라우트 · 다국어(SUPPORTED_LANGS) · 클리닉 계획 5칸 파싱 · sitemap · visitlog 등록
  config.py              SITE_CONFIG (이름 · GA · Maps · 강조색 #2EB5A8 · 지역 필터 · 카테고리)
  region.py              주소 → 시·도 / 구, 주요 구 (SEOUL_FEATURED · BUSAN_FEATURED)
  seo_index.py           색인할 클리닉 고르기 (MIN_INDEXABLE_WORDS 150)
  agoda_partners.py      Agoda 파트너 링크 (가장 가까운 도시, 언어별 hl)
  rakuten_affiliate.py   라쿠텐 트래블 · 라쿠텐 eSIM 링크
  a8_affiliate.py        A8 배너 + Agoda CTA 컨텍스트
  amazon_affiliate.py    Amazon JP 검색 링크 (kind별 일본어 검색어)
  reactions.py           좋아요/싫어요 (Firestore, IP 해시)
  family_sites.py        가족 사이트 링크 (OK 시리즈 · 캠퍼스 · KR 시리즈)
  content/mdcl_<contentid>_<lang>.md      클리닉 (319곳 × 4 = 1,276)
  content/guides/guide_<id>_<lang>.md     가이드 (22개 × 4 = 88)
  templates/             index · clinics · detail · guide_list · guide_detail · social_card · 정책 페이지
                         partials/ a8_banners · medical_disclaimer · share_bar · reactions · family_sites ·
                                   cross_site_links · travelpayouts_drive
  static/js/             main.js · map-core.js · regions.js · share.js · visit_track.js …
  static/json/           items_data.json (빌드 결과) · nearby_pois.json (근처 숙소·식당 1,280곳)
script/
  collect_medical_clinics.py   TourAPI MdclTursmService 수집
  seed_clinics.py · clinic_catalog.py · enrich_clinic_content.py   클리닉 md 생성·보강
  fetch_images.py · ensure_item_images.py · optimize_images.py      이미지 (Places / GCS)
  fetch_nearby_pois.py         클리닉 근처 숙소·식당
  guide_generator.py · item_generator.py · quickstart.py
  build_data.py                md → items_data.json
  csv/guides.csv · csv/items.csv
data/                    items.csv · a8/ (제휴 CSV, 커밋됨)
demo/                    목업 HTML (배포 안 함)
visitkit/                HQ 이용자 보기용 익명 방문 로그 패키지
tests/                   test_api_smoke · test_seo_index · test_share · test_visitkit
Dockerfile · cloudbuild.yaml · deploy.sh · run.py
```

`app/static/images/*.jpg|png`(로고·기본 이미지 제외), `data/visitlog.sqlite3`, `.env`는 커밋하지 않는다.

## 2. 라우트

| 경로 | 내용 |
|---|---|
| `/` | 지도 홈: 지역 필터 · 지도 · KR Care picks(가이드) · 클리닉 카드 |
| `/clinics` | 클리닉 목록 (`sido` · `district` · `page`) |
| `/item/<item_id>` | 클리닉 상세 (`mdcl_<contentid>_<lang>`). 색인 대상이 아니면 noindex |
| `/guide` · `/guide/<guide_id>` | 가이드 목록 · 상세 |
| `/card/item/<base_id>` · `/card/guide/<base_id>` | 공유용 카드 |
| `/api/items` · `/api/nearby` | 지도용 JSON |
| `/sitemap.xml` | 색인 대상 클리닉 + 가이드 (lastmod) |
| `/robots.txt` · `/ads.txt` · 아이콘 · `site.webmanifest` | |
| `/about.html` · `/privacy.html` · `/terms.html` · `/disclaimer.html` · `/contact` | 정책 |
| `/events` · `/hq/api/users` | visitkit (7장) |

- 언어: `?lang=` (en 기본, `ja` · `zh` · `zh_tw`; 코드는 `ko`도 받지만 콘텐츠 없음). 상세 페이지는 파일 접미사로 언어가 정해짐
- 같은 base id의 다른 언어로 가는 언어 전환 링크

## 3. 파일 형식

### 클리닉 `app/content/mdcl_<contentid>_<lang>.md`

```yaml
---
lang: en
title: "Kosin University Gospel Hospital (고신대학교복음병원)"   # 현지어 이름 (한국어 원명)
lat: 35.08
lng: 129.01
categories: ["Clinic"]
thumbnail: "/static/images/mdcl_3364075.jpg"
address: "262 Gamcheon-ro, Seo-gu, Busan (49267)"
date: "2026-09-01"
website: ""
tel: ""
source_image: ""
summary: "..."
image_prompt: ""
content_id: "3364075"        # TourAPI contentid
source: "MdclTursmService"
---
## Overview
## Listed details        # 계획 칸으로 파싱 (_PLAN_SECTION_TITLES)
## Before you book
## Visit checklist
## Getting there
## Nearby stay & food
```

- 계획 5칸 제목은 영어 키로 고정(`_PLAN_SECTION_TITLES`); 다른 언어 파일도 같은 구조
- 공개 목록에 없는 전화·웹사이트는 빈 값 → 화면에 「Not in public listing — ask the clinic」

### 가이드 `app/content/guides/guide_<id>_<lang>.md`

```yaml
---
lang: en          # en · ja · zh · zh_tw
title: "..."
date: "2026-07-27"
summary: "..."
---
```

- 4개 언어를 한 묶음으로 추가·수정한다
- 날짜는 본문을 고쳤을 때만 (`/opt/work/.cursor/rules/seo-safety.mdc`)

## 4. 색인 규칙 (`app/seo_index.py`)

클리닉 상세는 다음 중 하나일 때만 색인(그 밖은 noindex, sitemap 제외). 앱 시작 때 영어 파일(`mdcl_*_en.md`)로 한 번 계산:

- 본문 150단어 이상 (`MIN_INDEXABLE_WORDS`), 또는
- 주요 구에 있음 — 서울 강남·서초·중구·종로·마포 / 부산 부산진·해운대·남구

## 5. 빌드 · 배포

- 로컬: `python3 script/build_data.py && python run.py` → http://localhost:8080 · 테스트 `pytest -q`
- Docker: `python:3.10-slim`, 빌드 중 `script/build_data.py`, `gunicorn --workers 2 --threads 8 --timeout 120 app:app`
- `cloudbuild.yaml` (저장소에 있음; 프로젝트 `starful-258005`, us-central1):
  1. `krcare-repo/krcare:latest` 캐시 pull → build → push
  2. `gcloud run deploy krcare` — memory 1Gi · unauthenticated
     - env: `SITE_URL` · `ASSET_VERSION` · `MAPS_ID` · `GA_ID` · `STORE_BACKEND=firestore` · `FIRESTORE_COLLECTION=krcare`
     - secrets: `MAPS_API_KEY`(KRCARE_GOOGLE_MAPS_API_KEY) · `GOOGLE_PLACES_API_KEY` · `GEMINI_API_KEY` · `VISITLOG_SECRET`
- 배포는 HQ 배포 (main 기준). `deploy.sh --full | --content-only | --deploy-only --with-deploy` 도우미
- 이미지: `gs://ok-project-assets/krcare/`

## 6. 설정값

| 이름 | 용도 | 기본 |
|---|---|---|
| `SITE_URL` | sitemap · canonical | https://krcare.net |
| `PORT` | 서버 포트 | 8080 |
| `GA_ID` | GA4 측정 ID | G-8FYGGKZ1ST |
| `MAPS_API_KEY` / `KRCARE_GOOGLE_MAPS_API_KEY` | Maps JS | — |
| `MAPS_ID` | 지도 스타일 「krcare」 | 2938bb3f7f034d78a92f600c |
| `GOOGLE_PLACES_API_KEY` | 이미지·근처 POI 수집 | — |
| `GEMINI_API_KEY` | 콘텐츠·이미지 생성 | — |
| `AGODA_PARTNERS_CID` | Agoda | 1976216 |
| `AMAZON_JP_TAG` · `AMAZON_KRCARE_ENABLED` | Amazon 박스 | starful06-22 |
| `REACTIONS_COLLECTION` | 반응 Firestore 컬렉션 | krcare |
| `STORE_BACKEND` · `FIRESTORE_COLLECTION` · `VISITLOG_SECRET` | visitlog | sqlite (운영 firestore) |
| `CONTENT_LIMIT` · `GUIDE_LIMIT` | 생성 개수 (deploy.sh) | — |

`.env`는 커밋하지 않는다 (`.env.example` 참고).

## 7. HQ 연동

`/opt/work/sites.yaml`의 `krcare` 항목을 HQ가 읽는다 (이 저장소에서 바꾸지 않음). `hq.visitlog: true`.

- visitlog: `register_visitlog(app, site_id="krcare", ...)` · 이벤트 `POST /events` · HQ는 `GET /hq/api/users`를 Bearer 토큰(HMAC `VISITLOG_SECRET`)으로 읽음
- URL별 숫자: HQ `app/url_stats.py`가 GSC/GA4에서 페이지별 조회·노출·CTR·순위 (제목 꼬리 「- KR Care Guide」 제거)
- 회의: HQ `app/office/meeting.py`가 이미 있는 글 목록 + 기획서 본문 + URL별 숫자 + 최근 회의 결정·실행 결과를 프롬프트에 넣음

## 8. 테스트

`pytest -q` — test_api_smoke(라우트) · test_seo_index(색인 규칙) · test_share(공유 카드) · test_visitkit.
