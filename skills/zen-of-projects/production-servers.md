# Production Servers

These apply to every project whose merge to the default branch deploys a Heroku app: Scala servers ("Heroku deploys" under "Server Projects"), Spring Boot and other Maven or Gradle servers, and Node.js servers. heroku-ops and the owner read these apps' logs to find and diagnose incidents, so the logs have to be parseable and joinable. The reasons are in `DESIGN.md` (13) of `jamesward/projects`.

- **One JSON object per line on stdout.** Heroku's log router splits on newlines, so a multi-line stack trace becomes unrelated events. Log JSON with `timestamp`, `level` and `message` fields; put a stack trace in a `cause` (or `stack_trace`) field of the same line, where its newlines are escaped; and give every annotation or MDC entry its own top-level field. Logs from libraries (SLF4J, Netty, drivers) go through the same logger and format. Production logs at INFO and above; DEBUG is for local development. Never log credentials, tokens or request bodies.
- **A brief outage of a dependency logs at WARN.** A loop that retries logs a dependency it can't reach (a refused or timed-out connection) at `WARN` until the failures have lasted a minute, then at `ERROR`: heroku-ops alerts on 10 `ERROR` lines in 5 minutes, and a blip that heals by itself isn't an incident (rpms#4: a database unreachable for 30 seconds, retried every 2 seconds at `ERROR`, started an incident run). Other failures log at `ERROR` at once.
- **A request id on every entry made while a request is handled.** Heroku's router puts a unique id in the `X-Request-ID` header of every request (it keeps a client-supplied one of 20 to 200 ASCII letters, digits or `+/=-`) and prints the same value as `request_id` in its own log line. Log it as the top-level field `request_id` on every entry written during the request, including the request-served line, so a router line, the app's lines and an error join on it. Entries outside a request (startup, background jobs) have no `request_id`, and a request without the header (local development, tests) gets none either; don't invent one. Cover it with a test that sends the header and checks that an entry made by the handler carries it.
- **Runtime metrics on.** Every production app has the Heroku Labs feature `log-runtime-metrics` (free): `heroku labs:enable log-runtime-metrics -a <app>`, then a restart. Heroku then writes, for each dyno about every 20 seconds, `sample#memory_total`, `memory_rss`, `memory_cache`, `memory_swap`, `memory_quota` and `load_avg_1m/5m/15m` into the log stream, so memory pressure shows in the logs before it becomes R14 errors, on every dyno type (Heroku's metrics API covers only Standard and Performance dynos). Heroku writes these lines, so they aren't JSON; heroku-ops parses them as they are. It isn't available for Fir-generation apps. Turning it on changes the app's Heroku settings, so the maintenance routine doesn't: if `AGENTS.md` doesn't say it is on, say in the report that the owner should enable it (and `needs-human` an open PR or issue for it). The factory's `heroku control` routine reports watched apps without it.
- **An abuse guard in front of every public route.** Anyone on the internet reaches these apps, and the owner pays for what they do. Every request passes a guard that identifies the client (the `X-Forwarded-For` hop Heroku's router appends), answers scanner probes (`/.env`, `*.php`, `/wp-admin`) with a cheap `404` and flags the client, and gives each client a budget for the routes that do costly work: a download or parse of third-party content, a clone, storage, a paid API call, a publish. A budget is of requests per client, not distinct keys, unless the cost is per key (a cache miss). Thresholds, actions and an `observe` mode are config vars, so a new flood is handled with config rather than a deploy. A bound inside the app on work that runs past its request (a semaphore on concurrent jobs) stays in the app: the guard bounds requests, not what they start. Test that a client past its budget gets `429` while its other requests and other clients pass, and that a probe is a `404` that flags the client.
- **Record it.** `AGENTS.md` says that the app logs JSON with `request_id`, which logger does it, that runtime metrics are on, and which routes the guard budgets (with their config vars).
- **Adding this to an existing app** changes what the app logs and how, and which requests it refuses, so it is alignment beyond version bumps (`zen-of-maintenance` Maintenance Routine step 7): its own PR, labeled `needs-human`, never merged by the routine.

### Scala (ZIO)

Use `zio-logging` with its console JSON logger and the SLF4J bridge, so Java libraries log through ZIO. The reference is `AppLogging.json` in `jamesward/javadoccentral` (`zio-logging` and `zio-logging-slf4j2-bridge`; `consoleJsonLogger` with a format of `timestamp`, `level`, `thread`, `message`, `cause` and `LogFormat.annotations`; the default loggers removed; an INFO floor). Install it as the app's `bootstrap` layer, not with `.provide`, so fibers the server forks inherit it. The request id is a log annotation. With zio-http, apply the annotation outside `requestLogging`, so the request-served line carries it too:

```scala
val requestId = Middleware.logAnnotate((req: Request) =>
  req.headers.get("X-Request-ID").map(LogAnnotation("request_id", _)).toSet)

routes @@ Middleware.requestLogging() @@ requestId
```

Work a request forks, `forkDaemon` included, inherits the annotation (a forked fiber copies its parent's `FiberRef`s), so background lines the request started join it too, which is the intended behavior; count or match log lines in tests accordingly. A job started outside a request (a schedule, startup) has none. Test it with `ZTestLogger.logOutput`: run the routes with and without the header and compare each entry's `annotations.get("request_id")`.

With zio-http, the guard is `com.jamesward:zio-http-guard` (`com.jamesward.zio_http_guard.guard.Guard`), applied outermost to all of the app's routes, MCP included, with the request logger inside it so its lines carry the guard's `client_ip`, `guard_tier` and `guard_reason`. Its README lists the detectors and the `GUARD_*` config vars; the references are `JavadocsGuard` in `jamesward/javadoccentral` and `SkillsJarsGuard` in `skillsjars/skillsjars`. Use at least:

- `Probe.path` with `Probe.suspectPath`, judging the path without its `.well-known` segments: MCP clients' OAuth discovery also asks under the endpoint (`/mcp/.well-known/oauth-protected-resource`), which `suspectPath` allows only as the first segment, and a probe flags the whole client (it locked Codex out of javadocs.dev's `/mcp`).
- `NewKeyPerClient` for each costly route, with its own config prefix (`NewKeyPerClient.settings("GUARD_DEPLOY", defaults)`) and defaults sized for the route. An MCP `tools/call` that does the same work counts against the same budget (`JavadocsGuard.mcpAsApi`).
- `ClientHints.detector`.

```scala
routes @@ Middleware.requestLogging(loggedRequestHeaders = ClientId.identifyingHeaders) @@ requestId @@ Guard.fromEnvironment
```

Build the guard in a layer (`ZLayer.scoped(Guard.make(...))`, its config from `ZIO.config(GuardConfig.config())`) provided with the app's other layers. In tests, apply a built guard's `middleware` to stub routes and send `X-Forwarded-For`: a request without it isn't judged.

### Spring Boot

Use Spring Boot's built-in structured logging: `logging.structured.format.console=logstash` (or `ecs`) in `application.properties`, which puts MDC entries in the JSON as fields and a stack trace in a single field. Put the header in the MDC with a servlet filter that sets `request_id` first and removes it in `finally`; keep that filter first in the chain so every later entry has it.

### Node.js

Use `pino`, which writes one JSON object per line, with `pino-http` for requests. Make its `genReqId` return the `X-Request-ID` header, and bind the value as `request_id` on the per-request logger (`req.log`) that handlers log through.
