# Cufit — PRD (Product Requirements Document)

- **상태**: Draft (브레인스토밍 산출물; 계획·codex 교차검증 반영해 동기화)
- **작성일**: 2026-06-21 / **개정**: 2026-06-22 (진입 UX·데이터 모델·FSD 구조·게이팅 갱신)
- **제품명**: Cufit (큐레이터 + 베네핏 → 큐핏). "fit = 나에게 맞춤"의 이중 의미.
- **한 줄 정의**: 신청해야만 받을 수 있고 기간을 놓치면 손해인 정부 혜택을, 인스타 과장 광고가 아니라 *내 조건에 실제로 맞는 것만* 우선순위·출처와 함께 신뢰성 있게 큐레이션해주는 서비스.

---

## 1. 문제 정의

- 한국엔 정부 지원·혜택이 많지만 **신청해야만** 받을 수 있고(자동 지급 아님), 대부분 **기간제**라 놓치면 손해다.
- 이 정보가 주로 노출되는 경로는 **인스타그램 후킹성 광고** — 누구나 혹할 내용으로 과장돼 있다.
- 막상 깊이 찾아보면 **소득 등 내 조건과 안 맞아** 시간만 손해 본다 → 정부 혜택 정보 전반에 대한 **신뢰 붕괴**.

## 2. 솔루션 / 차별점

- **저마찰 진입 + 초개인화 프로필**: 진입은 **TextArea 한 개**(자유 서술)로 시작 — 허들 0. 그 시드를 AI가 구조화해 프로필을 만들고, 이후 *선택적* 심화 질문으로 점점 정교화. 더 알려줄수록 더 정확한 큐레이션이 제공된다는 점을 알려 자발적 고도화를 유도.
- **신뢰**: 흩어진 정보·과장 광고를 한 곳이 대체. "믿어"가 아니라 **"여기 출처, 직접 확인해봐"** — 카드마다 출처 노출, 추측 단정 금지.
- 시스템은 도메인 비의존(육아·개인사업자·취준생·자취생 등 확장 가능)이나, **MVP는 본인 상황(육아/출산)으로 한정**하고 추후 확장.

## 3. 목표 / 비목표 (Scope)

### MVP 목표
- **도메인**: 육아/출산 한정
- **타깃**: n=1 (작성자 본인) — 루프의 가치를 먼저 증명
- **성공 기준(검증 가능)**: 프로필 기반 큐레이션이 피드에 뜨고, **클릭해 직접 확인했을 때 내 상황·조건에 실제로 부합**하면 성공.

### 범위 IN (MVP)
1. **시드 진입**(TextArea) + 시드 파싱(프로필 자동 생성)
2. *선택적* 심화 질문(설문 카드)으로 프로필 고도화 + 정확도 넛지
3. 큐레이션 피드 — **전용 버튼**("내게 맞는 혜택 찾기")으로 트리거
4. 카드: 제목 / "너에게 맞는 이유" / 마감일(**표시만**) / 출처 링크
5. 신뢰 규칙 (출처 필수, 추측 금지, 빈 결과 정직)

### 범위 OUT (fast-follow / 로드맵)
- 능동 **리마인드 알림**(마감일은 MVP에선 표시만)
- 멀티유저 / 인증
- 도메인 확장(개인사업자 등)
- 프로필 "지속 고도화"의 풀버전 (MVP는 시드 + 1차 심화까지)

## 4. 사용자 시나리오

1. **진입(저마찰)**: `/profile`의 TextArea에 자기 상황을 한 문단으로 서술("서울 강남 거주, 4살·2살 아빠, 셋째 임신 중, 맞벌이") → "시작하기".
2. **자동 프로필 + 고도화**: AI가 시드에서 명시된 필드만 추출(나머지는 미상). 정확도 % 표시 + *선택적* 심화 질문. 답할수록 정확도 ↑(건너뛰어도 됨).
3. **혜택 찾기**: `/`에서 "내게 맞는 혜택 찾기" 버튼 → 큐레이션 → 피드에 카드.
4. **확인**: 카드 클릭 → 출처에서 직접 확인 → "정말 내 조건에 맞네" = 성공.

## 5. 기능 요구사항

### 5.1 프로필 빌더 (시드 우선 + 선택적 고도화)
- **진입 = TextArea 1개.** 자유 서술 → `parseSeed`가 Claude 구조화 출력으로 **명시된 필드만** 추출(미상은 그대로 둠).
- **고도화(선택)**: 남은 미상 필드를 겨냥해 AI가 **선택지형 설문** 생성. 사용자는 클릭/입력으로 응답. 자녀 출생연월 다건은 전용 입력 위젯.
  - `refineProfile(profile, answers) → { profile, questions: Question[], accuracy }`
  - `Question = { id: AllowedId, label, kind: 'single'|'multi'|'free'|'children', options?, help? }` — **`id`는 고정 enum**(임의 id 금지).
- **정확도 넛지**: "정확도 N% — 더 알려줄수록 더 정확한 혜택을 찾아드려요." 고도화는 사용자 선택.

### 5.2 큐레이션 엔진 (2단계)
- `curate(profile) → Card[]`
- **①검색 호출**(web_search, free-form): 정부 출처 검색 → **아는 조건에만** 근거해 자격 판정(미상 항목 의존 자격은 "확인 필요") → *출처 URL을 본문에 명시*. URL은 폴백으로도 수집.
- **②구조화 호출**(`output_config.format`, 검색 없음): ①의 결과 → `Card[]` JSON.
- 2단계 이유: 구조화 출력은 인용(citations)과 비호환(400)인데 web_search는 인용 생성 → 충돌 회피. (→ ADR-0001)

### 5.3 피드 / 카드
- 카드 = 제목 / "너에게 맞는 이유" / 마감일(표시만) / 출처 URL.
- 트리거 = 전용 버튼.

### 5.4 신뢰 규칙 (가치 제안의 핵심)
- 자격 불확실 → **"확인 필요"(`needs_check`)로 명시**, 추측으로 단정 **금지**.
- **출처 URL 없는 항목은 카드에서 제외**.
- 결과 없음 → 카드를 **지어내지 않고** 정직한 빈 상태.

## 6. 데이터 모델

```ts
type Child = { birthYearMonth: string }              // "2022-03" → 연령 자동 도출

// 미답 필드는 undefined(=미상). false/0 기본값으로 채우지 않음(unknown ≠ false).
type Profile = {
  region?: { sido: string; sigungu: string }
  householdSize?: number
  monthlyIncomeManwon?: number
  dualIncome?: boolean
  children?: Child[]                                 // undefined=미상, []=자녀 없음(명시)
  pregnancy?: { expecting: boolean; dueYearMonth?: string }
  seedText?: string                                  // 원본 시드 보관(고도화 참고)
  updatedAt: string
}

type Card = {
  title: string
  summary: string
  whyMatches: string         // 어떤 조건과 어떻게 부합하는지 (구체적)
  deadline?: string          // 찾은 경우만 (표시 전용)
  sourceUrls: string[]       // 1개 이상 필수 — 없으면 카드 제외
  confidence: 'high' | 'needs_check'
}
```

- **완성도 = 하드 게이트가 아니라 정확도(soft)**: `accuracyPct(p)` = 채워진 코어 필드 수 / 5. 피드는 **시드만 있으면 가능**(빈 프로필만 차단). 큐레이션은 아는 것 기준으로만 판정하고, 미상이면 카드에 "확인 필요"로 정직하게.
- **기준중위소득 구간표는 앱에 하드코딩하지 않는다** (매년 변경). 프로필엔 `가구원수 + 월소득`만 담고, 당해년도 표는 큐레이션 엔진이 web_search로 가져와 판정.

## 7. 아키텍처

- **단일 Next.js 15 앱** (App Router). 모노레포 아님 — Route Handler가 곧 백엔드이고 배포 단위가 하나.
- **프론트 = FSD**, `src/` 아래. **pages 레이어는 두지 않는다** — Next의 `app/<route>/page.tsx`가 FSD pages(라우트별 조립) 역할을 겸함. 화면이 복잡해지면 그때 `src/screens` 도입.
- **API 키는 서버 전용**(`import 'server-only'`).

### 디렉토리 구조
```
app/                       # Next 라우팅 + 조립(FSD pages 역할) + 서버 핸들러
  layout.tsx               # 전역 프로바이더/스타일
  page.tsx                 # 피드 조립
  profile/page.tsx         # 프로필(시드+고도화) 조립
  api/profile/route.ts · api/profile/seed/route.ts · api/profile/survey/route.ts · api/feed/route.ts
src/
  widgets/    profile-editor/ · benefit-feed/        # 복합 UI 블록
  features/   refine-profile/{model,server,api,ui}   # 시드 파싱·고도화
              generate-curation/{model,server,api,ui}# 검색·구조화·버튼
  entities/   profile/{model, api/store}  · benefit/{model}   # 타입·검증·정확도·영속화·카드파싱
  shared/     api/claude (순수 인프라, server-only) · ui · config
data/profile.json
```
- **import 방향(상→하)**: `app → widgets → features → entities → shared`. 역방향 금지.
- **서버 모듈 층별 배치**(FSD 규칙 준수): 도메인 모르는 인프라=`shared/api/claude`; 엔티티 영속화=`entities/profile/api/store`; 엔티티 쓰는 도메인 서버로직(시드 파싱·질문 생성·검색·구조화)=`features/*/server`.

### 데이터 흐름
- **A. 진입+고도화**: `TextArea 시드 → /api/profile/seed → parseSeed → 저장` → (선택) `/api/profile/survey → refineProfile → 갱신·다음 질문`
- **B. 피드**: `버튼 → /api/feed → curate(profile) → ①검색 ②구조화 → Card[] → 렌더`

## 8. 에러 처리 / 빈 상태 / UX

- 모든 라우트 `try/catch` + 의미 있는 상태코드(파싱 실패 502, 빈 시드 400 등).
- 검색 호출 실패 → 백오프 재시도(SDK) → 실패 시 에러. ① 실패 시 ②로 진행 안 함.
- 거부(refusal) → 정중한 안내, 추측 카드 금지.
- 검색 결과 없음 → 정직한 빈 상태, 카드 조작 금지.
- 출처 없는 항목 → 카드 제외.
- **피드 게이팅(soft)**: 빈 프로필(시드도 없음)이면 409 `no_profile` → 프로필 안내. 그 외엔 항상 큐레이션 가능 + 정확도 넛지로 보강.
- profile.json 없음/손상 → 빈 프로필 초기화.
- **로딩 UX**: 큐레이션은 web_search 포함이라 수초~수십초 → 진행 표시("정부 출처 검색 중…"). 시드 파싱도 진행 표시.
- **상태 화면**: 시드 입력 / 분석중 / 고도화 / 로딩 / no_profile / 빈 결과 / 에러.

## 9. 기술 스택 (요약 — 상세·근거는 ADR-0001)

| 레이어 | 선택 |
|---|---|
| 앱 | Next.js 15 (App Router) + TypeScript + Tailwind CSS |
| 큐레이션 엔진 | Claude API `claude-opus-4-8` + `web_search` + `output_config.format` (2단계) |
| 프로필 저장 | 로컬 **JSON 파일** (`data/profile.json`) |
| 프론트 구조 | FSD (pages 레이어 없음 — `app/`이 조립) |
| 배포 단위 | 단일 Next 앱 (모노레포 아님) |

## 10. 테스트 전략 (로직=TDD 원칙)

RED-first 강제(순수/로직 모듈):
- `entities/profile/model` — 검증·정확도(`filledCore`/`accuracyPct`/`isEmpty`)
- `entities/profile/api/store` — JSON 영속화
- `entities/benefit/model` — 카드 파싱·검증
- `features/refine-profile/model` — `applyAnswers`(미상 유지·검증) + `refineProfile`(id enum 필터)
- `features/generate-curation/model` — `curate`(2단계·빈 결과)

면제: UI/디자인, 실제 Claude 호출(서버 모듈 — 목킹 + 수동 스모크).

## 11. 향후 로드맵 (Out of Scope)

- **리마인드 알림**: 큐레이션 신뢰 증명 후 마감 알림(푸시/이메일/PWA).
- **멀티유저/인증**: Supabase(Postgres + Auth + RLS) 전환 → 보안 ADR. (JSON → DB 마이그레이션 저비용.)
- **도메인 확장**: 개인사업자·취준생·대학생·자취생 등.
- **모노레포**: 2번째 배포 단위(모바일/독립 백엔드) 시.
- **프로필 지속 고도화 풀버전**: 이용 전 과정의 능동적 정교화.

## 12. 미해결 / 검증 항목

- **SDK 구조화출력 표면 검증**: `messages.parse`/`zodOutputFormat`/`parsed_output` 실제 확인(계획 Task 2.5 스파이크). 불일치 시 수동 `output_config.format`로 폴백.
- web_search 포함 호출의 **비용·지연** 실측.
- **카피 톤**: 과장·약속·환대 멘트 배제, 사실 진술의 정중함.
- **데이터 출처 신뢰도** 모니터링 — 오류 시 신뢰 규칙(출처 필수·확인필요·빈결과 정직)으로 1차 방어.
