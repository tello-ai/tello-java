# Changelog

## 0.2.1 (2026-12-08)

- `TelloApiException.data` Javadoc names `reason` or `detail` as examples instead of
  `missingVariables`: the API no longer returns `missing_variables` and places a crew
  call even when some of its variables are missing.

## 0.2.0 (2026-11-19)

### Added (REST resource API)

- `io.telloai.TelloApi`, a REST client for the public API (`https://api.telloai.io/v1`),
  separate from the realtime `TelloClient`. Resources: `tools()` (list with
  `limit`/`cursor`, get, create, update, delete), `agents()` and `crews()` (list, get,
  create, update, delete), `crews().generate` / `generateAndWait` with
  `crewGenerations().get`, and `callDrafts()` (create, revise, confirm). Every method
  returns a `CompletableFuture`; bodies and results are Gson `JsonObject`s, so unknown
  fields are kept. Uses the built-in `java.net.http.HttpClient`; no new dependency.
- Key from the argument or `TELLO_API_KEY`; URL from the argument, `TELLO_API_URL`, or
  `https://api.telloai.io/v1` (https only; plain http for loopback hosts). Requests send
  `User-Agent: tello-java-sdk/<version>`. Timeouts are 30 s for reads (get, list) and
  120 s for every write (tool, agent and crew create/update/delete, crew generation,
  call draft create/revise/confirm); both can be changed on
  `TelloApi.builder()`. Nothing is retried automatically.
- `Idempotency-Key` is sent only when given, except `callDrafts().confirm`, which
  generates a UUID when none is given and reports it on failure.
- Errors: `TelloApiException` (`status`, snake_case `code` as the server sent it,
  `data`, `idempotencyKey`; `http_<status>` for non-envelope responses,
  `invalid_response` for undocumented success statuses or non-object bodies),
  `TelloApiConnectionException` (no response; the cause is kept) and
  `CrewGenerationTimeoutException` (`generateAndWait` ran out of time; carries the job
  id).

### Added (WebSocket error codes)

- `ipNotAllowed` (the connection's address is not on the server key's allowed IP
  list) fails `connect()` with `AuthenticationException`, whose new `ip` field carries
  the address the gateway proved (null when none).
- `insufficientScope` maps to the new `PermissionDeniedException` with
  `requiredScope`; only that command is refused and the connection stays open (a
  `createCall` refused this way ends `waitClosed()` with it).
- An `internalError` answering `auth`, or close 1011 before `auth.ok` (the gateway
  could not check the key), now fails `connect()` with `TelloServerException`
  (`code` `internalError`) instead of `ConnectionClosedException`.
- `ErrorEvent` gains `requiredScope` and `ip`; `Errors.exceptionFor(ErrorEvent)` maps
  an event with all of its fields.

### Changed (docs)

- The gateway is now called the API gateway (api-gateway). The README and package
  description use the new name, and `docs/protocol`, `docs/events` and `docs/errors`
  are synced from the gateway's canonical copies.
- The README lists `ErrorEvent`'s `requiredScope` and `ip`, adds the REST
  `ip_not_allowed` (403, `data.ip`) error and `data.requiredScope` on
  `insufficient_scope`, and states that call event webhooks (`call.ringing`,
  `call.started`, `call.transfer_started`, `call.ended`) are set per agent or crew in
  the Tello portal, not through this SDK.

## 0.1.3 (2026-10-01)

### Fixed (release)

- Same code as 0.1.2. The Maven Central publication of 0.1.2 never completed, so
  0.1.2 cannot be downloaded; use 0.1.3. It carries the client identity query
  described under 0.1.2.

## 0.1.2 (2026-10-01)

### Added (client identity on the upgrade URL)

- The WebSocket upgrade URL now carries `sdk=java`, `version=<package version>`
  and `protocol=<PROTOCOL_VERSION>` so the gateway can log which client
  connected. The URL's path and other query parameters are kept; those three
  keys replace any it already had. The version comes from the Gradle build.

## 0.1.1 (2026-09-30)

### Fixed (production gateway by default)

- **Behavior change**: with no URL argument and no `TELLO_URL`, a client
  (`new TelloClient()`, `new TelloClient(apiKey)`) now connects to the production
  gateway `wss://api.telloai.io/sdk`, the new `ClientConfig.DEFAULT_URL`. The
  default was `ws://localhost:3000/sdk`, a local development gateway, so a client
  built without a URL could not reach Tello. To use another gateway, pass its URL
  or set `TELLO_URL`; an explicit URL still wins over `TELLO_URL`.
- The README and `TelloClient` javadoc examples connected to
  `ws://localhost:3000/sdk`; they now connect to `wss://api.telloai.io/sdk`, and
  the README states the default.

## 0.1.0 (2026-09-30)

- Initial WS realtime client for turn-provider-gateway `/sdk`, ported from
  `tello-python` (behaviour 1:1 with the gateway).
- `TelloClient`: connect (in-band `auth` handshake), `createCall` /
  `answer` / `cancel`, pub/sub event handlers (`on`), `waitClosed`.
- Event parsing for `user.turn` / `agent.turn` / `call.status_changed` (now
  `call.statusChanged`) / `call.completed` / `call.no_answer` (now
  `call.noAnswer`) / `call.failed` / `error`.
- Outbound `{event,data}` envelope vs inbound flat `{type,...}` isolated at the
  module boundary (`Commands` / `EventParser`).
- Error-code → exception mapping; close 4401 → `AuthenticationException`,
  4429 → `SessionReplacedException`.
- Lifecycle correctness (matches the python code-review fixes): `waitClosed()`
  raises on a rejected `createCall` instead of hanging; abnormal mid-call
  disconnect → `ConnectionClosedException`; non-object frames dropped;
  done-flag re-set race guarded; `DISCONNECTED` delivered as a typed `Event`.
- Built-in `java.net.http.WebSocket` transport (auto pong); Gson for JSON.
- `TELLO_API_KEY` / `TELLO_URL` environment-variable config.

### Build (Maven Central release)

- Releases go to Maven Central through the Sonatype Central Portal
  (`com.vanniktech.maven.publish`). Every artifact is signed, the sources and
  javadoc jars ship with the jar, and the POM carries the name, description, URL,
  license, developer, and SCM that Central requires. Pushing a `v<version>` tag
  that matches the project version runs the tests and javadoc, then publishes.
- The Gradle wrapper is regenerated by Gradle 8.14.5 with its distribution
  checksum pinned, and the sources compile as UTF-8.

### Fixed (each call wait ends with its own call)

- **Behavior change**: a `waitClosed()` in progress now returns when the call it
  began in ends, with that call's outcome, even if a terminal-event handler starts
  a follow-up call. It used to carry on into the follow-up call and return only
  when that one ended. Call `waitClosed()` again to wait for the follow-up. A call
  now ends before the event that ends it (terminal event, ending error, or
  `DISCONNECTED`) reaches any handler, so a `createCall` from a handler opens a new
  call, and a late error echoing the previous call's `createCall` no longer ends
  the new one.
- A `callAlreadyActive` answering the `createCall` that opened a call now ends
  `waitClosed()` with `CallAlreadyActiveException`; the wait used to hang. The
  gateway holds its previous call for a short cleanup window after the terminal
  event (`docs/protocol/sdk-ws.v1.md` §4.1), so a `createCall` sent in that window
  never starts a call and gets no `call.created`. Send the `createCall` again
  shortly. A `callAlreadyActive` for a `createCall` sent during a live call is
  still only emitted, and `noActiveCall` still never ends the wait.
- A `createCall` that cannot be sent (for example after the connection closed)
  now ends the call it opened with the send error: its future fails, the client is
  not left with a call in progress, and `waitClosed()` returns instead of hanging.
  Commands sent after the connection closed fail at once with
  `ConnectionClosedException`.

### Fixed (connect transport failures)

- A transport failure in `connect()` (the socket cannot be opened, the upgrade is
  refused, or the `auth` frame cannot be sent) now fails it with
  `ConnectionClosedException`, with the underlying error as its cause. It used to
  surface as the raw `java.net` / `java.io` exception, which `connectBlocking()`
  threw wrapped in a `CompletionException`. Commands sent after such a failure
  fail instead of waiting for an `auth.ok` that never comes.
- The README said an `auth.ok` timeout fails `connect()` with
  `ConnectionClosedException`; it fails with `AuthenticationException`, as it
  always did.

### Fixed (call wait ends only on createCall errors)

- `waitClosed()` no longer returns on an error from a command other than
  `createCall`. It used to end on any error frame while a call was active (except
  `noActiveCall` / `callAlreadyActive`), so a rejected `sendDtmf`
  (`dtmfDigitsInvalid`), `answer`, `cancel`, or `getSummary` made it throw while
  the call was still live, and a caller that then closed the client made the
  gateway cancel the real call. A failed command does not end the call
  (`docs/protocol/sdk-ws.v1.md` §6), so those errors are now delivered only as
  `EventType.ERROR` events and `waitClosed()` keeps waiting for the terminal event
  or the connection close.
- `waitClosed()` still re-raises an error answering the current call's
  `createCall`: a refusal before `call.created`, or a call failure after it, which
  the gateway reports only as an error echoing that `createCall`'s `requestId`.
- `createCall` now always sends a `requestId`: a non-empty caller-supplied value
  unchanged, otherwise a generated UUID. Method signatures are unchanged.

### Changed (breaking — Maven group and Java package)

- Maven coordinates are `io.telloai:tello-sdk` (was `ai.tello:tello-sdk`) and
  every class moved from `ai.tello` to `io.telloai` (`io.telloai.TelloClient`,
  `io.telloai.events.*`, `io.telloai.errors.*`). Maven Central only grants a
  domain namespace to the domain's owner, and `tello.ai` is not ours; the
  service lives on `telloai.io`. Nothing was published under the old group.
- License is Apache-2.0, declared in the published POM.

### Removed (breaking — SMS off the SDK contract)

- `sendSms` removed entirely (`TelloClient.sendSms(to, message)` /
  `sendSms(to, message, requestId)`, `Commands.sendSms`, `EventType.SMS_SENT`,
  and `SmsSentEvent`) — command and `sms.sent` event dropped from the contract.
  The gateway no longer routes a `sendSms` frame, so an old client that sends one
  gets no response at all and blocks until its own timeout.
- Live examples: `SendSms` deleted; `CallSummarySms` / `CallSummarySmsTest`
  renamed to `CallSummary` / `CallSummaryTest` with the SMS half removed
  (`getSummary` is unchanged). `LIVE_SMS_TO` / `LIVE_SMS_MESSAGE` dropped from
  `examples/.env.example`.

### Removed (breaking — agent selection off the SDK path)

- `createCall` no longer takes an `agentId`: `createCall(to)` / `createCall(to, prompt)` /
  `createCall(to, prompt, metadata, requestId)`; the frame never carries an `agentId` key.
- `listAgents` removed entirely (`TelloClient.listAgents`, `Commands.listAgents`,
  `EventType.AGENTS_LISTED`, `AgentsListedEvent` / `AgentInfo`, and the
  `agentIdRequired` error mapping) — command and `agents.listed` event dropped from the contract.

### Changed (in-band auth frame handshake)

- Authentication moved off the WS upgrade and into the connection itself. The
  upgrade no longer sends an `Authorization: Bearer` header (or any `?token=`
  query), so the API key never appears in the URL, headers, logs, or exception
  messages.
- After the socket opens, `connect()` now sends an `auth` frame
  (`{"event":"auth","data":{"token":"<rawApiKey>","requestId":"…?"}}`) as its first
  application frame and withholds every other command until the server replies
  `{"type":"auth.ok",…}`. This is internal: the public API is unchanged — build a
  `TelloClient` and call `connect()` / `connectBlocking()` exactly as before.
- `connect()` fails (throws a `TelloException` from `connectBlocking()`) on an
  `unauthenticated` error frame, a close 4401, or an `auth.ok` wait timeout (bounded
  by the existing connect timeout). `auth.ok` is consumed internally and not
  re-emitted to subscribers.
- `Commands.auth(apiKey, requestId)` added (emits `event:"auth"`, field `token`);
  `EventType.AUTH_OK` added; optional `ClientConfig` auth `requestId` constructor added.

### Changed (command surface)

- Added `EventType.DTMF_ACCEPTED` (`dtmf.accepted`) with a typed
  `DtmfAcceptedEvent` (`requestId`, `messageId`, `digits`); `answer.accepted` /
  `call.created` already handled.

### Changed (camelCase wire contract)

- Inbound frames now use camelCase wire keys (`sessionId`, `callId`, `turnIndex`,
  `previousStatus`, `failureReason`, `requestId`); event types renamed:
  `call.status_changed` → `call.statusChanged`, `call.no_answer` → `call.noAnswer`.
- Status vocabulary now camelCase: `in_progress` → `inProgress`,
  `no_answer` → `noAnswer`.
- Error codes now camelCase: `toRequired`, `agentIdRequired`, `callAlreadyActive`,
  `noActiveCall`, `callRejected`, `internalError` (exception class names unchanged).
- Events now carry `sessionId` (exposed on `Event.sessionId`).
- Outbound commands unchanged (already camelCase).

### Fixes (code review)

- Replace the reassignable `done` future with a single monitor + `callFinished`
  flag (matches Python's in-place latch): a re-entrant follow-up call no longer
  orphans a `waitClosed()` waiter.
- Guard all call state (`active` / `callGen` / `callError` / `callFinished`)
  under one lock; `waitClosed()` reads/clears `callError` under the lock.
- Serialize outbound sends so concurrent `answer`/`createCall`/`cancel` cannot
  trigger `java.net.http.WebSocket`'s overlapping-Text-send `IllegalStateException`.
- `EventParser` tolerates unexpected field types (no throw); `dispatchRaw`
  guards parsing so a malformed frame is dropped, not fatal.
- `close()` waits (bounded) for the receive loop to finish so `DISCONNECTED`
  has fired; `finish()` is run-once.
- `onError` message uses `error.toString()` (avoids "connection error: null").
