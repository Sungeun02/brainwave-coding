# 프로젝트 개요

> 연구명: 뇌파코딩 - 뇌파를 이용한 단어 선택을 통하여 AI 코딩을 진행한다.

이 문서는 **왜 이 프로젝트를 했는지**를 설명합니다. 설치·실행은 [README](../README.md), 실험 절차는 [SSVEP_PROTOCOL.md](SSVEP_PROTOCOL.md), 코드 구조는 [CODE_GUIDE.md](CODE_GUIDE.md)를 보세요.

## 1. 한 줄 요약

화면의 깜빡이는 4분면 자극을 바라보는 것만으로 메뉴를 골라 짧은 영어 명령을 만들고, 생성형 AI가 그 명령을 Python 코드 후보 2개로 바꿔 주면 다시 응시로 하나를 고르는 **뇌파 입력 + AI 협업 코딩** 실험 시스템입니다.

## 2. 배경

- 키보드와 마우스 사용이 어려운 사람은 소프트웨어 개발 환경에 접근하기부터 어렵습니다.
- 뇌파 기반 보조 입력 기술은 의사소통, 단순 기기 제어, 재활 보조 등에서 주로 쓰여 왔고, 코딩처럼 복잡한 생산성 작업을 직접 지원하는 시도는 많지 않습니다.
- 뇌파 입력은 느립니다. 한 글자씩 골라 코드 전체를 직접 입력하는 방식으로는 실용적인 코딩이 어렵습니다.

## 3. 목적

핵심은 **뇌파로 코드를 직접 타이핑하는 것이 아니라, 뇌파로 최소한의 의도만 입력하고 AI가 나머지를 보완하는 구조**가 동작하는지 확인하는 것입니다.

| 목적 | 내용 |
|---|---|
| 손을 쓰지 않는 입력 | 시각 자극 응시만으로 코딩 명령을 입력할 수 있는지 확인 |
| 학습 없는 실시간 선택 | 사용자별 학습(Training) 없이 바로 메뉴를 선택할 수 있는지 확인 |
| AI 보완 | 짧고 불완전한 영어 입력을 AI가 실행 가능한 Python 코드로 바꿀 수 있는지 확인 |
| 사후 분석 | 실험 중 신호·선택·AI 결과를 기록해 나중에 분석할 수 있게 하기 |

## 4. 접근 방식

| 선택 | 이유 |
|---|---|
| SSVEP | 일정한 주파수로 깜빡이는 자극을 보면 뇌파에 같은 주파수 성분이 나타납니다. 원하는 칸을 바라보기만 하면 되므로 4칸 메뉴형 화면에 잘 맞고, 사용자 학습 부담이 적습니다. |
| 1채널 EEG | 후두부 중앙(Oz) 1채널만 측정하고 양쪽 귀 뒤에 기준 전극을 붙여, 장비 착용 부담을 줄였습니다. |
| 계층형 메뉴 | 자주 쓰는 시작어(`Make`, `Print`, `How to` …)는 한 번에, 나머지는 숫자·알파벳을 골라 입력합니다. |
| 코드 후보 2개 | 짧은 입력은 여러 뜻으로 읽힐 수 있어서, AI가 서로 다른 해석 2개를 보여 주고 사용자가 고릅니다. |

구체적인 분류 방법과 판정 기준은 [CODE_GUIDE.md](CODE_GUIDE.md)에 있습니다.

## 5. 기대 효과

아래는 이 시스템이 목표로 하는 효과이며, 검증된 결과가 아닙니다.

- 키보드·마우스 사용이 어려운 사람이 개발 도구에 접근하는 새로운 입력 경로가 될 수 있습니다.
- 느린 뇌파 입력을 생성형 AI가 보완하는 협업 구조의 가능성을 살펴볼 수 있습니다.
- 비침습 1채널 EEG만 쓰므로 장비 착용과 도입 부담이 비교적 적을 것으로 기대합니다.
- 실험 기록(뇌파, 선택 과정, AI 결과)을 남겨 이후 개선 연구의 바탕으로 쓸 수 있습니다.

## 6. 활용 가능성

- 신체 활동이 제한된 사용자를 위한 보조공학 입력 도구
- 뇌파와 다른 입력을 함께 쓰는 멀티모달 인터페이스 연구
- AI 코딩 도구의 새로운 입력 방식 실험
- 사용자별 뇌파 반응 차이에 맞춘 개인 맞춤 기준 설정으로 확장

## 7. 한계와 개선 방향

참여자 13명의 온라인 실험(결과 수치는 [README](../README.md#결과))에서 확인한 한계입니다.

| 한계 | 근거 |
|---|---|
| 짧은 문장만 현실적 | 피로가 쌓이고 실험 시간이 길어져서 대부분 짧은 문장만 입력할 수 있었습니다. |
| 신뢰도 기준에 자주 못 미침 | 선택 시간 초과의 55~81%가 conf(softmax 정규화 점수) 미달 때문이었고, conf는 대부분 0.28~0.29에 몰려 있었습니다 (기준 0.30). |
| 사람마다 반응 차이 | 신호가 안정적인 참여자도 있었지만, 반응 자체가 약해 목표 문장을 끝내지 못한 참여자도 있었습니다. 15Hz 반응이 약한 경우도 있었습니다. |
| 1채널 EEG | 공간 정보가 적어 잡음과 개인차에 약합니다. |
| AI 해석 차이 | 짧은 영어 입력을 AI가 사용자 의도와 다르게 해석할 수 있습니다. |

개선 방향:

| 방향 | 기대와 대가 |
|---|---|
| conf 기준 낮추기 | 확정이 빨라질 수 있지만 잘못 선택될 가능성이 올라갑니다. |
| 분석 창 3.8초 → 5초 | FBCCA 점수가 안정되어 conf가 오를 수 있지만 반응이 느려집니다. |
| 전극 수 늘리기 | 신호를 더 정밀하게 모아 인식 정확도를 높일 수 있습니다. |
| 개인별 기준 | 참여자마다 다른 반응에 맞춰 임계값을 조정합니다. |

## 8. 참고 문헌

1. Xiaogang Chen, Yijun Wang, Shangkai Gao, Tzyy-Ping Jung, Xiaorong Gao, "Filter bank canonical correlation analysis for implementing a high-speed SSVEP-based brain-computer interface," Journal of Neural Engineering, 2015. DOI: https://doi.org/10.1088/1741-2560/12/4/046008
2. Zhonglin Lin, Changshui Zhang, Wei Wu, Xiaorong Gao, "Frequency recognition based on canonical correlation analysis for SSVEP-based BCIs," IEEE Transactions on Biomedical Engineering, 2007.
3. Masaki Nakanishi, Yijun Wang, Yu-Te Wang, Tzyy-Ping Jung, "A Comparison Study of Canonical Correlation Analysis Based Methods for Detecting Steady-State Visual Evoked Potentials," PLOS ONE, Vol. 10, No. 10, e0140703, 2015. (자극 주파수 설정 참고)
4. American Electroencephalographic Society, "American Electroencephalographic Society Guidelines for Standard Electrode Position Nomenclature," Journal of Clinical Neurophysiology, Vol. 8, No. 2, pp. 200–202, 1991. (전극 부착 위치 참고)
