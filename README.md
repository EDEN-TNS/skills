# skills

공통으로 재사용하기 위한 Cursor Agent Skill 모음 저장소입니다.

## 목적

- 팀/개인 환경에서 자주 쓰는 스킬을 한곳에서 관리
- 스킬 버전 및 출처를 `skills-lock.json`으로 추적
- 프로젝트별로 반복되는 가이드 작성 비용 최소화

## 포함된 스킬

현재 `.agents/skills` 기준으로 다음 스킬을 포함합니다.

- `commit`: 커밋 메시지 작성 규칙/가이드
- `nestjs-best-practices`: NestJS 아키텍처/보안/성능/테스트 모범 사례
- `shadcn`: shadcn/ui 컴포넌트 추가/구성/스타일링 가이드
- `test-driven-development`: 기능/버그 수정 시 TDD 흐름 가이드
- `typescript-advanced-types`: 고급 타입 설계(제네릭, 조건부 타입 등) 가이드

## 디렉토리 구조

```text
.
├── .agents/
│   └── skills/
│       ├── commit/
│       ├── nestjs-best-practices/
│       ├── shadcn/
│       ├── test-driven-development/
│       └── typescript-advanced-types/
└── skills-lock.json
```

## 스킬 관리

- 스킬 메타 정보는 `skills-lock.json`에서 확인할 수 있습니다.
- 스킬별 상세 설명/규칙은 각 폴더의 `SKILL.md`를 참고하세요.
- 일부 스킬은 추가 문서(`rules`, `README.md`, `mcp.md` 등)를 함께 포함합니다.
- 일반적으로 스킬은 vercel skill에서 다운로드 https://skills.sh

## 사용 방법

1. 사용할 프로젝트 루트 에서 `.cursor/rules` 경로에 `setup-skills.mdc` 파일 생성후 아래 내용 입력

````
---
name: skills-setup
description: Clones or updates the EDEN-TNS/skills GitHub repository into the Cursor skills folder. Use when installing or updating Cursor skills from EDEN-TNS/skills.
---

# Pull skills

## What it does

It clones `https://github.com/EDEN-TNS/skills` into the Cursor skills folder (`.cursor/skills/`). If the destination is already a git repo, it updates it with `git pull --ff-only`.

## Install steps

1. From the workspace root, run:

```bash
mkdir -p ".cursor/skills"

REPO_URL="https://github.com/EDEN-TNS/skills.git"
DEST_DIR=".cursor/skills"

if [ -d "$DEST_DIR/.git" ]; then
  git -C "$DEST_DIR" pull --ff-only
else
  if [ -e "$DEST_DIR" ]; then
    echo "DEST_DIR already exists but is not a git repo: $DEST_DIR"
    echo "Please move/remove it and run again."
    exit 1
  fi

  git clone --depth 1 --single-branch "$REPO_URL" "$DEST_DIR"
fi
```

## Notes

- This does not overwrite this installer skill, because the repo is cloned into `.cursor/skills/`.
- If Cursor does not auto-discover the imported skills due to directory depth, adjust `DEST_DIR` to match how you want skills to be laid out.

````

2. cursor agent 에서 스킬 셋업 요청

## 업데이트 원칙 (권장)

- 스킬 추가 시: `.agents/skills/<skill-name>/SKILL.md` 생성
- 외부 소스 동기화 시: `skills-lock.json` 해시 업데이트
- 팀 공통 규칙 변경 시: README와 스킬 문서를 같이 갱신
