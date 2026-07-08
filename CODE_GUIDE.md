# SSVEP AI Coding Code Guide

이 문서는 프로젝트를 빠르게 이해하고 이어받기 위한 요약입니다. 전체 폴더를 무작정 읽기보다, 먼저 이 파일을 읽고 필요한 코드만 확인하는 것을 권장합니다.

## 1. 프로젝트 한 줄 요약

한백 1채널 EEG 보드에서 실시간 EEG를 수집하고, 4분면 SSVEP 자극을 FBCCA로 분류해 메뉴 선택을 확정한 뒤, 입력된 영어 명령을 Claude API로 보내 Python 코드 후보 2개를 생성하고 사용자가 최종 코드를 선택하는 온라인 BCI-AI 코딩 시스템입니다.

## 2. 현재 사용 파일

| 파일 | 역할 | 상태 |
|---|---|---|
| `ssvep_online.py` | 메인 온라인 실험. 자극, EEG 수집, FBCCA 분류, 메뉴 입력, Claude 연동, 저장 처리 | 핵심 실행 파일 |
| `ssvep_fbcca.py` | Standard CCA + FBCCA 분류기 | 학습 불필요 |
| `eeg_collector.py` | 한백 보드 시리얼 EEG 수집, CSV 저장, ring buffer 콜백 push | COM3 기본 |
| `ai_coder.py` | Claude API 비동기 클라이언트 | `.env`의 `ANTHROPIC_API_KEY` 사용 |
| `ssvep_demo.py` | 피실험자용 클릭 기반 메뉴/AI 흐름 데모 | 온라인 메뉴 구조와 맞춤 |

## 3. 실행 방법

EEG 수집기 단독 점검:

```bash
python eeg_collector.py
```

Claude API 단독 점검:

```bash
python ai_coder.py
```

온라인 실험:

```bash
python ssvep_online.py
```

EEG 보드 없이 UI 흐름 테스트:

```bash
python ssvep_online.py --demo
```

클릭 기반 피실험자 설명 데모:

```bash
python ssvep_demo.py
```

## 4. 온라인 실험 핵심 파라미터

| 항목 | 값 |
|---|---|
| EEG 보드 | 한백 1채널 EEG 보드 |
| 기본 포트 | `COM3` |
| 샘플링 | 222Hz |
| 자극 주파수 | 9.25 / 10 / 12 / 15Hz |
| 화면 기준 | 60 FPS |
| 분석 윈도우 | 3.8초 |
| 분석 간격 | 1초 |
| 선택 timeout | 30초 |
| timeout 후 휴식 | 3초 |
| 준비 화면 | 5초 |
| 선택 피드백 | 3초 |
| AI 코드 미리보기 | 30초 |

전극은 후두부 중앙 `Oz` 1개와 양쪽 귀 뒤 기준 전극 2개를 사용합니다. 자세한 부착 절차는 `SSVEP_PROTOCOL.md`를 참고합니다.

## 5. SSVEP 판정 조건

최종 선택은 세 조건을 모두 만족해야 확정됩니다.

| 조건 | 기준 | 의미 |
|---|---|---|
| softmax 정규화 점수 | 0.30 이상 | FBCCA raw score 4개를 softmax로 정규화한 상대 점수 |
| raw score 비율 | 1등 / 2등 >= 2.5x | 1등 후보가 2등보다 충분히 강한지 확인 |
| 연속 일치 | 4회 이상 | 같은 후보가 시간적으로 안정적으로 유지되는지 확인 |

화면과 로그의 softmax 값은 실제 정답 확률이 아니라 `softmax 정규화 점수`로 표현하는 것이 정확합니다.

## 6. 메뉴 구현 구조

| 항목 | 구현 위치 | 설명 |
|---|---|---|
| 메뉴 트리 | `ssvep_online.py::_MENU_TREE` | 전체 4분면 메뉴 구조 정의 |
| 메뉴 상태 | `ssvep_online.py::MenuState` | 현재 경로, 입력 문자열, 선택 결과 관리 |
| 데모 메뉴 | `ssvep_demo.py::_MENU_TREE`, `MenuState` | 온라인과 같은 메뉴 구조를 마우스 클릭으로 실행 |

상위 메뉴:

```text
명령문 / 의문문 / 직접입력 / 기능키
```

핵심 복귀 규칙:

| 선택 결과 | 복귀 위치 |
|---|---|
| 숫자, 괄호, 알파벳, `/`, `~` 입력 | `직접입력` 화면 (`self.path = [2]`) |
| 명령문/의문문 단어 입력 | 홈 화면 (`self.path = []`) |
| 스페이스 / 지우기 | 홈 화면 (`self.path = []`) |
| 실행 | AI 코드 생성 화면 |

자세한 피실험자용 메뉴 흐름은 `SSVEP_PROTOCOL.md`를 참고합니다.

## 7. AI 코드 생성 구현 구조

| 단계 | 구현 위치 | 역할 |
|---|---|---|
| 프롬프트 생성 | `ssvep_online.py::_refine_intent()` | 입력 문장을 Claude 요청문으로 변환 |
| API 호출 | `ai_coder.py::AICoder` | 백그라운드 스레드에서 Claude API 호출 |
| 후보 분리 | `ssvep_online.py::_split_ai_options()` | `### CODE 1`, `### CODE 2` 기준으로 코드 후보 분리 |
| 코드 저장 | `ssvep_online.py::_save_ai_code()` | `ai_001.py`, `ai_002.py` 형태로 저장 |
| 최종 선택 | `ssvep_online.py::_handle_ai_choice()` | 1번 코드, 2번 코드, 더 입력하기, 코드 다시 보기 처리 |

프롬프트 핵심 조건:

- `### CODE 1`, `### CODE 2` 형식 사용
- 두 후보의 `# 의도:` 문장은 서로 달라야 함
- 명시 요청이 없으면 GUI, 웹 서버, 파일 입출력 사용 금지

데모 차이:

- `ssvep_demo.py`는 같은 AI 흐름을 보여주지만 코드 파일과 이벤트 로그를 저장하지 않습니다.
- Backspace 삭제와 코드 선택 후 처음으로 돌아가는 동작은 데모 편의 기능입니다.

## 8. 저장 구조

온라인 실행 시 다음 위치에 실행 결과가 저장됩니다.

```text
recordings/sub{ID}/online/runXX/
```

| 파일 | 내용 |
|---|---|
| `*.csv` | raw EEG 데이터 |
| `*_events.csv` | SSVEP 선택, timeout, AI 요청/결과/선택 로그 |
| `ai_001.py`, `ai_002.py` | Claude가 생성한 코드 후보 |

이벤트 로그에는 FBCCA와 Standard CCA 결과가 함께 남습니다. 실시간 선택은 FBCCA만 사용하고, Standard CCA는 사후 비교용 로그입니다.

자세한 저장 구조와 실험 종료 체크는 `SSVEP_PROTOCOL.md`를 참고합니다.

## 9. 공개 저장소 관리 원칙

- `.env`는 API 키가 있으므로 업로드하지 않습니다.
- `recordings/`는 실험 데이터가 포함되므로 업로드하지 않습니다.
- 참여자 동의서 및 개인정보 관련 문서는 실제 실험에서는 별도 관리하고 공개 저장소에는 포함하지 않습니다.
