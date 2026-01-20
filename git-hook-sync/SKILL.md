---
name: git-hook-sync
description: Git post-commit hook으로 특정 파일을 다른 저장소로 자동 동기화. 파일 동기화 hook 설정 요청 시 사용.
---

# Git Hook Sync

Git commit 시 특정 파일을 다른 저장소로 자동 동기화하는 post-commit hook을 설정합니다.

## 사용 시점

- 특정 파일을 다른 저장소로 자동 동기화하고 싶을 때
- DevLog.md, README.md 등을 백업 저장소에 미러링할 때
- 프로젝트 문서를 중앙 문서 저장소에 자동 복사할 때

## 필요 정보

사용자에게 다음 정보를 확인하세요:

1. **원본 저장소 경로**: Git hook을 설치할 저장소 (예: `/path/to/project`)
2. **동기화할 파일**: 원본 저장소 내 파일 경로 (예: `DevLog.md`)
3. **대상 저장소 경로**: 파일을 복사할 저장소 (예: `/path/to/backup-repo`)
4. **대상 파일 경로**: 대상 저장소 내 저장 위치 (예: `project-name/DevLog.md`)

## 워크플로우

1. 원본/대상 경로 및 파일명 확인
2. `.git/hooks/post-commit` 스크립트 생성
3. `chmod +x` 실행 권한 부여
4. 현재 파일 즉시 동기화 (이미 존재하는 경우)
5. 대상 저장소에 초기 커밋

## 스크립트 템플릿

```bash
#!/bin/bash
# Git post-commit hook: 파일 자동 동기화
# 생성일: $(date +%Y-%m-%d)

# === 설정 ===
SOURCE_FILE="{{SOURCE_FILE}}"           # 원본 파일 (저장소 루트 기준 상대경로)
TARGET_REPO="{{TARGET_REPO}}"           # 대상 저장소 절대경로
TARGET_FILE="{{TARGET_FILE}}"           # 대상 파일 경로 (대상 저장소 기준)

# === 동기화 로직 ===
SOURCE_REPO="$(git rev-parse --show-toplevel)"
SOURCE_PATH="$SOURCE_REPO/$SOURCE_FILE"
TARGET_PATH="$TARGET_REPO/$TARGET_FILE"

# 원본 파일 존재 확인
if [ ! -f "$SOURCE_PATH" ]; then
    exit 0
fi

# 대상 디렉토리 생성
TARGET_DIR=$(dirname "$TARGET_PATH")
mkdir -p "$TARGET_DIR"

# 파일 복사
cp "$SOURCE_PATH" "$TARGET_PATH"

# 대상 저장소에서 커밋
cd "$TARGET_REPO"
if [ -n "$(git status --porcelain "$TARGET_FILE" 2>/dev/null)" ]; then
    git add "$TARGET_FILE"

    # 원본 커밋 정보 가져오기
    COMMIT_MSG=$(cd "$SOURCE_REPO" && git log -1 --format="%s")
    COMMIT_HASH=$(cd "$SOURCE_REPO" && git log -1 --format="%h")
    PROJECT_NAME=$(basename "$SOURCE_REPO")

    git commit -m "Sync $SOURCE_FILE from $PROJECT_NAME ($COMMIT_HASH)" \
               -m "Original commit: $COMMIT_MSG"
fi
```

## 설치 예시

```bash
# 1. hook 파일 생성
cat > /path/to/project/.git/hooks/post-commit << 'EOF'
#!/bin/bash
# [위 스크립트 내용]
EOF

# 2. 실행 권한 부여
chmod +x /path/to/project/.git/hooks/post-commit

# 3. 즉시 동기화 (선택)
/path/to/project/.git/hooks/post-commit
```

## 다중 파일 동기화

여러 파일을 동기화하려면 배열 사용:

```bash
#!/bin/bash
declare -A SYNC_FILES=(
    ["DevLog.md"]="project-name/DevLog.md"
    ["README.md"]="project-name/README.md"
)

TARGET_REPO="/path/to/backup-repo"
SOURCE_REPO="$(git rev-parse --show-toplevel)"

for SOURCE_FILE in "${!SYNC_FILES[@]}"; do
    TARGET_FILE="${SYNC_FILES[$SOURCE_FILE]}"
    # ... 동기화 로직
done
```

## 주의사항

- 대상 저장소는 미리 git init 되어 있어야 함
- 대상 저장소에 remote가 설정되어 있으면 수동 push 필요
- hook 실행 중 에러는 원본 커밋에 영향 없음 (백그라운드 실행 권장)
