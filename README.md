# Claude Skills

Claude Code에서 사용하는 개인 스킬 모음.

## 스킬 목록

| 스킬 | 설명 |
|------|------|
| [lichuan-esp32s3-control](./lichuan-esp32s3-control/) | Lichuan DS_R 485 서보 + ESP32-S3 메카넘휠 로봇 제어 |

## 사용법

### 방법 1: 직접 클론

```bash
cd ~/YourProject
mkdir -p .claude/skills
git clone https://github.com/suhongok/claude-skills.git .claude/skills
```

### 방법 2: 서브모듈로 추가

```bash
cd ~/YourProject
git submodule add https://github.com/suhongok/claude-skills.git .claude/skills
git commit -m "Add claude-skills submodule"
```

### 방법 3: 특정 스킬만 복사

```bash
cd ~/YourProject
mkdir -p .claude/skills
curl -L https://github.com/suhongok/claude-skills/archive/main.tar.gz | tar xz
cp -r claude-skills-main/lichuan-esp32s3-control .claude/skills/
rm -rf claude-skills-main
```

## 스킬 구조

```
skill-name/
├── SKILL.md              # 메인 가이드 (필수)
└── references/           # 상세 참조 문서
    ├── topic1.md
    └── topic2.md
```

## 프로젝트에서의 역할 분담

```
YourProject/
├── CLAUDE.md                 # 프로젝트 전용 정보 (IP, 핀맵, 구조)
├── .claude/
│   └── skills/               # 재사용 가능한 패턴
│       └── lichuan-esp32s3-control/
└── src/
```

| 정보 유형 | 위치 |
|----------|------|
| 라즈베리파이 IP | CLAUDE.md |
| GPIO 핀 번호 | CLAUDE.md |
| Modbus 프로토콜 | 스킬 |
| FreeRTOS 패턴 | 스킬 |

## 라이선스

개인 사용 목적. Allturn 프로젝트용.
