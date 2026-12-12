# 홍천군 생활정보 — `hongcheon`

강원특별자치도 홍천군(1읍 9면) 생활정보를 한 장에 모은 정적 사이트입니다.
`seosan-info` 지역 생활정보 사이트 공통 구조(9개 탭 · 2026-12-12 슬림화 UI)를 그대로 따릅니다.

- 주소(개통 후): `https://seosan-info.github.io/hongcheon/`
- 상단 허브: `/gangwon/?me=1` (강원 통합생활정보 · `https://seosan-info.github.io/gangwon/`)
- 맨 위 띠배너: `https://seosan-info.github.io/hotdeal/` (`data-hotdeal-topbar="1"`, 모바일 41px · PC 40px)

## 탭과 수록량 (2026-12-12 기준)

| 탭 | 수량 | 출처 |
|---|---|---|
| 🏥 병의원·약국 | 120곳 (약국 30 · 보건기관 28 · 치과 16 · 한의원·한방 13 · 일반의원 7 · 정형외과·외과 7 · 내과·가정의학과 4 · 병원·요양병원 4 · 안과·기타 3 · 피부과·비뇨기과·신경과 3 · 이비인후과 2 · 산부인과 1 · 소아청소년과 1 · 종합병원·응급 1) | 카카오맵 홍천군 전수(군 전체 + 10개 읍·면 교차 319회 질의) + 건강보험심사평가원·E-Gen 진료시간 교차(카카오 panel3) — 시간 확인 93곳 |
| 🛒 마트·편의 | 168곳 (편의점 81 · 동네마트·식자재 63 · 대형마트·슈퍼 16 · 전통시장 6 · 생활·편의 2) | 카카오맵. GS더프레시 홍천점 둘째·넷째 일요일 휴무(12/13·27, 2027 1/10·24)와 하나로마트 점포별 휴무 안내를 카드에 표기 |
| 💪 운동·체육 | 107곳 (골프 51 · 공공체육·수영 22 · 헬스·PT 16 · 태권도·무예 13 · 요가·필라테스 5) | 카카오맵 |
| 🛝 놀이터·키즈 | 48곳 (근린공원·놀이터 42 · 키즈카페 6) | 카카오맵 |
| 🚗 나들이 | 594곳 (1시간 84 · 1~2시간 455 · 2~3시간 55) | 카카오맵 여행 카테고리 + OSRM 실제 도로 소요시간(홍천군청 출발, ×1.03 보정) · 비발디파크·오션월드·수타사·홍천은행나무숲·팔봉산·가리산자연휴양림·알파카월드·홍천강 포함 |
| 🎉 축제·공연 | 7건 (축제·행사 1 · 공연 4 · 전시 2) | 홍천축제 포털(2027 홍천강 꽁꽁축제 1.8~1.24) · 홍천미술관·홍천문화원 전시 · 공연예술통합전산망(KOPIS) 12월 공연 4건 — 2026-12-12 ~ 2027-03-01 창 |
| 🎁 내주변할인 | 41개 브랜드 · 89개 지점 | 브랜드 공식 2026년 12월 이벤트 + 카카오맵 홍천 매장 실측(66개 브랜드 전수 조회) |
| 🚌 버스노선표 | 96개 노선(노선번호 89종) · 정류장 4,515곳(87개 노선) + 시외버스 14개 노선 시간표 | 국토교통부 TAGO(홍천군 `32310`) 노선·정류장 + 노선별 경유 정류소 순서 교차, 홍천종합버스터미널 출발 시외 시간표(동서울·춘천·원주·횡성·속초·성남·수원·고양·인천·의정부·하남·양평·용문·인제·양구·내면·대전·청주·전주) |
| 🔥 실시간핫딜 | 12카드 | `hotdeal/deals.json` 실시간 연동, 인피드 `litt.ly/coupanghalin` 유지 |

## 파일

- `index.html` — 빌드 산출물(데이터 내장, 약 1.0MB)
- `index.template.html` — 템플릿(`const DATA = __DATA__;` 자리 표시자)
- `data-clinic.js` — 병의원·약국 분리 데이터(`window.HONGCHEON_CLINIC`, 120곳)
- `routes.json` — 노선·정류장(노선도 모달, 87개 노선·4,515개 정류장)
- `guide/` — 주제별·읍·면 정적 SEO 페이지 20개(읍·면 10곳), `sitemap.xml`, `robots.txt`
- `banner.jpg`(1600×759) · `og.jpg`(1200×630) — 홍천강·수타사 설경 수채화 일러스트로 새로 생성

## 데이터 갱신 방법

`/workspace/hc/build/` 의 수집·조립 스크립트를 씁니다.

```
python3 build/bus_prep.py          # TAGO 노선·정류장 (cityCode 32310)
python3 build/clinic_harvest.py    # 카카오맵 병의원·약국 (군 전체 + 읍·면별)
python3 build/panel_fetch.py       # 진료시간(심평원·E-Gen)
python3 build/clinic_build.py      # → data-clinic.js
python3 build/cat_harvest.py mart big,small,market,cvs,life
python3 build/cat_harvest.py fit public,gym,yoga,golf,martial
python3 build/cat_harvest.py park play,kids
python3 build/tour_harvest.py      # 나들이 후보(3시간 권역)
python3 build/kids_build.py        # OSRM 실제 소요시간 → kids_selected.json
python3 build/pin_lookup.py        # 비발디파크·수타사 등 대표 명소·행사장 좌표
python3 build/deals_harvest.py     # 12월 브랜드별 홍천 매장
python3 build/events_build.py      # 축제·공연·전시 → events_final.json
python3 build/bus_build.py         # TAGO 노선·정류장 → routes.json
python3 build/term_fetch.py        # 시외버스 시간표 → hc_term_routes.json
python3 build/data_build.py        # → index.html
python3 tools/gen_guide.py         # → guide/, sitemap.xml
```

## 확인 사항

- 개인 휴대전화(`010`) 번호는 수집 단계에서 지웁니다(화면·검색·가이드 0건).
- 위치 스샷 팝업 3탭(삼성 인터넷·갤럭시 크롬·아이폰 사파리), 푸터 제보 폼은 `홍천군` 프리필.
- `무료주차` 필터·태그·문구는 쓰지 않습니다(0건).
- 상단 할인정보 링크는 쿠팡 파트너스 활동의 일환으로 수수료를 받을 수 있다는 문구를 1회 표시합니다.
- 병의원 진료 칩 12종은 모두 홍천군 수록 데이터와 일치합니다(야간진료 2 · 일·공휴일 15).
- 최종 업데이트 `2026. 12. 12.` — 상단·푸터 각 1줄.
