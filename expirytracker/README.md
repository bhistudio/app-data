# expirytracker — 소비기한 알리미 카탈로그

`com.bhistudio.expirytracker`(소비기한 알리미)가 하루 한 번 내려받는 **공용 카탈로그**입니다.
사용자가 등록한 품목·사진·영수증은 여기에 없고, 앱 안에만 있습니다.

```
expirytracker/seed-catalog.json   ← 사람이 고치는 원본(이 파일 하나)
```

- 앱 원격 주소: `https://raw.githubusercontent.com/bhistudio/app-data/main/expirytracker/seed-catalog.json`
- 앱 내장 사본(오프라인·폴백): `expiry-tracker-android` 저장소의 `app/src/main/assets/catalog_v1.json`
  (= v1.0.15-signed 시점의 이 파일과 같은 내용(catalogVersion 3). 원격이 실패하면 이 값으로 버팁니다.)
- 앱 코드: `expiry-tracker-android` `develop` 브랜치의 `data/catalog/CatalogSync.kt`(받기) · `CatalogCodec.kt`(검증)

## 고칠 때 지킬 것

1. **`catalogVersion` 을 1 올립니다.** 앱에 설치된 값보다 클 때만 적용됩니다(내리면 무시).
   저장소 규칙의 `dataVersion` 도 함께 올립니다(현재 `catalogVersion`·`dataVersion` 모두 3).
2. **`schema` 는 정수 `1` 로 둡니다.** 앱이 아는 값보다 크면 카탈로그 전체를 쓰지 않습니다.
   구조 이름은 `schemaId`(`bhistudio.expirytracker.catalog.v1`)에 따로 적습니다 — 앱은 이 키를 읽지 않습니다.
3. **`minAppVersionCode`**: 앱 `versionCode` 가 이 값보다 작으면 받지 않습니다.
   (현재 **16** = `v1.0.15-signed`. 구버전 `versionCode` ≤15 는 이 파일을 받지 않고 내장 사본(v2)을 그대로 씁니다.)
4. **같은 품목 이름·같은 바코드를 두 번 넣지 않습니다.** 중복은 조용히 버리지 않고 검증 실패로 처리되어
   파일 전체가 무시됩니다. (이름은 공백·대소문자를 정규화해 비교합니다 — `정수기 필터` = `정수기필터`)
5. **값 범위**: `cycleDays` 1~3650, `role` 은 아래 `categories` 13개 코드 중 하나(모르는 값은 `OTHER` 로 낮춤),
   `mode` 는 `EXPIRY`/`CYCLE` 만, `location` 은 아래 `locations` 11개 코드 중 하나(생략·`null`·모르는 값은
   그 항목만 `미지정` 으로 낮춤), 바코드는 8~14자리 숫자 + 체크섬, `maxNameLength` 10~60(현재 40).
6. **1MB 이하**로 유지합니다. (현재 약 316KB)
   — 앱 `CatalogCodec.kt` 의 `MAX_BYTES = 1MB` (v1.0.15 에서 구 512KB → 1MB)

## 무엇이 들어 있나

| 키 | 내용 | 앱에서 쓰는 곳 |
|---|---|---|
| `categories` | 분류 13개(12활성 + 기타 `OTHER`)의 `role`·`defaultName`·`defaultMode` | 분류 이름·기본 모드 |
| `locations` | 보관 위치 11개의 `code`·`defaultName` | 보관 위치 목록·제안 |
| `keywords` | 역할별 자동 분류 단어 (12개 역할 · 99개) | 제품명 입력 시 분류 추천 |
| `items` | 품목 이름 + 별칭 + `cycleDays` + `location` + `mode` + `frequent` + `addedAt` (1,575종) | 분류·주기·보관 위치 제안, 이름 자동완성 |
| `samples` | 첫 설치 예시 항목 7종 | 첫 실행 |
| `barcodes` | 공용 바코드 → 상품명·분류·주기 (v3 현재 비어 있음, `barcodes: []`) | 바코드 스캔 (사용자 기억 다음 순위) |
| `receipt` | 영수증 제외어 120개·머리말·수량 접미어·합계어·최대 건수(50)·이름 40자 | 영수증 다건 등록 |
| `defaults` | 주기·날짜 빠른 칩 | 등록 시트 |

### 분류 — `categories` 13개 (12활성 + 기타)

| role | defaultName | defaultMode |
|---|---|---|
| `FRUIT` | 과일 | `EXPIRY` |
| `PET` | 반려동물 | `EXPIRY` |
| `HOUSEHOLD` | 생활용품 | `CYCLE` |
| `FOOD` | 식료품 | `EXPIRY` |
| `HEALTH` | 영양제·약 | `EXPIRY` |
| `BABY` | 유아·육아 | `EXPIRY` |
| `MEAT_SEAFOOD` | 육류·수산 | `EXPIRY` |
| `SEASONING` | 조미료·소스 | `EXPIRY` |
| `KITCHEN_GOODS` | 주방용품 | `CYCLE` |
| `VEHICLE` | 차량용품 | `CYCLE` |
| `VEGETABLE` | 채소 | `EXPIRY` |
| `BEAUTY` | 화장품·뷰티 | `EXPIRY` |
| `OTHER` | 기타 | `CYCLE` |

### 보관 위치 — `locations` 11개

| code | defaultName |
|---|---|
| `FRIDGE` | 냉장 |
| `FREEZER` | 냉동 |
| `KIMCHI` | 김치냉장고 |
| `ROOM` | 실온 |
| `KITCHEN` | 주방 |
| `UTILITY` | 다용도실 |
| `BATH` | 욕실 |
| `VANITY` | 화장대 |
| `MEDICINE` | 약통 |
| `LIVING` | 거실·방 |
| `CAR` | 차량 |

### 모드(`mode`)와 자주 쓰는 것(`frequent`)

- `items[*].mode`(`EXPIRY` 소비기한 / `CYCLE` 교체 주기)가 **항상 우선**합니다. v3 는 1,575종 전부에
  `mode` 를 명시합니다(EXPIRY 1,347 · CYCLE 228). `mode` 가 없을 때만 `categories[*].defaultMode`
  → 역할 기본값 순으로 폴백합니다.
- 자주 쓰는 것 초기 목록은 **`items[*].frequent: true`(20종)가 단일 원본**입니다.
  구 `frequentSeeds` 배열은 v3 에서 제거했습니다.

## 안전장치

- 앱은 원격 파일을 받은 뒤 바로 쓰지 않고 `remote_v1.json` 으로 원자적 교체 후 **다음 실행**에 반영합니다.
- 직전 정상본은 `remote_v1.prev.json` 으로 1개 보관합니다.
- 파싱 실패·중복·범위 위반·크기 초과 시 **적용하지 않고** 이전 정상본 또는 내장값을 씁니다.

## 이력

| catalogVersion | 날짜 | 내용 |
|---|---|---|
| 2 | 2026-12-17 | v1.4.9: 영수증 제외어 120개(결제·합계·할인 보강) + 제외 접미어·합계 교차검증·이름 40자 규칙, 화장품·생활용품 키워드 43개, 마트 채소·육류·편의점 간식·생활용품 품목 52개 추가 (품목 147종 · 키워드 328개) |
| 2 (이관) | 2026-12-18 | `expiry-tracker-android/catalog/seed-catalog.json` 에서 이관. 데이터는 같고 머리말에 `schemaId`·`dataVersion` 2 추가, `minAppVersionCode` 7→1. 앱 원격 주소를 이 저장소로 변경(v1.4.13-test). |
| 3 | 2026-12-25 | v1.0.15: 품목 147종 → **1,575종** (34,290B → 316,475B). 12활성 분류+기타(`categories` 13개), 보관 위치 11개(`locations`), `items[*].mode` 전수 명시(EXPIRY 1,347 · CYCLE 228), `items[*].frequent` 20종·`addedAt`, `keywords` 99개(12개 역할), `frequentSeeds` 제거·`barcodes: []`, `minAppVersionCode` 1 → **16**, 파일 한도 512KB → 1MB. 커밋 `9e4d31e` |
