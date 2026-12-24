# Knowledge and decision management

Effective: 2026-12-24. Documentation only; no implementation, execution or acceptance status is changed.

## Project purpose

독자 가치와 재현 가능한 제작·운영

## Knowledge workflow

Maintain the project knowledge base using Markdown and linked decisions: **목표 → 질문 → 근거 → 판단 → 검증 → 교훈**.

- Goal: record the project's intended outcome and scope.
- Question: state the specific decision before investigating it.
- Evidence: link to original sources, versioned code, test inputs and outputs; distinguish observations, inference and uncertainty.
- Decision: record alternatives, rationale, limitations and approval requirements. Do not infer acceptance from planning or commentary.
- Verification: predeclare acceptance criteria and independent expected results. Preserve failed cases and their original conditions.
- Lesson: record what was demonstrated, its scope, and what must be checked before reuse.

## Project-specific use

- 핵심 질문: 정확한 출처·편집 과정을 유지하면서 독자 가치와 효율을 높일 수 있는가?
- 근거 연결: 주제·출처·주장·검증·승인·발행·성과 연결
- 검증 기준: 출처 오류 검사, 검수 통과 및 실제 발행·성과 확인
- 다음 검토: 동일 제작 흐름의 병목과 검수 실패를 기록
- 경계: 자동 초안과 승인된 발행을 구분한다.

## Source of truth

Git retains versioned code, original evidence and approved decisions. Obsidian is the linked knowledge and reasoning layer, not a replacement for repository contracts or original results. Operational dashboards show current execution state, not evidence of acceptance. Do not store credentials or private material in shared repositories. Never change or execute code, deploy, trade, publish or relax acceptance criteria solely because a knowledge note proposes it; existing project approval and operating rules remain authoritative.
