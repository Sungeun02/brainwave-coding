# SSVEP AI Coding System

SSVEP 기반 BCI 입력과 생성형 AI를 결합한 Python 코드 생성 실험 시스템입니다. 사용자는 4분면 SSVEP 자극을 응시해 메뉴를 선택하고, 짧은 영어 명령을 구성한 뒤 Claude API를 통해 Python 코드 후보 2개를 생성하고 선택합니다.

## 주요 기능

- 한백 1채널 EEG 보드에서 실시간 EEG 수집
- 9.25 / 10 / 12 / 15 Hz 4분면 SSVEP 자극
- FBCCA 기반 온라인 주파수 분류
- 계층형 메뉴를 통한 명령어, 문자, 숫자, 기호 입력
- Claude API 기반 Python 코드 후보 2개 생성
- SSVEP 선택을 통한 최종 코드 선택
- raw EEG, 이벤트 로그, AI 생성 코드 저장
- 마우스 클릭 기반 피실험자용 데모 제공

## 파일 구성

| 파일 | 역할 |
|---|---|
| `ssvep_online.py` | 메인 온라인 실험 실행 파일 |
| `ssvep_demo.py` | EEG 없이 마우스 클릭으로 메뉴와 AI 흐름을 체험하는 데모 |
| `ssvep_fbcca.py` | Standard CCA 및 FBCCA 분류기 |
| `eeg_collector.py` | 한백 EEG 보드 시리얼 수집 및 CSV 저장 |
| `ai_coder.py` | Claude API 비동기 코드 생성 클라이언트 |

## 설치

```bash
pip install -r requirements.txt
```

## 환경 변수

Claude API를 사용하려면 `.env` 파일을 만들고 다음 값을 설정합니다.

```env
ANTHROPIC_API_KEY=your_anthropic_api_key_here
```

`.env` 파일은 API 키를 포함하므로 저장소에 업로드하지 않습니다.

## 실행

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

EEG 보드 없이 UI 흐름만 테스트:

```bash
python ssvep_online.py --demo
```

피실험자용 클릭 데모:

```bash
python ssvep_demo.py
```

## 저장 구조

온라인 실행 1회마다 `recordings/sub{ID}/online/runXX/` 폴더가 생성됩니다.

```text
recordings/
└── sub01/
    └── online/
        └── run01/
            ├── sub01_run01_YYYYMMDD_HHMM.csv
            ├── sub01_run01_YYYYMMDD_HHMM_events.csv
            ├── ai_001.py
            └── ai_002.py
```

`recordings/`에는 실험 데이터가 저장되므로 공개 저장소에는 포함하지 않습니다.

## 문서

- `CODE_GUIDE.md`: 코드 구조와 실행 흐름 요약
- `SSVEP_PROTOCOL.md`: 실험 운영 프로토콜
- `PROJECT_OVERVIEW.md`: 프로젝트 배경, 목적, 기술 설명
