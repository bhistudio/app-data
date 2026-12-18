# dailyword — 오늘의 영단어·한자 학습 데이터

`com.bhistudio.dailyword`(오늘의 영단어·한자) 앱이 하루 한 번 내려받는 **단어·한자 목록**입니다.
사용자의 학습 기록(외운 항목·오답·점수·스트릭)은 여기에 없고 앱 기기 안에만 있습니다.

```
dailyword/daily-words.json   ← 사람이 고치는 원본(이 파일 하나)
```

- 앱 원격 주소: `https://raw.githubusercontent.com/bhistudio/app-data/main/dailyword/daily-words.json`
- 앱 내장 사본(오프라인·폴백): `daily-word-android` 저장소의 `app/src/main/assets/daily-words.json`
  (= dataVersion 1 시점의 이 파일과 같은 내용. 원격이 실패하면 이 값으로 버팁니다.)
- 앱 코드: `daily-word-android` `develop` 브랜치의 `data/EntryRepository.kt`(받기) · `core/EntryDataParser.kt`(검증)

## 고칠 때 지킬 것

1. **`dataVersion` 을 1 올립니다.** 앱에 설치된 값보다 클 때만 적용됩니다(내리면 무시).
2. **`schema` 는 정수 `1` 로 둡니다.** 앱이 아는 값보다 크면 파일 전체를 쓰지 않습니다.
   구조 이름은 `schemaId`(`bhistudio.dailyword.entries.v1`)에 적습니다.
3. **`minAppVersionCode`**: 앱 `versionCode` 가 이 값보다 작으면 받지 않습니다. (현재 1 = 모든 버전)
4. **항목은 `id` 로 관리합니다.** 같은 `id`·같은 단어를 두 번 넣지 않습니다.
   항목을 빼야 하면 삭제하지 않고 `enabled: false` 로 둡니다 — 사용자의 학습 기록이 `id` 를 참조하기 때문입니다.
5. **`kind` 는 `WORD` / `HANJA`**, `course` 는 `courses[]` 의 `id` 와 맞춥니다.
   코스는 `themes[]` 의 테마(`student`·`work`·`it`·`pro`·`travel`·`hanja`)에 속하고, 코스의 `theme` 에 그 테마 id를 적습니다.
   - 영단어: `basic`·`csat`(학생), `business`·`office`(직장인), `itdev`·`itai`(IT·개발·AI), `finance`·`medical`·`legal`(전문직), `daily`·`travel`(일상 회화·해외여행)
   - 한자: `hanja8`·`hanja7`·`hanja6`·`hanja_idiom`·`hanja23` (테마 `hanja`)
6. **빈 값·깨진 글자(`?`, 치환 문자)를 넣지 않습니다.** 앱은 그런 항목을 조용히 걸러 내지만,
   걸러진 만큼 학습량이 줄어듭니다.
7. **코스마다 4개 이상** 항목을 유지합니다. 4지선다 보기를 만들 수 없으면 퀴즈에서 빠집니다.
8. **512KB 이하**로 유지합니다. (2026-12-19 dataVersion 2: 약 388KB)

## 무엇이 들어 있나

| 키 | 내용 |
|---|---|
| `themes` | 테마 목록(id·이름·이모지·설명) — 선택 키. 없으면 코스 하나가 테마 하나로 동작합니다 |
| `courses` | 코스 목록(id·이름·kind·설명·`theme`) |
| `entries` | 학습 항목(단어·한자) 목록 |
| `entries[].term` | 영단어 / 한자 글자 / 사자성어 |
| `entries[].reading` | 발음기호(영단어) 또는 음(한자·사자성어). TTS가 이 값을 읽습니다 |
| `entries[].pos` | 품사(영단어) 또는 급수(한자: `8급`·`7급`·`6급`·`2급`·`3급`)·`사자성어` |
| `entries[].meaning` | 뜻(한자는 훈, 겹치면 `훈 (음)`) |
| `entries[].example` / `exampleKo` | 예문(한자는 그 한자가 든 한자어)과 해석. 빈칸 퀴즈가 이 예문을 씁니다 |
| `entries[].synonyms` / `antonyms` | 유의어·반의어(한자는 유의·반대 한자) |
| `entries[].radical` / `strokes` | 한자 항목의 부수·총획(선택 키) |
| `entries[].enabled` | `false` 면 학습에서 빠지지만 기록은 남습니다 |

## 안전장치

- 앱은 하루 1회만 원격을 확인하고, 받은 파일의 `schema`·`minAppVersionCode`·중복을 검사해 쓸 만할 때만 저장합니다.
- 다운로드·파싱에 실패하면 **내장값 또는 직전 정상본**으로 계속 학습합니다. 사용자에게 오류를 띄우지 않습니다.
- 학습 기록은 원격 갱신으로 지워지지 않습니다.

## 이력

| dataVersion | 날짜 | 내용 |
|---|---|---|
| 2 | 2026-12-19 | 6개 테마 1차 확장 — 영단어 500 + 한자 388 = 888개. 학생 100(기초 40·수능 60) / 직장인 100(비즈니스 60·오피스 40) / IT·개발·AI 100 / 전문직 100(금융 34·의료 33·법률 33) / 일상 회화·해외여행 100(일상 40·여행 60) / 한자 388(8급 50·7급 100·6급 150·사자성어 52·2~3급 36). `themes`·코스 `theme`·한자 `radical`/`strokes` 추가(minAppVersionCode 1 유지). 기존 114개 항목 유지 |
| 1 | 2026-12-18 | 첫 배포. 영단어 78개(비즈니스·토익 34 / 수능 필수 24 / 일상 회화 20) + 한자 36자(2~3급). 앱 v1.0.0-test(versionCode 1)와 같은 내용을 내장 사본으로도 둠 |
