<div align="center">

# 뇌파 코딩 (Brainwave Coding)

**키보드·마우스 대신 화면을 바라보는 것만으로 영어 명령을 입력하고, AI가 만든 Python 코드를 고르는 뇌파(EEG) 코딩 실험 시스템**

2026년 1학기 · 강남대학교 인공지능융합공학부 캡스톤디자인(AI) I

<img src="docs/images/demo_home.png" width="720" alt="뇌파 코딩 메뉴 화면">

</div>

## 목차
- [소개](#소개)
- [주요 기능](#주요-기능)
- [화면](#화면)
- [구조](#구조)
- [기술 스택](#기술-스택)
- [시작하기](#시작하기)
- [폴더 구조](#폴더-구조)
- [결과](#결과)
- [문서](#문서)
- [만든 사람](#만든-사람)

## 소개
- **배경**: 키보드와 마우스를 쓰기 어려운 사람은 개발 환경에 접근하기 어렵고, 뇌파 입력은 한 글자씩 고르기엔 느립니다.
- **해결**: 서로 다른 주파수로 깜빡이는 화면 4칸 중 하나를 바라보면 그 칸이 선택됩니다(SSVEP). 이렇게 짧은 영어 명령을 만들면 Claude API가 Python 코드 후보 2개를 만들고, 다시 바라보는 것으로 하나를 고릅니다.
- **특징**: 뇌파로 코드를 전부 입력하지 않고 최소한의 의도만 입력한 뒤 AI가 보완합니다. 후두부 1채널 EEG만 쓰고, 사용자별 학습 없이 바로 사용합니다.

## 주요 기능
| 기능 | 설명 |
| --- | --- |
| 4분면 SSVEP 자극 | 9.25 / 10 / 12 / 15Hz로 깜빡이는 4칸 메뉴 |
| 실시간 분류 | 1초마다 최근 3.8초 뇌파를 FBCCA로 분류, 세 가지 기준을 모두 넘어야 선택 확정 |
| 계층형 입력 메뉴 | 명령문(`Make`, `Print` …), 의문문(`How to` …), 숫자·알파벳·기호, 스페이스·지우기·실행 |
| AI 코드 후보 2개 | 짧은 입력을 서로 다르게 해석한 Python 코드 2개를 생성, 응시로 선택 |
| 실험 기록 | raw EEG, 선택·AI 이벤트 로그, 생성 코드를 실행마다 저장 |
| 클릭 데모 | 장비 없이 마우스로 같은 메뉴와 AI 흐름을 체험 |

## 화면
| 홈 메뉴 | 알파벳 입력 | AI 코드 선택 |
| :---: | :---: | :---: |
| <img src="docs/images/demo_home.png" width="260"> | <img src="docs/images/demo_alphabet.png" width="260"> | <img src="docs/images/demo_ai_choice.png" width="260"> |

클릭 데모(`ssvep_demo.py`) 화면입니다. 실제 실험에서는 같은 4칸이 각자의 주파수로 깜빡입니다.

## 구조
<img src="docs/images/pipeline.png" width="100%" alt="뇌파 측정, 화면 응시, 주파수 분류, 뇌파 코딩, 코드 생성·선택 5단계 흐름">

`eeg_collector.py` → `ssvep_fbcca.py` → `ssvep_online.py` → `ai_coder.py` 순서로 이어지며, 자세한 코드 흐름은 [docs/CODE_GUIDE.md](docs/CODE_GUIDE.md)에 있습니다.

## 기술 스택
| 분야 | 사용 |
| --- | --- |
| 언어 | Python |
| 화면 | pygame |
| 신호 처리·분류 | NumPy, SciPy, FBCCA·CCA 직접 구현 |
| EEG 수집 | pyserial, 한백전자 1채널 EEG 보드 |
| AI | Anthropic Claude API (`anthropic`) |

## 시작하기

### 필요한 것
- Windows (화면 글꼴로 맑은 고딕을 씀)
- Python 3.10 이상
- (선택) Claude API 키: [Anthropic Console](https://console.anthropic.com/)에서 발급. 없으면 더미 코드로 흐름만 확인
- (온라인 실험만) 한백전자 1채널 EEG 보드

### 설치
```bash
git clone https://github.com/Sungeun02/brainwave-coding.git
cd brainwave-coding
pip install -r requirements.txt
```

### 설정 (선택)
`.env.example`을 복사해 `.env`를 만들고 API 키를 넣습니다. `.env`는 GitHub에 올라가지 않습니다.
```bash
cp .env.example .env
```

### 실행 1 — 장비 없이 데모부터
```bash
python ssvep_demo.py
```
- 4칸 중 하나를 마우스로 클릭해 명령을 입력하고, `기능키 → 실행`으로 AI 코드 후보를 받아 봅니다.
- `Backspace`는 마지막 글자 삭제, `Esc`는 종료입니다.
- API 키가 없으면 STUB 모드로 1초 뒤 더미 코드가 나옵니다.

### 실행 2 — EEG 장비가 있을 때
```bash
python eeg_collector.py     # 장비 연결·수신 점검
python ai_coder.py          # Claude API 점검
python ssvep_online.py      # 온라인 실험 (실험자 ID, 포트 입력)
```
- 실험 순서, 전극 부착, 저장 데이터 확인은 [docs/SSVEP_PROTOCOL.md](docs/SSVEP_PROTOCOL.md)를 따릅니다.
- 장비 없이 실제 깜빡임 화면만 보려면 `python ssvep_online.py --demo` (무작위 값이 들어가므로 선택 확정은 보장되지 않음)
- 깜빡이는 자극이 나오므로 빛에 민감하거나 광과민성 발작 이력이 있으면 실행하지 마세요.

## 폴더 구조
```text
brainwave-coding/
├── ssvep_online.py      # 온라인 실험 프로그램
├── ssvep_demo.py        # 마우스 클릭 데모
├── eeg_collector.py     # EEG 수집, 장비 점검
├── ssvep_fbcca.py       # FBCCA·CCA 분류기
├── ai_coder.py          # Claude API 클라이언트
├── requirements.txt
├── .env.example         # API 키 자리표시자
└── docs/                # 설명 문서, 작업 규칙, README 이미지
```

실험 데이터(`recordings/`)는 실행하면 생기지만 GitHub에는 올리지 않습니다.

## 결과
참여자 13명(연구자 3명, 피실험자 10명)의 온라인 실험 로그 기준입니다. 실제 선택은 FBCCA로 했고, CCA 값은 같은 EEG 구간을 Standard CCA로 계산해 함께 남긴 비교 로그에서 구했습니다.

| 지표 | FBCCA | CCA |
| --- | --- | --- |
| 평균 raw 점수 비율 (1등 / 2등) | 2.217 | 1.576 |
| 같은 기준(conf ≥ 0.30, 비율 ≥ 2.5) 통과율 | 7.84% | 4.48% |
| 시도 대비 선택 확정 성공률 | 53.7% | 23.5% |
| 확정된 시도의 평균 결정 시간 | 13.04초 | 12.16초 |
| 분면 1개 결정까지 평균 시간 (실패 포함) | 38.3초 | 106.8초 |
| ITR (Wolpaw) | 3.32 bits/min | 0.46 bits/min |

- 통과율은 1초마다 분석한 EEG 구간 하나하나 기준이고, 성공률은 선택 시도(최대 30초) 기준입니다.
- 사람마다 반응 차이가 컸습니다. 신호가 안정적인 참여자도 있었지만, 반응이 약해 목표 문장을 끝내지 못한 참여자도 있었습니다.
- AI 코드 생성(후보 2개 생성과 선택)은 실험 중 안정적으로 실행됐습니다. 한계와 개선 방향은 [docs/PROJECT_OVERVIEW.md](docs/PROJECT_OVERVIEW.md#7-한계와-개선-방향)에 있습니다.

## 문서
| 문서 | 내용 |
| --- | --- |
| [docs/PROJECT_OVERVIEW.md](docs/PROJECT_OVERVIEW.md) | 왜 만들었는지: 배경, 목적, 기대 효과, 한계 |
| [docs/SSVEP_PROTOCOL.md](docs/SSVEP_PROTOCOL.md) | 실험자용 절차: 장비 점검, 전극 부착, 진행, 데이터 확인 |
| [docs/CODE_GUIDE.md](docs/CODE_GUIDE.md) | 코드를 고칠 사람용: 호출 관계, 화면 상태, 분류·AI·저장 흐름 |
| [docs/GIT_WORKFLOW.md](docs/GIT_WORKFLOW.md) | 브랜치·커밋·PR 규칙 |

## 만든 사람
2026년 1학기 캡스톤디자인(AI) I 유성우팀
- 윤지우, 유지원, 이성은
