# OMT CLI 사용 가이드

## 실제 사용 시나리오별 명령어 모음

이 문서는 사용자가 실제로CLI를 사용하는 상황을场景별로 정리합니다.

---

## 1. 프로젝트 시작하기

### 1.1 신규 프로젝트 생성

```bash
# 기본 프로젝트 생성
omt init my-webapp

# 템플릿 지정 + Git 초기화
omt init my-webapp --template=react --git

# 템플릿 목록 확인
omt init --help
```

**실행 결과 예시:**

```
✓ Creating project directory: my-webapp
✓ Applying template: react
✓ Initializing Git repository
✓ Creating .omt/config.json
✓ Installing dependencies...
✓ Project ready!

Next steps:
  cd my-webapp
  omt ai use claude-3.5-sonnet
  omt harness show
```

### 1.2 기존 프로젝트 연결

```bash
# 프로젝트 디렉토리에서
cd existing-project

# OMT 초기화 (프로젝트 설정만 생성)
omt init

# 설정 확인
omt config show
```

---

## 2. AI 개발자 사용하기

### 2.1 AI 목록 확인 및 선택

```bash
# 사용 가능한 AI 목록 조회
omt ai list

# 특정 AI 선택 (기본값으로 저장)
omt ai use claude-3.5-sonnet

# 현재 선택된 AI 확인
omt ai list --status=active
```

**출력 예시:**

```
┌─────────────────┬──────────┬─────────┬──────────┐
│ Name            │ Provider │ Status  │ Default  │
├─────────────────┼──────────┼─────────┼──────────┤
│ claude-3.5-sonnet│ Anthropic │ active  │ ✓       │
│ gpt-4-turbo     │ OpenAI   │ active  │          │
│ gemini-pro      │ Google   │ inactive│          │
└─────────────────┴──────────┴─────────┴──────────┘
```

### 2.2 AI에게 작업 요청

```bash
# 코드 리뷰 요청
omt ai task "src/auth/*.ts 파일을 리뷰해주세요"

# 특정 AI로 작업 요청
omt ai task --agent=gpt-4-turbo "이 함수의 버그를 찾아주세요"

# 결과 파일로 저장
omt ai task "API 문서를 작성해주세요" --output=api-docs.md

# 결과 대기 (동기 실행)
omt ai task "테스트를 작성해주세요" --wait
```

### 2.3 여러 AI 비교

```bash
# 여러 AI에게 같은 작업 요청 후 결과 비교
omt ai parallel --agents=claude,gpt4 --task="코드 개선 제안" --compare
```

---

## 3. 하네스 지침 사용하기

### 3.1 지침 조회

```bash
# 전체 지침 표시
omt harness show

# 특정 카테고리만
omt harness show --category=coding-convention

# 마크다운 형식으로 출력
omt harness show --format=markdown > guidelines.md
```

### 3.2 지침 검색

```bash
# 키워드로 검색
omt harness search "naming convention"

# 정규식으로 검색
omt harness search "function.*error"
```

### 3.3 코드 검증

```bash
# 현재 프로젝트 검증
omt harness validate

# 특정 경로만
omt harness validate --path=src/api

# 에러만 표시
omt harness validate --severity=error

# 자동 수정
omt harness validate --path=src --fix
```

**출력 예시:**

```
Validating project...
✗ src/utils/helper.ts:15 - 함수 이름은 camelCase여야 합니다
✗ src/components/Button.tsx:42 - 컴포넌트에 props 타입이 없습니다
✓ 2개 오류, 1개 경고
```

---

## 4. 작업 관리

### 4.1 작업 조회

```bash
# 내 작업 목록
omt task list

# 특정 상태만
omt task list --status=todo

# 다른 팀원 작업
omt task list --assignee=alice

# JSON으로 출력 (스크립트용)
omt task list --format=json
```

**출력 예시:**

```
┌────┬─────────────────────┬────────────┬──────────┬────────┐
│ ID │ Title               │ Status     │ Assignee │ Priority│
├────┼─────────────────────┼────────────┼──────────┼────────┤
│ 12 │ API 인증 구현       │ in_progress│ bob      │ high   │
│ 15 │ 테스트 코드 작성    │ todo       │ alice    │ medium │
│ 18 │ 버그 수정           │ review     │ charlie  │ high   │
└────┴─────────────────────┴────────────┴──────────┴────────┘
```

### 4.2 작업 생성

```bash
# 간단한 작업 생성
omt task create "새로운 컴포넌트 만들기"

# 상세 정보 포함
omt task create "결제 API 연동" \
  --description="PG사 API를 연동하여 결제 기능 구현" \
  --assignee=bob \
  --priority=high \
  --due=2026-06-01
```

### 4.3 작업 상태 변경

```bash
# 작업 시작
omt task start 15

# 작업 완료
omt task done 15

# 상태만 변경
omt task update 15 --status=review
```

---

## 5. 코드 리뷰

### 5.1 리뷰 요청

```bash
# 변경된 파일 리뷰 요청
omt review --files=src/**/*.ts

# 특정 이슈와 연결
omt review --files=src/**/*.ts --issue=123

# 커버리지 포함
omt review --files=src/**/*.ts --coverage
```

### 5.2 리뷰 결과 확인

```bash
# 리뷰 상태 확인
omt review status 456

# 상세 결과
omt review result 456

# 마크다운으로 저장
omt review result 456 --format=markdown --output=review.md
```

---

## 6. 팀 협업

### 6.1 팀 현황 확인

```bash
# 전체 팀 현황
omt team status

# 프로젝트별
omt team status --project=my-webapp

# 온라인 멤버만
omt team status --online
```

### 6.2 작업 할당

```bash
# 작업 할당
omt task assign --to=alice --task="API 문서 작성"

# 할당 확인
omt task list --assignee=alice
```

---

## 7. Git 사용 (AI 코드 푸시)

### 7.1 푸시 정책 확인

```bash
# 현재 프로젝트의 푸시 정책 확인
omt git policy
```

**출력 예시:**

```
Project: my-webapp
┌─────────────────────┬─────────┬──────────┐
│ Policy              │ Status  │ Branch   │
├─────────────────────┼─────────┼──────────┤
│ require-cli-push    │ enabled │ *        │
│ require-review      │ enabled │ main     │
│ block-force-push    │ enabled │ main     │
│ branch-protection   │ enabled │ main     │
└─────────────────────┴─────────┴──────────┘
```

### 7.2 AI 생성 코드 푸시

```bash
# 변경 사항 확인
omt git status

# AI가 생성한 코드로 커밋 (자동 메시지)
omt commit --auto-message

# CLI를 통한 푸시 (정책 검증 포함)
omt push --ai-generated

# 충돌 확인 후 푸시
omt push --check-conflicts
```

**푸시 흐름:**

```
omt commit --auto-message
  ↓
AI가 커밋 메시지 자동 생성
  ↓
omt push --ai-generated
  ↓
[정책 검증]
  - require-cli-push: ✓ 통과
  - 충돌 확인: ✓ 통과
  → 푸시 성공
```

### 7.3 직접 Git 푸시 시도 시 (차단됨)

```bash
# 직접 git push 시도 (CLI 없이)
git push origin main

# 결과 (거부됨)
remote: Pushing directly is not allowed.
remote: Please use: omt push --ai-generated
remote: 
remote: This project requires AI-generated code to be pushed via OMT CLI.
remote: Run 'omt git policy' for details.
```

### 7.4 PR 생성

```bash
# PR 생성 (AI가 설명 자동 생성)
omt pr create --base=main --head=feature/auth --auto-message

# 제목 지정
omt pr create --base=main --head=feature/payment --title="결제 기능 추가"
```

---

## 8. 문서 생성

### 8.1 API 문서 생성

```bash
# API 문서 생성
omt docs generate --type=api --output=docs/api.md

# HTML로
omt docs generate --type=html --output=docs/index.html
```

### 8.2 변경 로그

```bash
# 변경 로그 생성
omt docs changelog --from=v1.0.0 --to=v1.1.0

# latest까지
omt docs changelog --from=v1.0.0
```

### 8.3 README 업데이트

```bash
# 프로젝트 README 자동 업데이트
omt docs update-readme
```

---

## 9. 설정 관리

### 9.1 설정 확인

```bash
# 전체 설정
omt config show

# 특정 설정만
omt config show --key=api.baseUrl
```

### 9.2 설정 변경

```bash
# 출력 형식 변경
omt config set output.format json

# 기본 AI 변경
omt config set ai.default claude-3.5-sonnet

# 프로젝트 변경
omt config set project.current my-webapp
```

---

## 10. 인증

### 10.1 로그인

```bash
# 이메일/비밀번호
omt auth login --email=user@example.com --password=xxxxx

# API 키
omt auth login --api-key=sk-xxxxx
```

### 10.2 로그아웃

```bash
omt auth logout
```

---

## 자주 사용하는 명령어 모음

### 개발 시작 시

```bash
omt init my-project --template=react --git
omt ai use claude-3.5-sonnet
omt harness show
```

### 매일 아침

```bash
omt task list --status=todo
omt team status
omt git status
```

### AI 작업 요청

```bash
omt ai task "이 코드를 리뷰해주세요"
omt ai parallel --agents=claude,gpt4 --task="최적화 제안" --compare
```

### 코드 푸시 전

```bash
omt harness validate --fix
omt commit --auto-message
omt push --ai-generated
omt pr create --base=main --auto-message
```

### 작업 관리

```bash
omt task list
omt task create "새 작업" --priority=high
omt task start 15
omt task done 15
```

---

## 문제 해결

### 예상치 못한 동작

```bash
# 디버그 모드로 실행
omt --debug ai task "..."

#.verbose 모드
omt -v task list
```

### 설정 초기화

```bash
# 설정 초기화 (주의: 모든 설정 삭제)
omt config reset
```

### 도움말

```bash
# 전역 도움말
omt --help

# 명령어 도움말
omt ai --help
omt task create --help
```

---

**문서 버전**: 1.0.0  
**최종 업데이트**: 2026년 5월 15일  
**작성자**: Sisyphus (AI Agent)