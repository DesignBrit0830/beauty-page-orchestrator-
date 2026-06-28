# beauty-page-orchestrator

뷰티 제품 상세페이지를 **처음부터 끝까지 자동 생성**하는 Claude Code 스킬 세트.
제품 정보만 주면 4명의 에이전트가 순차 협업해 완성형 HTML 상세페이지를 만든다.

## 파이프라인

```
beauty-strategist → beauty-copywriter → beauty-html-builder → beauty-qa
   전략·기획            카피 작성             HTML 제작            품질 검수
```

## 구성

**스킬 (`.claude/skills/`)**
- `beauty-page-orchestrator` — 전체 파이프라인 총괄 (지휘자)
- `beauty-strategy` — 섹션 구조·컬러 시스템·디자인 브리프
- `beauty-copywriting` — 섹션별 헤드라인·카피
- `beauty-html-build` — 모바일 최적화 HTML/CSS 생성

**에이전트 (`.claude/agents/`)**
- `beauty-strategist` / `beauty-copywriter` / `beauty-html-builder` / `beauty-qa`

## 사용법

Claude Code에서:

```
"상세페이지 만들어줘" + 제품 정보
```

예시:
> 바이오던스 콜라겐 세럼 미스트 상세페이지 만들어줘.
> 스킨케어, 핑크 패키지, 콜라겐 243Da + 젤리 기술이 핵심이야

## 설치

이 저장소를 받아 `.claude/` 폴더를 작업 프로젝트 루트에 두면
Claude Code가 스킬과 에이전트를 자동 인식한다.
