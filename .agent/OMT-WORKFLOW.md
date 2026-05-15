# OMT 개발 워크플로우 가이드

## 분석 → 설계 → 구현 → 검증 → 문서화

---

## 개요

이 문서는 OMT (Oh-My-HarnessTeam) CLI와 웹 대시보드를 개발하기 위한 단계를 정의합니다. 각 단계는 명확한 산출물과 완료 기준을 가지며, 체계적인 진행을 보장합니다.

---

## phases 개요

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          OMT 개발 phases 흐름                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐  │
│   │ 분석    │───▶│ 설계    │───▶│ 구현    │───▶│ 검증    │───▶│ 문서화  │  │
│   │Analysis │    │Design   │    │Implement│    │Verify   │    │Document│  │
│   └─────────┘    └─────────┘    └─────────┘    └─────────┘    └─────────┘  │
│       │              │              │              │              │         │
│       ▼              ▼              ▼              ▼              ▼         │
│   · 요구사항       · 아키텍처      · CLI 구현      · 단위 테스트   · README  │
│   · 사용자 스토리  · API 설계      · 웹 구현       · 통합 테스트   · API 문서 │
│   · 기술 제약      · 데이터 모델   · DB 스키마     · E2E 테스트    · 사용자 가이드│
│   · 범위 정의      · UI 컴포넌트   · 인증/보안     · 성능 테스트   │ 개발자 가이드│
│                   · 스토리보드    │               │ 검증 보고서   │           │
│                                                                             │
│   각 phase 완료 후 Gate Review를 통과해야 다음 phase로 진행                │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Phase 1: 분석 (Analysis)

### 목표

프로젝트의 요구사항을 명확히 정의하고, 기술적 제약과 범위를 파악합니다.

### 활동

#### 1.1 요구사항 수집

| 항목 | 산출물 | 방법 |
|------|--------|------|
| 기능 요구사항 | 기능 정의서 | OMT-OVERVIEW.md 기반 분석 |
| 비기능 요구사항 | 품질 속성 정의 | 성능, 보안, 확장성 정의 |
| 사용자 스토리 | USER_STORIES.md | 사용자 관점 기술 |

#### 1.2 기술 제약 분석

- **CLI**: Node.js/Go/Rust 선택, 터미널 환경 호환성
- **Web**: React/Vue/Angular 선택, 브라우저 지원 범위
- **Backend**: REST vs GraphQL, 실시간 통신 (WebSocket)
- **Database**: SQLite (로컬) vs PostgreSQL (서버)
- **Authentication**: JWT, OAuth, API Key

#### 1.3 범위 정의 (Scope Definition)

```
phases 1 기간: 1주일

산출물:
├── REQUIREMENTS.md              # 요구사항 정의서
├── USER_STORIES.md              # 사용자 스토리
├── TECH_CONSTRAINTS.md          # 기술 제약 사항
└── RISK_ASSESSMENT.md          # 리스크 평가
```

### 완료 기준

- [ ] 모든 주요 기능이 사용자 스토리로 변환됨
- [ ] 기술 스택 선택 완료
- [ ] 의존성 및 외부 서비스 식별 완료
- [ ] 리스크 항목 목록화 완료

---

## Phase 2: 설계 (Design)

### 목표

구현 전 아키텍처와 상세 설계를 완료합니다.

### 활동

#### 2.1 아키텍처 설계

```
OMT 아키텍처 (개념적)

┌─────────────────────────────────────────────────────────────────┐
│                        OMT Architecture                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌────────────────┐         ┌──────────────────────────────┐   │
│  │   OMT CLI      │         │       OMT Web                │   │
│  │                │         │                              │   │
│  │  · Commands    │         │  · React/Vue App            │   │
│  │  · Flags       │         │  · Dashboard UI             │   │
│  │  · Config      │         │  · State Management         │   │
│  └───────┬────────┘         └──────────────┬───────────────┘   │
│          │                                 │                    │
│          ▼                                 ▼                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    OMT Server (Core)                    │   │
│  │                                                          │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐  │   │
│  │  │ Auth     │  │ Project  │  │ Task     │  │ AI     │  │   │
│  │  │ Service  │  │ Service  │  │ Service  │  │ Manager│  │   │
│  │  └──────────┘  └──────────┘  └──────────┘  └─────────┘  │   │
│  │                                                          │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐              │   │
│  │  │ Harness  │  │ Git      │  │ Docs     │              │   │
│  │  │ Manager  │  │ Integr.  │  │ Generator│              │   │
│  │  └──────────┘  └──────────┘  └──────────┘              │   │
│  └─────────────────────────────────────────────────────────┘   │
│          │                                                        │
│          ▼                                                        │
│  ┌────────────────┐                                              │
│  │   Database     │                                              │
│  │  · SQLite      │                                              │
│  │  · Migrations  │                                              │
│  └────────────────┘                                              │
└─────────────────────────────────────────────────────────────────┘
```

#### 2.2 CLI 설계

| 컴포넌트 | 설명 |
|---------|------|
| **Command Tree** | `omt <command> <subcommand> <options>` 구조 |
| **Config Manager** | `~/.omt/config.yaml` 관리 |
| **Output Formatter** | Table, JSON, YAML, Plain 출력 |
| **Plugin System** | 확장성 있는 플러그인架构 |
| **Interactive Mode** | REPL 스타일 대화형 인터페이스 |

```
CLI Command Structure:

omt
├── init              # 프로젝트 초기화
├── ai                # AI 개발자 관리
│   ├── list
│   ├── use <agent>
│   └── task <description>
├── harness           # 하네스 지침 관리
│   ├── show
│   ├── search <query>
│   ├── update
│   └── validate
├── task              # 작업 관리
│   ├── list
│   ├── assign
│   └── update
├── review            # 코드 리뷰
├── team              # 팀 협업
├── git               # Git 통합
│   ├── pr create
│   ├── commit
│   └── strategy
├── docs              # 문서 생성
└── config            # 설정 관리
    ├── show
    └── set
```

#### 2.3 Web Dashboard 설계

| 화면 | 컴포넌트 | 기능 |
|------|---------|------|
| **Dashboard** | StatsCard, ActivityTimeline, TeamStatus | 프로젝트 개요, 진행률 |
| **AI Manager** | AgentList, AgentCompare, UsageChart | AI 개발자 관리 |
| **Harness Portal** | DocViewer, SearchBar, VersionHistory | 지침 관리 |
| **Code Review** | ReviewList, DiffViewer, QualityChart | 리뷰 대시보드 |
| **Task Board** | KanbanBoard, TaskCard, SprintTracker | 작업 관리 |
| **Team Space** | Chat, FileManager, Calendar | 팀 협업 |
| **Analytics** | LineChart, BarChart, MetricCards | 분석 및 리포트 |
| **Settings** | ConfigForm, UserManagement, Integrations | 설정 |

#### 2.4 API 설계

```
Base URL: /api/v1

Authentication:
- Bearer Token (JWT)
- API Key (CLI용)

Endpoints:

Auth:
POST   /auth/login
POST   /auth/logout
POST   /auth/refresh

Projects:
GET    /projects
POST   /projects
GET    /projects/:id
PUT    /projects/:id
DELETE /projects/:id

Tasks:
GET    /tasks
POST   /tasks
GET    /tasks/:id
PUT    /tasks/:id
DELETE /tasks/:id

AI Agents:
GET    /ai/agents
POST   /ai/agents/:id/task

Harness:
GET    /harness/rules
PUT    /harness/rules
POST   /harness/validate

Reviews:
GET    /reviews
POST   /reviews
GET    /reviews/:id
```

#### 2.5 데이터 모델 설계

```typescript
// Core Entities

interface Project {
  id: string;
  name: string;
  description: string;
  harnessTemplate: string;
  createdAt: Date;
  updatedAt: Date;
}

interface Task {
  id: string;
  projectId: string;
  title: string;
  description: string;
  status: 'todo' | 'in_progress' | 'review' | 'done';
  assignee?: string;
  priority: 'low' | 'medium' | 'high';
  dueDate?: Date;
}

interface HarnessRule {
  id: string;
  projectId: string;
  category: string;
  title: string;
  content: string;
  version: number;
}

interface AIAgent {
  id: string;
  name: string;
  provider: 'claude' | 'openai' | 'gemini';
  model: string;
  status: 'active' | 'inactive';
  config: Record<string, any>;
}

interface CodeReview {
  id: string;
  projectId: string;
  files: string[];
  status: 'pending' | 'approved' | 'changes_requested';
  findings: ReviewFinding[];
  createdAt: Date;
}
```

#### 2.6 스토리보드 (UI Mockup)

```
Web Dashboard Layout:

┌──────────────────────────────────────────────────────────────────┐
│  Header: Logo | Navigation | User Menu                           │
├────────────┬─────────────────────────────────────────────────────┤
│            │                                                      │
│  Sidebar   │              Main Content Area                      │
│            │                                                      │
│  - Dashboard│  ┌─────────────────────────────────────────────┐    │
│  - AI      │  │  Page-specific Content                      │    │
│  - Harness │  │                                             │    │
│  - Review  │  │                                             │    │
│  - Tasks   │  │                                             │    │
│  - Team    │  │                                             │    │
│  - Analytics│  │                                             │    │
│  - Settings│  └─────────────────────────────────────────────┘    │
│            │                                                      │
└────────────┴─────────────────────────────────────────────────────┘
```

### 산출물

```
phases 2 기간: 1-2주일

산출물:
├── ARCHITECTURE.md            # 시스템 아키텍처
├── API_SPEC.md                # API 명세 (OpenAPI)
├── DATA_MODEL.md              # 데이터 모델
├── CLI_SPEC.md                # CLI 명령어 명세
├── UI_MOCKUP.md               # UI 스토리보드
└── SECURITY.md                # 보안 설계
```

### 완료 기준

- [ ] 아키텍처 다이어그램 완료
- [ ] API 스펙 완료 (RESTful 또는 GraphQL)
- [ ] CLI 명령어 구조 정의 완료
- [ ] UI 와이어프레임 또는 스토리보드 완료
- [ ] 데이터베이스 스키마 설계 완료

---

## Phase 3: 구현 (Implementation)

### 목표

설계된 내용을 기반으로 실제 코드를 작성합니다.

### 활동

#### 3.1 프로젝트 구조 설정

```
OMT 프로젝트 구조:

omt/
├── .agent/                    # 에이전트 설정
│   ├── OMT-OVERVIEW.md       # 프로젝트 개요
│   └── OMT-WORKFLOW.md       # 워크플로우 가이드
├── cli/                       # CLI 소스
│   ├── src/
│   │   ├── commands/         # 명령어 구현
│   │   ├── core/             # 핵심 로직
│   │   ├── utils/            # 유틸리티
│   │   └── index.ts          # 진입점
│   ├── package.json
│   └── tsconfig.json
├── web/                       # 웹 대시보드 소스
│   ├── src/
│   │   ├── components/       # UI 컴포넌트
│   │   ├── pages/            # 페이지
│   │   ├── hooks/            # 커스텀 훅
│   │   ├── services/        # API 클라이언트
│   │   ├── stores/           # 상태 관리
│   │   └── App.tsx           # 메인 앱
│   ├── package.json
│   └── vite.config.ts
├── server/                    # 서버 소스
│   ├── src/
│   │   ├── routes/           # API 라우트
│   │   ├── services/        # 비지니스 로직
│   │   ├── models/          # 데이터 모델
│   │   ├── middleware/      # 미들웨어
│   │   └── index.ts         # 진입점
│   ├── package.json
│   └── tsconfig.json
├── docs/                     # 문서
└── README.md                 # 프로젝트 읽기
```

#### 3.2 CLI 구현 체크리스트

| 순번 | 항목 | 설명 |
|------|------|------|
| 1 | **CLI 프레임워크 선택** | Commander.js (Node.js), Cobra (Go), Clap (Rust) |
| 2 | **기본 스캐폴딩** | `omt init`, `omt --help` 구현 |
| 3 | **Config 시스템** | 설정 파일 읽기/쓰기 |
| 4 | **Auth 구현** | 로그인, 토큰 관리 |
| 5 | **주요 명령어 구현** | ai, harness, task, review, team, git, docs |
| 6 | **출력 포맷터** | Table, JSON, YAML 지원 |
| 7 | **테스트 작성** | 단위 테스트 커버리지 80% 이상 |

#### 3.3 웹 대시보드 구현 체크리스트

| 순번 | 항목 | 설명 |
|------|------|------|
| 1 | **프론트엔드 프레임워크** | React 18+, TypeScript |
| 2 | **UI 라이브러리** | Tailwind CSS, shadcn/ui 또는 Material UI |
| 3 | **상태 관리** | Zustand 또는 Redux Toolkit |
| 4 | ** 라우팅** | React Router v6 |
| 5 | **API 클라이언트** | Axios 또는 TanStack Query |
| 6 | **컴포넌트 개발** | Dashboard, AI Manager, Harness Portal 등 |
| 7 | **인증 구현** | JWT 토큰 기반 인증 |
| 8 | **테스트 작성** | Jest + React Testing Library |

#### 3.4 서버 구현 체크리스트

| 순번 | 항목 | 설명 |
|------|------|------|
| 1 | **백엔드 프레임워크** | Express.js, Fastify 또는 NestJS |
| 2 | **데이터베이스** | SQLite (Prisma) 또는 PostgreSQL |
| 3 | **ORM/Query Builder** | Prisma 또는 Drizzle |
| 4 | **인증 미들웨어** | JWT 검증, API Key 검증 |
| 5 | **API 라우트 구현** | Full CRUD + 특수 엔드포인트 |
| 6 | **WebSocket** | 실시간 업데이트 (可选) |
| 7 | **에러 처리** | 전역 에러 핸들러, 로깅 |
| 8 | **테스트 작성** | 단위 및 통합 테스트 |

#### 3.5 구현 진행 방식

```
Iteration 1 (Week 1-2):
├── CLI 기본 구조 + config
├── 서버 기본 구조 + auth
└── Web 기본 구조 + 라우팅

Iteration 2 (Week 3-4):
├── CLI: ai, task 명령어
├── Web: Dashboard, AI Manager
└── Server: projects, tasks API

Iteration 3 (Week 5-6):
├── CLI: harness, review, git 명령어
├── Web: Harness Portal, Code Review
└── Server: harness, reviews API

Iteration 4 (Week 7-8):
├── CLI: docs, team 명령어
├── Web: Task Board, Team Space
└── Server: team, docs API
```

### 산출물

```
phases 3 기간: 4-8주일 (Iterative)

산출물:
├── cli/src/                  # CLI 구현
├── web/src/                  # 웹 구현
├── server/src/               # 서버 구현
├── tests/                    # 테스트 코드
└── docker-compose.yml       # 로컬 실행 설정
```

### 완료 기준

- [ ] CLI 모든 명령어 구현 완료
- [ ] 웹 모든 페이지 구현 완료
- [ ] 서버 모든 API 구현 완료
- [ ] 단위 테스트 80% 이상 커버리지
- [ ] 통합 테스트 통과

---

## Phase 4: 검증 (Verification)

### 목표

구현된 시스템이 요구사항을 충족하는지 검증합니다.

### 활동

#### 4.1 테스트 단계

```
Testing Pyramid:

       ┌─────────────┐
       │   E2E      │  ← 사용자 시나리오 기반
       │   Tests    │
    ┌──┴─────────────┴──┐
    │   Integration     │  ← 모듈 간 상호작용
    │     Tests         │
 ┌──┴───────────────────┴──┐
 │       Unit Tests         │  ← 개별 함수/메서드
 │                           │
 └───────────────────────────┘
```

#### 4.2 테스트 유형

| 유형 | 도구 | 대상 | 커버리지 목표 |
|------|------|------|---------------|
| **단위 테스트** | Jest, Vitest | 함수, 메서드 | 80%+ |
| **통합 테스트** | Supertest | API 엔드포인트 | 70%+ |
| **E2E 테스트** | Playwright | 사용자 플로우 | 주요 시나리오 |
| **성능 테스트** | k6, Artillery | API 응답시간 | SLA 기준 충족 |
| **보안 테스트** | OWASP ZAP | 취약점 스캐닝 | 주요 취약점 제거 |

#### 4.3 검증 체크리스트

**CLI 검증:**
- [ ] 모든 명령어 정상 동작
- [ ] 도움말 정확히 표시
- [ ] 에러 메시지 명확
- [ ] 출력 포맷 올바름
- [ ] 단위 테스트 통과
- [ ] 통합 테스트 통과

**Web 검증:**
- [ ] 모든 페이지 렌더링
- [ ] 사용자 상호작용 정상
- [ ] API 연동 정상
- [ ] 반응형 레이아웃 동작
- [ ] 접근성 기준 충족 (WCAG 2.1 A)
- [ ] E2E 테스트 통과

**Server 검증:**
- [ ] 모든 API 응답 정확
- [ ] 인증/인가 정상 동작
- [ ] 데이터 검증正确
- [ ] 에러 처리 적절
- [ ] 성능 기준 충족
- [ ] 보안 취약점 없음

#### 4.4 수동 검증 항목

| 영역 | 검증 항목 |
|------|-----------|
| **사용성** | CLI 사용법 직관적, 웹 UI 사용하기 쉬움 |
| **성능** | CLI 응답 1초 이내, 웹 페이지 로드 3초 이내 |
| **안정성** | 에러 발생 시 적절한 사용자 피드백 |
| **호환성** | 주요 브라우저 지원 (Chrome, Firefox, Safari) |

### 산출물

```
phases 4 기간: 1-2주일

산출물:
├── test-results/             # 테스트 결과 리포트
├── coverage/                 # 커버리지 리포트
├── performance-results/      # 성능 테스트 결과
├── security-scan-results/    # 보안 스캔 결과
└── VERIFICATION_REPORT.md    # 검증 종합 보고서
```

### 완료 기준

- [ ] 단위 테스트 통과 + 80% 커버리지
- [ ] 통합 테스트 통과
- [ ] E2E 테스트 주요 시나리오 통과
- [ ] 성능 기준 충족
- [ ] 보안 취약점 없음 ( Critial/High 없음)

---

## Phase 5: 문서화 (Documentation)

### 목표

사용자와 개발자를 위한 문서를 작성합니다.

### 활동

#### 5.1 문서 유형

| 문서 | 대상 | 형식 |
|------|------|------|
| **README.md** | 모든 사용자 | 마크다운 |
| **CLI 문서** | CLI 사용자 | 마크다운 + `--help` |
| **API 문서** | 개발자 | OpenAPI/Swagger |
| **사용자 가이드** | 일반 사용자 | 마크다운 + 웹 |
| **개발자 가이드** | 기여자 | 마크다운 |
| **아키텍처 문서** | 아키텍트 | 마크다운 + 다이어그램 |

#### 5.2 문서 작성 체크리스트

**README.md:**
- [ ] 프로젝트 소개 (1-2 문장)
- [ ] 설치 방법
- [ ] 빠른 시작 가이드
- [ ] 주요 기능 설명
- [ ] Contributing 가이드
- [ ] 라이선스

**CLI 문서:**
- [ ] 모든 명령어 설명
- [ ] 사용 예시
- [ ] 옵션 설명
- [ ] 환경 변수
- [ ] 설정 파일 형식

**API 문서:**
- [ ] 모든 엔드포인트 설명
- [ ] 요청/응답 스키마
- [ ] 에러 코드
- [ ] 인증 방법
- [ ] 사용 예시 (cURL)

**개발자 가이드:**
- [ ] 개발 환경 설정
- [ ] 빌드 및 실행 방법
- [ ] 테스트 실행 방법
- [ ] 코드 컨벤션
- [ ] 커밋 메시지 규칙

### 산출물

```
phases 5 기간: 1주일

산출물:
├── README.md                  # 프로젝트 개요
├── CLI.md                     # CLI 사용 가이드
├── API.md                     # API 레퍼런스
├── CONTRIBUTING.md            # 기여 가이드
├── docs/                      # 추가 문서
│   ├── cli/                   # CLI 상세 문서
│   ├── web/                   # 웹 사용 가이드
│   └── dev/                   # 개발자 가이드
└── CHANGELOG.md               # 변경 로그
```

### 완료 기준

- [ ] README.md 완성
- [ ] CLI 도움말 정확
- [ ] API 문서 Swagger/OpenAPI 생성
- [ ] 개발자 가이드 완료

---

## 마일스톤 및 일정

```
전체 일정: 8-12주일

Week 1:    phases 1 - 분석 완료
Week 2-3:  phases 2 - 설계 완료
Week 4-7:  phases 3 - 구현 (Iterative)
Week 8-9:  phases 4 - 검증
Week 10:   phases 5 - 문서화
Week 11-12: 버그 수정 및 출시準備
```

---

## 체크포인트 (Gate Reviews)

각 phase 완료 시 다음 항목을 검토합니다:

### phases 1 완료 시 (분석 게이트)

- [ ] REQUIREMENTS.md 승인
- [ ] 기술 스택 확정
- [ ] 리스크 목록承認

### phases 2 완료 시 (설계 게이트)

- [ ] 아키텍처 diagram 승인
- [ ] API spec 승인
- [ ] UI 디자인 승인

### phases 3 완료 시 (구현 게이트)

- [ ] 코드 리뷰 통과
- [ ] 테스트 커버리지 충족
- [ ] 빌드 정상

### phases 4 완료 시 (검증 게이트)

- [ ] 모든 테스트 통과
- [ ] 성능 기준 충족
- [ ] 보안 검사 통과

### phases 5 완료 시 (출시 게이트)

- [ ] 문서 검토 완료
- [ ] RELEASE_NOTES 작성
- [ ] 최종 승인

---

## 참고 사항

- **Iterative Development**: phases 3은 4개의 이터레이션으로 나누어 진행
- **Parallel Work**: CLI, Web, Server는 병렬 개발 가능
- **Early Testing**: phases 3부터 테스트 자동화 시작
- **Continuous Integration**: GitHub Actions로 CI/CD 구축

---

**문서 버전**: 1.0.0  
**최종 업데이트**: 2026년 5월 15일  
**작성자**: Sisyphus (AI Agent)