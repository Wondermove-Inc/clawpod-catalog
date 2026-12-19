# clawpod-catalog

[![publish-catalog](https://github.com/Wondermove-Inc/clawpod-catalog/actions/workflows/publish.yml/badge.svg)](https://github.com/Wondermove-Inc/clawpod-catalog/actions/workflows/publish.yml)

ClawPoD 에이전트 게이트웨이가 사용하는 **OpenClaw 생성기로 직접 만들어 검증·변환한 모델 카탈로그**입니다.

최종 카탈로그는 **upstream 원본 + OpenRouter 공개 모델 목록 + 이 레포의 수동 보완 모델 + 조건부 가격·상태 보정**으로 만듭니다. 여기서 upstream 원본은 `catalog.openclaw.ai`에서 받지 않고, 6시간 게시 작업이 `openclaw/openclaw`의 `scripts/publish-model-catalog.mts`를 직접 실행해 생성합니다. `openrouter` provider는 매 게시 작업마다 OpenRouter 공식 API(`https://openrouter.ai/api/v1/models`)에서 받아 자동 갱신합니다. models.dev(`https://models.dev/api.json`)도 매 게시 작업마다 받아 Thinking Effort 단계의 보조 출처로 씁니다. 그 뒤 같은 규칙을 적용합니다. 그 밖의 provider API와 Clawpod-Agent 소스는 수동 데이터 검토에 참고만 하며, 게시할 때 자동 수집하거나 실행하지 않습니다.

데이터를 고치거나 신모델을 반영하는 방법, 판단 기준은 **[MAINTAINING.md](MAINTAINING.md)**에 있습니다.

> 이 저장소는 모델 카탈로그 데이터와 게시 자동화만 담당합니다. 모델 요청을 proxy하지 않으며 provider endpoint, credential, runtime 설정을 배포하지 않습니다.

## 핵심 책임

- **안정된 소비 URL 제공**: ClawPoD gateway는 upstream에 직접 연결하지 않고 이 저장소의 raw artifact를 조회합니다.
- **검증과 변환**: publisher가 upstream bundle을 검사하고 ClawPoD 정책에 맞게 변환합니다.
- **변경 추적**: 게시 결과와 diff를 `main` commit으로 남깁니다.
- **방어 계층 제공**: publisher와 consumer가 각각 schema와 transport override를 검사합니다.

이 경계가 upstream 데이터의 진실성, 무중단 가용성, 암호학적 provenance, human approval 또는 fleet-wide rollback을 보장하는 것은 아닙니다. 정확한 한계는 [보안 및 신뢰 경계](#보안-및-신뢰-경계)와 [Rollback과 사고 대응](#rollback과-사고-대응)을 참고하세요.

## 아키텍처

```mermaid
flowchart TD
    O["openclaw/openclaw<br/>publish-model-catalog.mts"] -->|"CI에서 생성"| U["upstream 원본 (v1)"]
    U --> V["입력 검증"]
    OR["OpenRouter /api/v1/models"] -->|"CI에서 받기 · 변환"| V
    MD["models.dev api.json"] -->|"CI에서 받기 · Thinking 단계"| V
    S["sources/clawpod-providers.json<br/>수동 모델 · corrections · overrides · thinking · knownGaps"] --> V
    V --> T["upstream transport 필드·root pricing 제거"]
    T --> M["provider/model ID 병합<br/>중복은 upstream 우선"]
    M --> C["corrections<br/>기존 값 조건과 effectiveAt 확인 · 가격·상태 보정"]
    C --> OV["overrides<br/>자동 값 덮어쓰기"]
    OV --> TH["thinking<br/>Effort 단계·기본값 채우기"]
    TH --> P["게시 시각 결정 · 최종 검증<br/>models/v1/catalog.json 생성"]
    P -->|"변경 시 commit/push"| G["GitHub main raw URL"]
    P -->|"빈칸 보고"| I["이슈 Catalog gaps"]
    G -->|"소비자 검증 후 저장"| A["clawpod-agent cache"]
    A -->|"다음 프로세스 시작의 planning"| R["models.json"]
```

| 구성요소 | 책임 |
| --- | --- |
| OpenClaw 생성기 | models.dev·가격 출처에서 원본 모델 metadata와 추적 필드 생성 (`openclaw/openclaw` checkout에서 실행) |
| OpenRouter API | `openrouter` provider의 모델·가격·reasoning 메타데이터 |
| models.dev | Thinking Effort 지원 단계의 보조 출처 |
| 수동 관리 보완 JSON | 수동 provider 모델 정의, 출처, 보정·덮어쓰기·Effort 규칙, 검토 완료 빈칸 기록 |
| 이 저장소의 publisher | 생성 파일 입력, 검증, 병합, 보정·덮어쓰기·Effort 채우기·날짜 전환, sanitize, 시각 정책, 게시, 빈칸 보고 |
| GitHub repository | mutable `main` artifact와 변경 이력 제공 |
| `clawpod-agent` | HTTPS fetch, consumer gate, cache, build-stamp 비교, runtime 적용 결정 |

## 빠른 시작

### 카탈로그 소비

공개 소비 URL:

```text
https://raw.githubusercontent.com/Wondermove-Inc/clawpod-catalog/main/models/v1/catalog.json
```

현재 artifact의 metadata와 규모를 확인하려면:

```bash
CATALOG_URL="https://raw.githubusercontent.com/Wondermove-Inc/clawpod-catalog/main/models/v1/catalog.json"

curl -fsSL "$CATALOG_URL" |
  jq '{
    schemaVersion,
    generatedAt,
    sourceGeneratedAt,
    supplementDigest,
    minVersion,
    sourceMinVersion,
    sourceCommit,
    providers: (.providers | length),
    models: ([.providers[].models[]] | length)
  }'
```

고정 provider/model 수를 문서에 적지 않는 이유는 카탈로그가 게시될 때마다 바뀔 수 있기 때문입니다. 운영 판단에는 항상 현재 artifact를 사용하세요.

### 게시 dry-run

데이터를 고친 뒤 결과만 확인하려면 [수동 갱신](#수동-갱신)처럼 최근 CI 실행이 저장한 원본을 받아 쓰는 편이 간단합니다(OpenClaw 설치 불필요). 아래는 원본까지 로컬에서 새로 만드는 방법입니다. OpenClaw 의존성 설치에는 OpenClaw `package.json`의 `engines.node` 버전(2026-11 기준 Node 24.22.1 이상)과 pnpm(corepack)이 필요합니다.

```bash
npm ci
git clone --depth 1 https://github.com/openclaw/openclaw /tmp/openclaw
(cd /tmp/openclaw && corepack enable && pnpm install --frozen-lockfile)
scripts/generate-openclaw-catalog.sh /tmp/openclaw /tmp/openclaw-catalog.json
node scripts/fetch-openrouter.mjs --out /tmp/openrouter-models.json
node scripts/fetch-models-dev.mjs --out /tmp/models-dev.json
npm run publish-catalog:dry-run -- --source-file /tmp/openclaw-catalog.json --openrouter-file /tmp/openrouter-models.json --modelsdev-file /tmp/models-dev.json
```

`npm ci`는 local `node_modules`를 변경합니다. 생성 스크립트는 models.dev 등 가격 출처를 실제로 조회하고, 지정한 OpenClaw checkout의 파일을 수정합니다(아래 [1. Generate](#1-generate) 참고). 그래서 전용 clone을 사용하세요. 이어지는 publisher `--dry-run`은 검증·diff 판단을 수행하지만 `models/v1/catalog.json`은 쓰지 않습니다. 이 명령은 offline validator나 test suite가 아닙니다.

## Artifact 계약

게시 artifact는 [`models/v1/catalog.json`](models/v1/catalog.json)입니다.

| 필드 | Publisher ingress | 현재 게시 artifact | Consumer 경계 |
| --- | --- | --- | --- |
| `schemaVersion` | 선택 필드이나 존재하면 `1` | `1` | 반드시 `1`이어야 함 |
| `generatedAt` | 필수 양의 정수 | 실제 변경 시 갱신하는 단조 증가 게시 시각 | 양의 정수, 과도한 미래 시각 거부, build stamp보다 최신일 때 overlay 후보 |
| `sourceGeneratedAt` | upstream 입력에는 허용하지 않음 | 마지막으로 수락한 upstream 생성 시각 | unknown root field로 제거됨 |
| `supplementDigest` | upstream 입력에는 허용하지 않음 | 검증된 보완 입력의 SHA-256; 서명은 아님 | unknown root field로 제거됨 |
| `minVersion` | 선택 non-empty 문자열, 게시 시 [`MIN_VERSION`](MIN_VERSION) 값으로 재작성 | ClawPoD 게시 정책 값 | 선택 non-empty 문자열이며 정보용, runtime gate가 아님 |
| `sourceMinVersion` | 선택 non-empty 문자열. Upstream `minVersion`이 있으면 게시 변환이 그 값으로 설정 | 현재 upstream 원본 `minVersion` 문자열 | 선택 필드이나 존재하면 non-empty 문자열, 정보용 |
| `sourceCommit` | 선택 non-empty 문자열; commit의 진위는 검증하지 않음 | 현재 upstream 추적 문자열 | 선택 필드이나 존재하면 non-empty 문자열. 서명·검증된 provenance가 아님 |
| `providers` | 필수 record이며 `anthropic`·`openai` 존재를 별도 확인. 각 `models`는 비어 있으면 안 되며 provider 내부 중복 ID를 거부 | provider별 API 유형과 model metadata | provider별 model 최소 1개, provider 내부 model id 중복 금지 |

Publisher ingress schema와 consumer acceptance schema는 동일하지 않습니다.

| 단계 | 주요 동작 |
| --- | --- |
| Publisher ingress | Zod로 알려진 필드 형식을 검사합니다. `schemaVersion`은 ingress에서 선택이며 출력은 `1`로 정규화합니다. Unknown field는 허용하지만 빈 모델 배열과 중복 ID는 거부합니다. `anthropic`과 `openai` provider 존재를 별도로 요구합니다. |
| 게시 변환 | 수동 보완 데이터 병합, 조건부 보정(`corrections`), 덮어쓰기(`overrides`), Thinking Effort 채우기(`thinking`)를 적용하고 `baseUrl`·`headers`·`apiKey`·`auth`·`authHeader`를 재귀 제거합니다. Root `pricing`은 제거하지만 모델의 `cost`는 유지합니다. `minVersion`을 재작성하고 가능한 경우 원본을 `sourceMinVersion`으로 보존합니다. |
| Consumer acceptance | `schemaVersion: 1`, provider별 model 최소 1개, provider 내부 중복 id 금지와 gate field를 검사합니다. 알 수 없는 필드와 transport 설정은 제거하며, 지원하는 모델별 `cost` 필드는 소비합니다. |

따라서 “publisher 검증 통과”만으로 consumer acceptance를 보장한다고 가정하면 안 됩니다. 최종 계약 집행자는 `clawpod-agent`입니다.

### 모델 필드

모델 행은 OpenClaw catalog 형식(`openclaw/openclaw`의 `packages/model-catalog-core/src/model-catalog-types.ts`, `ModelCatalogModel`)을 따릅니다. 새 필드 이름을 만들지 않습니다.

| 필드 | 의미 |
| --- | --- |
| `id`, `name`, `api` | 모델 ID, 표시 이름, 호출 API 유형(없으면 provider의 `api`) |
| `input` | `text`, `image`, `document`, `video` 중 지원 입력 |
| `reasoning` | 생각(thinking) 모드 지원 여부 |
| `contextWindow`, `maxTokens` | 컨텍스트와 최대 출력 토큰. Codex는 Agent 운영 예산(272000) |
| `cost` | USD/백만 토큰: `input`, `output`, `cacheRead`, `cacheWrite`(5분), 선택적 `tieredPricing[{…, range}]`. 모르면 생략, 0은 공식 무료만 |
| `status`, `replacedBy` | `deprecated`·`disabled`, 같은 provider의 활성 대체 모델 |
| `compat.thinkingLevels` | 지원 Thinking Effort 단계, 낮은 것부터(`off`, `minimal`, `low`, `medium`, `high`, `xhigh`, `adaptive`, `max`, `ultra`, `persistent`) |
| `compat.defaultThinkingLevel` | 새 세션의 기본 단계(지원 단계 중 하나) |
| `compat.thinkingLevelLabels` | 표시 라벨. 켜기/끄기만 되는 모델은 `{"low":"on"}` |
| 그 밖의 `compat.*`, `thinkingLevelMap`, `mediaInput`, `contextWindows` 등 | upstream(OpenClaw)이 준 값을 그대로 둡니다 |

2026-11 기준 Agent(clawpod-agent) 로더는 이 중 일부만 읽습니다(예: `compat`, `tieredPricing`, `replacedBy`는 읽지 않음). catalog는 Agent가 SOT로 전환할 것을 전제로 OpenClaw 형식대로 모두 게시합니다.

## 게시 파이프라인

게시 명령은 [`scripts/publish-catalog.mjs`](scripts/publish-catalog.mjs), 병합·검증 로직은 [`scripts/catalog.mjs`](scripts/catalog.mjs), 자동화는 [`.github/workflows/publish.yml`](.github/workflows/publish.yml)에 있습니다.

### 1. Generate

- 생성기: `openclaw/openclaw`의 `scripts/publish-model-catalog.mts --pricing` (기본 `main`, 수동 실행 시 `openclaw_ref` 입력으로 변경 가능)
- 실행: [`scripts/generate-openclaw-catalog.sh`](scripts/generate-openclaw-catalog.sh)가 생성 후 결과 파일을 `publish-catalog.mjs --source-file`에 넘깁니다. `catalog.openclaw.ai`는 조회하지 않습니다.
- 로컬 패치 (upstream에서 해당 줄이 바뀌면 패치하지 않고 경고만 남깁니다):
  - 가격 출처 응답 제한 5MiB → 32MiB: 2026-09-29 models.dev가 5MiB를 넘어 OpenClaw 자체 게시가 멈췄습니다.
  - 생성 bundle 제한 4MiB → 32MiB: OpenClaw 클라이언트용 한도로, 2026-11-18 bundle이 4.49MB가 되어 생성이 실패했습니다. 우리는 이 bundle에서 가격 등을 빼고 게시하며, 최종 catalog의 4MiB 한도는 publisher가 따로 검사합니다.
- OpenClaw 코드와 npm 의존성은 외부 코드이므로 읽기 권한만 있는 `generate` job에서 실행합니다. 쓰기 권한이 있는 `publish` job에는 생성된 JSON 파일만 넘어가고, publisher가 그 파일을 검증합니다.
- 생성 실패(외부 출처 장애, OpenClaw 변경 등)는 run을 실패시키고 기존 artifact를 유지합니다.
- 생성 파일이 8MiB를 초과하면 게시 전 거부, JSON parse 오류는 fail closed

### 1-1. OpenRouter

- 원본: `https://openrouter.ai/api/v1/models` (공식 공개 목록, 인증 불필요). `generate` job의 [`scripts/fetch-openrouter.mjs`](scripts/fetch-openrouter.mjs)가 받고, publisher가 `--openrouter-file`로 읽어 [`scripts/openrouter.mjs`](scripts/openrouter.mjs)로 변환합니다.
- 변환 규칙은 OpenClaw의 OpenRouter live discovery와 같습니다: 텍스트 출력 모델만, `reasoning`/`include_reasoning` 지원 시 reasoning, 이미지 입력 시 `["text","image"]`, `top_provider` 한도 우선, 최대 출력 미상이면 8192, 가격은 USD/백만 토큰. 음수 가격(라우터의 가격 미상 표시)이나 입력·출력 가격이 없으면 `cost`를 생략하고 0원으로 쓰지 않습니다. `:free`·`:batch` 등 OpenRouter가 제공하는 변형 ID도 그대로 포함합니다.
- OpenRouter 행은 upstream과 같은 우선순위입니다. 수동 보완 파일에는 Agent 전용 별칭 `auto`만 남깁니다. OpenRouter 목록에서 빠진 모델은 다음 게시에서 catalog에서도 빠집니다.
- 응답이 30초 timeout·16MiB를 넘거나, 사용 가능한 모델이 100개 미만이면(부분 응답 방지) run을 실패시키고 기존 artifact를 유지합니다.

### 1-2. Thinking Effort (`compat.thinkingLevels`, `compat.defaultThinkingLevel`)

`reasoning: true`인 모든 모델에 **지원 단계**(낮은 단계부터 순서대로)와 **새 세션의 기본 단계**를 넣는 것이 목표입니다. 필드 이름과 단계 이름(`off`, `minimal`, `low`, `medium`, `high`, `xhigh`, `adaptive`, `max`, `ultra`, `persistent`)은 OpenClaw 형식 그대로라 Agent가 변환 없이 읽을 수 있습니다. 로직은 [`scripts/thinking.mjs`](scripts/thinking.mjs)에 있습니다.

값마다 아래 순서에서 처음 나오는 출처를 씁니다.

1. 수동 보완 파일의 `thinking` 규칙 (공식 문서로 확인한 값, [sources/README.md](sources/README.md) 참고)
2. OpenClaw upstream 행이 이미 명시한 값
3. OpenRouter의 `reasoning` 메타데이터: ID가 같은 OpenRouter 모델, 없으면 ID를 정규화했을 때 같은 모델 하나(`anthropic/claude-opus-5.5` = `us.anthropic.claude-opus-5-5` = `claude-opus-5-5`). 후보가 둘 이상이면 연결하지 않습니다.
4. models.dev의 `reasoning_options` (지원 단계만, 기본 단계는 없음). `generate` job의 [`scripts/fetch-models-dev.mjs`](scripts/fetch-models-dev.mjs)가 받고, 32MiB·60초 제한과 provider 50개 미만 거부(부분 응답 방지)가 적용됩니다.

- `none`은 `off`로 읽습니다. 끌 수 없는 모델(OpenRouter `mandatory`)에는 `off`가 없습니다. OpenRouter가 기본 꺼짐(`default_enabled: false`)이라고 하면 기본 단계는 `off`입니다.
- 단계 선택 없이 켜고 끄기만 되는 모델은 OpenClaw 관례대로 `["off","low"]`와 `thinkingLevelLabels: {"low":"on"}`으로 씁니다.
- upstream `thinkingLevelMap`이 `null`로 막은 단계는 빼고, 기본 단계가 지원 단계에 없으면 기본 단계를 비웁니다(출처 충돌). 단, 수동 규칙 `map`이 그 단계에 보낼 문자열을 적었으면 그 경로가 그 단계를 받는다는 뜻이라 빼지 않습니다.
- 채우지 못한 모델은 비워 둡니다. 남은 빈칸은 대부분 라우터 별칭과 공식 문서가 없는 모델입니다. 게시 로그에 `thinking profiles: 채운 수/전체` 줄이 남습니다. 빈칸이 있어도 게시는 막지 않습니다.

### 1-3. 빈칸 보고 (이슈 Catalog gaps)

- 게시할 때마다 전수 검사(`scripts/audit-catalog.mjs`, `npm run audit`와 같은 검사)를 실행하고, 그 결과를 workflow 요약에 붙입니다. 검사 항목은 필수 값 누락(이름·reasoning·한도·가격), 의심 값(가격 0, Claude 캐시 쓰기 0 등), Effort 누락·형식, 대체 모델 연결, 전송 필드 유출, GPT-6.2 이상 행의 `cachesInstructions` 빠짐입니다.
- 결과는 **open**(처리 대상)과 **known**(의도되거나 검토 완료)으로 나뉩니다. known에는 구독형 가격, 라우터 별칭, 수동 파일 `knownGaps`에 사유가 기록된 항목, `overrides`에서 `"cost": null`로 확정한 가격이 들어갑니다.
- main 게시 실행(dry-run 제외)은 GitHub 이슈 **"Catalog gaps"** 하나를 계속 갱신합니다(이전 제목 "Thinking effort gaps"). open이 0이면 이슈를 닫고, 닫힌 뒤 새 open이 생기면 같은 제목의 새 이슈를 만듭니다. workflow output은 `catalog_gaps`(open 수)와 `thinking_missing`(Effort 빈칸 전체 수)입니다.
- 이 단계는 `continue-on-error`라 이슈 API가 실패해도 catalog 커밋은 진행됩니다. 이를 위해 `publish` job에 `issues: write` 권한이 있습니다.
- 처리 방법은 [MAINTAINING.md](MAINTAINING.md)에 있습니다.

Publisher의 8MiB 검사는 streaming download/memory cap이 아닙니다. Consumer의 4MiB streaming body limit와 목적·구현이 다릅니다. 최종 직렬화한 게시 파일에는 별도로 4MiB 한도를 적용합니다.

### 2. Validate

- Zod 기반 ingress 검사
- `anthropic`, `openai` provider 존재 확인
- `generatedAt`이 현재보다 24시간을 초과해 미래이면 거부
- upstream `generatedAt`이 이전 `sourceGeneratedAt`보다 과거이면 변경하지 않음. 이전 형식의 게시본에는 `generatedAt`을 비교 기준으로 사용
- 보완 입력은 허용된 필드·API 유형만 수락하며 빈 목록·중복 ID·출처 누락을 거부
- `thinking` 규칙: 단계 이름·순서·중복, 기본값이 단계 안에 있는지, 근거 URL을 검사. `overrides`·`knownGaps`: 허용 필드와 근거 URL 형식을 검사

### 3. 보완 데이터 병합, sanitize와 정책 변환

- [`sources/clawpod-providers.json`](sources/clawpod-providers.json)을 매 실행마다 읽어 provider/model ID 기준으로 병합
- 같은 모델은 upstream 행 전체를 우선하고, 병합 후 `corrections`(공식 근거와 정확한 기존 값 조건이 있을 때만) → `overrides`(공식 근거로 자동 값을 무조건 덮어씀) → `thinking`(Effort 채우기) 순서로 적용
- 할인 종료·모델 EOL의 `effectiveAt` 경계가 지나면 다음 정상 게시에서 전환 (provider API 자동 수집 없음)
- provider API 또는 중복 모델의 유효 API가 충돌하면 게시 중단
- 중첩된 `baseUrl`, `headers`, `apiKey`, `auth`, `authHeader` 제거
- root `pricing` 제거
- [`MIN_VERSION`](MIN_VERSION) 값으로 `minVersion` 재작성
- upstream `minVersion`을 `sourceMinVersion`으로 보존
- upstream 유래 commit summary를 제한된 문자 집합으로 정규화
- 원본 시각은 `sourceGeneratedAt`, 보완 입력 digest는 `supplementDigest`로 기록
- 내용이 같으면 기존 `generatedAt`을 보존; 변경 시 현재 시각·upstream 시각·직전 게시 시각+1 중 최댓값을 사용
- 전체 결과를 검증하고 임시 파일+rename으로 교체

### 4. 변경 경로 선택

| 조건 | Workflow 동작 |
| --- | --- |
| 변경 없음 | commit 없이 종료 |
| 변경 있음 | `main`에 자동 commit/push |
| `dry_run=true` | catalog write, commit, push 없이 검증·diff만 수행 |

게시는 **무인 자동**입니다. 사람 검토를 요구하는 경로는 없습니다. Provider 삭제나 model 수 급변은 workflow log에 notice로 남을 뿐 게시를 막지 않습니다.

Schema 검증 실패, 필수 provider(`anthropic`, `openai`) 누락, API 충돌, 24시간을 초과한 미래 시각, 출력 크기 초과 또는 손상된 이전 artifact는 run을 실패시키고 기존 artifact를 유지합니다. 과거 upstream 시각은 실패 대신 변경 없이 종료합니다. 게시 시각이 upstream보다 앞서더라도 `sourceGeneratedAt` 기준으로 다음 정상 갱신을 수락합니다.

2026-09-05부터 8회 연속 실패한 원인이 이 부분입니다. 당시에는 model 수 급변(274 -> 1003)이 review 경로로 routing됐고, 그 경로가 `gh pr create`를 호출했는데 조직 정책이 GitHub Actions의 PR 생성을 금지하고 있어 branch push 직후 run이 실패했습니다. Review 경로 자체를 제거해 해결했습니다.

보완 파일 자체는 **수동 관리**합니다. 하루 한 번 도는 게시 작업은 그 파일을 다시 병합하고 검증된 보정·덮어쓰기·Effort 규칙·날짜 전환을 적용합니다. OpenRouter·models.dev 외의 provider API나 Clawpod-Agent 소스에서 보완 모델을 수집하지 않습니다. 수정 절차와 데이터 기준은 [MAINTAINING.md](MAINTAINING.md)와 [sources/README.md](sources/README.md)를 참고하세요.

Workflow는 nominal 하루 한 번 cron(`17 18 * * *`, 한국 시간 03:17)과 수동 dispatch로 실행됩니다. 동일 concurrency group에서 동시에 하나만 실행하고 running run은 취소하지 않지만, 대기 중인 pending run은 새 pending run으로 대체될 수 있습니다.

## 수동 보완 데이터가 반영되는 방식

수동 입력은 [`sources/clawpod-providers.json`](sources/clawpod-providers.json) 한 파일입니다. `providers`는 모델 정의, `provenance`는 provider별 출처, `corrections`는 조건부 보정, `overrides`는 자동 값 덮어쓰기, `thinking`은 Thinking Effort 규칙, `knownGaps`는 검토 완료 빈칸입니다. 각 칸의 형식은 [sources/README.md](sources/README.md)에 있습니다. 모델 정의가 공개 artifact로 들어가며, 수동 입력의 출처·규칙 자체는 artifact에 복사하지 않습니다. `supplementDigest`에는 출처·규칙을 포함한 검증된 입력 전체가 반영됩니다.

### 자동으로 하는 일과 수동으로 관리하는 일

| 대상 | 관리 방식 |
| --- | --- |
| Upstream 모델 목록 | 매 게시 실행에서 원본을 다시 조회 |
| 보완 모델의 추가·제외·스펙 | 공식 자료와 Agent 소스를 사람이 확인해 JSON 수정 |
| 가격·상태 오류의 보정 | 사람이 근거 URL·기존 값·수정값을 기록하면 매 게시에서 조건 확인(`corrections`) |
| 자동 값(이름·reasoning·한도(실사용 상한 `contextTokens` 포함)·가격·대체 모델) 오류 | 사람이 근거와 함께 `overrides`로 기록하면 매 게시에서 덮어씀 |
| Thinking Effort | OpenRouter·models.dev로 자동 채움. 공식 문서로 확인한 `thinking` 규칙이 우선 |
| 공지된 할인 종료·EOL | 사람이 기록한 `effectiveAt`을 매 게시에서 평가 |
| 자동 provider의 새 모델 | 매 게시에서 자동 추가. 빈칸은 이슈 **Catalog gaps**에 보고 |
| 수동 provider의 새 모델·가격 변경·할인 연장 | 자동 반영하지 않음. `npm run candidates`로 후보를 찾고 공식 문서로 확인해 수동 반영 |

### 병합 우선순위와 삭제

| 입력 상태 | 게시 결과 |
| --- | --- |
| Upstream에 provider가 없음 | 보완 provider와 모델 목록을 추가 |
| 같은 provider에 model ID가 없음 | 보완 모델을 추가 |
| 같은 provider/model ID가 양쪽에 있음 | upstream 행 전체를 우선하고 이후 `corrections`·`overrides`·`thinking` 적용 |
| Provider API 또는 중복 모델의 유효 API가 다름 | 오류로 게시 중단 |
| 보완에만 있던 모델을 보완 파일에서 삭제 | 다음 재생성에서 제외 |
| Upstream에도 있는 모델을 보완 파일에서 삭제 | upstream 모델은 유지 |
| Upstream에서 삭제했지만 보완에 남아 있는 모델 | 보완 모델이 다시 추가될 수 있음 |

판별 기준은 모델 이름이 아닌 **provider ID + model ID**입니다. 따라서 수동 목록을 줄이는 것은 전역 차단이 아닙니다. 폐기·지원 종료 여부를 관리하려면 모델의 `status`도 별도로 검토해야 합니다. 보완 모델을 삭제할 때 해당 모델을 대상으로 하는 `corrections`도 함께 정리해야 하며, 없는 대상을 참조하는 규칙은 검증 오류입니다.

2026-10-02부터 OpenRouter는 공개 API로 자동 갱신하므로 아래 OpenRouter 수동 제외 기록은 이력으로만 남습니다. 2026-09-08 검토에서는 OpenRouter 공개 목록에 없던 74개와 xAI 미확인 구형 4개를 수동 목록에서 제외했습니다. **78개 모두의 서비스 종료나 호출 불가를 확인한 것은 아니며, 자동 삭제 기능을 만든 것도 아닙니다.** 당시 제외 이유와 전체 ID는 [검토 기록](sources/REVIEW.md)에 있습니다. 이 변경으로 upstream의 기존 모델 ID를 삭제하지 않았습니다.

### `corrections`: 확인된 구값에만 적용

보완 모델에 올바른 가격을 적어도 같은 ID의 upstream 가격은 일반 병합에서 우선합니다. 이 경우 공식 근거가 있는 예외만 `corrections`에 기록합니다. 다음은 현재 입력에 있는 zAI 캐시 읽기 가격 보정 예입니다.

```json
{
  "kind": "cost",
  "provider": "zai",
  "model": "glm-5.3",
  "expected": { "cacheRead": 0.14 },
  "set": { "cacheRead": 0.26 },
  "source": "https://docs.z.ai/guides/overview/pricing"
}
```

병합 후 값이 `0.14`이면 `0.26`으로 고칩니다. 이미 `0.26`이거나 다른 값이면 그대로 둡니다. `expected`가 여러 필드이면 **모두 정확히 일치해야** 적용하며, 수정할 필드는 각각 기존 값 조건을 가져야 합니다. 비용 객체가 없으면 새로 만들지 않고 건너뜁니다. 다른 모델 필드와 비용 필드는 유지합니다.

상태 보정은 `kind: "status"`, `from`, `to`를 사용합니다. `from: null`은 상태 미기재를 뜻하고, `to`는 `deprecated` 또는 `disabled`만 허용합니다. 규칙은 배열 순서대로 실행하며, 모델을 새로 만들거나 활성 상태로 되돌리지 않습니다. `source` URL은 검토 근거를 기록하는 필드로, publisher가 매번 해당 문서를 조회해 진위를 검증하지는 않습니다.

### 날짜 전환과 게시 시각

`effectiveAt`은 UTC epoch 밀리초입니다. 없으면 즉시 조건을 평가하고, 있으면 실행 시각이 해당 값 이상일 때부터 평가합니다. 가격 할인 종료는 비용 보정으로, Legacy에서 EOL로 전환하는 상태는 순서가 있는 상태 보정으로 기록합니다.

- 경계 시각에 별도 작업을 예약하지 않습니다. **경계 후 첫 정상 게시 실행**에서 반영되며, 작업 지연·실패에 따라 반영도 늦어집니다.
- `sourceGeneratedAt`은 그대로여도 보정 결과가 달라지면 `generatedAt`이 증가합니다. 같은 입력과 같은 적용 결과를 다시 실행하면 파일은 바뀌지 않습니다.
- `supplementDigest`는 입력 내용의 해시입니다. 날짜만 지나 보정이 적용되면 digest는 같고 게시 결과와 `generatedAt`만 달라질 수 있습니다.
- Upstream이 마지막으로 수락한 원본보다 오래됐거나 조회·검증에 실패하면 기존 artifact를 유지합니다. 이때 보완 데이터·날짜 전환만 별도로 게시하지 않습니다.
- 공급자가 종료를 연장하거나 인상을 취소하면 사람이 규칙을 수정해야 합니다. 날짜만 공지된 Google/AWS 규칙은 UTC 자정을 게시 기준으로 사용하며 실제 서비스 전환 시각을 보장하지 않습니다.

### 비용과 상태 필드의 의미

`cost`는 기본적으로 USD/백만 토큰의 표준 기본 요금입니다. 구독 비용이나 미확인 가격은 `cost`를 생략합니다. `0`은 미확인의 대체값으로 쓰지 않고, 공식적으로 무료일 때만 씁니다. Upstream의 비용이 틀렸거나 근거가 없으면 `overrides`로 고치거나 `"cost": null`로 지웁니다.

기본 비용은 지역·장문·Priority·Batch·캐시 TTL 등 모든 조건을 표현하지 않습니다. Codex의 context 운영 예산, xAI·MiniMax의 출력 기본값, Mantle의 transport 호환성 설정도 공식 최대 사양과 구분해야 합니다. 적용 범위는 [검토 기록](sources/REVIEW.md)에 기록합니다.

`status: deprecated/disabled`는 카탈로그 상태입니다. 현재 Agent overlay는 이런 모델을 새로 추가하지 않지만, 이미 로컬에 구성된 모델은 메타데이터를 갱신하며 유지할 수 있습니다. `replacedBy`는 대체 모델 안내이며 이 publisher나 overlay가 사용자 설정을 자동으로 이전하지 않습니다. 모델 목록에서의 제외도 원격 API 호출을 강제로 차단하는 기능은 아닙니다.

## Consumer lifecycle

`clawpod-agent`의 기본 source는 이 저장소의 raw URL입니다.

1. Gateway가 process 시작 후 즉시 확인하고 이후 6시간 TTL에 따라 확인합니다.
2. HTTPS만 허용하며 SSRF guard, 15초 timeout, 4MiB streaming body limit를 적용합니다.
3. ETag와 Last-Modified가 있으면 conditional request를 사용합니다.
4. 통과한 bundle을 state directory cache에 temp file + rename 방식으로 저장합니다.
5. 저장된 bundle이 build stamp보다 최신이고 acceptance gate를 통과하면 vendored snapshot 자리에 overlay합니다.
6. 새로 fetch한 bundle은 live state를 즉시 바꾸지 않습니다. 다음 process restart 이후 models.json planning에서 적용됩니다.

### Cache와 fallback의 정확한 의미

- 동일 source URL의 **순차 실행**에서는 더 오래된 `generatedAt`이 더 최신 cache를 덮어쓰지 않도록 검사합니다.
- compare와 rename은 atomic CAS가 아닙니다. Gateway와 CLI 같은 동시 writer가 경합하면 stale bundle이 일시적으로 덮어쓸 수 있으며 이후 refresh에서 수렴할 수 있습니다.
- source URL이 달라지면 timestamp와 무관하게 새 source의 store로 교체될 수 있습니다.
- fetch, JSON 또는 새 bundle validation 실패는 기존의 유효한 cache를 자동 삭제하지 않습니다.
- 유효한 remote cache에는 별도의 최대 보존 기간이 없습니다. Build stamp보다 최신이면 다음 restart에서도 계속 overlay가 될 수 있습니다.
- Cache 부재·손상, source URL 불일치, build stamp 부재, stored bundle이 build stamp보다 오래됨, refresh 비활성화 등 overlay gate가 성립하지 않으면 vendored snapshot이 사용됩니다.

Consumer 세부 구현은 [`clawpod-agent` model catalog 문서](https://github.com/Wondermove-Inc/clawpod-agent/blob/main/docs/concepts/model-catalog.md)를 참고하세요.

## 보안 및 신뢰 경계

| 계층 | 현재 방어 | 남는 위험 |
| --- | --- | --- |
| Publisher | ingress·보완 schema 검사, 필수 provider, API 충돌 검사, 미래 skew·회귀 guard, transport/auth key 제거, 출력 크기 제한 | loose unknown field, root 수준 `pricing` 제거, upstream 신뢰 |
| Workflow | schedule/dispatch trigger, 외부 코드(OpenClaw)는 읽기 전용 `generate` job에서만 실행, `publish` job만 `contents: write`·`issues: write`, output의 env 전달, concurrency | approval 미강제, repository 설정 의존, workflow 자체의 write 권한 |
| Actions toolchain | 게시 workflow는 Node.js 24(`generate`는 `check-latest`로 24.x 최신), 테스트 workflow는 Node.js 22, lockfile 기반 `npm ci`, OpenClaw는 `pnpm install --frozen-lockfile` | `actions/*@v4` major-version ref, `ubuntu-latest` rolling runner, OpenClaw `main`을 매번 그대로 실행 |
| Transport | GitHub HTTPS raw URL | mutable `main`, commit pin·checksum·signature 없음 |
| Consumer | HTTPS, SSRF guard, timeout, streaming size limit, acceptance gate, sanitize, temp+rename | 동시 writer race, restart 전 미적용, 유효 cache 장기 유지, model metadata·목록이 planning에 미치는 영향 |

`baseUrl`과 `headers` 제거는 remote catalog가 agent traffic endpoint를 직접 바꾸는 위험을 줄입니다. 그러나 악성 model metadata, model 목록 변경, planning 오류 또는 가용성 영향을 모두 막는 보장은 아닙니다.

Credential, token, internal endpoint 또는 secret을 catalog와 workflow output에 넣지 마세요. 현재 sanitize 규칙만으로 모든 미래 unknown field의 민감정보 부재가 자동 보장되지는 않으므로 diff review가 필요합니다.

이 workflow는 `pull_request_target`을 사용하지 않습니다. Privileged context에서 untrusted code/content를 처리하는 trigger를 추가하려면 별도 보안 설계와 검토가 필요합니다.

## 운영 Runbook

### 정상 게시 확인

1. [publish-catalog workflow](https://github.com/Wondermove-Inc/clawpod-catalog/actions/workflows/publish.yml)의 결론과 summary를 확인합니다.
2. `main`에 catalog commit이 올라갔는지 확인합니다.
3. [빠른 시작](#카탈로그-소비)의 `curl | jq`로 현재 artifact가 parse되는지 확인합니다.
4. Commit이 올라갔다는 사실을 내용 검증 완료로 간주하지 않습니다.
5. Consumer 적용이 필요하면 fetch 시점과 process restart 여부를 별도로 확인합니다.

### 수동 갱신

모델·가격·상태·Thinking Effort를 수정할 때는 다음 순서로 작업합니다.

1. `sources/clawpod-providers.json`을 수정합니다. 어느 칸에 쓸지와 값 기준은 [MAINTAINING.md](MAINTAINING.md)를 따릅니다.
2. 근거 URL과 판단(가격 적용 조건·종료 시각·제외 이유 등)을 `sources/REVIEW.md`에 기록합니다.
3. 최근 성공한 게시 실행이 저장한 원본 3개를 받아 catalog를 다시 생성하고 테스트합니다. 로컬에 OpenClaw를 설치할 필요가 없습니다. 원본은 7일간 보관됩니다.

```bash
npm ci
run=$(gh run list --workflow publish.yml --branch main --status success -L 1 --json databaseId --jq '.[0].databaseId')
rm -rf /tmp/catalog-sources   # 같은 곳에 두 번 받으면 실패해도 종료 코드 0이라 옛 원본을 쓰게 됩니다
gh run download "$run" -n catalog-sources -D /tmp/catalog-sources
git checkout origin/main -- models/v1/catalog.json   # main 게시본 기준으로 다시 만듭니다
node scripts/publish-catalog.mjs \
  --source-file /tmp/catalog-sources/openclaw-catalog.json \
  --openrouter-file /tmp/catalog-sources/openrouter-models.json \
  --modelsdev-file /tmp/catalog-sources/models-dev.json \
  --report-file /tmp/catalog-gaps.md
npm test
```

입력·검토 기록·생성된 `models/v1/catalog.json`의 diff를 함께 검토하고 커밋합니다. Generated artifact는 직접 편집하지 않습니다. `/tmp/catalog-gaps.md`로 남은 빈칸을 확인합니다. 테스트는 구조와 게시 동작을 확인하며 공식 가격·가용성의 최신성을 대신 검증하지 않습니다.

`npm run audit`으로 전수 검사를 실행해 open 항목이 늘지 않았는지도 확인합니다(이슈 Catalog gaps와 같은 검사). PR을 올린 뒤 workflow를 바꿨다면 브랜치에서 `gh workflow run publish.yml --ref <branch> -f dry_run=true`로 확인합니다. 작업 브랜치를 푸시한 것만으로 공개 `main` raw URL이 바뀌지는 않습니다. 변경을 `main`에 병합한 뒤 공개 artifact와 게시 workflow를 확인해야 합니다. 로컬 게시 명령은 Git commit/push를 수행하지 않으며, 자동 게시 workflow의 commit 단계가 그 작업을 담당합니다.

### 신모델 대응 절차

신모델 반영, 빈칸 처리, 정기 점검, 판단 기준(가격·한도·reasoning·Effort·상태), 장애 대응은 **[MAINTAINING.md](MAINTAINING.md)**에 모두 정리돼 있습니다. 요약하면 이렇습니다.

1. `npm run candidates`로 수동 provider의 신모델 후보를 찾고, `npm run audit`과 이슈 **Catalog gaps**로 빈칸을 확인합니다.
2. 공식 문서로 값을 확인합니다(models.dev·OpenRouter는 후보 찾기용 2차 출처).
3. 수동 파일의 알맞은 칸에 씁니다: 수동 행은 `providers`, 자동 값 수정은 `overrides`, Effort는 `thinking`, 날짜 전환은 `corrections`, 값이 없는 빈칸은 `knownGaps`.
4. [수동 갱신](#수동-갱신)의 명령으로 재생성·검증하고, `sources/REVIEW.md`에 기록한 뒤 PR을 올립니다.

### 오프라인 검증·재생성

```bash
npm test
node scripts/publish-catalog.mjs --source-file /path/to/openclaw-catalog.json --openrouter-file /path/to/openrouter-models.json --modelsdev-file /path/to/models-dev.json --dry-run
node scripts/publish-catalog.mjs --source-file /path/to/openclaw-catalog.json --openrouter-file /path/to/openrouter-models.json --modelsdev-file /path/to/models-dev.json
```

`--source-file`, `--openrouter-file`, `--modelsdev-file`은 모두 필수이며, publisher는 네트워크를 사용하지 않고 생성해 둔 원본 bundle을 입력으로 사용합니다. 보완 데이터 병합·시각 회귀 검사·크기 제한은 CI 실행과 같습니다. 이미 보완된 최종 게시 파일을 입력으로 재사용하면 이전 수동 모델이 영구히 남는 문제가 생기므로 거부합니다. 더 새로운 입력이 필요하면 `scripts/generate-openclaw-catalog.sh`로 다시 생성합니다.

### Rollback과 사고 대응

1. 잘못된 게시 commit과 영향받은 field/provider/model을 식별합니다.
2. 추가 자동 게시를 막아야 하는지 판단합니다. Scheduled publisher가 upstream 상태를 다시 게시할 수 있습니다.
3. Repository artifact는 Git 이력으로 복구할 수 있지만, 더 낮은 `generatedAt`은 이미 더 최신 bundle을 보관한 consumer cache를 덮어쓰지 못할 수 있습니다.
4. Fleet 복구는 consumer cache, configured source URL, build stamp와 process restart 상태를 별도로 확인해야 합니다.
5. 이 저장소에는 지원되는 fleet-wide rollback 명령이 없습니다. Runtime 조치는 해당 운영 승인 절차를 따르세요.

## 문제 해결

| 증상 | 확인할 내용 |
| --- | --- |
| Dry-run 결과가 `nothing to do` | upstream `generatedAt`이 게시본의 `sourceGeneratedAt`보다 과거인지, 변환 결과가 현재 artifact와 byte 단위로 같은지 확인 |
| Workflow가 `main`에 commit하지 않음 | 변경 유무(`changed`), `dry_run` 값, publish step의 검증 실패 여부 |
| `Fetch OpenRouter model list` / `Fetch models.dev catalog` 단계 실패 | 외부 API 장애·응답 형식 변경·부분 응답(OpenRouter 모델 100개 미만, models.dev provider 50개 미만) 여부. 장애가 풀리면 다음 실행에서 자동 복구 |
| `Install OpenClaw dependencies` 실패, `requires Node >=…` | OpenClaw가 Node 최소 버전을 올림. `check-latest`로 24.x 최신을 받으므로 메이저 버전이 바뀐 경우에만 `node-version` 수정 |
| `Generate OpenClaw catalog` 단계 실패 | 로그의 OpenClaw 에러 메시지(외부 출처 장애·형식 변경 등). `… exceeds …` 크기 제한이면 `scripts/generate-openclaw-catalog.sh`의 `raise_limit`에 상수 추가. 상수 줄이 바뀌면 패치 경고가 남음. 필요하면 `openclaw_ref`로 정상 동작하던 commit을 지정해 수동 실행 |
| `Report catalog gaps` 단계 실패 | GitHub 이슈 API 오류. 커밋에는 영향 없고 다음 실행에서 다시 갱신 |
| 이슈 Catalog gaps에 같은 항목이 계속 남음 | 공식 값이 없으면 `knownGaps`에 사유를 기록해 known으로 옮김([MAINTAINING.md](MAINTAINING.md)) |
| Consumer에 즉시 반영되지 않음 | 6시간 TTL, stored cache, build stamp, source URL, process restart 여부 |
| Consumer가 vendored snapshot 사용 | cache 부재·손상, URL mismatch, build stamp 부재/신선도, refresh 비활성화, acceptance 오류 |
| Fetch 실패 후 이전 결과가 계속 보임 | 기존 valid cache가 유지될 수 있으며 최대 보존 기간이 없음 |
| 보완 가격을 고쳤는데 최종 가격은 그대로 | 같은 ID가 upstream에도 있는지와 `corrections.expected`가 병합 후 값에 일치하는지 확인 |
| 할인 종료일이 지났는데 이전 가격이 보임 | `effectiveAt`의 UTC 밀리초, 경계 후 정상 게시 여부, 원본 회귀·조회 실패, 규칙의 기존 값 조건 확인 |
| 삭제한 보완 모델이 계속 보임 | upstream에도 있는지 또는 Agent 로컬 설정에 남아 있는지 확인 |

## 변경 관리

- `models/v1/catalog.json`은 generated artifact입니다. 직접 편집하지 마세요.
- 보완 모델 변경은 `sources/clawpod-providers.json`과 출처를 수정하고 재생성하세요. Upstream에도 있는 모델은 보완 파일에서 삭제해도 유지됩니다.
- Publisher 동작 변경은 [`scripts/publish-catalog.mjs`](scripts/publish-catalog.mjs)와 consumer acceptance의 차이를 함께 검토해야 합니다.
- Automation 변경은 [`.github/workflows/publish.yml`](.github/workflows/publish.yml)의 token 권한, untrusted input, trigger, concurrency를 검토해야 합니다.
- `MIN_VERSION` 변경은 게시 artifact의 `minVersion` 정책을 바꿉니다. Consumer runtime gate를 바꾸는 것은 아닙니다.
- README의 운영·보안 주장은 source와 함께 갱신하세요.

`npm test`는 네트워크·인증 없이 병합, 시각 처리, 오류 시 보존, dry-run, 보완 데이터, OpenRouter·models.dev 변환, Thinking Effort 규칙, 덮어쓰기, 빈칸 판정, 검사 스크립트를 검증합니다. PR 검증 workflow와 6시간 게시 workflow 모두 실행합니다. 데이터 내용은 `npm run audit`(전수 검사)로 따로 확인합니다.

## Repository 구조

| 경로 | 설명 |
| --- | --- |
| [`models/v1/catalog.json`](models/v1/catalog.json) | Consumer가 조회하는 게시 artifact |
| [`MAINTAINING.md`](MAINTAINING.md) | **데이터 유지보수 가이드**: 판단 기준, 신모델 대응, 재생성·검증·PR, 장애 대응 |
| [`CLAUDE.md`](CLAUDE.md) | 에이전트 세션이 자동으로 읽는 안내(MAINTAINING.md로 연결) |
| [`scripts/publish-catalog.mjs`](scripts/publish-catalog.mjs) | 입력 검증·병합·게시, 빈칸 보고서 출력 |
| [`scripts/catalog.mjs`](scripts/catalog.mjs) | 병합·`corrections`·`overrides`·검증·시각 정책, 수동 파일 스키마 |
| [`scripts/thinking.mjs`](scripts/thinking.mjs) | Thinking Effort 채우기, `modelKey`, 규칙 매칭, 라우터 별칭·검토 완료 빈칸 판정 |
| [`scripts/openrouter.mjs`](scripts/openrouter.mjs), [`scripts/models-dev.mjs`](scripts/models-dev.mjs) | 외부 목록 변환·검증 (`fetch-*.mjs`가 CI에서 받음) |
| [`scripts/generate-openclaw-catalog.sh`](scripts/generate-openclaw-catalog.sh) | OpenClaw 생성기 실행(크기 제한 패치) |
| [`scripts/audit-catalog.mjs`](scripts/audit-catalog.mjs) | 전수 검사 (`npm run audit`)와 이슈 Catalog gaps 보고서 |
| [`scripts/find-model-candidates.mjs`](scripts/find-model-candidates.mjs) | 수동 provider 신모델 후보 (`npm run candidates`) |
| [`sources/clawpod-providers.json`](sources/clawpod-providers.json) | 수동 관리 보완 데이터와 출처 |
| [`sources/README.md`](sources/README.md) | 보완 데이터 갱신 방법과 범위 |
| [`sources/REVIEW.md`](sources/REVIEW.md) | 공식 자료 검토 근거, 가격 범위와 제외 목록 |
| [`tests/`](tests) | 오프라인 회귀 테스트 (`npm test`) |
| [`.github/workflows/test.yml`](.github/workflows/test.yml) | PR·main 테스트 |
| [`.github/workflows/publish.yml`](.github/workflows/publish.yml) | Schedule·manual dispatch·commit automation |
| [`MIN_VERSION`](MIN_VERSION) | 게시 artifact의 ClawPoD `minVersion` 정책 입력 |
| [`package.json`](package.json) | `test`, `publish-catalog`, `audit`, `candidates` 명령 |
| [`package-lock.json`](package-lock.json) | npm dependency lock |

## 지원 및 라이선스

- 이 저장소에는 공식 지원 담당자, 응답 시간 또는 지원 채널을 정하는 `SUPPORT`/issue policy가 없습니다. Repository의 issue 기능이 활성화되어 있다는 사실만으로 공식 지원 계약을 추정하지 마세요. 운영 조직이 별도로 지정한 채널과 절차가 있으면 그것을 따르세요.
- 장애 자료를 공유할 때는 workflow run URL과 영향을 받은 provider/model 등 재현 가능한 정보만 제공하고 credential이나 내부 endpoint는 첨부하지 마세요.
- 이 저장소에는 현재 `LICENSE` 파일이 없습니다. 별도 라이선스 정책을 확인하기 전에는 사용·복제·배포 권한을 추정하지 마세요.
