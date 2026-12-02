# AI 코딩 도구 규칙 (뇌파 코딩 · brainwave-coding)

Claude Code·Codex 같은 AI 도구가 이 저장소에서 작업할 때 지킬 규칙. Git 규칙·명령어는 `docs/GIT_WORKFLOW.md`.

## 1. 작업 전
1. 현재 브랜치와 상태 확인
   ```bash
   git branch --show-current
   git status
   git diff
   git diff --cached
   ```
2. `main`이면 작업 브랜치부터 (`<종류>/<설명>`), 아주 작은 수정은 사용자에게 물어보고 `main`에서
3. 고칠 파일과 그 파일을 부르는 쪽 먼저 읽기 (호출 관계는 `docs/CODE_GUIDE.md`)
4. 요청 범위 밖 수정·대규모 정리 금지
5. 기존 구조·이름·말투 따르기
6. 사용자가 "설명부터"라고 하면 설명 후 확인받고 코드 수정

## 2. 비밀·큰 파일
- `.env`(Claude API 키)는 **열지도, 출력하지도, stage하지도 않기**
- 키·토큰·계정 비밀번호도 같은 취급
- 실험 데이터(`recordings/`, `eeg_data_*.csv`), 참여자 동의서·개인정보, 보고서(`*.hwp`, `*.pdf`) 커밋 금지 (`.gitignore`)
- 비밀 파일이 diff·stage 목록에 보이면 작업을 멈추고 사용자에게 알리기

## 3. Git
- 커밋·푸시·PR·병합은 사용자가 요청할 때만
- 관련 파일만 stage (`git add .`·`-A` 금지), 커밋 메시지는 실제 diff 기준 (`<종류>: <내용>`)
- AI 도구 서명 줄(`Generated with …`, `Co-Authored-By: Claude …` 등)은 붙이지 않기
- `--force`, `reset --hard` 금지

## 4. 확인
| 영역 | 명령 |
| --- | --- |
| 코드 문법 | `python -m py_compile ssvep_online.py ssvep_demo.py ssvep_fbcca.py eeg_collector.py ai_coder.py` |
| 메뉴·AI 흐름 (장비 없이) | `python ssvep_demo.py`, `python ssvep_online.py --demo` |
| Claude API | `python ai_coder.py` → `결과: ok` (키가 없으면 STUB 모드로 더미 코드) |
| EEG 장비 | `python eeg_collector.py` (장비를 연결했을 때만) |

- 실행 못 한 확인은 이유와 함께 보고, 실패를 숨기거나 "확인됨"으로 쓰지 않기
- EEG 장비·실제 API 호출이 필요한 확인은 사용자에게 결과를 물어서 기록
- `ssvep_demo.py`와 `ssvep_online.py`의 차이(마우스 클릭, 백스페이스 삭제, 로그 미저장, 선택 후 처음 화면 복귀)는 시연 편의를 위한 **의도된 차이**라 맞추지 않기

## 5. README
- 기능·실행 방법·폴더 구조가 바뀌면 `README.md`의 해당 절도 같이 고치기를 제안
- 문서 역할: `README.md`(무엇·설치·실행), `docs/PROJECT_OVERVIEW.md`(왜), `docs/SSVEP_PROTOCOL.md`(실험 절차), `docs/CODE_GUIDE.md`(코드 흐름) — 같은 내용을 여러 문서에 반복하지 말고 링크
- README에 비밀값·개인 정보(이메일, 비밀번호, 내부 주소) 넣지 않기

## 6. 보고
- 한국어, 결과 먼저
