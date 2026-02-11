# Claude Code WebSocket SDK 프로토콜 — 리버스 엔지니어링

> **Claude Code CLI v2.1.37 (`cli.js`) 및 Agent SDK v0.2.37 (`sdk.mjs`, `sdk.d.ts`)에서 리버스 엔지니어링됨**
>
> 이 문서는 Claude Code CLI가 `--sdk-url` 플래그를 통해 프로그래밍 방식으로 제어할 때 사용하는 비공개 WebSocket 프로토콜을 설명합니다. stdin/stdout을 통해 사용되는 동일한 NDJSON 프로토콜이지만 WebSocket을 통해 전송되며, tmux나 PTY 해킹 없이 완전한 양방향 제어가 가능합니다.

---

## 목차

1. [개요](#1-개요)
2. [WebSocket 모드로 Claude Code 실행하기](#2-websocket-모드로-claude-code-실행하기)
3. [전송 아키텍처](#3-전송-아키텍처)
4. [연결 수명 주기](#4-연결-수명-주기)
5. [와이어 프로토콜 (NDJSON)](#5-와이어-프로토콜-ndjson)
6. [메시지 타입 — 전체 레퍼런스](#6-메시지-타입--전체-레퍼런스)
7. [제어 프로토콜 (13개 서브타입)](#7-제어-프로토콜-13개-서브타입)
8. [권한 / 도구 승인 흐름](#8-권한--도구-승인-흐름)
9. [세션 관리](#9-세션-관리)
10. [재연결 및 복원력](#10-재연결-및-복원력)
11. [환경 변수](#11-환경-변수)
12. [전송 클래스 계층 구조](#12-전송-클래스-계층-구조)
13. [구현 가이드](#13-구현-가이드)

---

## 1. 개요

Claude Code CLI에는 **숨겨진** `--sdk-url <ws-url>` 플래그(Commander에서 `.hideHelp()`)가 있어, CLI가 사용자가 제어하는 서버에 연결하는 **WebSocket 클라이언트**로 동작합니다. 프로토콜은 **NDJSON**(개행 구분 JSON)으로, 공식 `@anthropic-ai/claude-agent-sdk`에서 stdin/stdout을 통해 사용하는 것과 동일한 형식입니다.

### 이것이 중요한 이유

- **SDK 의존성 없음**: `--sdk-url` 플래그가 CLI 바이너리 자체에 내장되어 있음
- **Claude Code 구독 사용**: API 과금 없이 기존 플랜 사용
- **완전한 프로그래밍 제어**: 프롬프트 전송, 권한 승인/거부, 실행 중단 가능
- **tmux 해킹 대체**: PTY 자동화 대신 깔끔한 WebSocket 채널
- **Claude Code 웹과 동일한 프로토콜**: 웹 UI도 동일한 NDJSON-over-WebSocket 방식 사용

### 주요 특성

| 속성 | 값 |
|----------|----------|
| 전송 | WebSocket (`ws://` 또는 `wss://`) |
| 프로토콜 | NDJSON (한 줄에 하나의 JSON 객체, `\n`으로 구분) |
| 방향 | CLI가 서버에 접속 (CLI = 클라이언트) |
| 인증 | 업그레이드 요청 시 `Authorization: Bearer <token>` 헤더 |
| 첫 번째 메시지 | 서버가 `user` 메시지 전송, CLI가 `system/init`으로 응답 |
| 킵얼라이브 | `keep_alive` 메시지 + 10초마다 WebSocket ping/pong |

---

## 2. WebSocket 모드로 Claude Code 실행하기

### 기본 명령어

```bash
claude --sdk-url ws://localhost:8765 \
       --print \
       --output-format stream-json \
       --input-format stream-json \
       --verbose \
       -p "placeholder"
```

### 필수 플래그

| 플래그 | 필수 | 용도 |
|------|----------|---------|
| `--sdk-url <url>` | 예 | 연결할 WebSocket URL |
| `--print` (`-p`) | 예 | 헤드리스/비대화형 모드 활성화 |
| `--output-format stream-json` | 예 | NDJSON 출력 (CLI에서 검증) |
| `--input-format stream-json` | 예 | NDJSON 입력 (CLI에서 검증) |

### 유용한 선택 플래그

| 플래그 | 용도 |
|------|---------|
| `--verbose` | `stream_event` 메시지 포함 (토큰 단위 스트리밍) |
| `--model <model>` | 모델 오버라이드 (예: `claude-opus-4-6`) |
| `--permission-mode <mode>` | 초기 권한 모드 설정 |
| `--allowedTools <tools>` | 특정 도구 자동 승인 |
| `--resume <session-id>` | 이전 세션 재개 |
| `--continue` | 가장 최근 세션 계속 |
| `--max-turns <n>` | 대화 턴 수 제한 |

### 참고

- `-p "placeholder"` 프롬프트 인자는 `--sdk-url` 사용 시 **무시됨** — CLI는 대신 WebSocket을 통한 `user` 메시지를 기다림
- `--input-format`과 `--output-format` 모두 `stream-json`이어야 함 (그렇지 않으면 CLI가 오류와 함께 종료)
- CLI는 연결 후 첫 번째 `user` 메시지를 무한정 대기

---

## 3. 전송 아키텍처

난독화된 CLI에서 6개의 전송 클래스가 디코딩됨:

```
                           ┌─────────────────────┐
                           │  ad1 (ProcessInput)  │  기본: NDJSON 파서 + 제어 요청/응답
                           │  - read() 제너레이터 │
                           │  - sendRequest()     │
                           │  - createCanUseTool() │
                           └──────────┬──────────┘
                                      │ extends
                           ┌──────────▼──────────┐
                           │  LQA (SdkUrl)        │  --sdk-url 모드  ← 우리의 대상
                           │  - PassThrough 브릿지 │
                           │  - transport 위임     │
                           └──────────┬──────────┘
                                      │ uses
                    ┌─────────────────┼─────────────────┐
                    │                                     │
          ┌─────────▼─────────┐              ┌───────────▼───────────┐
          │  sd1 (WebSocket)   │              │  kQA (Hybrid)          │
          │  - WS 송수신       │              │  extends sd1           │
          │  - 재연결 로직     │              │  - WS 수신 전용        │
          │  - 메시지 버퍼     │              │  - HTTP POST로 전송    │
          │  - ping/pong       │              │  - 백오프 재시도        │
          └────────────────────┘              └────────────────────────┘

  웹 UI / 원격 세션:
          ┌────────────────────┐         ┌─────────────────────────┐
          │  MFA (SessionsWS)  │◄────────│  WFA (RemoteSessionMgr) │
          │  - Subscribe WS    │         │  - 권한 라우팅           │
          │  - API 인증        │         │  - HTTP POST로 전송     │
          └────────────────────┘         └─────────────────────────┘

  Direct Connect (브라우저):
          ┌────────────────────┐
          │  fFA (DirectConnect)│  브라우저용 간소화된 WS
          │  - sendMessage()   │
          │  - respondToPermit │
          │  - sendInterrupt() │
          └────────────────────┘
```

### 전송 선택 로직

```typescript
function createTransport(url: URL, headers?: Record<string, string>, sessionId?: string) {
  if (url.protocol === "ws:" || url.protocol === "wss:") {
    if (process.env.CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2) {
      return new HybridTransport(url, headers, sessionId);  // WS 수신 + HTTP POST 전송
    }
    return new WebSocketTransport(url, headers, sessionId);  // 순수 WebSocket
  }
  throw Error(`지원하지 않는 프로토콜: ${url.protocol}`);
}
```

---

## 4. 연결 수명 주기

### 시퀀스 다이어그램

```
  사용자 서버 (WS)                        Claude Code CLI
       │                                         │
       │◄──────── WebSocket 연결 ─────────────────│  (Auth 헤더 포함)
       │                                         │
       │                                         │──► system/init 메시지
       │◄──────── {"type":"system","subtype":"init",...} ──│
       │                                         │
       │──── {"type":"user","message":{...}} ────►│  (첫 번째 프롬프트 전송)
       │                                         │
       │                                         │──► LLM 처리 중...
       │                                         │
       │◄──── {"type":"stream_event",...} ────────│  (--verbose일 때)
       │◄──── {"type":"stream_event",...} ────────│
       │◄──── {"type":"assistant",...} ───────────│  (전체 응답)
       │                                         │
       │  (도구에 권한이 필요한 경우)              │
       │◄──── {"type":"control_request",          │
       │       "request":{"subtype":"can_use_tool"│
       │       ,"tool_name":"Bash",...}} ─────────│
       │                                         │
       │──── {"type":"control_response",          │  (승인/거부)
       │      "response":{"subtype":"success",    │
       │      "request_id":"...","response":      │
       │      {"behavior":"allow",...}}} ─────────►│
       │                                         │
       │◄──── {"type":"assistant",...} ───────────│  (승인 후 계속)
       │◄──── {"type":"result",...} ──────────────│  (쿼리 완료)
       │                                         │
       │──── {"type":"user","message":{...}} ────►│  (다음 턴, 선택)
       │         ...                              │
```

### 인증

CLI는 WebSocket 업그레이드 요청 시 HTTP 헤더를 통해 인증을 전송:

```
Authorization: Bearer <session_access_token>
X-Environment-Runner-Version: <version>  (선택)
X-Last-Request-Id: <uuid>  (재연결 시, 메시지 재전송용)
```

**토큰 소스** (우선순위 순):
1. `CLAUDE_CODE_SESSION_ACCESS_TOKEN` 환경 변수
2. 내부 세션 인그레스 토큰
3. `CLAUDE_CODE_WEBSOCKET_AUTH_FILE_DESCRIPTOR`로 지정된 파일 디스크립터에서 읽은 토큰

---

## 5. 와이어 프로토콜 (NDJSON)

각 메시지는 하나의 JSON 객체 뒤에 `\n`(개행)이 옵니다. 여러 메시지를 연속으로 보낼 수 있습니다.

```
{"type":"user","message":{"role":"user","content":"Hello"},"parent_tool_use_id":null,"session_id":""}\n
{"type":"assistant","message":{...},"session_id":"abc123","uuid":"..."}\n
```

### 메시지 카테고리

| 방향 | 타입 |
|-----------|-------|
| **서버 → CLI** | `user`, `control_response`, `control_cancel_request`, `keep_alive`, `update_environment_variables` |
| **CLI → 서버** | `system`, `assistant`, `result`, `stream_event`, `tool_progress`, `tool_use_summary`, `auth_status`, `control_request` (can_use_tool, hook_callback), `keep_alive`, `streamlined_text`, `streamlined_tool_use_summary` |
| **양방향** | `control_request`, `control_response`, `keep_alive` |

### SDK에서 필터링됨 (와이어에 존재하지만 소비자에게 노출되지 않음)

이 타입들은 NDJSON 스트림에 존재하지만 공식 SDK가 필터링:
- `control_request` / `control_response` / `control_cancel_request` — 내부적으로 처리
- `keep_alive` — 조용히 소비
- `streamlined_text` / `streamlined_tool_use_summary` — 내부 간소화 모드

---

## 6. 메시지 타입 — 전체 레퍼런스

### 6.1. `user` — 사용자 메시지 (서버 → CLI)

Claude Code 에이전트에 프롬프트 또는 후속 메시지를 전송합니다.

```typescript
interface SDKUserMessage {
  type: "user";
  message: {
    role: "user";
    content: string | ContentBlock[];  // 단순 텍스트는 string, 구조화된 경우 배열
  };
  parent_tool_use_id: string | null;   // 최상위는 null, 서브 에이전트는 string
  session_id: string;                  // 첫 메시지는 "", 이후 init의 session_id 사용
  uuid?: string;                       // 선택
  isSynthetic?: boolean;               // 내부 생성 메시지이면 true
}
```

**예시 — 단순 텍스트 프롬프트:**
```json
{
  "type": "user",
  "message": { "role": "user", "content": "이 프로젝트에 어떤 파일이 있어?" },
  "parent_tool_use_id": null,
  "session_id": ""
}
```

### 6.2. `system/init` — 초기화 (CLI → 서버)

WebSocket 연결 후 CLI가 보내는 첫 번째 메시지. 전체 기능 정보를 포함합니다.

```typescript
interface SDKSystemMessage {
  type: "system";
  subtype: "init";
  cwd: string;
  session_id: string;
  tools: string[];                     // ["Task", "Bash", "Glob", "Grep", "Read", "Edit", "Write", ...]
  mcp_servers: { name: string; status: string }[];
  model: string;                       // "claude-sonnet-4-5-20250929"
  permissionMode: PermissionMode;
  apiKeySource: string;
  claude_code_version: string;         // "2.1.37"
  slash_commands: string[];
  agents?: string[];
  skills?: string[];
  plugins?: { name: string; path: string }[];
  output_style: string;
  uuid: string;
  session_id: string;
}
```

### 6.3. `assistant` — LLM 응답 (CLI → 서버)

LLM이 응답을 완료한 후의 전체 어시스턴트 메시지.

```typescript
interface SDKAssistantMessage {
  type: "assistant";
  message: {
    id: string;                        // "msg_01..."
    type: "message";
    role: "assistant";
    model: string;
    content: ContentBlock[];           // text 블록, tool_use 블록, thinking 블록
    stop_reason: string | null;        // "end_turn", "tool_use" 등
    usage: {
      input_tokens: number;
      output_tokens: number;
      cache_creation_input_tokens: number;
      cache_read_input_tokens: number;
    };
  };
  parent_tool_use_id: string | null;
  error?: "authentication_failed" | "billing_error" | "rate_limit" | "invalid_request" | "server_error" | "unknown";
  uuid: string;
  session_id: string;
}
```

### 6.4. `stream_event` — 스트리밍 청크 (CLI → 서버)

토큰 단위 스트리밍 이벤트. `--verbose` 플래그 사용 시에만 전송됩니다.

```typescript
interface SDKPartialAssistantMessage {
  type: "stream_event";
  event: BetaRawMessageStreamEvent;    // Anthropic 스트리밍 이벤트
  parent_tool_use_id: string | null;
  uuid: string;
  session_id: string;
}
```

### 6.5. `result` — 쿼리 완료 (CLI → 서버)

쿼리가 완료(성공 또는 오류)되었을 때 전송됩니다.

```typescript
// 성공
interface SDKResultSuccess {
  type: "result";
  subtype: "success";
  is_error: false;
  result: string;                      // 최종 텍스트 결과
  duration_ms: number;
  duration_api_ms: number;
  num_turns: number;
  total_cost_usd: number;
  stop_reason: string | null;
  usage: {
    input_tokens: number;
    output_tokens: number;
    cache_creation_input_tokens: number;
    cache_read_input_tokens: number;
  };
  modelUsage: Record<string, {
    inputTokens: number;
    outputTokens: number;
    cacheReadInputTokens: number;
    cacheCreationInputTokens: number;
    webSearchRequests: number;
    costUSD: number;
    contextWindow: number;
    maxOutputTokens: number;
  }>;
  permission_denials: { tool_name: string; tool_use_id: string; tool_input: Record<string, unknown> }[];
  structured_output?: unknown;
  uuid: string;
  session_id: string;
}

// 오류
interface SDKResultError {
  type: "result";
  subtype: "error_during_execution" | "error_max_turns" | "error_max_budget_usd" | "error_max_structured_output_retries";
  is_error: true;
  errors: string[];
  duration_ms: number;
  duration_api_ms: number;
  num_turns: number;
  total_cost_usd: number;
  stop_reason: string | null;
  usage: NonNullableUsage;
  modelUsage: Record<string, ModelUsage>;
  permission_denials: SDKPermissionDenial[];
  uuid: string;
  session_id: string;
}
```

### 6.6. `system/status` — 상태 변경 (CLI → 서버)

```typescript
interface SDKStatusMessage {
  type: "system";
  subtype: "status";
  status: "compacting" | null;         // null = 압축 종료
  permissionMode?: PermissionMode;     // 모드 변경 시 포함
  uuid: string;
  session_id: string;
}
```

### 6.7. `system/compact_boundary` — 압축 후 (CLI → 서버)

```typescript
interface SDKCompactBoundaryMessage {
  type: "system";
  subtype: "compact_boundary";
  compact_metadata: {
    trigger: "manual" | "auto";
    pre_tokens: number;
  };
  uuid: string;
  session_id: string;
}
```

### 6.8. `tool_progress` — 도구 실행 하트비트 (CLI → 서버)

```typescript
interface SDKToolProgressMessage {
  type: "tool_progress";
  tool_use_id: string;
  tool_name: string;
  parent_tool_use_id: string | null;
  elapsed_time_seconds: number;
  uuid: string;
  session_id: string;
}
```

### 6.9. `tool_use_summary` — 도구 실행 요약 (CLI → 서버)

```typescript
interface SDKToolUseSummaryMessage {
  type: "tool_use_summary";
  summary: string;
  preceding_tool_use_ids: string[];
  uuid: string;
  session_id: string;
}
```

### 6.10. `auth_status` — 인증 흐름 (CLI → 서버)

```typescript
interface SDKAuthStatusMessage {
  type: "auth_status";
  isAuthenticating: boolean;
  output: string[];
  error?: string;
  uuid: string;
  session_id: string;
}
```

### 6.11. `system/task_notification` — 서브 에이전트 태스크 완료 (CLI → 서버)

```typescript
interface SDKTaskNotificationMessage {
  type: "system";
  subtype: "task_notification";
  task_id: string;
  status: "completed" | "failed" | "stopped";
  output_file: string;
  summary: string;
  uuid: string;
  session_id: string;
}
```

### 6.12. `system/files_persisted` — 파일 업로드 완료 (CLI → 서버)

```typescript
interface SDKFilesPersistedEvent {
  type: "system";
  subtype: "files_persisted";
  files: { filename: string; file_id: string }[];
  failed: { filename: string; error: string }[];
  processed_at: string;
  uuid: string;
  session_id: string;
}
```

### 6.13. Hook 수명 주기 메시지 (CLI → 서버)

```typescript
interface SDKHookStartedMessage {
  type: "system";
  subtype: "hook_started";
  hook_id: string;
  hook_name: string;
  hook_event: string;
  uuid: string;
  session_id: string;
}

interface SDKHookProgressMessage {
  type: "system";
  subtype: "hook_progress";
  hook_id: string;
  hook_name: string;
  hook_event: string;
  stdout: string;
  stderr: string;
  output: string;
  uuid: string;
  session_id: string;
}

interface SDKHookResponseMessage {
  type: "system";
  subtype: "hook_response";
  hook_id: string;
  hook_name: string;
  hook_event: string;
  output: string;
  stdout: string;
  stderr: string;
  exit_code?: number;
  outcome: "success" | "error" | "cancelled";
  uuid: string;
  session_id: string;
}
```

### 6.14. 전송 내부 메시지

```typescript
// 킵얼라이브 (양방향)
interface SDKKeepAliveMessage {
  type: "keep_alive";
}

// 간소화된 텍스트 (CLI → 서버, SDK에서 필터링)
interface SDKStreamlinedTextMessage {
  type: "streamlined_text";
  text: string;
  session_id: string;
  uuid: string;
}

// 간소화된 도구 사용 요약 (CLI → 서버, SDK에서 필터링)
interface SDKStreamlinedToolUseSummaryMessage {
  type: "streamlined_tool_use_summary";
  tool_summary: string;
  session_id: string;
  uuid: string;
}

// 환경 변수 업데이트 (서버 → CLI, stdin 전용)
interface UpdateEnvironmentVariables {
  type: "update_environment_variables";
  variables: Record<string, string>;
}
```

---

## 7. 제어 프로토콜 (13개 서브타입)

제어 메시지는 상관된 `request_id` 필드를 사용하는 요청/응답 패턴을 사용합니다.

### 엔벨로프 형식

```typescript
// 요청
interface SDKControlRequest {
  type: "control_request";
  request_id: string;              // 상관관계를 위한 UUID
  request: ControlRequestPayload;  // "subtype"으로 구분
}

// 성공 응답
interface SDKControlResponse {
  type: "control_response";
  response: {
    subtype: "success";
    request_id: string;            // 요청과 매칭
    response?: Record<string, unknown>;
  };
}

// 오류 응답
interface SDKControlErrorResponse {
  type: "control_response";
  response: {
    subtype: "error";
    request_id: string;
    error: string;
    pending_permission_requests?: SDKControlRequest[];  // 대기 중인 권한
  };
}

// 요청 취소
interface SDKControlCancelRequest {
  type: "control_cancel_request";
  request_id: string;              // 취소할 요청
}
```

### 7.1. `initialize` (서버 → CLI)

훅, MCP 서버, 에이전트, 시스템 프롬프트를 등록합니다. **첫 번째 `user` 메시지 전에 반드시 전송해야 합니다**.

```typescript
// 요청
{
  subtype: "initialize",
  hooks?: Record<HookEvent, { matcher?: string; hookCallbackIds: string[]; timeout?: number }[]>,
  sdkMcpServers?: string[],
  jsonSchema?: Record<string, unknown>,
  systemPrompt?: string,
  appendSystemPrompt?: string,
  agents?: Record<string, AgentDefinition>
}

// 응답
{
  commands: { name: string; description: string; argumentHint?: string }[],
  output_style: string,
  available_output_styles: string[],
  models: { value: string; displayName: string; description: string }[],
  account: { email?: string; organization?: string; subscriptionType?: string; apiKeySource?: string },
  fast_mode?: boolean
}
```

**오류**: 두 번 호출하면 `"Already initialized"`.

### 7.2. `can_use_tool` (CLI → 서버)

**가장 중요한 제어 메시지.** CLI가 서버에 도구 사용 권한을 요청합니다.

```typescript
// 요청 (CLI에서)
{
  subtype: "can_use_tool",
  tool_name: string,                    // "Bash", "Edit", "Write", "Read" 등
  input: Record<string, unknown>,       // 도구 인자
  permission_suggestions?: PermissionUpdate[],
  blocked_path?: string,
  decision_reason?: string,             // "hook"|"asyncAgent"|"sandboxOverride"|"classifier"|"workingDir"|"other"
  tool_use_id: string,
  agent_id?: string,
  description?: string
}

// 응답: 허용
{
  behavior: "allow",
  updatedInput: Record<string, unknown>,  // 필수 — 도구 인자 수정 가능
  updatedPermissions?: PermissionUpdate[], // 향후를 위한 규칙 저장
  toolUseID?: string
}

// 응답: 거부
{
  behavior: "deny",
  message: string,
  interrupt?: boolean,                    // true = 전체 세션 중단
  toolUseID?: string
}
```

### 7.3. `interrupt` (서버 → CLI)

현재 에이전트 턴을 중단합니다.

```typescript
// 요청
{ subtype: "interrupt" }

// 응답: 빈 성공
```

### 7.4. `set_permission_mode` (서버 → CLI)

```typescript
// 요청
{ subtype: "set_permission_mode", mode: PermissionMode }

// 응답
{ mode: PermissionMode }
```

**오류**: `"Cannot set permission mode to bypassPermissions because it is disabled by settings or configuration"`

### 7.5. `set_model` (서버 → CLI)

```typescript
// 요청
{ subtype: "set_model", model?: string }  // 리셋하려면 "default"

// 응답: 빈 성공
```

### 7.6. `set_max_thinking_tokens` (서버 → CLI)

```typescript
// 요청
{ subtype: "set_max_thinking_tokens", max_thinking_tokens: number | null }

// 응답: 빈 성공
```

### 7.7. `mcp_status` (서버 → CLI)

```typescript
// 요청
{ subtype: "mcp_status" }

// 응답
{
  mcpServers: {
    name: string,
    status: "connected" | "failed" | "disabled" | "connecting",
    serverInfo?: any,
    error?: string,
    config: { type: string; url?: string; command?: string; args?: string[] },
    scope: string,
    tools?: { name: string; annotations?: { readOnly?: boolean; destructive?: boolean; openWorld?: boolean } }[]
  }[]
}
```

### 7.8. `mcp_message` (양방향)

MCP 서버로/에서 JSON-RPC 메시지를 라우팅합니다.

```typescript
// 요청
{ subtype: "mcp_message", server_name: string, message: JSONRPCMessage }

// 응답: 빈 성공 (또는 SDK 측에서 { mcp_response: ... })
```

### 7.9. `mcp_reconnect` (서버 → CLI)

```typescript
{ subtype: "mcp_reconnect", serverName: string }
```

### 7.10. `mcp_toggle` (서버 → CLI)

```typescript
{ subtype: "mcp_toggle", serverName: string, enabled: boolean }
```

### 7.11. `mcp_set_servers` (서버 → CLI)

```typescript
{
  subtype: "mcp_set_servers",
  servers: Record<string, {
    type: "stdio" | "sse" | "http" | "sdk",
    command?: string,
    args?: string[],
    env?: Record<string, string>,
    url?: string
  }>
}
```

### 7.12. `rewind_files` (서버 → CLI)

```typescript
// 요청
{ subtype: "rewind_files", user_message_id: string, dry_run?: boolean }

// 응답 (성공)
{ canRewind: true, filesChanged?: number, insertions?: number, deletions?: number }
```

### 7.13. `hook_callback` (CLI → 서버)

CLI가 등록된 훅 콜백을 호출합니다.

```typescript
// 요청 (CLI에서)
{
  subtype: "hook_callback",
  callback_id: string,
  input: HookInput,
  tool_use_id?: string
}

// 동기 응답
{
  continue?: boolean,
  suppressOutput?: boolean,
  stopReason?: string,
  decision?: "approve" | "block",
  reason?: string,
  systemMessage?: string,
  hookSpecificOutput?: {
    hookEventName: "PreToolUse" | "PostToolUse" | "PermissionRequest",
    permissionDecision?: "allow" | "deny" | "ask",
    permissionDecisionReason?: string,
    updatedInput?: Record<string, unknown>,
    additionalContext?: string,
    decision?: { behavior: "allow" | "deny", ... }
  }
}

// 비동기 응답
{ async: true, asyncTimeout?: number }
```

### 방향 요약

| 서브타입 | 방향 | 용도 |
|---------|-----------|---------|
| `initialize` | 서버 → CLI | 훅, MCP, 에이전트 설정 |
| `can_use_tool` | CLI → 서버 | 권한 요청 |
| `interrupt` | 서버 → CLI | 현재 턴 중단 |
| `set_permission_mode` | 서버 → CLI | 런타임에 모드 변경 |
| `set_model` | 서버 → CLI | 런타임에 모델 변경 |
| `set_max_thinking_tokens` | 서버 → CLI | 사고 예산 변경 |
| `mcp_status` | 서버 → CLI | MCP 서버 상태 조회 |
| `mcp_message` | 양방향 | JSON-RPC 메시지 라우팅 |
| `mcp_reconnect` | 서버 → CLI | MCP 서버 재연결 |
| `mcp_toggle` | 서버 → CLI | MCP 서버 활성화/비활성화 |
| `mcp_set_servers` | 서버 → CLI | MCP 서버 설정 |
| `rewind_files` | 서버 → CLI | 체크포인트로 파일 되돌리기 |
| `hook_callback` | CLI → 서버 | 등록된 훅 호출 |

---

## 8. 권한 / 도구 승인 흐름

### 3단계 결정 파이프라인

CLI는 와이어를 통해 `can_use_tool`을 보내기 전에 3단계를 거쳐 권한을 평가합니다:

```
도구 사용 요청
  │
  ├─► 1단계: PreToolUse 훅 (로컬 셸 스크립트)
  │     ├─ allow → 도구 실행
  │     ├─ deny → 도구 차단
  │     └─ ask → 다음 단계로
  │
  ├─► 2단계: 로컬 규칙 평가 (R5z)
  │     ├─ deny 규칙 확인 → 매칭 시 → 거부됨
  │     ├─ ask 규칙 확인 → 매칭 시 → behavior="ask"
  │     ├─ 모드 확인:
  │     │   bypassPermissions → 허용됨 (와이어에 도달하지 않음)
  │     │   dontAsk → 거부됨 (와이어에 도달하지 않음)
  │     ├─ allow 규칙 확인 (--allowedTools 포함) → 허용됨
  │     └─ 기본값 → behavior="ask"
  │
  └─► 3단계: 원격 프롬프트 (WebSocket)
        └─ control_request { subtype: "can_use_tool", ... } 전송
           ├─ 응답: { behavior: "allow", updatedInput: {...} } → 실행
           └─ 응답: { behavior: "deny", message: "..." } → 차단됨
```

### `updatedInput` — 도구 인자 수정

`{ behavior: "allow" }`로 응답할 때 `updatedInput`을 **반드시** 포함해야 합니다. 도구의 입력을 완전히 대체합니다. 가능한 작업:
- 변경 없이 전달: `updatedInput: original_input`
- 명령어 살균: `rm -rf /`를 `echo "blocked"`로 변경
- 경로 수정: 파일 접근 제한

### `updatedPermissions` — 규칙 학습

세션이나 설정에 규칙을 저장하려면 `updatedPermissions`를 반환:

```typescript
type PermissionUpdate =
  | { type: "addRules", rules: { toolName: string, ruleContent?: string }[], behavior: "allow"|"deny"|"ask", destination: PermissionDestination }
  | { type: "replaceRules", rules: [...], behavior: "...", destination: "..." }
  | { type: "removeRules", rules: [...], behavior: "...", destination: "..." }
  | { type: "setMode", mode: PermissionMode, destination: PermissionDestination }
  | { type: "addDirectories", directories: string[], destination: PermissionDestination }
  | { type: "removeDirectories", directories: string[], destination: PermissionDestination }

type PermissionDestination = "userSettings" | "projectSettings" | "localSettings" | "session" | "cliArg";
```

**예시 — 향후 git 명령어 자동 승인:**
```json
{
  "behavior": "allow",
  "updatedInput": { "command": "git status" },
  "updatedPermissions": [
    {
      "type": "addRules",
      "rules": [{ "toolName": "Bash", "ruleContent": "git:*" }],
      "behavior": "allow",
      "destination": "session"
    }
  ]
}
```

### 타임아웃 동작

- 서버가 `can_use_tool`에 응답하지 않으면 CLI는 무한정 차단
- CLI는 `control_cancel_request`를 보내 자체 대기 중인 요청을 취소할 수 있음
- 전송 연결이 닫히면 모든 대기 중인 요청이 `"Tool permission stream closed before response received"`로 거부됨

---

## 9. 세션 관리

### 세션 ID

- CLI가 시작 시 `crypto.randomUUID()`로 생성
- 모든 발신 메시지에 포함 (`session_id` 필드)
- 전역 상태에 저장, 내부적으로 `U6()`를 통해 접근 가능
- 세션 재개에 사용: `--resume <session-id>`

### 초기화 시퀀스 (상세)

`initialize` control_request는 **첫 번째 `user` 메시지 전에** 보내야 합니다. 정확한 시퀀스:

```
서버                                    CLI
  |                                      |
  |<-- WS 연결 -------------------------|
  |                                      |
  |-- control_request {initialize} ---->|  (선택: 훅, MCP, 에이전트 등록)
  |<-- control_response {success} ------|  (명령어, 모델, 계정 정보 반환)
  |                                      |
  |-- user 메시지 ---------------------->|  (첫 번째 프롬프트)
  |<-- system/init ---------------------|  (도구, 모델, session_id 등)
  |<-- assistant ... -------------------|
  |<-- result ---------------------------|
```

`initialize` 요청으로 할 수 있는 것:
- 커스텀 `systemPrompt` 또는 `appendSystemPrompt` 설정
- 훅 콜백 등록 (`hook_callback` 제어 요청에 매핑되는 `hookCallbackIds`)
- SDK 측 MCP 서버 이름 등록
- 구조화된 출력을 위한 JSON 스키마 설정
- 커스텀 에이전트 정의 등록

### 멀티턴 대화

`result` 메시지를 받은 후 다른 `user` 메시지를 보내 대화를 계속할 수 있습니다. 내부적으로 사용자 메시지는 `queuedCommands`에 큐잉되어 CLI의 `c()` 함수에서 루프로 처리됩니다.

```
서버: {"type":"user","message":{"role":"user","content":"첫 번째 질문"},...}
CLI:  {"type":"system","subtype":"init",...}
CLI:  {"type":"assistant",...}
CLI:  {"type":"result","subtype":"success",...}

서버: {"type":"user","message":{"role":"user","content":"후속 질문"},...}
CLI:  {"type":"assistant",...}
CLI:  {"type":"result","subtype":"success",...}
```

**중복 감지**: `uuid` 필드가 있는 메시지는 중복 확인 함수를 거칩니다. 중복은 건너뛰지만 `replayUserMessages`가 활성화된 경우 `isReplay: true`로 확인 응답됩니다.

**세션 종료 동작**:
- 단일 턴 쿼리: 첫 번째 결과 후 stdin/전송이 닫힘
- 멀티턴 (스트리밍 입력): CLI가 계속 실행되며 추가 사용자 메시지 대기
- WebSocket 연결이 열려 있는 한 CLI는 살아 있음

### 세션 재개

```bash
claude --sdk-url ws://localhost:8765 --print --output-format stream-json --input-format stream-json --resume <session-id> -p ""
```

재개 시:
1. CLI가 `~/.claude/projects/<project>/<sessionId>.jsonl`에서 트랜스크립트 JSONL 파일을 읽음
2. 이전 메시지를 `isReplay: true`로 로드하고 재생
3. `sessionId`를 재개된 세션의 ID로 설정
4. 그 후 새 `user` 메시지 대기

**특정 메시지에서 재개**: `--resume-session-at <uuid>`는 해당 메시지까지 히스토리를 잘라냄.

### 세션 포크

```bash
claude --sdk-url ws://localhost:8765 --print --output-format stream-json --input-format stream-json --resume <session-id> --fork-session -p ""
```

포크 시:
- 새 세션 ID가 생성됨
- 이전 세션의 메시지가 컨텍스트로 로드됨
- 새 세션은 새 UUID를 받음 — 원본 세션을 수정하지 않고 분기 가능

### 컨텍스트 압축

컨텍스트 윈도우가 가득 찰 때:
1. CLI가 `{"type":"system","subtype":"status","status":"compacting"}` 전송
2. 압축 후: `{"type":"system","subtype":"compact_boundary","compact_metadata":{"trigger":"auto","pre_tokens":N}}`
3. 그 후: `{"type":"system","subtype":"status","status":null}` (압축 종료)

### 결과 트리거

| 결과 서브타입 | 트리거 |
|----------------|---------|
| `success` | 정상 완료 — 어시스턴트가 응답 완료 |
| `error_during_execution` | 도구 실행 중 처리되지 않은 오류 |
| `error_max_turns` | `--max-turns` 제한 도달 |
| `error_max_budget_usd` | USD 예산 초과 |
| `error_max_structured_output_retries` | N회 재시도 후 구조화된 출력 실패 |

---

## 10. 재연결 및 복원력

### WebSocket 재연결 (sd1 클래스)

| 상수 | 값 |
|----------|-------|
| 최대 재연결 시도 | 3 |
| 기본 재연결 지연 | 1000ms |
| 최대 재연결 지연 | 30000ms |
| 백오프 공식 | `min(1000 * 2^(attempt-1), 30000)` |
| Ping 간격 | 10000ms |
| 순환 버퍼 용량 | 1000 메시지 |

### 재연결 흐름

1. WebSocket 연결 끊김
2. CLI가 지수 백오프로 재연결 시도
3. 마지막으로 보낸 메시지 UUID와 함께 `X-Last-Request-Id` 헤더 전송
4. 서버는 해당 UUID 이후에 보낸 메시지를 재전송해야 함
5. CLI가 순환 버퍼에서 버퍼링된 발신 메시지를 재전송
6. 3회 실패 후 → 상태 = "closed", close 콜백 발생

### 킵얼라이브

- CLI가 주기적으로 `{"type":"keep_alive"}` 전송
- 10초마다 WebSocket ping/pong (Node.js 전용, Bun에서는 생략)
- 다음 ping 전에 pong을 받지 못하면 → 연결 죽은 것으로 간주 → 재연결 트리거

### 하이브리드 전송 (kQA) — HTTP POST 복원력

`CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2` 설정 시:

| 상수 | 값 |
|----------|-------|
| 최대 POST 재시도 | 10 |
| 기본 POST 지연 | 500ms |
| 최대 POST 지연 | 8000ms |
| 백오프 공식 | `min(500 * 2^(attempt-1), 8000)` |

URL 변환: `wss://host/ws/path` → `https://host/session/path/events`

POST 본문 형식:
```json
{ "events": [<message>] }
```

---

## 11. 환경 변수

| 변수 | 용도 |
|----------|---------|
| `CLAUDE_CODE_SESSION_ACCESS_TOKEN` | WebSocket 인증을 위한 Bearer 토큰 (최고 우선순위) |
| `CLAUDE_CODE_WEBSOCKET_AUTH_FILE_DESCRIPTOR` | 인증 토큰을 읽을 파일 디스크립터 |
| `CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2` | 하이브리드 전송 활성화 (WS 수신 + HTTP POST 전송) |
| `CLAUDE_CODE_ENVIRONMENT_RUNNER_VERSION` | `x-environment-runner-version` 헤더로 전송 |
| `CLAUDE_CODE_REMOTE` | 원격 모드에서 실행 중임을 표시 |
| `CLAUDE_CODE_REMOTE_SESSION_ID` | 원격 세션 식별자 |
| `CLAUDE_CODE_CONTAINER_ID` | 원격 환경의 컨테이너 ID |

---

## 12. 전송 클래스 계층 구조

### `ad1` — ProcessInputTransport (기본)

```typescript
class ProcessInputTransport {
  input: ReadableStream;
  replayUserMessages: boolean;
  pendingRequests: Map<string, PendingRequest>;
  inputClosed: boolean;
  unexpectedResponseCallback?: (msg: any) => Promise<void>;

  async *read(): AsyncGenerator<ParsedMessage>;
  async processLine(line: string): Promise<ParsedMessage | undefined>;
  async write(message: any): Promise<void>;
  async sendRequest(request: ControlRequestPayload, schema?: ZodSchema, signal?: AbortSignal): Promise<any>;
  createCanUseTool(onPrompt?: () => void): CanUseToolFn;
  createHookCallback(callbackId: string, timeout: number): HookCallback;
  async sendMcpMessage(serverName: string, message: any): Promise<any>;
  getPendingPermissionRequests(): ControlRequest[];
}
```

### `sd1` — WebSocketTransport

```typescript
class WebSocketTransport {
  ws: WebSocket | null;
  url: URL;
  state: "idle" | "connecting" | "reconnecting" | "connected" | "closing" | "closed";
  headers: Record<string, string>;
  sessionId: string | undefined;
  reconnectAttempts: number;
  messageBuffer: CircularBuffer;  // 용량: 1000

  async connect(): Promise<void>;
  sendLine(data: string): boolean;
  async write(message: any): Promise<void>;
  handleConnectionError(): void;      // 지수 백오프 재연결
  replayBufferedMessages(lastReceivedId: string): void;
  startPingInterval(): void;          // 10초 ping/pong
  close(): void;
  setOnData(cb: (data: string) => void): void;
  setOnClose(cb: () => void): void;
}
```

### `kQA` — HybridTransport (sd1 확장)

```typescript
class HybridTransport extends WebSocketTransport {
  postUrl: string;  // wss://host/ws/path → https://host/session/path/events

  async write(message: any): Promise<void>;  // 재시도를 포함한 HTTP POST
}
```

### `LQA` — SdkUrlTransport (ad1 확장)

```typescript
class SdkUrlTransport extends ProcessInputTransport {
  url: URL;
  transport: WebSocketTransport | HybridTransport;
  inputStream: PassThrough;

  constructor(sdkUrl: string, replayStream?: AsyncIterable<string>, replayUserMessages?: boolean);
  async write(message: any): Promise<void>;  // transport에 위임
  close(): void;
}
```

### `fFA` — DirectConnectWebSocket (브라우저 클라이언트)

가장 간단한 클라이언트 구현으로, 자체 클라이언트를 만들 때 참고하기 좋습니다:

```typescript
class DirectConnectWebSocket {
  ws: WebSocket | null;
  config: { wsUrl: string; authToken?: string };
  callbacks: {
    onMessage: (msg: any) => void;
    onConnected?: () => void;
    onDisconnected?: () => void;
    onError?: (err: Error) => void;
    onPermissionRequest: (request: CanUseToolRequest, requestId: string) => void;
  };

  connect(): void;
  sendMessage(content: string): boolean;
  respondToPermissionRequest(requestId: string, response: PermissionResponse): void;
  sendInterrupt(): void;
  disconnect(): void;
  isConnected(): boolean;
}
```

**`fFA`의 주요 구현 세부사항:**
```javascript
// 사용자 메시지 전송
sendMessage(content) {
  const msg = JSON.stringify({
    type: "user",
    message: { role: "user", content },
    parent_tool_use_id: null,
    session_id: ""
  });
  this.ws.send(msg);
}

// 권한 요청에 응답
respondToPermissionRequest(requestId, response) {
  const msg = JSON.stringify({
    type: "control_response",
    response: {
      subtype: "success",
      request_id: requestId,
      response: { behavior: response.behavior, ...response }
    }
  });
  this.ws.send(msg);
}

// 인터럽트 전송
sendInterrupt() {
  const msg = JSON.stringify({
    type: "control_request",
    request_id: crypto.randomUUID(),
    request: { subtype: "interrupt" }
  });
  this.ws.send(msg);
}
```

---

## 13. 구현 가이드

### 최소 WebSocket 서버 (Bun)

```typescript
const messages: any[] = [];

Bun.serve({
  port: 8765,
  fetch(req, server) {
    if (server.upgrade(req)) return;
    return new Response("Claude Code용 WebSocket 서버", { status: 200 });
  },
  websocket: {
    open(ws) {
      console.log("[연결됨] Claude Code 연결됨");
    },
    message(ws, data) {
      const lines = data.toString().split("\n").filter(Boolean);
      for (const line of lines) {
        const msg = JSON.parse(line);
        messages.push({ direction: "IN", ...msg });

        // system/init 처리
        if (msg.type === "system" && msg.subtype === "init") {
          console.log(`[초기화] session=${msg.session_id} model=${msg.model}`);

          // 첫 번째 사용자 메시지 전송
          const userMsg = JSON.stringify({
            type: "user",
            message: { role: "user", content: "안녕! 뭘 할 수 있어?" },
            parent_tool_use_id: null,
            session_id: msg.session_id
          }) + "\n";
          ws.send(userMsg);
        }

        // 권한 요청 처리
        if (msg.type === "control_request" && msg.request?.subtype === "can_use_tool") {
          console.log(`[권한] ${msg.request.tool_name}: ${JSON.stringify(msg.request.input)}`);

          // 모두 자동 승인 (또는 여기에 로직 추가)
          const response = JSON.stringify({
            type: "control_response",
            response: {
              subtype: "success",
              request_id: msg.request_id,
              response: {
                behavior: "allow",
                updatedInput: msg.request.input
              }
            }
          }) + "\n";
          ws.send(response);
        }

        // 어시스턴트 메시지 처리
        if (msg.type === "assistant") {
          const text = msg.message?.content
            ?.filter((b: any) => b.type === "text")
            .map((b: any) => b.text)
            .join("");
          console.log(`[어시스턴트] ${text?.substring(0, 200)}`);
        }

        // 결과 처리
        if (msg.type === "result") {
          console.log(`[결과] ${msg.subtype} | 비용=$${msg.total_cost_usd} | 턴=${msg.num_turns}`);
        }

        // keep_alive 무시
        if (msg.type === "keep_alive") return;
      }
    },
    close(ws) {
      console.log("[연결 해제됨]");
    }
  }
});

console.log("WebSocket 서버가 ws://localhost:8765에서 실행 중");
```

### Claude Code 실행

```bash
claude --sdk-url ws://localhost:8765 \
       --print \
       --output-format stream-json \
       --input-format stream-json \
       --verbose \
       -p ""
```

### 완전한 컨트롤러 구축

이 프로토콜 위에 프로덕션 컨트롤러를 구축하려면:

1. **WebSocket 서버**: 연결을 수락하고 NDJSON 메시지 처리
2. **메시지 라우터**: `type` 필드로 디스패치 (system, assistant, result, control_request 등)
3. **권한 핸들러**: `can_use_tool` 요청에 대한 정책 구현 (자동 승인, 거부, 또는 사용자에게 프롬프트)
4. **세션 관리자**: session_id 추적, `--resume`을 통한 재개 지원
5. **멀티턴**: 각 `result` 후 추가 `user` 메시지 전송
6. **스트리밍**: 실시간 출력을 위한 `stream_event` 메시지 처리
7. **오류 처리**: `is_error: true`인 `result`, 연결 끊김, 재연결 처리
8. **수명 주기**: 훅/MCP를 위한 `initialize` control_request, 중단을 위한 `interrupt` 사용

### 파일시스템 인박스 프로토콜과의 주요 차이점

| 측면 | 파일시스템 인박스 | WebSocket 프로토콜 |
|--------|-----------------|-------------------|
| 전송 | `~/.claude/teams/`의 JSON 파일 | WebSocket을 통한 NDJSON |
| 권한 | 인박스를 통해 기본 라우팅되지 않음 | 완전한 `can_use_tool` 흐름 |
| 지연시간 | 폴링 (500ms) | 실시간 |
| 멀티턴 | 메시지 전송 → 응답 폴링 | 메시지 전송 → 응답 스트리밍 |
| 스트리밍 | 지원하지 않음 | `stream_event` 메시지 |
| 세션 제어 | 제한적 (모드, 종료) | 완전한 제어 (모델, 사고, MCP, 되돌리기) |
| 의존성 | Teammate 모드 필요 | 독립 실행 (`--print` 모드) |

---

## 부록: 권한 모드 레퍼런스

| 모드 | `can_use_tool` 전송 여부 | 동작 |
|------|------------------------|--------|
| `default` | 예 (규칙으로 해결되지 않을 때) | 일반 흐름 |
| `acceptEdits` | 예 (비편집 도구에 대해) | 파일 편집 자동 승인 |
| `bypassPermissions` | **아니오** | 모든 것이 로컬에서 자동 승인 |
| `plan` | 예 (제한적) | 읽기 전용 탐색 모드 |
| `delegate` | 해당 없음 | 조정 도구만 사용 제한 |
| `dontAsk` | **아니오** | 미해결 권한 자동 거부 |

---

## 부록: 공유 타입

```typescript
type PermissionMode = "default" | "acceptEdits" | "bypassPermissions" | "plan" | "delegate" | "dontAsk";

type HookEvent =
  | "PreToolUse" | "PostToolUse" | "PostToolUseFailure"
  | "Notification" | "UserPromptSubmit"
  | "SessionStart" | "SessionEnd"
  | "Stop" | "SubagentStart" | "SubagentStop"
  | "PreCompact" | "PermissionRequest"
  | "Setup" | "TeammateIdle" | "TaskCompleted";

type ContentBlock =
  | { type: "text"; text: string }
  | { type: "tool_use"; id: string; name: string; input: Record<string, unknown> }
  | { type: "tool_result"; tool_use_id: string; content: string | ContentBlock[]; is_error?: boolean }
  | { type: "thinking"; thinking: string; budget_tokens?: number };
```
