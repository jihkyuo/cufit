# Cufit — 구현 핸드오프 (START HERE)

> 이 문서는 **새 Claude 세션이 구현을 이어받기 위한 진입점**입니다. 작성 시점(2026-06-22)에 기획·설계·구현 계획은 완료됐고 **코드는 아직 없습니다.**

## 1. 이 프로젝트가 뭔가
정부 혜택(MVP: 육아/출산)을 사용자 프로필 조건에 맞춰 **출처와 함께** 큐레이션해 피드에 띄우는 단일 사용자(n=1) 웹앱. 한 줄: "내 조건에 실제로 맞는 정부 혜택만 신뢰성 있게 보여준다."

## 2. 읽는 순서 (구현 전 필독)
1. [PRD.md](PRD.md) — 무엇을·왜 (문제·범위·성공기준·데이터모델·아키텍처)
2. [decisions/0001-tech-stack.md](decisions/0001-tech-stack.md) — 기술 결정과 근거
3. [plans/2026-06-21-cufit-mvp.md](plans/2026-06-21-cufit-mvp.md) — **실제 구현 계획**(태스크별 전체 코드·TDD·검증)

세 문서는 서로 동기화돼 있다. 충돌 시 **계획서가 실행 기준**, 의도는 PRD/ADR로 확인.

## 3. 실행 방식
- 계획서를 **superpowers `subagent-driven-development`**(권장) 또는 `executing-plans` 스킬로 **태스크 순서대로** 구현.
- 계획은 "컨텍스트 0" 기준으로 전체 코드·정확한 경로·인터페이스가 박혀 있으므로 그대로 따르면 된다.
- 로직 모듈은 **RED-first TDD**(계획에 실패 테스트→구현 순서 명시). UI·실제 Claude 호출은 테스트 면제.

## 4. 시작 순서
- **Task 1**부터 순서대로. Task 1은 `pnpm create next-app .` 인데 **빈 디렉토리를 요구**하므로, 계획 Task 1 Step 1대로 `docs/`를 잠시 대피→복귀시킨다(이 핸드오프 포함 docs 전체 보존).
- **Task 2.5(SDK 검증 스파이크)는 Task 8 전에 반드시 선행** — `messages.parse`/`zodOutputFormat`/`parsed_output` 표면을 실제 확인하고, 불일치 시 수동 `output_config.format`로 폴백 확정.

## 5. 전제 조건 (사람이 준비)
- **pnpm**, Node(LTS).
- **`ANTHROPIC_API_KEY`** — 구현 중 `.env.local`에 넣어야 Task 2.5/스모크가 동작(`echo "ANTHROPIC_API_KEY=sk-ant-..." > .env.local`). `.env.local`은 .gitignore 대상.
- 모델은 `claude-opus-4-8` 고정.

## 6. 규칙 (반드시 준수)
- **git**: `git init`·스테이징·커밋·푸시는 **사용자가 명시적으로 지시할 때만**. 계획의 각 "Checkpoint"는 *승인 시에만* 커밋. 미승인 시 변경만 보고.
- **FSD**: import 방향 `app → widgets → features → entities → shared`(역방향 금지). **pages 레이어 없음** — `app/`이 라우트별 조립 겸함.
- **서버 모듈 배치**: 인프라=`shared/api/claude`, 엔티티 영속화=`entities/profile/api`, 도메인 서버로직=`features/*/server`. 전부 `import 'server-only'`. **API 키는 서버에만.**
- **큐레이션 2단계**(검색→구조화) — web_search와 구조화출력을 한 호출에 결합 금지.
- **unknown ≠ false**: 미답 프로필 필드는 undefined(미상). 큐레이션엔 아는 것만 전달.
- **신뢰 규칙**: 출처 없는 카드 제외, 빈 결과 정직, 추측 금지. 카피는 과장·약속 배제.

## 7. 현재 상태 / 첫 행동
- 상태: `docs/`만 존재. 코드·`package.json`·`CLAUDE.md`·git 저장소 **없음**(프로젝트 CLAUDE.md는 계획 Task 2에서 생성).
- 첫 행동: 위 3개 문서를 읽고 → `subagent-driven-development`로 **Task 1**부터 착수.
