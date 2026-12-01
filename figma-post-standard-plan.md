# Figma 모션 계획 — PS → P[ ]S → POST [ ] STANDARD → 단어 사이클

> 상태: **구현 완료 (단어 8개 전체 적용)** — 사용자 단어 레이어 직접 생성 / 단어 사이클 약 1분 후 전체 반복
> 대상 파일: `RSxYvSzDyjyCmbsvO2VlBr` / 결과물: **새 페이지 "POST STANDARD 모션"** 안에 16:9 프레임 1장

---

## 1. 리서치 결과

### 1-1. 원본 슬라이드 (페이지 "기말장표" 1888:1538)

| 슬라이드 | 내용 (폰트: neurimbo Gothic Regular 98) | 주요 좌표 |
|---|---|---|
| 563 `2424:609` | `PS` | PS x895, y459, w130 |
| 564 `2424:620` | `P   S` + `[]` | "P   S" x859 w203 · "[]" x923 w72 |
| 565 `2424:624` | `POST [          ] STANDARD` | POST x207 · 괄호 x479 w660 · STANDARD x1159 (y480) |
| 566 `2424:629` | `POST [ AI ] STANDARD` | POST x392 · 괄호 x666 w219 · AI x732 w87 · STANDARD x914 |
| 567 `2424:635` | `POST [ HUMAN SCALE ] STANDARD` | POST x174 · 괄호 x430 w807 · HUMAN SCALE x506 w654 · STANDARD x1246 (y459) |

공통: 좌상단 `: NEW FORM`, 우상단 `02` (D2Coding Bold), 흰 배경

### 1-2. 참고 영상 분석
- **영상 A (MELHORAMIGO.AI)** — 글자가 왼쪽부터 한 글자씩 타이핑되듯 생성 → "두번째 영상"
- **영상 B (CONTROL MATRIX)** — 가운데 빈 괄호 `[]`가 생겼다 사라지며 **두 번 깜빡**, 이후 괄호가 **좌우로 벌어지며** 안쪽 글자가 드러남 → "세번째 영상"

### 1-3. 기술 제약 (중요)
- **neurimbo Gothic / D2Coding 폰트가 Figma 서버 환경에 없음**
  - 기존 텍스트 레이어의 복제·이동·키프레임·글자별 애니메이션(TextStagger)은 **가능** (테스트 완료, 흔적 없이 삭제함)
  - **글자 내용 변경/새 텍스트 생성은 불가** → `COMPANION, AGENT, COMFORT, SECRETARY, PHYSICAL AI, CLOTHES` 6개 단어 레이어가 파일에 없음 (`AI`, `HUMAN SCALE`만 존재)
- 하나의 텍스트(`PS`, `[ ]`)를 글자별로 쪼갤 수 없음
  → **같은 텍스트를 두 번 복제해 각각 왼쪽/오른쪽 절반만 보이도록 잘라내는(clip) 방식**으로 `P`/`S`, `[`/`]`를 분리

---

## 2. 모션 구성 (한 장의 프레임 · 타임라인)

| 구간 | 시간(안) | 동작 | 참고 |
|---|---|---|---|
| ① PS | 0 – 0.6s | `PS` 정지 | 563 |
| ② 괄호 생성 | 0.6 – 1.6s | 가운데에 `[]` 등장 → **두 번 깜빡** → P와 S가 좌우로 벌어지며 그 사이에 `[]` 자리 잡음 | 영상 B / 564 |
| ③ 정지 | 1.6 – 2.0s | `P[]S` | 564 |
| ④ POST/STANDARD 생성 | 2.0 – 3.2s | P·S가 각각 POST·STANDARD 첫 글자 자리로 이동 → **왼쪽부터 한 글자씩 생성** (P→POST, S→STANDARD) | 영상 A |
| ⑤ 괄호 확장 | 2.2 – 3.2s | 가운데 `[]`가 **두 번 깜빡** → **좌우로 넓어져** 565의 빈 괄호 폭까지 | 영상 B / 565 |
| ⑥ 정지 | 3.2 – 3.8s | `POST [        ] STANDARD` | 565 |
| ⑦ 단어 사이클 | 3.8s – | 단어가 0.35~0.4초 간격으로 바뀜. 단어 폭에 맞춰 괄호와 POST/STANDARD가 **벌어졌다 좁아졌다** 반복(살짝 튀는 이징) | 566 / 567 |

단어 순서: `AI → COMPANION → AGENT → HUMAN SCALE → COMFORT → SECRETARY → PHYSICAL AI → CLOTHES` (반복)
(기존 슬라이드가 대문자라 대문자로 통일 제안)

### 레이아웃 규칙 (단어마다 자동 계산)
- 괄호 폭 = 단어 폭 + 좌우 여백 약 70px (566·567에서 측정: 66~77px)
- `POST` 오른쪽 끝 = 괄호 왼쪽 − 27px, `STANDARD` 시작 = 괄호 오른쪽 + 20px (565에서 측정)
- 전체 묶음은 화면 가로 중앙 정렬, y는 480 고정

---

## 3. 구현 방법

1. 새 페이지 `POST STANDARD 모션` + 프레임 1920×1080 (흰 배경)
2. 원본 슬라이드에서 레이어 **복제**해 배치 (원본은 수정하지 않음)
   - `: NEW FORM`, `02` — 고정
   - `P` / `S` — 564의 `P   S`를 복제 2개 + 각각 절반만 보이는 clip 프레임
   - `[` / `]` — 565의 넓은 괄호 텍스트를 복제 2개 + clip 프레임 (좁은 `[]` ↔ 넓은 괄호 모두 이 한 쌍으로 이동)
   - `POST`, `STANDARD` — 565에서 복제, TextStagger(왼쪽→오른쪽, 글자별 투명도)로 타이핑 효과
   - 단어 8개 — 단어마다 하나의 레이어, 투명도 HOLD 키프레임으로 순간 교체
3. 키프레임: `TRANSLATION_X`(이동), `OPACITY`(깜빡임·교체, HOLD 이징), 단어 등장 시 `SCALE_X` 살짝 튀기
4. `export_video` 로 렌더 → 구간별 프레임 추출해 검증/수정

```js
// 예: 괄호 왼쪽 조각의 깜빡임 (HOLD = 순간 on/off)
applyManualKeyframeTrack({ type:'PROPERTY', name:'OPACITY' }, { keyframes: [
  { timelinePosition: 0.60, value:{type:'FLOAT', value:1} },
  { timelinePosition: 0.75, value:{type:'FLOAT', value:0}, easing:{type:'HOLD'} },
  { timelinePosition: 0.90, value:{type:'FLOAT', value:1}, easing:{type:'HOLD'} },
  { timelinePosition: 1.05, value:{type:'FLOAT', value:0}, easing:{type:'HOLD'} },
  { timelinePosition: 1.20, value:{type:'FLOAT', value:1}, easing:{type:'HOLD'} },
]})
```

---

## 4. 트레이드오프 / 결정 필요

1. **없는 단어 6개 처리** — (a) 사용자가 Figma에서 `AI` 레이어를 복제해 글자만 바꿔 6개 만들어 두면 그걸 사용 (폰트 동일, 추천) / (b) 서버에 있는 비슷한 폰트로 생성 (폰트 불일치) / (c) AI·HUMAN SCALE 2개만 사용
2. **반복 방식** — 프레젠테이션에서 타임라인은 끝나면 처음(PS)부터 다시 재생됨. 단어 사이클만 따로 반복시키는 설정은 없음
   → 단어 사이클을 길게(예: 3바퀴, 약 10초) 깔고 전체가 반복되게 할지, 아주 길게(10분) 두어 사실상 단어만 계속 돌게 할지 선택
3. clip 방식으로 자른 `P`/`S`, `[`/`]`는 원본 글자와 겹쳐 보이도록 위치를 맞추지만, 1~2px 오차가 있을 수 있음

---

## 5. 체크리스트

- [x] 1. 새 페이지/프레임 생성, 레이어 복제·배치(clip 조각 포함) → 정지 화면 스크린샷 확인
- [x] 2. ①~⑥ 인트로 키프레임 + TextStagger → 렌더로 확인
- [x] 3. ⑦ 단어 사이클 레이아웃 계산 + 키프레임 → 렌더로 확인
- [x] 4. 최종 렌더 프레임 검증, 계획서 업데이트·커밋

---

## 6. 구현 결과

- 페이지 `POST STANDARD 모션` (2455:74) / 프레임 `Slide 16:9 - POST STANDARD 모션` (2455:75), 타임라인 61.6s
- 레이어: `: NEW FORM` 2455:76, `02` 2455:77, `P (clip)` 2455:78, `S (clip)` 2455:80, `POST` 2455:82, `STANDARD` 2455:83, `[ (clip)` 2455:84, `] (clip)` 2455:86, `AI` 2455:88, `HUMAN SCALE` 2455:89
- 원본 슬라이드는 수정하지 않음 (복제만 사용)

| 시간 | 동작 |
|---|---|
| 0 – 0.6s | PS |
| 0.6 – 0.95s | P·S 좌우로 벌어짐 |
| 1.0 – 1.48s | `[]` 두 번 깜빡이며 등장 → P[]S |
| 2.0 – 2.45s | `[]` 두 번 더 깜빡 + P·S가 POST·STANDARD 첫 글자 자리로 이동 |
| 2.45 – 3.17s | POST·STANDARD 왼쪽부터 글자 생성, 괄호 좌우로 확장 (2.45–3.05s) |
| 3.2 – 3.8s | POST [        ] STANDARD |
| 3.8 – 61.4s | 단어 0.4초마다 교체, 괄호·POST·STANDARD가 단어 폭에 맞춰 튕기듯 벌어졌다 좁아짐 (단어 등장 시 가로 1.12배 → 1배) |

### 구현 중 발견/변경
- TextStagger 시작 시점을 `timelineOffset` 으로 지정하면 0으로 저장됨 → `props.delay = 2.45` 로 지정해 해결
- 단어가 바뀌는 순간 긴 단어가 괄호보다 먼저 보여 POST와 겹침 → 괄호 이동 시작 0.09초 뒤에 단어 표시
- 타이핑은 글자가 순간 등장하기보다 왼쪽부터 빠르게 페이드되는 형태로 렌더됨

### 남은 작업
- [x] ~~사용자가 프레임 안에 `COMPANION, AGENT, COMFORT, SECRETARY, PHYSICAL AI, CLOTHES` 텍스트 레이어 추가 → 단어 사이클 스크립트 재실행 (단어 폭 자동 측정, 순서: AI → COMPANION → AGENT → HUMAN SCALE → COMFORT → SECRETARY → PHYSICAL AI → CLOTHES)
  - 재실행 시 주의: TextStagger는 `props.delay: 2.45`, 단어 팝 스케일은 1.12 로 적용할 것

## 7. 나머지 단어 6개 생성 (사용자 위임)
- 파일 전체 검색 결과 neurimbo Gothic의 F·Y는 없고, G는 소문자(gripon)만 존재
- 방법: HUMAN SCALE·POST·STANDARD·AI 텍스트의 글자 외곽선(벡터)을 글자 단위로 분리해 단어로 조립 → 같은 폰트 형태 유지
  - 글자 간격: 원본 단어들에서 측정한 글자별 좌우 여백(직선 획 4.4px / 사선·곡선 -1~2.4px), 단어 사이 공백 21.6px
  - F = 획 두께(9.8px)·E 폭 기준으로 생성, G = C + 가로/세로 바, Y = 사선 2개 + 기둥 (모두 neurimbo 획 두께·글자 높이에 맞춤)
- 생성 레이어(벡터, 글자 편집 불가): COMPANION 2475:74, AGENT 2475:76, COMFORT 2475:78, SECRETARY 2475:80, PHYSICAL AI 2475:82, CLOTHES 2475:84
- 단어 사이클 8개로 재적용: AI → COMPANION → AGENT → HUMAN SCALE → COMFORT → SECRETARY → PHYSICAL AI → CLOTHES (0.4초 간격, 약 1분)
- 렌더 검증: 8개 단어 모두 괄호 안에 겹침 없이 표시됨
- 참고: 벡터 단어는 양옆 6px 여백이 포함돼 괄호 안쪽 간격이 텍스트 단어(48px)보다 약간 넓은 54px

## 8. 단어 교체 깜빡임 제거
- 원인: 이전 단어를 끈 뒤 0.09초 후 새 단어를 켜는 빈 구간 + 등장 시 가로 1.12배 팝
- 조치: 8개 단어의 SCALE_X 트랙 삭제, OPACITY를 빈 구간 없이 즉시 교체(HOLD)로 재작성
  - 더 짧은 단어로 바뀔 때: 괄호 이동 시작과 동시에 교체 / 더 긴 단어로 바뀔 때: 괄호가 벌어진 뒤(0.1초) 교체 → 글자와 괄호 겹침 없음
- 검증: 30fps 렌더 7초 구간의 프레임별 글자 픽셀 수에 빈 프레임(단어 없음) 없음, 교체 프레임 육안 확인

## 9. 단어 교체 속도 점진 가속
- 교체 간격: 0.6s에서 시작해 매 교체마다 약 4.4%씩 줄어 15.2s 지점에 0.1s 도달, 이후 0.1s 유지 (총 501회 교체, 61.4s까지)
- 괄호·POST·STANDARD 이동 시간도 간격에 비례해 축소 (최대 0.14s, 간격의 55%), 단어 교체는 빈 구간 없이 즉시(HOLD) 유지
- 타임라인 61.51s
- 검증: 30fps 렌더 3.7~23.7s 구간에서 2초당 화면 변화 횟수가 2 → 23회로 증가, 단어 없는 빈 프레임 없음
