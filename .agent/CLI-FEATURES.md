# OMT CLI 기능 요구사항

## 기능 요약

OMT CLI는 **터미널 기반 명령줄 도구**로, 프로젝트 초기화, AI 개발자 관리, 하네스 지침 관리, 작업 관리, 코드 리뷰, 팀 협업, Git 통합, 문서 생성 기능을 제공합니다.

---

## 핵심 기능 목록

### 1. 프로젝트 관리

#### 1.1 프로젝트 초기화

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 새 프로젝트 생성 | `omt init [name]`으로 프로젝트 디렉토리 생성 | P0 |
| 템플릿 적용 | `--template` 옵션으로 하네스 템플릿 선택 | P0 |
| 설정 파일 생성 | `.omt/config.json` 자동 생성 | P0 |
| Git 초기화 | `--git` 옵션으로 Git 저장소 초기화 | P1 |
| 의존성 설치 | 프로젝트 타입에 맞는 의존성 자동 설치 | P1 |
| 기존 프로젝트 덮어쓰기 | `--force` 옵션으로 기존 프로젝트 덮어쓰기 | P2 |

**사용 예시:**

```bash
omt init my-project
omt init --template=web-app my-project
omt init --template=api --git --force my-project
```

#### 1.2 프로젝트 설정

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 설정 확인 | `omt config show`로 현재 설정 확인 | P0 |
| 설정 변경 | `omt config set <key> <value>`로 설정 수정 | P0 |
| 설정 초기화 | `omt config reset`으로 기본값 복원 | P1 |
| 프로젝트 전환 | 여러 프로젝트 간 전환 | P1 |

---

### 2. AI 개발자 관리

#### 2.1 AI 목록 조회

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| AI 목록 표시 | 등록된 모든 AI 개발자 목록 조회 | P0 |
| 상태 필터 | `--status`로 active/inactive 필터링 | P1 |
| 제공자 필터 | `--provider`로 claude/openai/gemini 필터링 | P1 |
| 출력 형식 변경 | `--format`으로 table/json/yaml 선택 | P1 |

**사용 예시:**

```bash
omt ai list
omt ai list --status=active --provider=claude --format=json
```

#### 2.2 AI 선택 및 사용

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| AI 선택 | `omt ai use <agent-id>`로 사용할 AI 변경 | P0 |
| 기본값 설정 | 선택한 AI를 기본값으로 저장 | P0 |
| 현재 AI 확인 | 현재 선택된 AI 표시 | P1 |

#### 2.3 작업 요청

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 단일 작업 요청 | AI에게 텍스트로 작업 요청 | P0 |
| 에이전트 지정 | `--agent`로 특정 AI 선택 | P1 |
| 결과 대기 모드 | `--wait`로 동기적 실행 | P1 |
| 결과 저장 | `--output`으로 파일로 저장 | P2 |

**사용 예시:**

```bash
omt ai task "이 코드의 버그를 찾아주세요"
omt ai task --agent=claude "코드 리뷰해주세요" --output=review.md
```

#### 2.4 병렬 작업

| 기능 | 설명 |優先순위 |
|------|------|---------|
| 여러 AI 동시 작업 | `--agents`로 여러 AI에 같은 작업 요청 | P0 |
| 결과 비교 | `--compare`로 결과 비교 모드 | P1 |
| 병렬 결과 수집 | 각 AI의 결과를 통합 | P1 |

**사용 예시:**

```bash
omt ai parallel --agents=claude,gpt4 --task="코드 리뷰" --compare
```

---

### 3. 하네스 지침 관리

#### 3.1 지침 조회

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 지침 표시 | `omt harness show`로 전체 지침 표시 | P0 |
| 카테고리 필터 | `--category`로 특정 카테고리만 표시 | P1 |
| 출력 형식 변경 | `--format`으로 table/json/yaml/markdown 선택 | P1 |

**사용 예시:**

```bash
omt harness show
omt harness show --category=coding-convention --format=markdown
```

#### 3.2 지침 검색

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 키워드 검색 | `omt harness search <query>`로 검색 | P0 |
| 카테고리 제한 | 검색 결과의 카테고리 필터링 | P1 |
| 정규식 검색 | 고급 검색 옵션 | P2 |

#### 3.3 지침 업데이트

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 파일에서 업데이트 | `--file`로 외부 파일 적용 | P0 |
| 카테고리 지정 | `--category`로 적용 대상 지정 | P1 |
| 병합 모드 | 기존 지침과 병합 | P1 |

#### 3.4 지침 검증

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 코드 검증 | `omt harness validate`로 코드 검사 | P0 |
| 경로 지정 | `--path`로 검증 대상 지정 | P0 |
| 자동 수정 | `--fix`로 가능한 수정 자동 적용 | P1 |
| 심각도 필터 | `--severity`로 표시 수준 조절 | P1 |

**사용 예시:**

```bash
omt harness validate --path=src --severity=error
omt harness validate --path=src --fix
```

---

### 4. 작업 관리 (Task)

#### 4.1 작업 조회

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 작업 목록 | `omt task list`로 전체 작업 표시 | P0 |
| 프로젝트 필터 | `--project`로 특정 프로젝트만 | P0 |
| 상태 필터 | `--status`로 todo/in_progress/review/done | P0 |
| 담당자 필터 | `--assignee`로 팀원별 필터링 | P1 |
| 우선순위 필터 | `--priority`로 low/medium/high | P1 |

**사용 예시:**

```bash
omt task list --status=todo --assignee=bob
omt task list --priority=high --format=json
```

#### 4.2 작업 생성

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 작업 생성 | `omt task create <title>`으로 생성 | P0 |
| 설명 추가 | `--description`으로 상세 내용 | P0 |
| 담당자 지정 | `--assignee`로 작업자 지정 | P0 |
| 우선순위 설정 | `--priority`로 우선순위 | P1 |
| 마감일 설정 | `--due`로 날짜 지정 | P1 |

**사용 예시:**

```bash
omt task create "결제 API 구현" --description="PG 연동" --assignee=bob --priority=high
```

#### 4.3 작업 업데이트

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 상태 변경 | `--status`로 작업 상태 변경 | P0 |
| 담당자 변경 | `--assignee`로 담당자 변경 | P0 |
| 우선순위 변경 | `--priority`로 우선순위 변경 | P1 |
| 빠른 시작/완료 | `omt task start/done <id>`로 상태 변경 | P0 |

**사용 예시:**

```bash
omt task update 42 --status=in_progress
omt task start 42
omt task done 42
```

---

### 5. 코드 리뷰

#### 5.1 리뷰 요청

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 리뷰 요청 | `omt review --files=<paths>`로 리뷰 요청 | P0 |
| 파일 지정 | 리뷰할 파일 경로 지정 | P0 |
| 이슈 연동 | `--issue`로 관련 이슈 연결 | P1 |
| 커버리지 포함 | `--coverage`로 테스트 커버리지 함께 표시 | P2 |

#### 5.2 리뷰 상태 확인

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 상태 조회 | `omt review status <id>`로 진행 상황 확인 | P0 |
| 변경 대기 | `--watch`로 새로운 변경 사항 대기 | P2 |

#### 5.3 리뷰 결과 확인

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 결과 표시 | `omt review result <id>`로 상세 결과 | P0 |
| 파일로 저장 | `--output`으로 결과 저장 | P1 |
| 출력 형식 | `--format`으로 table/json/markdown | P1 |

**사용 예시:**

```bash
omt review --files=src/**/*.ts --issue=123
omt review status 456 --watch
omt review result 456 --format=markdown --output=review.md
```

---

### 6. 팀 협업

#### 6.1 팀 현황

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 팀 상태 표시 | `omt team status`로 팀원별 현황 | P0 |
| 프로젝트 필터 | `--project`로 특정 프로젝트만 | P1 |
| 온라인 표시 | `--online`으로 온라인 멤버만 표시 | P2 |

#### 6.2 멤버 관리

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 멤버 목록 | `omt team list`로 전체 멤버 표시 | P0 |
| 멤버 상세 | 특정 멤버의 작업 현황 | P1 |

#### 6.3 작업 할당

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 작업 할당 | `omt task assign`으로 작업 배정 | P0 |
| 팀원 선택 | `--to`로 담당자 지정 | P0 |
| 작업 제목 | `--task`로 작업 내용 지정 | P0 |

**사용 예시:**

```bash
omt team status
omt task assign --to=alice --task="API 문서 작성"
```

---

### 7. Git 통합

#### 7.1 Pull Request

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| PR 생성 | `omt pr create`로 Pull Request 생성 | P0 |
| 브랜치 지정 | `--base`, `--head`로 브랜치 선택 | P0 |
| 제목 지정 | `--title`으로 PR 제목 | P1 |
| 자동 메시지 | `--auto-message`로 AI가 설명 생성 | P0 |

#### 7.2 커밋

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 커밋 생성 | `omt commit`으로 커밋 | P0 |
| 자동 메시지 | `--auto-message`로 AI가 메시지 생성 | P0 |
| 커밋 수정 | `--amend`으로 이전 커밋 수정 | P1 |

#### 7.3 브랜치 및 충돌 해결

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 브랜치 전략 | `omt git strategy`로 전략 표시 | P1 |
| 충돌 해결 도움 | `omt git resolve-conflicts`로 가이드 | P1 |
| 병합 도구 선택 | `--tool`로 사용할 도구 지정 | P2 |

**사용 예시:**

```bash
omt pr create --base=main --head=feature/auth --auto-message
omt commit --auto-message
omt git resolve-conflicts --tool=vscode
```

#### 7.4 코드 푸시 정책

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| AI 코드 푸시 | AI로 생성한 코드는 CLI를 통해서만 푸시 가능 | P0 |
| 푸시 검증 | 푸시 전 코드 충돌 및安全问题 체크 | P0 |
| 푸시 정책 확인 | `omt git policy`로 현재 푸시 정책 확인 | P0 |
| 정책 위반 차단 | 직접 git 푸시 시 에러 발생 | P0 |
| 푸시 이력 | CLI를 통한 푸시만 허용, 직접 푸시 차단 | P1 |

**사용 예시:**

```bash
# 푸시 정책 확인
omt git policy

# CLI를 통한 푸시 (AI 생성 코드)
omt push --ai-generated

# 푸시 시 충돌 방지 검증
omt push --check-conflicts

# 정책 확인 (웹 대시보드에서 설정)
omt git policy show
```

**정책 상세:**

| 정책 | 설명 | 기본값 |
|------|------|-------|
| `require-cli-push` | AI 생성 코드는 CLI만 사용 | 활성화 |
| `require-review` | 병합 전 리뷰 필수 | 활성화 (main) |
| `block-force-push` | Force push 차단 | 활성화 (main) |
| `branch-protection` | 브랜치별 보호 규칙 | 변경 가능 |

### 8. 문서 생성

#### 8.1 문서 생성

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| API 문서 생성 | `omt docs generate --type=api`로 API 문서 | P0 |
| 출력 형식 | `--type`으로 api/markdown/html | P0 |
| 출력 경로 | `--output`으로 저장 위치 지정 | P0 |

#### 8.2 프로젝트 문서

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| README 업데이트 | `omt docs update-readme`로 README 갱신 | P1 |
| 변경 로그 생성 | `omt docs changelog`로 릴리스 노트 | P1 |
| 버전 범위 지정 | `--from`, `--to`로 버전 지정 | P1 |

**사용 예시:**

```bash
omt docs generate --type=api --output=./docs/api.md
omt docs changelog --from=v1.0.0 --to=v1.1.0
```

---

### 9. 인증 (Auth)

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 로그인 | `omt auth login`으로 인증 | P0 |
| 이메일/비밀번호 | `--email`, `--password`로 로그인 | P0 |
| API 키 로그인 | `--api-key`로 API 키 인증 | P0 |
| 로그아웃 | `omt auth logout`으로 세션 종료 | P0 |
| 토큰 갱신 | `omt auth refresh`로 토큰 재발급 | P1 |

**사용 예시:**

```bash
omt auth login --email=user@example.com --password=xxxxx
omt auth login --api-key=sk-xxxxx
```

---

### 10. 전역 기능

#### 10.1 도움말 및 버전

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 도움말 표시 | `--help`로 명령어 도움말 | P0 |
| 버전 표시 | `--version`으로 버전 확인 | P0 |

#### 10.2 출력 제어

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 상세 로그 | `-v, --verbose`로 로그 레벨 증가 | P1 |
| 디버그 모드 | `--debug`로 디버그 정보 표시 | P1 |
| 색상 비활성화 | `--no-color`로 색상 끄기 | P1 |
| 출력 형식 지정 | `--format`으로 기본 형식 설정 | P1 |

#### 10.3 대화형 모드

| 기능 | 설명 | 우선순위 |
|------|------|---------|
| 대화형 시작 | `omt interactive` 또는 `omt i` | P2 |
| 자동완성 | `omt completion install` | P2 |

---

## 우선순위 매트릭스

| 우선순위 | 정의 | 해당 기능 |
||----------|------|-----------|
| **P0** | 필수 기능 | init, ai list/use/task, harness show/search/validate, task CRUD, review 기본, pr create, commit, auth login, git push, git policy |
| **P1** | 주요 기능 | config, team, git strategy, docs, 병렬 AI, 자동완성, 인터랙티브, branch-protection, force-push бл록 |
| **P2** | 보조 기능 | 대화형 모드, completion, 색상 테마 |

---

## 기능依赖 관계

```
┌─────────────────────────────────────────────────────────┐
│                    기능 의존성 그래프                     │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  Auth (P0)                                              │
│    └── 모든 API 호출의 전제 조건                          │
│                                                          │
│  Config (P1)                                           │
│    └── 프로젝트별 설정 관리                              │
│                                                          │
│  Init (P0) ──┬──> Harness 적용                          │
│              └──> Config 생성                          │
│              └──> Git 초기화 (P1)                       │
│                                                          │
│  AI (P0) ──┬──> Auth 필요                              │
│            └──> API 클라이언트 필요                     │
│                                                          │
│  Task (P0) ─┬─> Auth 필요                              │
│             └──> API 클라이언트 필요                    │
│                                                          │
│  Review (P0) ─┬─> Auth 필요                            │
│               └──> Git 정보 참조                        │
│                                                          │
│  Team (P0) ─┬─> Task 의존                              │
│             └──> Auth 필요                             │
│                                                          │
│  Git (P1) ─┬─> 로컬 Git 저장소 접근                     │
│            └──> GitHub API 연동                        │
│                                                          │
│  Docs (P1) ─┬─> 코드 파싱                              │
│             └──> Git 히스토리 참조                      │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## 기술 요구사항

| 항목 | 요구사항 |
|------|----------|
| Node.js 버전 | 20.x 이상 |
| 패키지 매니저 | npm 또는 yarn |
| TypeScript | strict 모드 활성화 |
| 테스트 커버리지 | 80% 이상 |
| 빌드 출력 |单个 JavaScript 파일 (bundled) |

---

**문서 버전**: 1.0.0  
**최종 업데이트**: 2026년 5월 15일  
**작성자**: Sisyphus (AI Agent)