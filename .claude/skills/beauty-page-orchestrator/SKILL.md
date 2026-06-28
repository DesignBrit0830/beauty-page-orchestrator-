---
name: beauty-page-orchestrator
description: 뷰티 제품 상세페이지 제작 파이프라인 총괄 오케스트레이터. 제품 정보를 입력받아 전략→카피→HTML→QA 순서로 에이전트 팀을 조율해 완성형 상세페이지를 자동 생성한다. '상세페이지 만들어줘', '뷰티 상세페이지 시작', '제품 페이지 만들어줘', '상세페이지 다시 만들어줘', '상세페이지 수정해줘', '결과 개선해줘' 등 뷰티 상세페이지 제작 전반 요청 시 반드시 이 스킬을 사용할 것. 단순 질문에는 사용하지 않는다.
---

# beauty-page-orchestrator

## 목적

뷰티 제품 상세페이지를 처음부터 끝까지 자동으로 생성하는 파이프라인.
4명의 에이전트 팀이 순차 협업하여 완성형 HTML 파일을 산출한다.

## 실행 모드: 파이프라인 (에이전트 팀)

```
beauty-strategist → beauty-copywriter → beauty-html-builder → beauty-qa
```

## Phase 0: 컨텍스트 확인

시작 전 `_workspace/` 폴더 존재 여부 확인:

| 상황 | 실행 모드 |
|------|----------|
| `_workspace/` 없음 | **초기 실행** — 전체 파이프라인 실행 |
| `_workspace/` 있음 + 부분 수정 요청 | **부분 재실행** — 해당 에이전트만 재호출 |
| `_workspace/` 있음 + 새 제품 정보 제공 | **새 실행** — 기존 폴더를 `_workspace_prev/`로 이동 후 전체 재실행 |

## Phase 1: 제품 정보 수집

사용자로부터 다음 정보를 확인한다 (없으면 질문):

```
필수:
- 제품명
- 브랜드명
- 제품 카테고리 (스킨케어/메이크업/헤어케어/바디케어)
- 핵심 특장점 또는 성분 (1~3가지)

선택 (없으면 카테고리 기본값 사용):
- 패키지 컬러 또는 브랜드 컬러
- 수상 이력 또는 판매 수치
- 타겟 고객 힌트
- 특별히 강조하고 싶은 섹션
```

## Phase 2: beauty-strategist 실행

**역할:** 제품 분석 → 섹션 구조 + 컬러 시스템 + 디자인 브리프 산출
**스킬:** `beauty-strategy`
**출력:** `_workspace/01_strategy.md`

에이전트 호출:
```
Agent(
  subagent_type: "beauty-strategist",
  model: "opus",
  prompt: "제품 정보를 분석하여 _workspace/01_strategy.md를 생성하라. [제품 정보 전달]"
)
```

완료 확인: `_workspace/01_strategy.md` 존재 여부

## Phase 3: beauty-copywriter 실행

**역할:** 전략 브리프 기반 섹션별 카피 전체 작성
**스킬:** `beauty-copywriting`
**입력:** `_workspace/01_strategy.md`
**출력:** `_workspace/02_copy.md`

에이전트 호출:
```
Agent(
  subagent_type: "beauty-copywriter",
  model: "opus",
  prompt: "_workspace/01_strategy.md를 읽고 _workspace/02_copy.md를 생성하라."
)
```

완료 확인: `_workspace/02_copy.md` 존재 여부

## Phase 4: beauty-html-builder 실행

**역할:** 전략 + 카피 기반 HTML/CSS 완성형 파일 생성
**스킬:** `beauty-html-build`
**입력:** `_workspace/01_strategy.md` + `_workspace/02_copy.md`
**출력:** `output/{브랜드명}_{제품명}_detail.html`

에이전트 호출:
```
Agent(
  subagent_type: "beauty-html-builder",
  model: "opus",
  prompt: "_workspace/01_strategy.md와 _workspace/02_copy.md를 읽고 output/ 폴더에 HTML 파일을 생성하라."
)
```

완료 확인: `output/` 폴더에 HTML 파일 존재 여부

## Phase 5: beauty-qa 실행

**역할:** HTML 파일 품질 검토 및 이슈 리포트 작성
**입력:** `_workspace/01_strategy.md` + `_workspace/02_copy.md` + HTML 파일
**출력:** `_workspace/03_qa_report.md`

에이전트 호출:
```
Agent(
  subagent_type: "beauty-qa",
  model: "opus",
  prompt: "생성된 HTML 파일과 _workspace/ 파일들을 교차 비교하여 _workspace/03_qa_report.md를 작성하라."
)
```

QA 결과에 따른 분기:
- **PASS** → Phase 6 진행
- **NEEDS FIX** → beauty-html-builder 재호출 (수정 지침 전달), 1회 재검토

## Phase 6: 최종 결과 보고

사용자에게 보고:
```
✅ 상세페이지 생성 완료

📄 파일: output/{브랜드명}_{제품명}_detail.html
📋 QA: _workspace/03_qa_report.md

[섹션 구성 요약]
[주요 컬러 시스템]
[개선 제안 (있을 경우)]
```

## 에러 핸들링

| 에러 상황 | 처리 방식 |
|----------|----------|
| 제품 정보 부족 | Phase 1에서 질문으로 보완 |
| 에이전트 산출물 미생성 | 해당 Phase 1회 재실행 |
| QA NEEDS FIX 2회 반복 | 이슈 목록과 함께 사용자에게 수동 검토 요청 |
| 파일 쓰기 실패 | 오류 내용 보고 후 중단 |

## 데이터 전달 프로토콜

- **파일 기반**: 모든 산출물은 `_workspace/` 또는 `output/`에 저장
- **파일명 컨벤션**: `{phase번호}_{내용}.{ext}` (예: `01_strategy.md`)
- **중간 파일 보존**: `_workspace/`는 삭제하지 않음 (사후 검토용)

## 부분 재실행 가이드

| 요청 예시 | 재실행 대상 |
|----------|-----------|
| "카피만 다시 써줘" | Phase 3 (beauty-copywriter) + Phase 4 + Phase 5 |
| "HTML 색상 바꿔줘" | Phase 4 (beauty-html-builder) + Phase 5 |
| "전략부터 다시" | Phase 2~5 전체 |
| "QA 이슈 수정해줘" | Phase 4 (수정 지침 포함) + Phase 5 |

## 테스트 시나리오

**정상 흐름:**
- 입력: "바이오던스 콜라겐 세럼 미스트, 스킨케어, 핑크, 콜라겐 243Da + 젤리 기술"
- 기대: strategy → copy → HTML → QA PASS → output/ 파일 생성

**에러 흐름:**
- 입력: 제품명만 제공 (성분/카테고리 없음)
- 기대: Phase 1에서 추가 정보 질문 → 답변 후 재시작
