# 코드 가이드

이 문서는 **코드를 읽거나 고칠 사람이 어디부터 보면 되는지**를 설명합니다. 실행 방법은 [README](../README.md), 실험 절차와 저장 폴더 구조는 [SSVEP_PROTOCOL.md](SSVEP_PROTOCOL.md)를 보세요.

## 1. 파일과 호출 관계

| 파일 | 역할 | 부르는 파일 |
|---|---|---|
| `ssvep_online.py` | 실제 실험 프로그램. 자극 화면, 분류 스레드, 메뉴, AI 호출, 저장 | `eeg_collector`, `ssvep_fbcca`, `ai_coder` |
| `ssvep_demo.py` | 장비 없이 마우스로 조작하는 데모 | `ai_coder` |
| `eeg_collector.py` | 시리얼로 EEG 패킷을 받아 CSV 저장 + 샘플마다 콜백 호출. 단독 실행하면 장비 점검 도구 | (없음) |
| `ssvep_fbcca.py` | FBCCA(실제 선택용)와 Standard CCA(비교 로그용) 분류기 | (없음) |
| `ai_coder.py` | Claude API를 백그라운드 스레드에서 부르는 클라이언트. 키가 없으면 STUB 모드 | (없음) |

```text
ssvep_online.py ──┬── eeg_collector.EEGCollector   (EEG 수신·CSV 저장)
                  ├── ssvep_fbcca.FBCCA / StandardCCA
                  └── ai_coder.AICoder               (Claude API)

ssvep_demo.py ────── ai_coder.AICoder
```

처음 읽는 순서 (`ssvep_online.py`):

1. 파일 맨 위 상수 (`FREQS`, 판정 기준, 시간 설정)
2. `OnlineExperiment.run()` — 화면 상태 전환 전체
3. `SSVEPAnalyzer.run()` — 분류와 선택 확정
4. `MenuState.select()` — 메뉴 이동과 입력
5. `_trigger_ai()` → `_split_ai_options()` → `_handle_ai_choice()` — AI 단계

## 2. 전체 흐름 (EEG 입력 → 저장)

스레드 3개가 함께 돕니다.

```text
[EEG 수신 스레드] EEGCollector._record_loop
    패킷(33byte, 샘플 14개) 수신
    ├─ raw EEG CSV에 쓰기
    └─ on_sample → RingBuffer.push   (최근 10초 보관)
                         │
[분류 스레드] SSVEPAnalyzer.run   (활성 상태일 때 1초마다)
    최근 3.8초 꺼내기 → bandpass 1~40Hz → notch 60Hz
    → FBCCA 점수 4개 → 선택 확정 검사 (3절)
    → result_queue에 ssvep_update / ssvep_confirmed / ssvep_timeout
                         │
[메인 스레드] OnlineExperiment.run   (60 FPS)
    큐 처리 → 메뉴 선택 또는 AI 코드 선택
    → 화면 그리기, events CSV에 로그
    → 실행 선택 시 AICoder.generate() → 매 프레임 get_result()
    → 결과가 오면 ai_00N.py 저장
```

`--demo`로 실행하면 EEG 장비에 연결하지 않고, 메인 루프가 매 프레임 무작위 값을 `RingBuffer`에 넣습니다. 실제 뇌파가 아니라서 선택이 확정된다는 보장은 없으며, 화면 흐름 확인용입니다.

## 3. SSVEP 분류와 선택 확정

| 단계 | 위치 | 내용 |
|---|---|---|
| 전처리 | `ssvep_online.bandpass()`, `notch()` | 1~40Hz 대역통과, 58~62Hz 대역저지 |
| 점수 | `FBCCA._compute_scores()` | 필터뱅크 5개 × 고조파 3개 참조 신호와 CCA, 가중합 |
| 비교 로그 | `StandardCCA._compute_scores()` | 같은 창으로 계산만 하고 선택에는 쓰지 않음 |
| 확정 | `SSVEPAnalyzer.run()` | 아래 세 조건을 모두 만족하면 `ssvep_confirmed` |
| 제한 시간 | `SSVEPAnalyzer.run()` | 활성화 후 30초가 지나면 `ssvep_timeout` |

| 조건 | 상수 | 값 |
|---|---|---|
| softmax 정규화 점수 | `SSVEP_CONF_THRESHOLD` | 0.30 이상 |
| raw 점수 1등 / 2등 | `SSVEP_SCORE_RATIO_THRESHOLD` | 2.5배 이상 |
| 같은 후보 연속 | `SSVEP_CONSEC_REQUIRED` | 4회 이상 |

- softmax 값은 정답 확률이 아니라 FBCCA 점수 4개를 정규화한 **상대 점수**입니다.
- 확정되거나 시간이 끝나면 분석기는 `deactivate()`되고, 메인 스레드가 다음 화면에서 `activate()`합니다 (연속 횟수 초기화).

## 4. 화면 상태 전환

`OnlineExperiment.phase` 값으로 화면이 바뀝니다.

| 상태 | 화면 | 다음 상태 |
|---|---|---|
| `preparing` | 준비 5초 | `ssvep` |
| `ssvep` | 4분면 메뉴 자극 | 선택 확정 → `feedback`, `실행` → `ai`, 30초 초과 → `timeout` |
| `feedback` | 선택 결과 3초 | `ssvep` |
| `timeout` | 검출 실패 3초 | 직전이 `ai_choice`면 `ai_choice`, 아니면 `ssvep` |
| `ai` | AI 생성 대기 → 후보 2개 30초 표시 | `ai_choice` |
| `ai_choice` | 4분면 코드 선택 자극 | 1·2번 → `ai_selected`, 더 입력하기 → `ssvep`(직접입력), 코드 다시 보기 → `ai`, 30초 초과 → `timeout` |
| `ai_selected` | 선택된 코드 표시 | (`Esc`로 종료) |

## 5. 메뉴

| 항목 | 위치 |
|---|---|
| 메뉴 구조 | `_MENU_TREE` (노드 종류: `submenu`, `direct_input`, `leaf_phrase`, `leaf_letter`, `leaf_function`) |
| 현재 위치·입력 문자열 | `MenuState.path`, `MenuState.output` |
| 선택 처리 | `MenuState.select(idx)` → 반환값으로 피드백 문구 결정 (`_finish_selection()`) |

| `select()` 반환값 | 상황 | 이동 |
|---|---|---|
| `char` | 숫자, 괄호, 알파벳, `/`, `~` | `path = [2]` (직접입력) |
| `phrase` | 명령문·의문문 단어 (뒤에 공백 추가) | `path = []` (홈) |
| `space` / `delete` | 스페이스 / 마지막 글자 지우기 | 홈 |
| `run` | 실행 | AI 단계 |
| `back` / `navigate` | 뒤로 / 하위 메뉴 진입 | 한 단계 위 / 아래 |

화면에 보이는 메뉴 배치는 [SSVEP_PROTOCOL.md](SSVEP_PROTOCOL.md#5-참여자에게-설명할-화면)에 있습니다.

## 6. 저장

저장 폴더 구조와 실험 후 확인 목록은 [SSVEP_PROTOCOL.md](SSVEP_PROTOCOL.md#6-데이터-저장과-확인)에 있습니다. 여기서는 **어느 코드가 언제 쓰는지**만 정리합니다.

| 파일 | 쓰는 코드 | 언제 |
|---|---|---|
| raw EEG CSV | `EEGCollector._record_loop()` | `OnlineExperiment.__init__()`에서 수집 시작 → 패킷마다 쓰기, 1초마다 flush → `cleanup()`(`Esc`)에서 종료. `--demo`에서는 만들지 않음 |
| events CSV | `OnlineExperiment.log()` | `__init__()`에서 열고, 이벤트마다 한 줄 쓰고 바로 flush, `cleanup()`에서 닫음 |
| `ai_00N.py` | `OnlineExperiment._save_ai_code()` | `AI_RESULT`가 성공일 때 후보 2개를 저장. 번호는 한 실행 안에서 계속 증가 |
| run 폴더 이름 | `OnlineExperiment._next_run_name()` | 실행 시작 때 기존 `runXX` 중 가장 큰 번호 + 1 |

events CSV의 주요 이벤트:

| 이벤트 | 기록 시점 |
|---|---|
| `PHASE_PREPARING`, `PHASE_SSVEP`, `PHASE_AI_CHOICE`, `PHASE_TIMEOUT` | 화면 상태가 바뀔 때 |
| `SSVEP_UPDATE` | 분류 결과가 올 때마다 (FBCCA + Standard CCA 점수) |
| `SSVEP_CONFIRMED` | 선택 확정 |
| `SELECTION` | 메뉴 선택 처리 후 입력 문자열 |
| `AI_REQUEST`, `AI_RESULT` | AI 요청 / 응답 |
| `AI_CHOICE`, `AI_CODE_SELECTED`, `AI_CONTINUE_MORE_INPUT` | 코드 선택 화면에서 고른 것 |

## 7. AI 코드 생성

| 단계 | 위치 | 역할 |
|---|---|---|
| 프롬프트 | `ssvep_online._refine_intent()` | 입력 문장을 "코드 후보 2개" 요청문으로 감쌈 |
| 시스템 프롬프트·모델 | `ai_coder.SYSTEM_PROMPT`, `MODEL_NAME`, `MAX_TOKENS` | 짧은 영어 입력을 코딩 명령으로 해석하는 규칙 |
| 호출 | `AICoder.generate()` → `get_result()` | 백그라운드 스레드에서 호출, 메인 루프가 매 프레임 확인 |
| 후보 나누기 | `_split_ai_options()` | `### CODE 1`, `### CODE 2` 기준. 구분자가 없으면 같은 코드를 두 후보로 |
| 의도 문장 | `_extract_ai_intent()` | 각 후보의 `# 의도:` 줄 |
| 최종 선택 | `_handle_ai_choice()` | 1번, 2번, 더 입력하기, 코드 다시 보기 |

- `ai_coder.py`는 import될 때 **현재 폴더의** `.env`를 읽어 `ANTHROPIC_API_KEY`를 환경변수로 넣습니다.
- 키가 없거나 `anthropic` 패키지가 없으면 STUB 모드로 1초 뒤 더미 코드를 돌려줍니다.

## 8. 데모(`ssvep_demo.py`)와의 관계

**같게 맞춘 것** — 한쪽을 바꾸면 다른 쪽도 같이 바꿉니다.

| 항목 | 온라인 | 데모 |
|---|---|---|
| 준비 / 피드백 / 미리보기 시간 | `PREPARE_DURATION_SEC`, `INTER_SELECTION_REST_SEC`, `AI_REVIEW_SEC` | `PREPARE_SEC`, `FEEDBACK_SEC`, `AI_REVIEW_SEC` |
| 메뉴 구조 | `_MENU_TREE` | `_MENU_TREE` |
| AI 선택 문구 (`코드 다시 보기` 등) | `ai_choice_labels` | `ai_choice_labels` |
| 코드 생성 프롬프트 | `_refine_intent()` | `_refine()` |

**일부러 다르게 둔 것** — 시연 편의 기능이므로 온라인과 맞추지 않습니다.

| 데모 동작 | 이유 |
|---|---|
| 마우스 클릭으로 선택 | 장비 없이 설명·시연 |
| 백스페이스 키로 마지막 글자 삭제 | 시연 중 빠른 수정 |
| 파일·이벤트 로그를 저장하지 않음 | 실험 데이터가 아님 |
| 코드 선택 후 아무 키나 누르면 처음 화면으로 | 여러 번 반복 시연 |

## 9. 자주 바꾸는 값

| 바꾸고 싶은 것 | 위치 |
|---|---|
| 자극 주파수 | `ssvep_online.FREQS` (분류기 기본값은 `ssvep_fbcca.FREQS`) |
| 선택 확정 기준 | `ssvep_online.SSVEP_CONF_THRESHOLD`, `SSVEP_SCORE_RATIO_THRESHOLD`, `SSVEP_CONSEC_REQUIRED` |
| 분석 창·간격 | `SSVEP_WINDOW_SEC`, `SSVEP_SHIFT_SEC` |
| 제한 시간 | `SSVEP_TIMEOUT_SEC`, `TIMEOUT_REST_SEC` |
| 필터뱅크·고조파 | `ssvep_fbcca.FILTER_BANKS`, `N_HARMONICS`, `WEIGHTS` |
| EEG 포트 | `ssvep_online.DEFAULT_EEG_PORT` (실행 시 입력 가능), `eeg_collector.PORT` |
| Claude 모델 | `ai_coder.MODEL_NAME` |
