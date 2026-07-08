# SSVEP 기반 AI 코딩 프로젝트 개요

> 연구명: 뇌파코딩 - 뇌파를 이용한 단어 선택을 통하여 AI 코딩을 진행한다.  
> 목적: SSVEP 기반 BCI 입력으로 영어 명령을 구성하고, AI가 이를 Python 코드 후보로 변환하는 온라인 시스템을 구현 및 평가한다.  
> 현재 구현: 한백 보드 1채널 EEG + FBCCA 온라인 분류 + Claude API 코드 생성

## 1. 프로젝트 한 줄 요약

본 실험은 피실험자가 화면의 4분면 SSVEP 자극을 응시하여 메뉴를 선택하고, 선택된 문자와 명령 조각을 조합해 영어 코딩 명령을 만든 뒤, Claude API가 Python 코드 후보 2개를 생성하도록 하는 BCI 기반 AI 코딩 시스템입니다. EEG는 후두부 중앙 `Oz` 위치의 1채널 측정 전극과 양쪽 귀 뒤 기준 전극을 사용해 수집합니다.

## 2. 프로젝트 배경

기존의 뇌파 기반 서비스와 보조 입력 기술은 의사소통, 단순 제어, 재활 보조 등 다양한 영역에서 활용되어 왔습니다. 그러나 소프트웨어 개발처럼 복잡한 생산성 작업을 직접 지원하는 뇌파 기반 시스템은 아직 제한적입니다.

특히 키보드와 마우스 사용이 어려운 사용자는 개발 환경에 접근하는 과정에서 높은 장벽을 겪을 수 있습니다. 본 프로젝트는 SSVEP 기반 EEG 입력과 생성형 AI를 결합하여, 느린 뇌파 입력을 AI가 보완하는 코딩 인터페이스를 실험적으로 구현하는 것을 목표로 합니다.

## 3. 연구 목적

| 목표 | 설명 |
|---|---|
| BCI 입력 가능성 확인 | 손이나 키보드를 사용하지 않고 시각 자극 응시만으로 코딩 명령을 입력할 수 있는지 확인 |
| SSVEP 온라인 분류 검증 | Training 없이 FBCCA만으로 실시간 메뉴 선택이 가능한지 확인 |
| AI 코딩 연계 검증 | 불완전하거나 짧은 영어 입력을 AI가 보정해 실행 가능한 Python 코드로 만들 수 있는지 확인 |
| 로그 기반 사후 분석 | raw EEG, FBCCA 로그, Standard CCA 비교 로그, AI 선택 로그를 남겨 사후 분석 가능 |
| 접근 가능한 코딩 환경 탐색 | 신체 제약과 관계없이 사용자가 개발 의도를 표현하고 AI와 협업해 코드를 완성할 수 있는 구조 실험 |

이 연구의 핵심은 EEG 신호만으로 완벽한 코드를 직접 타이핑하는 것이 아니라, EEG로 최소한의 의도를 입력하고 AI가 그 입력을 보완하여 코드를 생성하는 협업 구조를 검증하는 것입니다.

## 4. 전체 시스템 흐름

```text
한백 EEG 보드 (COM3, 222Hz, A0 1채널)
  ↓
EEGCollector
  ↓
RingBuffer 10초
  ↓
1초마다 3.8초 윈도우 추출
  ↓
bandpass 1~40Hz + notch 60Hz
  ↓
FBCCA 분류
  ↓
softmax + raw score 비율 + 연속 일치 검증
  ↓
메뉴 선택
  ↓
영어 명령 입력
  ↓
Claude API
  ↓
Python 코드 후보 2개 생성
  ↓
SSVEP로 1번/2번 코드 선택
```

## 5. 왜 SSVEP를 사용하는가

SSVEP는 일정한 주파수로 깜빡이는 시각 자극을 응시할 때 EEG에 해당 주파수 성분과 고조파 성분이 나타나는 현상입니다. 사용자는 원하는 선택지가 있는 분면을 바라보기만 하면 되므로 별도의 손동작 없이 입력 선택이 가능합니다.

SSVEP 기반 BCI는 메뉴형 UI에 적합하고, 학습 부담이 비교적 적으며, 주파수 참조 신호와 EEG의 상관을 이용해 온라인 분류가 가능합니다.

## 6. CCA와 FBCCA

CCA는 EEG 신호와 각 후보 주파수의 사인/코사인 참조 신호 사이의 상관관계를 계산해 어느 자극 주파수를 보고 있는지 추정하는 방법입니다.

FBCCA는 Filter Bank Canonical Correlation Analysis의 약자로, 여러 필터뱅크를 통해 EEG를 여러 주파수 대역으로 나누고 각 대역의 CCA 결과를 가중 결합합니다. SSVEP는 기본 주파수뿐 아니라 고조파 성분도 포함할 수 있으므로, 여러 대역 정보를 함께 쓰면 분류 안정성이 좋아질 수 있습니다.

본 실험에서는 실시간 선택은 FBCCA로 수행하고, Standard CCA는 사후 비교 로그로만 남깁니다.

## 7. 전처리와 판정 기준

EEG는 실시간으로 ring buffer에 누적되고, 1초마다 최근 3.8초 구간을 분석합니다.

| 처리 | 내용 |
|---|---|
| bandpass | 1~40Hz |
| notch | 60Hz |
| 분석 윈도우 | 3.8초 |
| 분석 간격 | 1초 |

최종 선택은 softmax 1등만 보고 확정하지 않습니다.

| 조건 | 기준 | 이유 |
|---|---|---|
| softmax 정규화 점수 | 30% 이상 | 4분면 상대값이 최소한의 우세를 가져야 함 |
| raw score 비율 | 1등 / 2등 >= 2.5x | softmax가 30%대에 압축되는 문제 보완 |
| 연속 일치 | 같은 후보 4회 이상 | 순간 잡음으로 인한 오선택 방지 |

## 8. 메뉴 설계

메뉴는 다음 네 가지 역할로 구성됩니다.

```text
명령문        의문문

직접입력      기능키
```

| 메뉴 | 목적 |
|---|---|
| 명령문 | `Make`, `Print`, `Search`처럼 자주 쓰는 시작어 입력 |
| 의문문 | `How to`, `What is`, `Why`처럼 질문형 입력 확장 |
| 직접입력 | 숫자, 괄호, 알파벳, `/`, `~` 입력 |
| 기능키 | 스페이스, 지우기, 실행 |

숫자, 괄호, 알파벳, `/`, `~`를 입력하면 반복 입력 피로를 줄이기 위해 홈이 아니라 직접입력 화면으로 돌아갑니다.

## 9. AI 코드 생성 설계

피실험자는 SSVEP로 한 글자씩 입력하기 때문에 입력 문장이 짧고 불완전할 수 있습니다. AI는 이 짧은 입력을 Python 코딩 명령으로 보정하고, 실행 가능한 코드 후보 2개를 만듭니다.

| 후보 | 의도 |
|---|---|
| 1번 코드 | 가장 짧고 직접적인 기본 해석 |
| 2번 코드 | 입력을 다르게 해석할 수 있는 합리적 대안 |

AI가 코드를 생성하면 먼저 30초 동안 코드 후보 2개를 보여줍니다. 이후 SSVEP 선택 화면으로 넘어갑니다.

```text
1번 코드        2번 코드

더 입력하기     코드 다시 보기
```

## 10. 데이터 저장과 분석 가능성

온라인 실행 1회는 `runXX` 폴더 하나로 저장됩니다.

```text
recordings/sub01/online/run01/
├── sub01_run01_YYYYMMDD_HHMM.csv
├── sub01_run01_YYYYMMDD_HHMM_events.csv
├── ai_001.py
└── ai_002.py
```

| 데이터 | 분석 목적 |
|---|---|
| raw EEG CSV | 신호 품질, 주파수 반응, 후처리 분석 |
| events CSV | 선택 흐름, timeout, 신뢰도, ratio, AI 결과 추적 |
| FBCCA 로그 | 실제 선택 기준 분석 |
| Standard CCA 로그 | 비교 기준 분석 |
| AI 코드 파일 | 생성 결과 품질 분석 |
| AI 선택 로그 | 사용자가 어떤 코드 후보를 선택했는지 확인 |

## 11. 기대 효과 및 활용 가능성

기대 효과:

- 키보드와 마우스 사용이 어려운 사용자의 소프트웨어 접근성 향상
- EEG 입력의 낮은 속도를 생성형 AI가 보완하는 협업 구조 제시
- 비침습 EEG 기반 입력 방식으로 심리적 부담과 도입 장벽 완화
- SSVEP 기반 메뉴 선택과 AI 코드 생성의 결합 가능성 검증
- raw EEG, 이벤트 로그, AI 선택 로그를 통한 사후 분석 기반 확보

활용 가능성:

- 신체 활동이 제한된 사용자를 위한 보조공학 입력 도구
- EEG 기반 멀티모달 인터페이스 연구
- AI 코딩 도구의 새로운 입력 방식 실험
- 피실험자별 뇌파 반응 차이를 반영하는 개인 맞춤 기준 설정으로 확장
- 실험 중 신호 상태에 따라 판정 기준을 조정하는 방식으로 확장

## 12. 현재 설계의 장점과 한계

장점:

- Training 불필요
- 1초 간격 온라인 분석
- 명령문, 직접입력, 기능키를 포함한 계층형 메뉴
- 짧은 입력을 AI가 보완
- FBCCA와 Standard CCA 비교 로그 저장
- raw EEG, 이벤트, AI 코드 저장

한계:

- 1채널 EEG라 공간 정보가 제한적임
- 긴 입력 과정에서 피로도 영향이 커질 수 있음
- 특정 주파수나 분면에서 반응이 약할 수 있음
- 짧은 영어 입력을 AI가 다르게 해석할 가능성이 있음

## 13. 참고 문헌

1. Xiaogang Chen, Yijun Wang, Shangkai Gao, Tzyy-Ping Jung, Xiaorong Gao, "Filter bank canonical correlation analysis for implementing a high-speed SSVEP-based brain-computer interface," Journal of Neural Engineering, 2015. DOI: https://doi.org/10.1088/1741-2560/12/4/046008
2. Zhonglin Lin, Changshui Zhang, Wei Wu, Xiaorong Gao, "Frequency recognition based on canonical correlation analysis for SSVEP-based BCIs," IEEE Transactions on Biomedical Engineering, 2007.
3. Masaki Nakanishi, Yijun Wang, Yu-Te Wang, Tzyy-Ping Jung, "A Comparison Study of Canonical Correlation Analysis Based Methods for Detecting Steady-State Visual Evoked Potentials," PLOS ONE, 2015.
