# expirytracker — 소비기한 알리미 카탈로그

`com.bhistudio.expirytracker`(소비기한 알리미)가 하루 한 번 내려받는 **공용 카탈로그**입니다.
사용자가 등록한 품목·사진·영수증은 여기에 없고, 앱 안에만 있습니다.

```
expirytracker/seed-catalog.json   ← 사람이 고치는 원본(이 파일 하나)
```

- 앱 원격 주소: `https://raw.githubusercontent.com/bhistudio/app-data/main/expirytracker/seed-catalog.json`
- 앱 내장 사본(오프라인·폴백): `expiry-tracker-android` 저장소의 `app/src/main/assets/catalog_v1.json`
  (= v1.4.13-test 시점의 이 파일과 같은 내용. 원격이 실패하면 이 값으로 버팁니다.)
- 앱 코드: `expiry-tracker-android` `develop` 브랜치의 `data/catalog/CatalogSync.kt`(받기) · `CatalogCodec.kt`(검증)

## 고칠 때 지킬 것

1. **`catalogVersion` 을 1 올립니다.** 앱에 설치된 값보다 클 때만 적용됩니다(내리면 무시).
2. **`schema` 는 정수 `1` 로 둡니다.** 앱이 아는 값보다 크면 카탈로그 전체를 쓰지 않습니다.
   구조 이름은 `schemaId`(`bhistudio.expirytracker.catalog.v1`)에 따로 적습니다 — 앱은 이 키를 읽지 않습니다.
3. **`minAppVersionCode`**: 앱 `versionCode` 가 이 값보다 작으면 받지 않습니다. (현재 1 = 모든 버전)
4. **같은 품목 이름·같은 바코드를 두 번 넣지 않습니다.** 중복은 조용히 버리지 않고 검증 실패로 처리되어
   파일 전체가 무시됩니다.
5. **값 범위**: `cycleDays` 1~3650, `location` 은 `FRIDGE`/`FREEZER`/`ROOM`/null,
   바코드는 8~14자리 숫자 + 체크섬, `maxNameLength` 10~60(현재 40).
6. **512KB 이하**로 유지합니다. (현재 약 34KB)

## 무엇이 들어 있나

| 키 | 내용 | 앱에서 쓰는 곳 |
|---|---|---|
| `keywords` | 역할별 자동 분류 단어 | 제품명 입력 시 분류 추천 |
| `items` | 품목 이름 + 별칭 + 기본 주기 + 보관 위치 | 분류·주기·보관 위치 제안, 이름 자동완성 |
| `frequentSeeds` | 자주 쓰는 것 초기 6종 | `기본 6종 초기화` |
| `samples` | 첫 설치 예시 항목 | 첫 실행 |
| `barcodes` | 공용 바코드 → 상품명·분류·주기 | 바코드 스캔 (사용자 기억 다음 순위) |
| `receipt` | 영수증 제외어·머리말·수량 접미어·최대 건수 | 영수증 다건 등록 |
| `defaults` | 주기·날짜 빠른 칩 | 등록 시트 |

## 안전장치

- 앱은 원격 파일을 받은 뒤 바로 쓰지 않고 `remote_v1.json` 으로 원자적 교체 후 **다음 실행**에 반영합니다.
- 직전 정상본은 `remote_v1.prev.json` 으로 1개 보관합니다.
- 파싱 실패·중복·범위 위반·크기 초과 시 **적용하지 않고** 이전 정상본 또는 내장값을 씁니다.

## 이력

| catalogVersion | 날짜 | 내용 |
|---|---|---|
| 2 | 2026-12-17 | v1.4.9: 영수증 제외어 120개(결제·합계·할인 보강) + 제외 접미어·합계 교차검증·이름 40자 규칙, 화장품·생활용품 키워드 43개, 마트 채소·육류·편의점 간식·생활용품 품목 52개 추가 (품목 147종 · 키워드 328개) |
| 2 (이관) | 2026-12-18 | `expiry-tracker-android/catalog/seed-catalog.json` 에서 이관. 데이터는 같고 머리말에 `schemaId`·`dataVersion` 2 추가, `minAppVersionCode` 7→1. 앱 원격 주소를 이 저장소로 변경(v1.4.13-test). |
