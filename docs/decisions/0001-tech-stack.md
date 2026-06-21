# ADR-0001: 기술 스택 및 데이터 저장 방식

- **상태**: Accepted
- **날짜**: 2026-06-21 / **개정**: 2026-06-22 (FSD pages 레이어 제거·서버 모듈 배치·프로필 스키마 unknown 명문화)
- **관련**: [PRD](../PRD.md), [구현 계획](../plans/2026-06-21-cufit-mvp.md)

## Context

Cufit MVP는 "정부 혜택 초개인화 큐레이션" 제품이다. 제약·전제:

- **타깃 n=1**(작성자 본인), 도메인은 육아/출산 한정.
- **큐레이션 = AI 실시간 검색**으로 결정 (수기 DB 아님). 사용자가 의도와 트레이드오프를 인지하고 내린 결정.
- 가치 제안의 핵심은 **신뢰**(정확성·최신성·출처).
- 작성자는 Next.js/TS/Tailwind에 익숙(sungbok-web). 새로 배울 의지 있음.

## Decision

| 항목 | 선택 |
|---|---|
| 앱 프레임워크 | **Next.js 15 (App Router) + TypeScript + Tailwind CSS** |
| 큐레이션 엔진 | **Claude API `claude-opus-4-8`** + `web_search` 서버 도구 + `output_config.format`(구조화 출력) |
| 큐레이션 호출 방식 | **2단계** — ①web_search(free-form, 출처 포함) → ②구조화 출력으로 카드화 |
| 프로필 저장 | **로컬 JSON 파일** (`data/profile.json`) |
| 프론트 구조 | **FSD** — `src/` 레이어, **pages 레이어 없음**(Next `app/`이 라우트별 조립 겸함) |
| 프로필 스키마 | **optional 필드(unknown≠false)** — 미답은 undefined로 저장 |
| 배포 단위 | **단일 Next 앱** (모노레포 아님) |
| API 키 | **서버(route handler)에만** — 클라이언트 직접 호출 금지 |

## 근거

- **Claude + web_search**: 작성자가 실제 경험상 정부 제도 검색 정확도가 높았고(육아기 단축급여 사례), 검색 결과를 **출처 인용과 함께** 반환 → "출처 노출" 신뢰 장치가 엔진에 내장. 별도 검색 인프라 불필요.
- **2단계 호출**: 구조화 출력은 인용(citations)과 비호환(400)인데 web_search는 인용을 생성 → 한 번에 결합 불가. 2단계로 충돌을 원천 회피(검증 부담 제거). 비용은 호출 2회지만 n=1엔 무방.
- **JSON 파일**: 저장 대상은 사용자 1명·레코드 1개·질의 불필요. DB가 빛나는 조건(다수 레코드·검색·동시쓰기)이 전무 → DB는 과설계. "단순함 우선".
- **단일 Next 앱**: Route Handler가 곧 백엔드. 프론트/백엔드 분리는 폴더(FSD `src/` vs `app/api`)로 충분히 달성. 배포 단위 1개라 모노레포는 오버헤드.
- **FSD(pages 레이어 없음)**: 프론트 베스트 프랙티스. Next `app/`이 FSD pages(라우트별 조립) 역할을 겸하므로 별도 pages/screens 레이어를 두지 않음 — `src/pages`가 Next Pages Router와 충돌하는 문제도 회피. 서버 모듈은 층을 지켜 배치(인프라=shared, 엔티티 영속화=entities/api, 도메인 서버로직=features/server).
- **프로필 스키마 optional(unknown≠false)**: 미답 필드를 undefined(미상)로 저장. false/0 기본값으로 채우면 큐레이션이 자격을 오판정(예: 맞벌이 아님으로 단정)할 수 있어 신뢰 목표를 해치기 때문.

## 고려했으나 기각한 대안

- **수기 큐레이션 DB**: 신뢰 최대지만 MVP 속도/범위에 부적합. 작성자가 AI 검색을 선택.
- **지금 SQLite/Postgres 도입**: n=1엔 과설계. JSON으로 충분.
- **단일 호출(web_search + 구조화출력)**: 인용 충돌(400) 위험 → 2단계로 회피.
- **모노레포(now)**: 배포 단위 1개라 이득 없음. workspaces·빌드 파이프라인 오버헤드만.
- **MariaDB/MySQL(미래 DB)**: 작성자에게 익숙하나, 제품 데이터 모양(반정형 프로필=JSONB, 자격조건=range, 미래 임베딩 매칭=pgvector)엔 Postgres가 더 적합 → 미래 DB 후보는 Postgres.

## Consequences

**장점**: 가장 빠른 MVP, 인프라 0, 익숙한 스택, 신뢰 장치(출처) 내장.

**한계/리스크**:
- web_search 포함 호출의 비용·지연 (n=1엔 무방, 확장 시 캐싱·모델 티어 재검토).
- JSON 파일은 멀티유저 불가 — 확장 시 마이그레이션 필요(구조 단순해 저비용).
- AI 검색은 오류 가능 → 신뢰 규칙(출처 필수·"확인 필요" 표시·빈 결과 정직)으로 1차 방어.
- 구조화출력 SDK 표면(`messages.parse`/`zodOutputFormat`/`parsed_output`)이 SDK 버전에 따라 다를 수 있음 → 구현 전 검증 스파이크(계획 Task 2.5)로 확정, 불일치 시 수동 `output_config.format`로 폴백.

## 후속 결정 트리거

- **멀티유저 전환** → 관리형 **Postgres(Supabase 우선: Postgres + Auth + RLS)**. 소득 등 민감정보 암호화·RLS 포함 보안 ADR 동반. (별도 ADR)
- **2번째 배포 단위**(모바일 앱 / 독립 백엔드 서비스) 등장 → **모노레포**(`apps/web` + `apps/api` + `packages/shared`). (별도 ADR)
