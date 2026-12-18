# bhistudio/app-data — 앱 공개 데이터

앱이 **로그인 없이** 내려받는 정적 데이터만 모아 두는 공개 저장소입니다.

- 코드 저장소(`bhistudio/expiry-tracker-android` 등)의 **비공개 전환**에 대비해, 앱이 실행 중에 읽어야 하는
  데이터(카탈로그·단어 목록·개인정보처리방침 등)만 이곳에 공개로 둡니다.
- 앱은 GitHub Releases나 API 없이 **`raw.githubusercontent.com` 주소 하나**만으로 파일을 받습니다.
  (예: `https://raw.githubusercontent.com/bhistudio/app-data/main/expirytracker/seed-catalog.json`)
- 서버비 0원 원칙: 이 저장소는 정적 파일만 담고, 빌드·배포 파이프라인이 없습니다. `main`에 커밋·푸시하면 그대로 배포됩니다.

## 폴더 구조 — 앱 1개 = 폴더 1개

폴더 이름은 앱 패키지(`com.bhistudio.<앱이름>`)와 **1:1**로 맞춥니다.
패키지명이 `com.bhistudio.sudoku`이면 폴더는 `sudoku/`입니다.

```
app-data/
├── shared/              여러 앱이 함께 쓰는 공통 데이터(개인정보처리방침 등)
├── expirytracker/       com.bhistudio.expirytracker — 소비기한 알리미
│   └── seed-catalog.json
├── sudoku/              com.bhistudio.sudoku — 스도쿠
└── dailyword/           com.bhistudio.dailyword — 오늘의 단어
```

| 폴더 | 앱 패키지 | 주요 파일 | 쓰는 앱 버전 |
|---|---|---|---|
| `shared/` | (공통) | 개인정보처리방침 등 | 전 앱 |
| `expirytracker/` | `com.bhistudio.expirytracker` | `seed-catalog.json` — 자동 분류 키워드, 품목 카탈로그, 영수증 제외어 | 카탈로그 동기화는 v1.3.0(versionCode 7)부터, 파일의 `minAppVersionCode`는 1 |
| `sudoku/` | `com.bhistudio.sudoku` | (추가 예정) | — |
| `dailyword/` | `com.bhistudio.dailyword` | `daily-words.json` — 6개 테마·16개 코스, 영단어 500 + 한자 388 = 888개 (뜻·예문·유의어, 한자 부수·획수), `README.md` — 수정 규칙·이력 | 데이터 동기화는 v1.0.0(versionCode 1)부터, 테마·부수/획수는 v1.2.0(versionCode 3)부터(구버전도 읽힘), 파일의 `minAppVersionCode`는 1 |

- 앱 안에 넣는 **내장 사본**(`app/src/main/assets/…`)은 오프라인·폴백용으로 남겨 둡니다.
  이 저장소의 파일은 그 위에 덮어쓰는 **갱신본**이고, 앱은 받은 파일을 바로 쓰지 않고 다음 실행에 반영합니다.
- **앱 폴더의 파일은 그 앱 담당자만 고칩니다.** 다른 앱 폴더·`shared/`를 건드리면 그 앱 사용자에게 바로 반영됩니다.

## 보안 원칙 — 절대 커밋 금지

이 저장소는 **공개**입니다. 아래는 어떤 형태로도(파일·주석·테스트 데이터·커밋 메시지) 넣지 않습니다.

- API 키, 액세스 토큰, 클라이언트 시크릿
- 비밀번호, 앱 비밀번호, 메일 계정
- 서명 키(`.jks`, `.keystore`), 키스토어 비밀번호
- 개인정보: 이름·전화번호·주소·이메일·기기 식별자, 사용자가 등록한 품목·사진·영수증
- 내부 서버 주소, 비공개 저장소의 코드 조각

공개해도 되는 것만 둡니다: 일반 상식 수준의 사전 데이터(품목 이름·기본 주기·키워드), 게임 문제 은행, 법적 고지문.

## JSON 규격

모든 데이터 파일은 아래 머리말을 갖는 **JSON 객체 하나**입니다.

```json
{
  "schema": 1,
  "schemaId": "bhistudio.<앱이름>.<데이터종류>.v1",
  "dataVersion": 2,
  "minAppVersionCode": 1,
  "publishedAt": "2026-12-18T00:00:00+09:00",
  ...
}
```

| 키 | 필수 | 뜻 |
|---|---|---|
| `schema` | ✔ | 데이터 구조 세대. **정수**로 두고, 구조가 바뀌어 앱이 모르는 값이 되면 앱은 파일 전체를 쓰지 않습니다. |
| `schemaId` | 권장 | 이 파일의 정식 이름(문자열). 지금은 사람과 도구가 읽는 식별자이고, 소비기한 앱처럼 `schema` 정수만 읽는 앱은 이 키를 무시합니다(파싱에는 영향 없음). |
| `dataVersion` | ✔ | 내용 세대. **올리기만** 합니다(내리면 앱이 무시). 앱에 설치된 값보다 클 때만 적용됩니다. 카탈로그처럼 `catalogVersion`이라는 이름을 이미 쓰는 앱은 그 키를 그대로 씁니다. |
| `minAppVersionCode` | ✔ | 이 파일을 쓸 수 있는 **최소 앱 versionCode**. 앱은 자기 versionCode가 이 값보다 작으면 받지 않습니다. |
| `publishedAt` | 권장 | 배포 시각(ISO 8601, `+09:00`). |

지켜야 할 것:

1. **파일 하나 512KB 이하** (권장). 넘으면 앱이 받지 않습니다.
2. **같은 항목을 두 번 넣지 않습니다.** 중복은 조용히 버리지 않고 검증 실패로 처리되어 파일 전체가 무시됩니다.
3. **값 범위**를 앱과 맞춥니다. (예: 소비기한 앱 `cycleDays` 1~3650, `location`은 `FRIDGE`/`FREEZER`/`ROOM`/null)
4. 키 이름·구조를 바꾸면 `schema`를 올리고 **앱 코드와 같은 커밋 묶음**으로 배포합니다.
5. UTF-8, 들여쓰기 2칸, 끝에 줄바꿈.

## 다운로드 실패는 앱이 버틴다

- 앱은 파일을 못 받거나(404·오프라인·시간 초과), JSON이 깨졌거나, `schema`/`minAppVersionCode`가 맞지 않으면
  **조용히** 앱 내장값(`assets/`) 또는 **직전 정상본**으로 폴백합니다. 사용자에게 오류를 띄우지 않습니다.
- 그래서 이 저장소의 파일이 깨져도 앱은 멈추지 않지만, 그 수정은 **다음 배포 전까지 아무에게도 적용되지 않습니다.**
  배포 전에 반드시 아래 검증을 합니다.

## 배포 절차

1. 파일을 고치고 `dataVersion`(또는 앱별 `catalogVersion`)을 **1 올립니다**.
2. JSON 유효성·크기(512KB 이하)·중복 항목을 확인합니다.
   ```bash
   python3 -m json.tool expirytracker/seed-catalog.json > /dev/null && echo JSON_OK
   ```
3. 해당 앱의 단위 테스트·린트를 통과시킨 뒤 `main`에 커밋·푸시합니다.
4. 반영 확인: raw 주소를 그대로 열어 새 파일이 보이는지 봅니다.
   ```bash
   curl -s https://raw.githubusercontent.com/bhistudio/app-data/main/expirytracker/seed-catalog.json | head -5
   ```
   GitHub raw는 CDN 캐시가 있어 드물게 수 분 늦게 바뀔 수 있습니다.

## 이력

- 2026-12-18: 저장소 개설. `expirytracker/seed-catalog.json`을 `expiry-tracker-android/catalog/seed-catalog.json`에서 이관.
  앱의 원격 카탈로그 주소를 `byun7448/expiry-tracker-android/main/catalog/…` → `bhistudio/app-data/main/expirytracker/…`로 변경(v1.4.13-test).
- 2026-12-18: `dailyword/daily-words.json`(dataVersion 1) 첫 배포 — 오늘의 영단어·한자 앱 v1.0.0-test의 원격 갱신본.
- 2026-12-19: `dailyword/daily-words.json`(dataVersion 2) 테마 확장 — 6개 테마·16개 코스, 영단어 500 + 한자 388 = 888개, `themes`·코스 `theme`·한자 `radical`/`strokes` 추가(`minAppVersionCode` 1 유지).
