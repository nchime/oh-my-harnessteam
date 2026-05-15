# OMT CLI 개발 스펙

## 개요

이 문서는 OMT CLI의 기술적 설계와 구현 요구사항을 정의합니다.

---

## 1. 기술 스택

### 1.1 런타임 및 언어

| 항목 | 선택 | 근거 |
|------|------|------|
| **ラン타임** | Node.js 20+ | npm生态系统丰富, TypeScript原生支持 |
| **언어** | TypeScript | 타입 안전성, 유지보수성 |
| **CLI 프레임워크** | Commander.js | 가장成熟한 Node.js CLI 프레임워크 |
| **출력 포맷터** | Ink / Chalk | 터미널 UI/색상 지원 |

### 1.2 프로젝트 구조

```
cli/
├── package.json
├── tsconfig.json
├── bin/
│   └── omt                    # 실행 진입점
├── src/
│   ├── index.ts               # CLI 진입점
│   ├── commands/              # 명령어 디렉토리
│   │   ├── init.ts            # 프로젝트 초기화
│   │   ├── ai.ts              # AI 개발자 관리
│   │   ├── harness.ts          # 하네스 지침 관리
│   │   ├── task.ts             # 작업 관리
│   │   ├── review.ts           # 코드 리뷰
│   │   ├── team.ts             # 팀 협업
│   │   ├── git.ts              # Git 통합
│   │   ├── docs.ts             # 문서 생성
│   │   └── config.ts           # 설정 관리
│   ├── core/                  # 핵심 기능
│   │   ├── config.ts           # 설정 관리
│   │   ├── auth.ts             # 인증
│   │   ├── api-client.ts       # API 클라이언트
│   │   └── output.ts           # 출력 포맷터
│   ├── utils/                 # 유틸리티
│   │   ├── logger.ts           # 로깅
│   │   ├── validator.ts        # 검증
│   │   └── interactive.ts      # 대화형 입력
│   └── types/                  # 타입 정의
│       └── index.ts
├── test/                      # 테스트
└── dist/                      # 빌드 출력
```

---

## 2. CLI 명령어 구조

### 2.1 명령어 계층

```bash
omt [global options] <command> [command options] [arguments]
```

### 2.2 명령어 상세

#### 2.2.1 Init (프로젝트 초기화)

```bash
omt init [options] [project-name]

Options:
  --template <name>    하네스 템플릿 선택 (default: "default")
  --force              기존 프로젝트 덮어쓰기
  --no-install         의존성 설치 건너뛰기
  --git                Git 저장소 초기화

Examples:
  omt init my-project
  omt init --template=web-app my-project
  omt init --force --git
```

#### 2.2.2 AI (AI 개발자 관리)

```bash
# 목록 조회
omt ai list [options]

Options:
  --status <status>    필터: active, inactive, all
  --provider <name>    필터: claude, openai, gemini
  --format <type>      출력 형식: table, json, yaml

# AI 선택
omt ai use <agent-id>

# 작업 요청
omt ai task [options] <description>

Options:
  --agent <id>         사용할 AI 개발자
  --wait               결과 대기 (기본: 비동기)
  --output <path>      결과 저장 경로

# 병렬 작업
omt ai parallel [options] --agents <ids> --task <description>

Options:
  --agents <ids>       쉼표로 구분된 AI ID 목록
  --task <desc>       작업 설명
  --compare           결과 비교 모드
```

#### 2.2.3 Harness (하네스 지침 관리)

```bash
# 지침 조회
omt harness show [options]

Options:
  --category <name>    카테고리 필터
  --format <type>      table, json, yaml, markdown

# 검색
omt harness search <query>

# 업데이트
omt harness update [options]

Options:
  --file <path>        지침 파일 경로
  --category <name>   카테고리 지정

# 검증
omt harness validate [options]

Options:
  --path <path>        검증할 코드 경로
  --fix               자동 수정 (가능한 경우)
  --severity <level>  표시할 심각도: error, warning, info
```

#### 2.2.4 Task (작업 관리)

```bash
# 목록 조회
omt task list [options]

Options:
  --project <id>      프로젝트 필터
  --assignee <name>   담당자 필터
  --status <status>   상태 필터: todo, in_progress, review, done
  --priority <level>  우선순위: low, medium, high
  --format <type>     table, json

# 생성
omt task create [options] <title>

Options:
  --description <desc>  작업 설명
  --assignee <name>    담당자
  --priority <level>   우선순위
  --due <date>         마감일

# 업데이트
omt task update [options] <task-id>

Options:
  --status <status>    상태 변경
  --assignee <name>   담당자 변경
  --priority <level>  우선순위 변경

# 시작
omt task start <task-id>

# 완료
omt task done <task-id>
```

#### 2.2.5 Review (코드 리뷰)

```bash
# 리뷰 요청
omt review [options]

Options:
  --files <paths>     리뷰할 파일 (쉼표 구분)
  --issue <id>        관련 이슈 번호
  --coverage          커버리지 포함
  --format <type>     출력 형식

# 상태 확인
omt review status [options] <review-id>

Options:
  --watch             변경 대기 모드

# 결과 확인
omt review result <review-id> [options]

Options:
  --format <type>     table, json, markdown
  --output <path>     파일로 저장
```

#### 2.2.6 Team (팀 협업)

```bash
# 팀 현황
omt team status [options]

Options:
  --project <id>      프로젝트별 필터
  --online            온라인 멤버만 표시

# 작업 할당
omt task assign [options]

Options:
  --to <member>       할당할 팀원
  --task <title>     작업 제목

# 멤버 목록
omt team list [options]
```

#### 2.2.7 Git (Git 통합)

```bash
# PR 생성
omt pr create [options]

Options:
  --base <branch>    베이스 브랜치 (default: "main")
  --head <branch>    헤드 브랜치
  --title <title>    PR 제목
  --auto-message     AI가 메시지 자동 생성

# 커밋
omt commit [options]

Options:
  --auto-message     AI가 메시지 자동 생성
  --amend             이전 커밋 수정

# 브랜치 전략
omt git strategy

# 충돌 해결
omt git resolve-conflicts [options]

Options:
  --tool <name>      사용할 병합 도구
  -- theirs          theirs 규칙 사용
```

#### 2.2.8 Docs (문서 생성)

```bash
# API 문서 생성
omt docs generate [options]

Options:
  --type <type>       api, markdown, html
  --output <path>     출력 경로

# README 업데이트
omt docs update-readme

# 변경 로그 생성
omt docs changelog [options]

Options:
  --from <version>   시작 버전
  --to <version>     종료 버전 (기본: latest)
```

#### 2.2.9 Config (설정 관리)

```bash
# 설정 표시
omt config show [options]

Options:
  --key <path>       특정 설정만 표시
  --format <type>    table, json, yaml

# 설정 변경
omt config set <key> <value>

# 설정 초기화
omt config reset
```

### 2.3 전역 옵션

```bash
Global Options:
  -v, --verbose      상세 로그 출력
  --debug            디버그 모드
  --format <type>    기본 출력 형식 (table, json, yaml)
  --no-color         색상 비활성화
  --config <path>    설정 파일 경로 지정
  --version          버전 표시
  --help             도움말 표시
```

---

## 3. 핵심 기능 구현

### 3.1 설정 관리 (Config Manager)

```typescript
interface OMTConfig {
  // 인증
  auth: {
    token?: string;
    refreshToken?: string;
    expiresAt?: Date;
  };
  
  // API
  api: {
    baseUrl: string;
    timeout: number;
  };
  
  // 프로젝트
  project: {
    current?: string;
    defaultTemplate: string;
  };
  
  // 출력
  output: {
    format: 'table' | 'json' | 'yaml';
    color: boolean;
    verbose: boolean;
  };
  
  // 통합
  integrations: {
    github?: {
      token?: string;
      owner?: string;
      repo?: string;
    };
    jira?: {
      host?: string;
      token?: string;
    };
  };
}
```

**설정 파일 위치:**
- Linux/macOS: `~/.omt/config.json`
- Windows: `%USERPROFILE%\.omt\config.json`

### 3.2 API 클라이언트

```typescript
class APIClient {
  // Base URL 설정
  // 인증 토큰 관리
  // 요청/응답 로깅
  // 에러 처리
  // 재시도 로직
  
  async get<T>(path: string, options?: RequestOptions): Promise<T>;
  async post<T>(path: string, data: any, options?: RequestOptions): Promise<T>;
  async put<T>(path: string, data: any, options?: RequestOptions): Promise<T>;
  async delete<T>(path: string, options?: RequestOptions): Promise<T>;
}
```

### 3.3 출력 포맷터

```typescript
type OutputFormat = 'table' | 'json' | 'yaml' | 'markdown' | 'plain';

interface OutputFormatter {
  formatTable(data: any[], columns: Column[]): string;
  formatJSON(data: any): string;
  formatYAML(data: any): string;
  formatMarkdown(data: any): string;
  formatPlain(data: any): string;
  
  // 프로그레스 바
  progress(total: number, label?: string): ProgressBar;
  
  // 스피너
  spinner(label?: string): Spinner;
}
```

### 3.4 인증 (Auth)

```bash
# 로그인
omt auth login [options]

Options:
  --email <email>    이메일
  --password <pass>  비밀번호
  --api-key <key>    API 키로 로그인

# 로그아웃
omt auth logout

# 토큰 갱신
omt auth refresh
```

---

## 4. 사용자 경험 (UX)

### 4.1 도움말 시스템

```bash
# 전역 도움말
omt --help

# 명령어 도움말
omt <command> --help

# 하위 명령어 도움말
omt <command> <subcommand> --help
```

**도움말 출력 예시:**

```
NAME
  omt ai - AI 개발자 관리

SYNOPSIS
  omt ai <command> [command options] [arguments]

COMMANDS
  list    AI 개발자 목록 조회
  use     사용할 AI 개발자 선택
  task    AI 개발자에게 작업 요청
  parallel 여러 AI 개발자 동시 작업

OPTIONS
  --help  도움말 표시

EXAMPLES
  omt ai list
  omt ai use claude-3.5-sonnet
  omt ai task "코드 리뷰해주세요"
```

### 4.2 대화형 모드 (Interactive Mode)

```bash
# 대화형 모드 시작
omt interactive
# 또는
omt i
```

**대화형 인터페이스:**

```
┌─────────────────────────────────────────┐
│  OMT Interactive Mode                    │
├─────────────────────────────────────────┤
│  > _                                     │
│                                          │
│  사용 가능한 명령어:                      │
│  - ai list      - 프로젝트별 AI 목록      │
│  - task create  - 새 작업 생성           │
│  - team status  - 팀 현황 확인           │
│                                          │
│  도움말: help                            │
│  종료: exit                              │
└─────────────────────────────────────────┘
```

### 4.3 자동완성 (Autocomplete)

```bash
# 자동완성 설치
omt completion install

# 사용 가능한 쉘:
# bash, zsh, fish, powershell
omt completion install --shell=bash
```

### 4.4 에러 처리

**에러 유형:**

| 유형 | 처리 |
|------|------|
| 네트워크 에러 | 재시도 후 사용자에게 알림 |
| 인증 에러 | 토큰 갱신 시도 또는 재로그인 요청 |
| validation 에러 | 구체적인 필드 오류 표시 |
| 서버 에러 | 에러 메시지 + 지원 요청 안내 |

**에러 출력 예시:**

```
ERROR: Failed to create task

  Code: TASK-001
  Message: 제목은 필수입니다
  Field: title
  
  사용법:
    omt task create "작업 제목" --description "설명"
  
  도움말:
    omt task create --help
```

---

## 5. 테스트 전략

### 5.1 단위 테스트

| 모듈 | 테스트 대상 | 도구 |
|------|-------------|------|
| commands/ | 각 명령어 논리 | Vitest |
| core/config.ts | 설정读写 | Vitest |
| core/api-client.ts | HTTP 요청/응답 | nock |
| utils/ | 유틸리티 함수 | Vitest |

### 5.2 통합 테스트

```typescript
// CLI 통합 테스트 예시
describe('omt init', () => {
  it('should create project with default template', async () => {
    const { stdout } = await exec('omt init test-project');
    expect(stdout).toContain('Project created');
    expect(fs.existsSync('./test-project')).toBe(true);
  });
});
```

### 5.3 커버리지 목표

- **단위 테스트**: 80% 이상
- **CLI 명령어 테스트**: 모든 명령어별 기본 시나리오

---

## 6. 빌드 및 배포

### 6.1 빌드 설정

```json
{
  "name": "@harness-team/omt",
  "version": "1.0.0",
  "bin": {
    "omt": "./bin/omt"
  },
  "scripts": {
    "build": "tsc",
    "prepublishOnly": "npm run build"
  },
  "dependencies": {
    "commander": "^11.0.0",
    "chalk": "^5.3.0",
    "inquirer": "^9.2.0"
  }
}
```

### 6.2 배포

```bash
# npm 배포
npm publish

# 또는 로컬 설치 테스트
npm link
```

---

## 7. 마일스톤

| Week | 내용 |
|------|------|
| 1 | 프로젝트 설정, Commander.js 기본 구조, init 명령어 |
| 2 | Config 시스템, Auth 명령어, API 클라이언트 |
| 3 | AI 명령어 (list, use, task) |
| 4 | Harness 명령어 (show, search, validate) |
| 5 | Task 명령어 (CRUD) |
| 6 | Review, Team 명령어 |
| 7 | Git 명령어, Docs 명령어 |
| 8 | 테스트, 문서화, 버그 수정 |

---

## 8. 완료 기준

- [ ] 모든 명령어 구현 완료
- [ ] 단위 테스트 80% 이상
- [ ] 통합 테스트 통과
- [ ] 도움말 정확히 동작
- [ ] 에러 처리 적절
- [ ] 색상/출력 포맷 동작
- [ ] npm 패키지 생성 가능

---

**문서 버전**: 1.0.0  
**최종 업데이트**: 2026년 5월 15일  
**작성자**: Sisyphus (AI Agent)