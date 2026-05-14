# Oh-My-HarnessTeam (OMT) - CLI와 웹 개요

## 📋 프로젝트 개요

**Oh-My-HarnessTeam (OMT)**는 하네스 엔지니어링 팀의 개발 워크플로우를 최적화하는 통합 개발 도구입니다. CLI와 웹 인터페이스를 통해 팀 협업, AI 개발자 관리, 프로젝트 지침 관리를 지원합니다.

---

## 🎯 OMT의 핵심 목표

1. **개발 워크플로우 자동화**: 반복적인 작업을 CLI 명령어로 간소화
2. **팀 협업 강화**: 웹 대시보드를 통한 실시간 프로젝트 현황 파악
3. **AI 개발자 통합**: 여러 AI 개발자(Claude, GPT, Gemini 등)를 하나의 인터페이스로 관리
4. **하네스 지침 관리**: 프로젝트별 개발 가이드라인과 베스트 프랙티스 중앙 관리

---

## 🖥️ OMT CLI (Command Line Interface)

### 역할과 용도

OMT CLI는 **개발자의 터미널에서 직접 실행되는 명령줄 도구**로, 빠르고 효율적인 작업 수행에 최적화되어 있습니다.

### 주요 기능

#### 1. 프로젝트 초기화 및 설정

```bash
# 새 프로젝트 초기화
omt init

# 하네스 지침 템플릿 적용
omt harness apply --template=web-app

# 프로젝트 설정 확인
omt config show
```

**용도**:

- 새 프로젝트 시작 시 표준 구조 자동 생성
- 팀 표준 하네스 지침 자동 적용
- 프로젝트별 설정 관리

#### 2. AI 개발자 관리

```bash
# AI 개발자 목록 확인
omt ai list

# 특정 AI 개발자 선택
omt ai use claude-3.5-sonnet

# AI 개발자에게 작업 요청
omt ai task "Add user authentication feature"

# 여러 AI 개발자 동시 작업
omt ai parallel --agents=claude,gpt4 --task="Review code quality"
```

**용도**:

- 프로젝트에 사용할 AI 개발자 선택 및 전환
- AI 개발자에게 작업 할당 및 실행
- 여러 AI의 결과 비교 및 병합

#### 3. 하네스 지침 관리

```bash
# 하네스 지침 조회
omt harness show

# 특정 지침 검색
omt harness search "coding convention"

# 지침 업데이트
omt harness update --file=.agent/project-guidelines.md

# 지침 검증
omt harness validate
```

**용도**:

- 프로젝트 가이드라인 빠른 참조
- 지침 준수 여부 자동 검증
- 팀 표준 지침 동기화

#### 4. 코드 리뷰 및 품질 관리

```bash
# 코드 리뷰 요청
omt review --files=src/**/*.ts

# 특정 이슈와 연결된 코드 리뷰
omt review --issue=123 --coverage

# 자동 코드 품질 검사
omt lint --fix

# 테스트 실행
omt test --coverage
```

**용도**:

- AI 기반 자동 코드 리뷰
- GitHub 이슈와 코드 변경사항 매칭
- 코드 품질 자동 검증

#### 5. 팀 협업 기능

```bash
# 팀 현황 확인
omt team status

# 작업 할당
omt task assign --to=alice --task="Implement payment API"

# 작업 진행 상황 업데이트
omt task update --id=42 --status=in-progress

# 팀원 작업 목록 확인
omt task list --assignee=bob
```

**용도**:

- 팀원별 작업 할당 및 추적
- 작업 진행 상황 실시간 업데이트
- 팀 전체 작업 현황 파악

#### 6. Git 통합

```bash
# PR 생성 (AI가 자동으로 설명 생성)
omt pr create --base=main --head=feature/auth

# 커밋 메시지 자동 생성
omt commit --auto-message

# 브랜치 전략 확인
omt git strategy

# 충돌 해결 도움
omt git resolve-conflicts
```

**용도**:

- Git 워크플로우 자동화
- AI 기반 커밋 메시지 및 PR 설명 생성
- 충돌 해결 가이드 제공

#### 7. 문서 생성 및 관리

```bash
# API 문서 자동 생성
omt docs generate --type=api

# README 업데이트
omt docs update-readme

# 변경 로그 생성
omt docs changelog --from=v1.0.0 --to=v1.1.0
```

**용도**:

- 코드 기반 자동 문서 생성
- 프로젝트 문서 최신 상태 유지
- 릴리스 노트 자동 작성

---

## 🌐 OMT 웹 (Web Dashboard)

### 역할과 용도

OMT 웹은 **브라우저 기반 대시보드**로, 프로젝트 전체를 시각적으로 관리하고 팀 협업을 지원합니다.

### 주요 기능

#### 1. 프로젝트 대시보드

**화면 구성**:

- 프로젝트 개요 (진행률, 마일스톤, 주요 지표)
- 최근 활동 타임라인
- 팀원별 작업 현황
- AI 개발자 활동 로그

**용도**:

- 프로젝트 전체 현황 한눈에 파악
- 병목 지점 식별
- 팀 생산성 모니터링

#### 2. AI 개발자 관리 센터

**기능**:

- AI 개발자 목록 및 상태 확인
- 각 AI의 작업 히스토리 조회
- AI 간 작업 결과 비교
- AI 성능 및 비용 분석

**용도**:

- 여러 AI 개발자의 작업 결과 시각적 비교
- AI 사용 패턴 분석 및 최적화
- 비용 대비 효율성 평가

#### 3. 하네스 지침 포털

**기능**:

- 프로젝트 가이드라인 웹 뷰어
- 지침 검색 및 필터링
- 지침 버전 관리 및 히스토리
- 팀원별 지침 접근 권한 관리

**용도**:

- 팀 전체가 동일한 가이드라인 참조
- 지침 변경 이력 추적
- 역할별 맞춤 지침 제공

#### 4. 코드 리뷰 대시보드

**기능**:

- 진행 중인 리뷰 목록
- AI 리뷰 결과 시각화
- 코드 품질 트렌드 차트
- 리뷰 코멘트 관리

**용도**:

- 리뷰 진행 상황 추적
- 코드 품질 개선 추세 파악
- 팀원 간 리뷰 피드백 공유

#### 5. 작업 관리 보드 (Kanban)

**기능**:

- 드래그 앤 드롭 작업 보드
- 작업 상태별 필터링 (To Do, In Progress, Review, Done)
- 작업 할당 및 우선순위 설정
- 스프린트 계획 및 추적

**용도**:

- 시각적 작업 흐름 관리
- 팀 작업 부하 균형 조정
- 스프린트 진행 상황 모니터링

#### 6. 팀 협업 공간

**기능**:

- 팀 채팅 및 토론
- 파일 공유 및 버전 관리
- 회의록 및 의사결정 기록
- 팀 캘린더 및 일정 관리

**용도**:

- 실시간 팀 커뮤니케이션
- 프로젝트 관련 문서 중앙 관리
- 팀 일정 조율

#### 7. 분석 및 리포트

**기능**:

- 프로젝트 진행률 차트
- 팀 생산성 지표
- AI 사용 통계
- 코드 품질 메트릭스

**용도**:

- 데이터 기반 의사결정
- 팀 성과 평가
- 프로세스 개선 포인트 발견

#### 8. 설정 및 관리

**기능**:

- 프로젝트 설정 관리
- 팀원 권한 관리
- AI 개발자 API 키 설정
- 통합 서비스 연결 (GitHub, Slack, Jira 등)

**용도**:

- 프로젝트 환경 구성
- 접근 권한 제어
- 외부 도구 통합

---

## 🔄 CLI와 웹의 상호작용

### 데이터 동기화

```mermaid
graph LR
    A[OMT CLI] -->|작업 실행| B[OMT Server]
    B -->|실시간 업데이트| C[OMT Web]
    C -->|설정 변경| B
    B -->|설정 동기화| A
```

### 사용 시나리오

#### 시나리오 1: 아침 작업 시작

1. **CLI**: `omt status` - 오늘 할 일 확인
2. **웹**: 대시보드에서 팀 전체 현황 파악
3. **CLI**: `omt task start --id=42` - 작업 시작
4. **웹**: 작업 보드에서 상태 자동 업데이트 확인

#### 시나리오 2: 코드 리뷰

1. **CLI**: `omt review --issue=123 --coverage` - 코드 리뷰 요청
2. **웹**: 리뷰 대시보드에서 AI 분석 결과 확인
3. **웹**: 팀원에게 추가 리뷰 요청
4. **CLI**: `omt review status --id=123` - 리뷰 진행 상황 확인

#### 시나리오 3: 하네스 지침 업데이트

1. **웹**: 지침 포털에서 새 가이드라인 작성
2. **CLI**: `omt harness sync` - 로컬에 지침 동기화
3. **CLI**: `omt harness validate` - 현재 코드가 지침 준수하는지 검증
4. **웹**: 팀 전체 지침 준수율 확인

---

## 📊 CLI vs 웹 비교

| 기능         | CLI            | 웹            | 권장 사용 상황          |
| ------------ | -------------- | ------------- | ----------------------- |
| **속도**     | ⚡ 매우 빠름   | 🐢 보통       | CLI: 빠른 작업 실행     |
| **시각화**   | 📊 제한적      | 🎨 풍부함     | 웹: 데이터 분석 및 비교 |
| **자동화**   | 🤖 우수        | 🔧 보통       | CLI: 스크립트 및 CI/CD  |
| **협업**     | 👤 개인 작업   | 👥 팀 협업    | 웹: 팀 커뮤니케이션     |
| **접근성**   | 💻 터미널 필요 | 🌐 브라우저만 | 웹: 비개발자 접근       |
| **오프라인** | ✅ 가능        | ❌ 불가능     | CLI: 네트워크 불안정 시 |

---

## 🎯 사용 권장 사항

### CLI를 사용해야 할 때

- ✅ 빠른 명령 실행이 필요할 때
- ✅ 스크립트나 자동화 워크플로우에 통합할 때
- ✅ 개발 중 즉각적인 피드백이 필요할 때
- ✅ Git 워크플로우와 긴밀하게 연동할 때
- ✅ 키보드만으로 작업하고 싶을 때

### 웹을 사용해야 할 때

- ✅ 프로젝트 전체 현황을 파악할 때
- ✅ 팀원들과 협업하고 소통할 때
- ✅ 데이터를 시각적으로 분석할 때
- ✅ 여러 AI 개발자의 결과를 비교할 때
- ✅ 프로젝트 설정을 관리할 때
- ✅ 비개발자(PM, 디자이너)가 접근할 때

---

## 🚀 시작하기

### CLI 설치

```bash
# npm을 통한 설치
npm install -g @harness-team/omt

# 또는 curl을 통한 설치
curl -fsSL https://omt.harness-eng.com/install.sh | sh

# 설치 확인
omt --version
```

### 웹 접속

```bash
# 로컬 웹 서버 시작
omt web start

# 브라우저에서 자동으로 열림
# http://localhost:3000
```

### 초기 설정

```bash
# 프로젝트 초기화
omt init

# AI 개발자 설정
omt ai setup

# 하네스 지침 적용
omt harness apply --template=default
```

---

## 📚 추가 리소스

- **CLI 문서**: [docs.omt.harness-eng.com/cli](https://docs.omt.harness-eng.com/cli)
- **웹 가이드**: [docs.omt.harness-eng.com/web](https://docs.omt.harness-eng.com/web)
- **API 레퍼런스**: [api.omt.harness-eng.com](https://api.omt.harness-eng.com)
- **GitHub**: [github.com/harness-team/omt](https://github.com/harness-team/omt)

---

**최종 업데이트**: 2026년 5월 14일  
**버전**: 1.0.0  
**작성자**: Bob (AI Assistant)
