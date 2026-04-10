---
created: 2026-04-10 00:00
status: planning
priority: 🔥
context: "#work"
tags:
  - project
  - agentic
  - automation
  - AI
aliases:
  - 에이전틱 브레인
  - Agentic Brain
---

# Agentic Brain: Agentic Ecosystem

> [!abstract] Vision
> Obsidian vault를 **수동적 저장소**에서 **능동적으로 사고하고, 처리하고, 연결하고, 행동하는 에이전틱 시스템**으로 진화시킨다. GTD+PARA 방법론 위에 AI 에이전트 레이어를 구축하여 지식관리의 완전 자동화를 실현한다.

---

## 1. 현재 상태 분석

### 1.1 보유 인프라
| 구성요소 | 현황 | 에이전트 활용 가능성 |
|---------|------|-------------------|
| GTD 워크플로우 | Inbox → Process → Organize → Review | Curator Agent로 자동 분류 |
| Templater | 템플릿 자동 생성 (daily, capture, review) | Agent 트리거 포인트 |
| Dataview | 쿼리 기반 데이터 시각화 | Agent 상태 대시보드 |
| CustomJS | JavaScript 확장 (현재 빈 상태) | Agent 로직 브릿지 |
| QuickAdd | 매크로 & 빠른 캡처 | Agent 입력 인터페이스 |
| GitHub Actions | vault-action.yml (자동 커밋) | 스케줄 기반 Agent 실행 |
| Periodic Notes | Daily/Weekly/Monthly/Quarterly/Annual | 자동 리뷰 생성 |

### 1.2 자동화 접점 (Automation Touchpoints)
```
[외부 소스] → [Capture] → [11_Inbox] → [GTD 분류] → [각 폴더 라우팅]
                  ↑                          ↑                ↑
             Connector Agent          Curator Agent     Librarian Agent
```

---

## 2. 아키텍처 설계

### 2.1 시스템 레이어

```
┌─────────────────────────────────────────────────────┐
│                   Meta Layer                         │
│        자기 개선 / 학습 / 전략 최적화                    │
├─────────────────────────────────────────────────────┤
│                                                      │
│     ┌─────────────────────────────────────┐          │
│     │         🧠 Cortex (대뇌)             │          │
│     │     Central Orchestrator Agent       │          │
│     └──────────┬──────────────────────────┘          │
│                │                                     │
│  ┌─────────────┼─────────────────────────────┐      │
│  │   Processing Layer - Specialized Agents    │      │
│  │                                            │      │
│  │  📥 Curator   📚 Librarian   📊 Analyst   │      │
│  │  (큐레이터)    (사서)         (분석가)       │      │
│  │                                            │      │
│  │  🎯 Strategist  🔗 Connector  👁 Sentinel  │      │
│  │  (전략가)        (연결자)      (감시자)      │      │
│  └────────────────────────────────────────────┘      │
│                │                                     │
├────────────────┼─────────────────────────────────────┤
│  Memory Layer  │  Obsidian Vault + Vector DB         │
├────────────────┼─────────────────────────────────────┤
│  Action Layer  │  MCP Servers + External APIs        │
└────────────────┴─────────────────────────────────────┘
```

### 2.2 에이전트 간 통신 구조

```
Cortex (대뇌)
  ├── 이벤트 버스: 에이전트 간 메시지 라우팅
  ├── 상태 관리: 각 에이전트의 실행 상태 추적
  ├── 스케줄러: 주기적 작업 관리
  └── 컨텍스트 공유: 글로벌 컨텍스트 유지
```

---

## 3. 에이전트 상세 설계

### 3.1 📥 Curator Agent (큐레이터)
> **역할**: Inbox 자동 처리 및 GTD 분류

| 항목 | 내용 |
|------|------|
| **입력** | `11_Inbox`에 새로 생성된 노트 |
| **처리** | 내용 분석 → GTD 규칙 적용 → 메타데이터 추출 |
| **출력** | 분류된 노트 (폴더 이동 + 메타데이터 업데이트) |
| **트리거** | 파일 생성 이벤트 / 수동 호출 / 스케줄 |

**GTD 자동 분류 로직:**
```
새 노트 도착
  ├── 2분 이내 처리 가능? → 즉시 처리 태그 + 알림
  ├── 프로젝트 관련? → 131_Active로 이동 + 프로젝트 링크
  ├── 일정 관련? → Calendar 이벤트 생성 제안
  ├── 위임 필요? → waiting 태그 + 담당자 설정
  ├── 참고자료? → 31_Bear 또는 52_Reference로 이동
  └── 미래 아이디어? → 133_Someday로 이동
```

**기술 스택**: MCP (Filesystem) + Claude API (분류 추론)

---

### 3.2 📚 Librarian Agent (사서)
> **역할**: 지식 관리 및 연결 자동화

| 항목 | 내용 |
|------|------|
| **입력** | Bear/Literature의 미처리 노트 |
| **처리** | 요약 → 키워드 추출 → 연관 노트 탐색 → 백링크 생성 |
| **출력** | 가공된 노트 + MOC 업데이트 + 연결 그래프 |
| **트리거** | 노트 상태 변경 / 주기적 스캔 |

**지식 파이프라인:**
```
31_Bear (가공 대기)
  → 내용 분석 및 요약
  → 키워드/태그 자동 추출
  → 관련 노트 검색 (의미적 유사도)
  → 32_Literature (가공 완료)
  → 충분히 검증된 지식
  → 33_Permanent (영구 보관)
  → 34_MOC 자동 업데이트
```

**핵심 기능:**
- 의미적 유사도 기반 노트 연결 (Vector Embedding)
- MOC 자동 생성 및 유지보수
- 지식 갭 식별 및 학습 제안
- 중복 노트 탐지 및 병합 제안

**기술 스택**: Vector DB (ChromaDB/Local) + Claude API + Obsidian MCP

---

### 3.3 📊 Analyst Agent (분석가)
> **역할**: 리뷰 자동화 및 메트릭 분석

| 항목 | 내용 |
|------|------|
| **입력** | Daily notes의 메트릭 데이터 (물섭취, 집중시간, 운동, 독서) |
| **처리** | 트렌드 분석 → 패턴 식별 → 인사이트 생성 |
| **출력** | 자동 생성된 리뷰 초안 + 차트 데이터 |
| **트리거** | Periodic Notes 생성 시 / 스케줄 |

**리뷰 자동화:**
```
Daily  → 전일 대비 메트릭 변화, 미완료 태스크 캐리오버
Weekly → 주간 트렌드, 목표 달성률, 다음 주 제안
Monthly → 월간 패턴, 습관 분석, 전략 조정
Quarterly → 분기 목표 리뷰, 방향성 재설정
Annual → 연간 회고, 성장 지표, 다음해 비전
```

**기술 스택**: Dataview API + Chart.js + Claude API

---

### 3.4 🎯 Strategist Agent (전략가)
> **역할**: 프로젝트 관리 및 스프린트 최적화

| 항목 | 내용 |
|------|------|
| **입력** | 프로젝트 노트, 스프린트 DB, 태스크 목록 |
| **처리** | 우선순위 산정 → 스프린트 계획 → 진행 추적 |
| **출력** | 스프린트 보드 업데이트 + 블로커 알림 + 진행 리포트 |
| **트리거** | 스프린트 주기 / 태스크 상태 변경 |

**핵심 기능:**
- 아이젠하워 매트릭스 기반 자동 우선순위
- Notion DB ↔ Obsidian 양방향 동기화
- 블로커 자동 감지 및 해결 제안
- 스프린트 번다운 차트 자동 생성

**기술 스택**: Notion MCP Server + Claude API

---

### 3.5 🔗 Connector Agent (연결자)
> **역할**: 외부 시스템 통합 및 데이터 동기화

**통합 대상:**
| 서비스 | 연동 방식 | 용도 |
|--------|----------|------|
| GitHub | MCP Server | 코드 프로젝트, 이슈, PR 추적 |
| Notion | MCP Server / API | 프로젝트 DB 양방향 동기화 |
| Calendar | CalDAV / API | 일정 관리 연동 |
| Web | Web Search MCP | 리서치, 콘텐츠 큐레이션 |
| Email | IMAP / API | 인박스 캡처 자동화 |

---

### 3.6 👁 Sentinel Agent (감시자)
> **역할**: 시스템 모니터링 및 이벤트 기반 자동화

**모니터링 대상:**
- 파일 시스템 변경 감지 (새 노트, 수정, 삭제)
- vault 일관성 검사 (깨진 링크, 고아 노트, 메타데이터 누락)
- 에이전트 상태 헬스체크
- 스케줄 기반 트리거 (cron)

**기술 스택**: GitHub Actions (스케줄) + Claude Code Hooks + FS Watch

---

### 3.7 🧠 Cortex (대뇌) - Central Orchestrator
> **역할**: 모든 에이전트를 조율하는 중앙 두뇌

**핵심 책임:**
1. **오케스트레이션**: 에이전트 실행 순서 및 의존성 관리
2. **컨텍스트 관리**: 전역 상태 및 에이전트 간 정보 공유
3. **의사결정**: 모호한 상황에서의 판단 (사용자 개입 요청 포함)
4. **자기 개선**: 에이전트 성능 모니터링 및 전략 최적화
5. **자연어 인터페이스**: 사용자와의 대화형 상호작용

**실행 모드:**
```
Interactive Mode  → 사용자 명령에 의한 실행
Scheduled Mode    → 스케줄 기반 자동 실행
Event-Driven Mode → 이벤트 트리거 기반 반응형 실행
Autonomous Mode   → 완전 자율 판단 및 실행 (최종 단계)
```

---

## 4. 기술 스택

### 4.1 AI 백본
| 모델 | 용도 | 비용 효율 |
|------|------|----------|
| Claude Opus | 복잡한 추론, 전략적 판단, 아키텍처 결정 | 핵심 판단에만 사용 |
| Claude Sonnet | 일반 처리, 분류, 요약, 코드 생성 | 주력 워크로드 |
| Claude Haiku | 빠른 분류, 메타데이터 추출, 트리거 판단 | 대량 처리 |

### 4.2 MCP 서버 구성
```
┌─────────────────────────────────────────────┐
│              MCP Server Layer                │
├─────────────┬──────────────┬────────────────┤
│ Filesystem  │ Obsidian     │ GitHub         │
│ Server      │ Server       │ Server         │
├─────────────┼──────────────┼────────────────┤
│ Notion      │ Web Search   │ Browser        │
│ Server      │ Server       │ Server         │
├─────────────┼──────────────┼────────────────┤
│ SQLite      │ Memory       │ Custom         │
│ Server      │ Server       │ Servers        │
└─────────────┴──────────────┴────────────────┘
```

### 4.3 인프라
- **Agent Framework**: Claude Agent SDK / Custom Orchestration Layer
- **State Management**: SQLite (에이전트 상태) + JSON (설정)
- **Vector Store**: ChromaDB (로컬) 또는 Pinecone (클라우드)
- **Scheduling**: GitHub Actions (원격) + Cron (로컬)
- **Event Bus**: File watcher + Webhook + Claude Code Hooks

---

## 5. Vault 구조 확장

```
Overview/
  ├── 1_Concentrate/
  │     ├── 11_Inbox/          ← Curator Agent 감시 영역
  │     └── 12_Projects/
  │           ├── 131_Active/  ← Strategist Agent 관리
  │           ├── 132_Sprint-DB/
  │           └── 133_Someday/
  ├── 2_Area/                  ← Analyst Agent 메트릭 연동
  ├── 3_Knowledge/
  │     ├── 31_Bear/           ← Librarian Agent 파이프라인 입구
  │     ├── 32_Literature/     ← Librarian Agent 가공 결과
  │     ├── 33_Permanent/      ← Librarian Agent 최종 산출물
  │     └── 34_MOC/            ← Librarian Agent 자동 생성
  ├── 4_Review/                ← Analyst Agent 자동 생성
  ├── 5_Archive/
  │     └── 53_Calendar/       ← Analyst Agent 데이터 소스
  └── 9_System/
        ├── 91_Templates/      ← Agent 템플릿 확장
        ├── 92_Scripts/
        │     └── CustomJS/    ← Agent 로직 브릿지
        ├── 93_Assets/
        ├── 94_History/
        └── 95_Agentic/        ← [신규] 에이전트 시스템 전용
              ├── agents/      # 에이전트 설정 및 프롬프트
              ├── state/       # 에이전트 상태 저장
              ├── logs/        # 실행 로그
              └── dashboard.md # 에이전트 대시보드
```

---

## 6. 구현 로드맵

### Phase 0: Planning & Design (현재) ✅
- [x] 현재 인프라 분석
- [x] 아키텍처 설계
- [x] 에이전트 역할 정의
- [x] 로드맵 수립

### Phase 1: Foundation (기반 구축)
> 목표: 첫 번째 동작하는 에이전트 시스템

- [ ] `95_Agentic` 폴더 구조 생성
- [ ] MCP 서버 환경 구성 (Filesystem, Obsidian)
- [ ] Claude Code Hooks 기본 설정
- [ ] **Curator Agent v1** 구현
  - [ ] Inbox 파일 감지
  - [ ] GTD 규칙 기반 자동 분류
  - [ ] 메타데이터 자동 추출
- [ ] 기본 대시보드 구성 (Dataview)

### Phase 2: Core Intelligence (핵심 지능)
> 목표: 지식 관리와 리뷰 자동화

- [ ] **Librarian Agent v1** 구현
  - [ ] Bear → Literature 파이프라인
  - [ ] 자동 요약 및 키워드 추출
  - [ ] 백링크 자동 생성
- [ ] **Analyst Agent v1** 구현
  - [ ] Daily note 메트릭 수집
  - [ ] Weekly review 자동 초안 생성
  - [ ] 트렌드 차트 자동 생성
- [ ] Vector embedding 파이프라인 구축
- [ ] 에이전트 간 기본 통신 프로토콜

### Phase 3: Integration & Expansion (통합 확장)
> 목표: 외부 시스템 연동 및 프로젝트 관리 자동화

- [ ] **Strategist Agent v1** 구현
  - [ ] 스프린트 자동 계획
  - [ ] Notion DB 양방향 동기화
- [ ] **Connector Agent v1** 구현
  - [ ] GitHub 연동 (이슈 → Inbox)
  - [ ] Web 리서치 자동화
- [ ] **Sentinel Agent v1** 구현
  - [ ] vault 일관성 검사
  - [ ] 스케줄 기반 자동화 (GitHub Actions)

### Phase 4: Orchestration (오케스트레이션)
> 목표: 중앙 두뇌를 통한 에이전트 조율

- [ ] **Cortex v1** 구현
  - [ ] 에이전트 오케스트레이션 엔진
  - [ ] 글로벌 컨텍스트 관리
  - [ ] 워크플로우 자동화 파이프라인
- [ ] 자연어 인터페이스 (vault와 대화)
- [ ] 에이전트 성능 모니터링 대시보드

### Phase 5: Evolution (진화)
> 목표: 자율적으로 진화하는 지식 시스템

- [ ] Autonomous Mode 활성화
- [ ] 예측 기능 (다음 행동 제안, 일정 최적화)
- [ ] 멀티모달 지원 (이미지, 오디오 캡처 및 분석)
- [ ] 자기 개선 루프 (에이전트 전략 자동 최적화)
- [ ] 개인화 학습 (사용자 패턴 기반 적응)

---

## 7. 핵심 설계 원칙

1. **점진적 자동화 (Incremental Automation)**
   - 한 번에 모든 것을 자동화하지 않는다
   - 각 에이전트를 독립적으로 검증 후 통합

2. **인간 중심 (Human-in-the-Loop)**
   - 중요한 결정은 항상 사용자 확인을 거친다
   - 자동화 수준을 사용자가 제어할 수 있다

3. **투명성 (Transparency)**
   - 모든 에이전트 행동은 로그로 기록된다
   - 대시보드를 통해 실시간 상태를 확인할 수 있다

4. **복원력 (Resilience)**
   - 에이전트 실패 시 안전하게 폴백한다
   - vault 데이터의 무결성을 최우선으로 보장한다

5. **비용 효율 (Cost Efficiency)**
   - 모델 선택을 태스크 복잡도에 맞춘다 (Haiku → Sonnet → Opus)
   - 불필요한 API 호출을 최소화한다

---

## 8. 성공 지표

| 지표 | 목표 |
|------|------|
| Inbox 자동 분류 정확도 | > 90% |
| 리뷰 초안 생성 시간 절감 | > 80% |
| 지식 연결 자동화율 | > 70% |
| 프로젝트 상태 동기화 지연 | < 5분 |
| 일일 수동 vault 관리 시간 | < 10분 |
| 에이전트 시스템 가동률 | > 99% |

---

## 9. 리스크 및 대응

| 리스크 | 영향 | 대응 전략 |
|--------|------|----------|
| API 비용 증가 | 높음 | 모델 티어링, 캐싱, 배치 처리 |
| 잘못된 자동 분류 | 중간 | Human-in-the-Loop, 신뢰도 임계값 |
| vault 데이터 손상 | 높음 | Git 버전 관리, 변경 전 백업 |
| 에이전트 간 충돌 | 중간 | 락 메커니즘, 순차 실행 모드 |
| 외부 API 장애 | 낮음 | 재시도 로직, 그레이스풀 디그레이드 |

---

> [!tip] Next Step
> **Phase 1: Foundation** 시작 - `95_Agentic` 폴더 구조를 생성하고 첫 번째 에이전트(Curator)를 프로토타이핑한다.
