# myliving — 상품 소개 페이지

기영희님의 네이버 스마트스토어 **myliving(마이리빙)** 과 쿠팡 마이샵 **(주)준본** 의 상품을 소개하고, 각 스토어로 연결하는 한 페이지 웹사이트입니다.
대표 상품 두 가지(마마르떼 30 오일스킬렛·라파 402 VIP 골드)는 자세히 소개하고, 스토어에 올라와 있는 **전체 판매 상품 56종**은 분류별 카탈로그로 모았습니다.

- 웹 주소: https://yosulsuper-ship-it.github.io/myliving/
  - 이 저장소(`yosulsuper-ship-it/myliving`)의 `main` 브랜치 루트를 그대로 올린 사이트입니다. GitHub 저장소 Settings → Pages 에서 Source 를 `Deploy from a branch` → `main` / `/ (root)` 로 한 번 켜면 위 주소에서 열립니다.
  - 예전 임시 주소(https://yosulsuper-ship-it.github.io/440years-two-chuseok/myliving/)는 위 주소가 열린 뒤 정리했습니다.
- 스토어: https://smartstore.naver.com/hiliving
- 전체상품: https://smartstore.naver.com/hiliving/category/ALL
- 쿠팡 마이샵((주)준본): https://shop.coupang.com/A00877477
- 생활/건강 카테고리: https://smartstore.naver.com/hiliving/category/50000008

## 대표 상품 (자세히 소개)

| 상품 | 가격(스마트스토어) | 스마트스토어 |
|---|---|---|
| 마마르떼 30 오일스킬렛 | 950,000원 | https://smartstore.naver.com/hiliving/products/12604118710 |
| 라파 402 VIP 골드 (의료용 레이저 조사기) | 1,540,000원 | https://smartstore.naver.com/hiliving/products/11966613486 |

라파 402 VIP 골드는 식품의약품안전처 허가 3등급 의료기기(제허 04-1227호, 제조사 메디펄스 주식회사)이며,
사용 목적은 슬관절 퇴행성 관절염(골관절염) 환자의 통증 완화(치료)입니다.
페이지에는 의료기기 법정 고지 문구를 넣었고, 과장·체험담 문구는 넣지 않았습니다.

## 전체 상품 카탈로그 (56종, 2026-12-05 기준)

네이버 스마트스토어 `myliving` 전체상품 목록(https://smartstore.naver.com/hiliving/category/ALL)에서 상품명·판매가·할인·상품 링크·대표 이미지를 그대로 가져와, 종류별로 묶었습니다.

| 분류 | 수 | 상품 |
|---|---|---|
| 주방·마마르떼 | 25 | 마마르떼 냄비·세트·오일스킬렛·커버·핸들·믹싱볼 |
| 건강·의료·온열 | 5 | 라파 402 VIP 골드, 쉼 온후 GX(온열매트·찜질 패드), 하이리빙 멀티 돔, Hools 훌스 음파 방석 |
| 화장품·뷰티 | 10 | 코어 에센셜 리블루 4종, 리쥬톡샷 4종, 하이리빙 수분크림, 위쎄네이처 헤어컬러 |
| 건강식품 | 8 | 엔트리 이뮨파워 맥스 2종, 커큐민 2종, 메타엑티브 4종 |
| 침구·생활 | 8 | 써큐케어 이불·커버 6종, 세탁전처리제, 닥터브라이트 칫솔 |

- 페이지 안에서 `전체 / 주방·마마르떼 / 건강·의료·온열 / 화장품·뷰티 / 건강식품 / 침구·생활` 분류 버튼으로 걸러 볼 수 있습니다.
- 카드에는 스토어 대표 이미지, 상품명, 판매가(할인 상품은 정가·할인율 함께), 배송비 표시, `스마트스토어에서 보기` 직링크가 들어갑니다.
- 표시·광고: 의료기기·건강기능식품·화장품은 스토어에 적힌 상품명과 가격만 표시하고, 효능·치료 문구나 체험담은 넣지 않았습니다.

## 파일

- `index.html` — 페이지 전체(스타일·카탈로그 필터 스크립트 포함, 단일 파일)
- `assets/products/{상품번호}.jpg` — 스토어 대표 이미지 56장(640×640, 상품번호는 스마트스토어 URL의 숫자)
- `assets/mamarte-skillet.jpg` — 마마르떼 30 오일스킬렛 제품 사진
- `assets/rafa-402.jpg` — 라파 402 VIP 골드 제품 사진
- `assets/og.png` — 카카오톡·SNS 공유 미리보기 이미지 (1200×630)
- `assets/favicon.svg` — 브라우저 탭 아이콘

## 고칠 때

- **쿠팡 링크 변경**: `index.html` 의 `shop.coupang.com/A00877477` 을 찾아 바꿉니다(카드 2·상세 2·스토어 안내 1·푸터 1).
- **대표 상품 가격 변경**: `950,000원` / `1,540,000원` 을 찾아 바꿉니다(카드·상세·구조화 데이터에 모두 있습니다).
- **카탈로그 상품 추가·가격 변경**: `index.html` 의 `<article class="p-card" data-cat="...">` 블록을 복제해 상품명·가격·링크(`/hiliving/products/{상품번호}`)·이미지(`assets/products/{상품번호}.jpg`)를 바꾸고, 분류 버튼의 개수와 `.cat-count` 숫자도 함께 맞춥니다. 구조화 데이터(`application/ld+json`)의 `itemListElement` 도 같이 고칩니다.
- **스토어 링크 변경**: `smartstore.naver.com/hiliving` 주소를 바꿉니다.
