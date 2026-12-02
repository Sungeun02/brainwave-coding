# 뇌파 코딩 (brainwave-coding)

1채널 EEG로 SSVEP 메뉴를 선택해 영어 명령을 만들고, Claude API가 생성한 Python 코드 후보 2개 중 하나를 고르는 실험 시스템. 공통 규칙은 아래 파일 하나에서만 관리 (Codex 등 다른 도구와 공유).

@AGENTS.md

## Claude Code 전용
- 브랜치·커밋·푸시·PR 작업: `git-workflow` 스킬 (`.claude/skills/git-workflow/`)
- Git 규칙·명령어 `docs/GIT_WORKFLOW.md`, README 작성법 `docs/README_작성법.md`
- 코드 구조는 `docs/CODE_GUIDE.md`부터 읽기
- 개인 설정은 `CLAUDE.local.md`(올라가지 않음)에
