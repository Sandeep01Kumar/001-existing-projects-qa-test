# Technical Specification

# 1. Introduction

## 1.1 Executive Summary

This repository, titled `hao-backprop-test` in its `README.md`, is a deliberately minimal Node.js HTTP responder. It consists of five flat files at the repository root — one 342-byte entry script (`server.js`), an npm manifest (`package.json`), an empty npm lock graph (`package-lock.json`), a two-line `README.md`, and two zero-byte ignore-list files (`.blitzyignore.txt`, `test.blitzyignore.txt`) — and no sub-folders, no dependencies, no tests and no build pipeline. The system's entire behaviour is a loopback HTTP listener on `127.0.0.1:3000` that answers every request, regardless of method, path, headers or body, with status `200`, `Content-Type: text/plain`, and the 14-byte body `Hello, World!\n`.

**Project overview.** The repository's own front page states its purpose: `# hao-backprop-test` followed by `test project for backprop integration. Do not touch!` (`README.md` lines 1–2). The system is therefore an integration-test sandbox — a stable, dependency-free target used to exercise external integration and tooling against a running process whose behaviour cannot vary. It is not a product, service or library: `server.js` exports nothing, declaring no `module.exports` or `export`, and the npm manifest declares no `dependencies`, `devDependencies`, `engines`, `repository` or `files`.

**Core problem being solved.** Integration and tooling validation needs a target with zero independent variables. Every artefact in this repository removes variability: the listener address and port are hard-coded constants (`server.js` lines 3–4), the response is a literal (`server.js` lines 7–9), the request is never inspected (`req` is accepted but unused on line 6), the install graph is empty (`package-lock.json` holds a single `packages` entry, the root `""`), and `scripts.test` is npm's placeholder `echo "Error: no test specified" && exit 1`, which fails deterministically. A run against this system either reaches `127.0.0.1:3000` and receives exactly `Hello, World!` or it does not; there is no application logic between the probe and the verdict.

**Stakeholders and users.** The user population is small and internal, as the repository contains no authentication, no accounts, no persistence and no user-facing interface of any kind.

| Stakeholder | Relationship to the system | Evidence |
|---|---|---|
| Integration / QA engineers | Run the process as a live target and assert the fixed response | `README.md` line 2 frames the repository as a backprop-integration test project |
| Test-environment operators | Provision the host and a free loopback port 3000, with a Node.js runtime | `server.js` lines 3–4, 12–14; no `engines` constraint in `package.json` |
| Repository maintainers | Control the code as a frozen fixture ("Do not touch!") | `README.md` line 2; single commit `28e5918` on `main` |
| Manifest author / owner | Attribution recorded in the package metadata | `package.json` line 9 (`"author": "hxu"`) |

**Business impact and value proposition.** The value is diagnostic, not commercial: a one-file, zero-dependency process produces an unambiguous pass/fail signal for integration plumbing — network reachability, process supervision, port allocation, HTTP framing and response-body comparison — with no confounding application behaviour. The cost side is equally small: `npm ci` or `npm install` resolves zero packages, so a test environment needs only a Node.js runtime; and because the process requires nothing beyond Node's built-in `http` module (`server.js` line 1, the sole import), it has no supply-chain surface. The trade-off is that the system delivers no business capability whatsoever — no routing, no data, no configuration and no error handling — so it must not be mistaken for a production service. Its only bind failure mode is an unhandled `'error'` event that terminates the process with `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000`, which is the appropriate behaviour for a fixture that must fail loudly rather than degrade quietly.


## 1.2 System Overview

The system is a single-process HTTP responder with no internal structure beyond one file. Its architecture is best described as a fixed response contract delivered over loopback TCP: the process opens one listening socket at startup, and every accepted connection is answered with the same 14 bytes. There are no layers, no services, no data stores and no external integrations to describe.

### 1.2.1 Project Context

**Business context and market positioning.** The repository is an internal engineering fixture, not a market-facing product. `README.md` line 1 names it `hao-backprop-test` and line 2 declares `test project for backprop integration. Do not touch!`. The npm manifest restates this at the package level: `name: "hello_world"`, `version: "1.0.0"`, `description: "Hello world in Node.js"`, `license: "MIT"` (`package.json` lines 2–4, 10) — with `"private": false` unset and no `repository`, `homepage` or `keywords` field, there is no published-artefact or distribution posture. The positioning is therefore "inert reference target": something a CI job, environment check or integration harness can start and probe without interpreting application semantics.

**Current system limitations.** No predecessor or superseded system exists. The Git history of the default branch is a single commit, `28e5918 Add files via upload`, and the branches `main`, `origin/main`, `QA-win-vm-15-dec` and `origin/QA-Linux-env-20-nov` all resolve to that same commit, so this repository has no migration, upgrade or replacement dimension. Limitations are intrinsic to the design rather than inherited:

| Limitation | Consequence | Evidence |
|---|---|---|
| Request is never inspected | Method, path, query string, headers and body cannot influence the response; every route is `/` | `server.js` line 6 (handler arity, `req` unused); observed identical replies for `GET /` and `POST /nonexistent?q=1` |
| Address and port are compile-time constants | Cannot be repositioned without editing source; no `process.env` or configuration read anywhere | `server.js` lines 3–4 |
| No error handling or shutdown logic | A bind conflict terminates the process via an unhandled `'error'` event; no `SIGTERM`/`SIGINT` handling | `server.js` lines 6–14; observed `Error: listen EADDRINUSE` with exit code 1 |
| No test harness | `npm test` runs npm's placeholder and exits 1 unconditionally; no test framework is declared | `package.json` line 7 |
| Manifest entry point is wrong | `main` declares `index.js`, which does not exist; the real entry script is `server.js` | `package.json` line 5 |

**Integration with the existing enterprise landscape.** The repository integrates with nothing. It declares no dependencies in any npm category, so its install graph resolves to the single root entry `""` in `package-lock.json` (`lockfileVersion: 3`, `requires: true`); it makes no outbound network calls; it reads no environment variables, files, secrets or credentials; and it starts no database, queue or cache client. Its only integration surface is inbound: an HTTP listener bound to loopback. Two consequences follow for an enterprise test landscape: the fixture introduces no supply-chain review burden, and it is unreachable from outside the host, so any probe must run on the same machine as the process (`server.js` line 3 pins `127.0.0.1`).

### 1.2.2 High-Level Description

**Primary system capabilities.** The system exposes exactly three observable capabilities.

| Capability | Description | Evidence |
|---|---|---|
| Start an HTTP listener | Binds TCP port 3000 on the loopback interface; `npm start` resolves to the default `node server.js` | `server.js` lines 3–4, 12; `package.json` defines no `start` script |
| Emit a startup trace | Logs `Server running at http://127.0.0.1:3000/` once, from the listen callback | `server.js` lines 12–14 |
| Answer every request identically | Sets status `200`, `Content-Type: text/plain`, writes the body `Hello, World!\n`, ends the response | `server.js` lines 7–9 |

**Major system components.** The repository has no module decomposition; every component is a file at the root.

| Component | Role | Evidence |
|---|---|---|
| `server.js` | Sole executable artefact — the whole application | 15 lines, 342 bytes; only `require` is the built-in `http` (line 1) |
| `package.json` | npm manifest: identity, entry-point declaration, test hook | `name`, `version`, `description`, `main`, `scripts`, `author`, `license` — no dependency, `engines` or `repository` key |
| `package-lock.json` | Lock file recording an empty install graph | `lockfileVersion: 3`; `packages` holds only the root `""` |
| `README.md` | Two-line statement of purpose and change prohibition | `README.md` lines 1–2 |

Two further files, `.blitzyignore.txt` and `test.blitzyignore.txt`, are both zero bytes and exclude nothing; they configure analysis tooling rather than participating in runtime behaviour.

**Core technical approach.** The design is one CommonJS script over Node's built-in `http` module, with no framework and no dependency graph. `hostname` and `port` are module-level constants; the server is created from an inline arrow listener and stored in a module-level constant; the listener unconditionally overwrites `statusCode`, sets a single header and ends the response. Because the handler is synchronous and has no I/O, requests are served on the event loop with no concurrency management, timeouts, or per-request logging. The core of the artefact is four statements:

```javascript
res.statusCode = 200;
res.setHeader('Content-Type', 'text/plain');
res.end('Hello, World!\n');
```

The resulting request path has a single branch-free route from socket acceptance to response:

```mermaid
flowchart LR
    Client[HTTP client<br/>curl, browser, integration probe]
    subgraph Proc["node server.js — single OS process"]
        Listen[server.listen<br/>127.0.0.1:3000]
        Handler[Inline request handler<br/>req accepted but never inspected]
        Reply[Fixed reply<br/>200 · text/plain · Hello, World!]
    end
    Client --> Listen
    Listen --> Handler
    Handler --> Reply
    Reply --> Client
```

Because `req` is unused, the reply is independent of method, path, query, headers and body — confirmed by issuing `GET /` and `POST /nonexistent?q=1` (with a body and `Accept: application/json`) against separate runs and receiving byte-identical `200`/`text/plain`/14-byte responses.

### 1.2.3 Success Criteria

The repository defines no formal objectives, service levels or KPI document; no roadmap, backlog or acceptance-criteria file is tracked. The criteria below are the properties the code itself makes verifiable, each observed against a running process on Node v22.23.5.

**Measurable objectives.**

| Objective | Measurement | Observed result |
|---|---|---|
| Process starts and binds loopback port 3000 | Process stays alive; stdout contains the startup line | Sat indefinitely, logging `Server running at http://127.0.0.1:3000/` |
| Every request receives the fixed contract | Status, `Content-Type` header, exact body length | `200 OK`, `text/plain`, `Content-Length: 14`, `Hello, World!` |
| Zero-dependency installation | Package count resolved by `npm ci` / `npm install` | Lock file holds only the root entry; no package is fetched |
| Bind conflict fails loudly | Process exit status and stderr on second instance | Exit code 1 with `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000` |

**Critical success factors.** Two preconditions decide every run. First, a Node.js runtime must be present, and the manifest declares no `engines` range to enforce a version, so the requirement is implicit in the language features used (arrow functions, template literals, `const`) and satisfied by any current LTS release. Second, `127.0.0.1:3000` must be free on the host, because both values are hard-coded in `server.js` and no override mechanism exists. A third, softer factor is repository immutability: `README.md` line 2 instructs `Do not touch!`, so any change to `server.js` invalidates the fixture's premise.

**Key performance indicators.** No KPI, SLO or benchmark is defined anywhere in the repository. The only quantities that can be asserted are structural and binary — listener reachable or not, response body equal to `Hello, World!` or not, install graph empty or not. The system has no throughput, latency or availability target, no metrics endpoint, and no logging beyond the single startup line, so it cannot report on its own health; the integration harness that drives it owns the verdict.


## 1.3 Scope

The scope is unusually narrow and is defined entirely by what the checked-out code does. Nothing in the repository declares intended future functionality, so the boundaries below distinguish exercised behaviour from capabilities the code demonstrably does not have.

### 1.3.1 In-Scope

**Core features and functionalities.** The must-have capability set is the three behaviours in §1.2.2 and nothing more.

| In-scope capability | Behaviour guaranteed | Evidence |
|---|---|---|
| Serve HTTP over loopback | Listener accepts connections on `127.0.0.1:3000` for the life of the process | `server.js` lines 3–4, 12–14 |
| Return a fixed, uniform response | Every request receives `200`, `Content-Type: text/plain`, body `Hello, World!\n` (14 bytes) | `server.js` lines 7–9; observed for `GET`, `POST` and `HEAD` |
| Report readiness on stdout | One startup line naming the reachable URL | `server.js` lines 12–14 |
| Install without artifacts | `npm ci` / `npm install` complete against an empty lock graph | `package-lock.json` `packages` map with only the root `""` |

**Primary user workflows.** All workflows are operator- or harness-driven; the system has no end-user interaction.

| Workflow | Steps | Expected outcome |
|---|---|---|
| Start the fixture | Run `node server.js`, or `npm start` (npm falls back to `node server.js`) | Process listens; `Server running at http://127.0.0.1:3000/` is printed |
| Probe the fixture | Send any request to `http://127.0.0.1:3000/` from the same host | `200 OK`, `text/plain`, body `Hello, World!` |
| Provision dependencies | Run `npm ci` in a clean checkout | Zero packages resolved; no registry fetch beyond metadata |
| Stop the fixture | Terminate the process | Listener closes with the process; no shutdown handler runs |

**Essential integrations.** One inbound integration point exists: the HTTP listener. It is consumed by whatever client the harness supplies — `curl`, a browser on the same host, or an integration-test HTTP client. No outbound integration exists: `server.js` imports only Node's built-in `http` module (line 1), and no file in the repository references an external host, service, queue or datastore.

**Key technical requirements.** The runtime requirements are implicit because the manifest declares no `engines` range, no dependencies and no scripts beyond the placeholder test hook.

| Requirement | Detail | Evidence |
|---|---|---|
| Node.js runtime | Must supply the built-in `http` module; observed working on Node v22.23.5 | `server.js` line 1; `package.json` has no `engines` key |
| Free loopback port 3000 | Cannot be overridden; a conflict aborts startup with exit code 1 | `server.js` lines 3–4; observed `EADDRINUSE` |
| CommonJS loading | Script uses `require` and declares no exports | `server.js` lines 1, 6, 12; no `module.exports` |
| Same-host probe origin | Loopback bind makes the listener unreachable from other hosts | `server.js` line 3 |

**Implementation boundaries.** The system boundary encloses exactly one OS process containing one listening socket, one inline synchronous request handler and two module-level constants (`hostname`, `port`). Everything else — the host operating system, the TCP/IP stack, the invoking shell, the process supervisor, and the probing client — lies outside the system and is not controlled or observed by it.

**User groups covered.** Coverage is limited to technical operators on the host that runs the process: integration and QA engineers, test-environment operators and repository maintainers. There are no consumer, administrative, privileged or authenticated user classes, because the code contains no authentication, authorisation, session, account or role concept of any kind.

**Geographic and market coverage.** None. The service binds the loopback interface only (`server.js` line 3), so its reachable surface is a single machine; there is no deployment topology, region, locale, internationalisation or market segmentation anywhere in the repository. Response text is a fixed ASCII literal with no localisation mechanism.

**Data domains included.** The system holds no data domain. It performs no reads or writes of files, databases, caches or queues; accepts no request parameters; persists nothing; and carries no in-memory state across requests beyond the immutable module-level constants. The only datum the system produces is the constant 14-byte response body defined at `server.js` line 9.

### 1.3.2 Out-of-Scope

The following capabilities are explicitly outside the scope of this system. Each is listed because a reader could reasonably expect it of an HTTP service, and each is absent from the code rather than deferred by documentation.

| Excluded capability | Why it is out of scope | Evidence |
|---|---|---|
| Routing and multiple endpoints | The handler never inspects `req.url`; every path, including non-existent ones, returns the same body | `server.js` line 6; observed `POST /nonexistent?q=1` → `Hello, World!` |
| Request parsing | No body reader, query parser or header inspection exists | Handler ignores `req` entirely |
| Configuration and environments | No `process.env`, config file, `.env`, CLI argument or `engines` declaration | Text search across all files found no match |
| Persistence and state | No database driver, ORM, file I/O or cache client; no dependency of any kind | `package.json`, `package-lock.json` |
| Authentication, authorisation, TLS | Plain HTTP on loopback; no token, session, credential or certificate handling | `server.js` lines 1–14 |
| Observability | No metrics endpoint, structured logging, tracing or health probe; only one startup `console.log` | `server.js` lines 12–14 |
| Automated testing and CI | `scripts.test` is npm's placeholder that exits 1; no framework, config or workflow file exists | `package.json` line 7; search found no test or CI artefacts |
| Build, lint and containerisation | No bundler, transpiler, linter, `Dockerfile` or pipeline definition | No source tree beyond the root; no dependency to run tooling |
| Resilience and lifecycle control | No error listener, timeout, retry, graceful shutdown or signal handling; a bind conflict kills the process | `server.js` lines 6–14; observed `EADDRINUSE` exit 1 |
| Production hardening | Loopback-only bind, unauthenticated listener, no rate limiting, no security headers | `server.js` lines 3, 7–9 |

**Future phase considerations.** No future phase is planned, documented or implied by the repository: there is no roadmap, backlog, changelog, `TODO` marker or issue template in the tracked tree, and the default branch consists of the single commit `28e5918 Add files via upload`. `README.md` line 2 additionally instructs `Do not touch!`, which frames any functional extension as new work requiring the fixture constraint to be lifted, not as a pending phase of this system. Readers should therefore treat the capability list in §1.3.1 as closed.

**Integration points not covered.** The system provides nothing for message queues, event buses, scheduled jobs, webhooks, outbound HTTP calls, service discovery, identity providers, telemetry backends, or any datastore. It also offers no integration contract beyond "send any HTTP request, receive `Hello, World!`" — no OpenAPI document, schema, version header, content negotiation or error-response format exists, so consumers cannot rely on structured error signalling; a request that reaches the listener cannot fail at the application level, and a request that does not reach it fails at the transport level instead.

**Unsupported use cases.** The system must not be used as a production service, a reverse-proxy or API gateway backend, a load-testing subject whose behaviour varies under different inputs, a health-check endpoint that reports dependency state, a route under test for path-based assertions, or a demonstration of error handling — each is contradicted either by the fixed response (`server.js` lines 7–9), the loopback bind (`server.js` line 3), or the total absence of request inspection and error handling in the handler (`server.js` lines 6–14).


## 1.4 References

- `server.js` — sole executable artefact (15 lines, 342 bytes): built-in `http` import on line 1, hard-coded `hostname`/`port` on lines 3–4, `http.createServer` with an inline listener that sets `200`, `text/plain` and `Hello, World!\n` on lines 6–10, and the logging `server.listen` call on lines 12–14; establishes every runtime capability and limitation described in §1.2 and §1.3.
- `package.json` — npm manifest (`hello_world` v1.0.0, MIT, author `hxu`): establishes the declared entry point `index.js` on line 5, the placeholder failing test hook on line 7, and the absence of any dependency, `engines`, `repository` or `files` key.
- `package-lock.json` — lock file with `lockfileVersion: 3` and a single `packages` entry for the root `""`; establishes that the install graph resolves to zero packages.
- `README.md` — two-line front page (`# hao-backprop-test`; `test project for backprop integration. Do not touch!`); establishes the repository's stated purpose and immutability instruction.
- `.blitzyignore.txt` — zero-byte ignore-list file; establishes that no path in this repository is excluded from analysis.
- `test.blitzyignore.txt` — zero-byte ignore-list file; likewise excludes nothing.
- `/` (repository root) — flat layout of six files with no sub-folders; establishes the absence of a source tree, test suite, build pipeline or documentation set.

No external or web sources were used; every statement in this section is drawn from the files above and from direct observation of the running process (`node server.js` on Node v22.23.5, probed with `curl` for `GET /`, `POST /nonexistent?q=1`, `HEAD /`, plus `npm test`, `npm start` and a deliberate second instance to observe `EADDRINUSE`).


# 2. Product Requirements

## 2.1 Feature Catalog

The product decomposes into three features. The set is closed: every behaviour the checked-out code performs is covered below, and no capability is catalogued that the repository does not implement. Each feature is `Completed` because its behaviour is present and observable in `server.js` and the npm manifests on the current commit (`28e5918`).

| ID | Feature name | Category | Priority |
|---|---|---|---|
| F-001 | Loopback HTTP Listener Lifecycle | Runtime / Network | Critical |
| F-002 | Uniform Fixed-Response HTTP Contract | API behaviour | Critical |
| F-003 | Packaging and Launch Contract | Build / Distribution | High |

Two files are deliberately excluded from the catalog because they carry no product behaviour: `.blitzyignore.txt` and `test.blitzyignore.txt` are both zero-byte analysis-tooling ignore lists (confirmed by `wc -c -l` returning `0 0`), and `README.md` is a two-line statement of purpose, not a feature.

### 2.1.1 F-001 — Loopback HTTP Listener Lifecycle

| Field | Value |
|---|---|
| Unique ID | F-001 |
| Feature name | Loopback HTTP Listener Lifecycle |
| Category | Runtime / Network |
| Priority level | Critical |
| Status | Completed |

**Overview.** The process opens exactly one TCP listening socket on the loopback interface at `127.0.0.1`, port `3000`, and stays resident until the process is terminated. Both values are module-level constants (`server.js` lines 3–4), and the listener is created by `http.createServer(...)` and started by `server.listen(port, hostname, callback)` (`server.js` lines 6, 12).

**Business value.** This is the precondition for every other behaviour: without a reachable listener, the integration fixture described in §1.1 produces no signal. It fixes the two variables that would otherwise make an integration run ambiguous — the address and the port — so a probe either reaches the process or fails at the transport layer.

**User benefits.** An integration or QA engineer can hard-code `http://127.0.0.1:3000/` in a harness, and a test-environment operator can assert readiness from the single stdout line, with no discovery step, no service registry and no configuration file to consult.

**Technical context.** The listener is served by Node's built-in `http` module, the file's only import (`server.js` line 1), and the listen callback writes one readiness line with `console.log` (`server.js` lines 12–14). No `'error'` listener, timeout, retry policy or shutdown handler exists: the string patterns `on('error'`, `SIGTERM`, `SIGINT` and `try`/`catch` do not occur anywhere in the tracked files, so bind failure surfaces as an unhandled `'error'` event and process exit.

| Dependency type | Detail |
|---|---|
| Prerequisite features | None. F-001 is the root feature; it depends only on the Node.js runtime. |
| System dependencies | A Node.js runtime supplying the built-in `http` module; observed working on Node v22.23.5. `package.json` declares no `engines` range, so no version is enforced. |
| External dependencies | TCP port `3000` free on the `127.0.0.1` interface of the host. No package, service, credential or file is required. |
| Integration requirements | The listener is inbound-only and loopback-bound (`server.js` line 3), so every consuming probe must run on the same host. No outbound integration exists. |

### 2.1.2 F-002 — Uniform Fixed-Response HTTP Contract

| Field | Value |
|---|---|
| Unique ID | F-002 |
| Feature name | Uniform Fixed-Response HTTP Contract |
| Category | API behaviour |
| Priority level | Critical |
| Status | Completed |

**Overview.** Every accepted request receives the same reply: status `200`, header `Content-Type: text/plain`, and the 14-byte body `Hello, World!\n` (`server.js` lines 7–9). The handler never reads `req`, so method, path, query string, headers and body are all irrelevant to the outcome.

**Business value.** The feature converts the fixture into a deterministic assertion: a comparison of status, content type and body either matches exactly or it does not. Because the reply cannot vary, a mismatch is attributable to the surrounding integration plumbing — network reachability, proxying, process supervision, port allocation or HTTP framing — and never to application logic.

**User benefits.** Harness authors write one assertion for all cases, and the same assertion covers `GET`, `POST`, `HEAD` and non-existent paths. No fixtures, schemas, seed data or expected-error catalogue are needed.

**Technical context.** The contract is three statements in the inline arrow handler: `res.statusCode = 200`, `res.setHeader('Content-Type', 'text/plain')`, `res.end('Hello, World!\n')`. Node writes `Content-Length: 14` because the response ends in a single chunk, and defaults the connection headers to `Connection: keep-alive` and `Keep-Alive: timeout=5`; no `Server` header is emitted. Verified against a running instance for `GET /`, `POST /nonexistent?q=1` (with a JSON body and `Accept: application/json`) and `HEAD /anything` — byte-identical status, content type and body each time.

| Dependency type | Detail |
|---|---|
| Prerequisite features | F-001. The contract is produced by the request handler that F-001's listener owns; without a bound socket no reply is ever emitted. |
| System dependencies | Node.js built-in `http` module for response framing (`Content-Length`, connection reuse); no template engine, serialiser or framework. |
| External dependencies | None. The body is a literal at `server.js` line 9; no data source, locale or configuration feeds it. |
| Integration requirements | Consumers must accept `text/plain` and compare the body including its trailing newline; a client that trims trailing whitespace would not distinguish `Hello, World!` from `Hello, World!\n`. |

### 2.1.3 F-003 — Packaging and Launch Contract

| Field | Value |
|---|---|
| Unique ID | F-003 |
| Feature name | Packaging and Launch Contract |
| Category | Build / Distribution |
| Priority level | High |
| Status | Completed |

**Overview.** The npm manifest and lock file define how the fixture is identified, installed and launched. `package.json` declares `name: "hello_world"`, `version: "1.0.0"`, `description: "Hello world in Node.js"`, `license: "MIT"` and `author: "hxu"` (lines 2–4, 9–10); `package-lock.json` records `lockfileVersion: 3` with a `packages` map whose only entry is the root `""`. `npm start` — which `package.json` does not define — falls back to npm's default `node server.js` and was observed printing the readiness line.

**Business value.** A zero-package install graph means the fixture can be provisioned in a locked-down or offline test environment with nothing but a Node.js runtime, and introduces no supply-chain review burden. This is what allows the repository to be used as an always-available integration target rather than a project requiring dependency upkeep.

**User benefits.** Test-environment operators run `npm ci` and get a reproducible empty install in seconds; no lock-file drift, vulnerability triage or registry availability can block a test run. `npm start` gives a conventional launch command without any script being declared.

**Technical context.** The lock graph was verified by loading `package-lock.json`: it contains no `dependencies`, `devDependencies`, `peerDependencies`, `optionalDependencies`, `bin` or `requires` map on any entry, so nothing resolves from the registry. Two manifest defects are intrinsic to this feature and are recorded as constraints in §2.4.3: `main` declares `index.js`, which does not exist (`require('./')` fails with `MODULE_NOT_FOUND`), and `scripts.test` is npm's placeholder `echo "Error: no test specified" && exit 1`, which fails unconditionally.

| Dependency type | Detail |
|---|---|
| Prerequisite features | None at runtime; the manifest is independent of F-001 and F-002. Its launch path, however, is what starts F-001, so `npm start` is the operator-facing entry into both. |
| System dependencies | The npm CLI (for `npm ci`, `npm start`, `npm test`) and a Node.js runtime to execute `node server.js`. |
| External dependencies | None declared. No registry dependency, no install-time script, no post-install hook exists in the manifest. |
| Integration requirements | Any pipeline that clones and runs this repository must invoke `npm start` or `node server.js` directly; it must not rely on `main`, which points at a non-existent file, and must not treat the failure of `npm test` as a build break of a real suite. |


## 2.2 Functional Requirements Table

The thirteen requirements below are the testable expression of the three catalogued features. Every requirement is derived from statements present in `server.js` or the npm manifests and, where the statement concerns runtime behaviour, was confirmed against a running instance on Node v22.23.5. Requirements are versioned with the release they describe: baseline `v1.0.0`, revision 1, commit `28e5918` (the repository's only commit). The baseline changes only if the fixture's premise does — `README.md` line 2 instructs `Do not touch!`.

Priority uses MoSCoW (Must-Have / Should-Have / Could-Have); complexity is uniformly Low because each requirement is realised by at most three statements in a single 15-line file.

| Requirement ID | Requirement | Priority | Complexity |
|---|---|---|---|
| F-001-RQ-001 | Bind TCP port 3000 on `127.0.0.1` only | Must-Have | Low |
| F-001-RQ-002 | Emit one readiness line naming the reachable URL | Should-Have | Low |
| F-001-RQ-003 | Abort with a non-zero exit status when the port is taken | Must-Have | Low |
| F-001-RQ-004 | Serve until the process is terminated, with no shutdown logic | Should-Have | Low |
| F-002-RQ-001 | Return status `200` for every request | Must-Have | Low |
| F-002-RQ-002 | Declare `Content-Type: text/plain` on every response | Must-Have | Low |
| F-002-RQ-003 | Return the exact 14-byte body `Hello, World!\n` | Must-Have | Low |
| F-002-RQ-004 | Produce an identical reply regardless of method, path, headers or body | Must-Have | Low |
| F-002-RQ-005 | Reuse HTTP/1.1 connections using Node's defaults | Could-Have | Low |
| F-003-RQ-001 | Publish a stable package identity (`hello_world` 1.0.0, MIT, `hxu`) | Should-Have | Low |
| F-003-RQ-002 | Install with zero packages resolved | Must-Have | Low |
| F-003-RQ-003 | Launch the server through `npm start` | Should-Have | Low |
| F-003-RQ-004 | Keep `npm test` failing deterministically while no suite exists | Could-Have | Low |

### 2.2.1 F-001 Functional Requirements

#### F-001-RQ-001 — Bind TCP port 3000 on the loopback interface

| Aspect | Detail |
|---|---|
| Acceptance criteria | After `node server.js`, the process is alive and a request to `http://127.0.0.1:3000/` is answered; no socket is listening on a non-loopback address. |
| Priority / complexity | Must-Have / Low |
| Input parameters | None at runtime. The address and port are constants: `hostname = '127.0.0.1'`, `port = 3000` (`server.js` lines 3–4). No CLI argument, environment variable or config file is read. |
| Output / response | One listening socket; `server.listen(port, hostname, callback)` invoked at `server.js` line 12. |
| Performance criteria | Bind completes within the process's first second; observed listening after a 1.2 s wait. No latency target applies to the accept path. |
| Data requirements | None. No file, datastore or cache is opened. |
| Business rules | The listener is the fixture's sole inbound surface; it must be reachable from the same host and from nowhere else. |
| Data validation | Not applicable — no input is validated at bind time. |
| Security requirements | Loopback binding (`server.js` line 3) is the security control: the unauthenticated listener is unreachable from other hosts. Binding `0.0.0.0` would violate the requirement. |
| Compliance requirements | None declared in the repository. |

#### F-001-RQ-002 — Emit one readiness line naming the reachable URL

| Aspect | Detail |
|---|---|
| Acceptance criteria | Immediately after a successful bind, stdout contains exactly `Server running at http://127.0.0.1:3000/` and nothing else for that event. |
| Priority / complexity | Should-Have / Low |
| Input parameters | The two module-level constants interpolated by a template literal (`server.js` line 13). |
| Output / response | One line on stdout from the listen callback; no log level, timestamp, JSON structure or destination other than stdout. |
| Performance criteria | Printed once, from the listen callback, so it cannot appear before the socket is accepting. |
| Data requirements | None. |
| Business rules | Operators assert readiness by matching this line; changing its text changes the readiness contract. |
| Data validation | The line must contain the same address and port the listener bound, which the shared constants guarantee. |
| Security requirements | The line exposes only a loopback address and port — no credential, token or internal hostname. |
| Compliance requirements | None declared in the repository. |

#### F-001-RQ-003 — Abort with a non-zero exit status when the port is taken

| Aspect | Detail |
|---|---|
| Acceptance criteria | Starting a second instance while the first holds port 3000 terminates the second with exit code 1 and stderr containing `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000`. |
| Priority / complexity | Must-Have / Low |
| Input parameters | External state only: the availability of `127.0.0.1:3000`. |
| Output / response | Unhandled `'error'` event on the `Server` instance, Node's stack trace on stderr, process exit code 1. |
| Performance criteria | Fails during startup, before the readiness line is printed. |
| Data requirements | None. |
| Business rules | The fixture must fail loudly rather than degrade quietly, so a harness never probes a stale or absent listener. This behaviour is emergent from the absence of an `'error'` listener — no handler implements it. |
| Data validation | Not applicable. |
| Security requirements | Error output names only the local address and port. |
| Compliance requirements | None declared in the repository. |

#### F-001-RQ-004 — Serve until terminated, with no shutdown logic

| Aspect | Detail |
|---|---|
| Acceptance criteria | The process remains resident and answers requests indefinitely until it is terminated externally; on termination the listener closes with the process and no shutdown output is produced. |
| Priority / complexity | Should-Have / Low |
| Input parameters | None; termination signals come from the host. |
| Output / response | No output beyond the startup line. |
| Performance criteria | No uptime target is defined; the process has no self-monitoring. |
| Data requirements | No resource to release — no connection pool, file handle or datastore link exists. |
| Business rules | Lifecycle is delegated entirely to the supervisor or shell that started the process. |
| Data validation | Not applicable. |
| Security requirements | Not applicable; no privileged resource is held open. |
| Compliance requirements | None declared in the repository. The search for `SIGTERM`, `SIGINT` and `close(` returned no match in any tracked file. |

### 2.2.2 F-002 Functional Requirements

#### F-002-RQ-001 — Return status 200 for every request

| Aspect | Detail |
|---|---|
| Acceptance criteria | `GET /`, `POST /nonexistent?q=1` and `HEAD /anything` each return `HTTP/1.1 200 OK`. |
| Priority / complexity | Must-Have / Low |
| Input parameters | The request object, which is accepted on `server.js` line 6 and never read. |
| Output / response | `res.statusCode = 200` set unconditionally (`server.js` line 7). |
| Performance criteria | Constant work per request; no branch, I/O or allocation beyond the reply literal. |
| Data requirements | None. No request state is stored between calls. |
| Business rules | No error status is reachable at the application level: a request that reaches the listener cannot receive `4xx` or `5xx`. |
| Data validation | Not applicable — no part of the request is inspected. |
| Security requirements | Uniform replies disclose nothing about server state, versions or routes. |
| Compliance requirements | None declared in the repository. |

#### F-002-RQ-002 — Declare `Content-Type: text/plain` on every response

| Aspect | Detail |
|---|---|
| Acceptance criteria | Response headers include `Content-Type: text/plain` exactly, with no charset parameter, for every method and path. |
| Priority / complexity | Must-Have / Low |
| Input parameters | None; the value is a literal (`server.js` line 8). |
| Output / response | One header set by `res.setHeader('Content-Type', 'text/plain')`. |
| Performance criteria | Not applicable; header assembly is constant-time. |
| Data requirements | None. |
| Business rules | Consumers must not need content negotiation; `Accept` is ignored even when it requests `application/json`. |
| Data validation | The media type must remain `text/plain`; adding a charset or another type breaks harness assertions. |
| Security requirements | Plain-text framing prevents the reply from being interpreted as active content by a browser. |
| Compliance requirements | None declared in the repository. |

#### F-002-RQ-003 — Return the exact 14-byte body `Hello, World!n`

| Aspect | Detail |
|---|---|
| Acceptance criteria | The response body is the 14 bytes `48 65 6c 6c 6f 2c 20 57 6f 72 6c 64 21 0a` and `Content-Length` is `14`. |
| Priority / complexity | Must-Have / Low |
| Input parameters | None; the payload is the literal at `server.js` line 9. |
| Output / response | `res.end('Hello, World!\n')`, single chunk, terminated response. |
| Performance criteria | One write per request; response completed immediately with no streaming or chunking. |
| Data requirements | The literal is the system's only datum; it is neither read from nor written to any store. |
| Business rules | The trailing newline is part of the contract; a body comparison must be byte-exact rather than whitespace-trimmed. |
| Data validation | Length must remain 14; any change to the literal changes the assertion every harness performs. |
| Security requirements | The static body contains no user data and no reflected input, so there is no injection or disclosure path. |
| Compliance requirements | None declared in the repository. |

#### F-002-RQ-004 — Produce an identical reply regardless of method, path, headers or body

| Aspect | Detail |
|---|---|
| Acceptance criteria | Requests differing only in method, path, query string, headers or body yield byte-identical status, content type and body; a path that does not exist behaves as `/`. |
| Priority / complexity | Must-Have / Low |
| Input parameters | All present in the request and all deliberately unread; the handler's `req` parameter is unused. |
| Output / response | The reply described by F-002-RQ-001 to F-002-RQ-003. |
| Performance criteria | Reply independence removes any need for per-route lookup. |
| Data requirements | No request-derived value is stored or logged. |
| Business rules | The system has exactly one route, `/`, and one response; there is no routing table and no `404` path. |
| Data validation | No parsing occurs, so no malformed input can be rejected; a body is neither read nor awaited. |
| Security requirements | Absence of request parsing eliminates the injection, deserialisation and path-traversal surfaces a routed service would carry. |
| Compliance requirements | None declared in the repository. |

#### F-002-RQ-005 — Reuse HTTP/1.1 connections using Node's defaults

| Aspect | Detail |
|---|---|
| Acceptance criteria | Responses carry `Connection: keep-alive` and `Keep-Alive: timeout=5` on HTTP/1.1 requests, and no `Server` header is emitted. |
| Priority / complexity | Could-Have / Low |
| Input parameters | The client's protocol version and connection headers, handled by Node's HTTP server rather than by the application. |
| Output / response | Framing headers written by the runtime; the application sets none of them. |
| Performance criteria | Connection reuse is available for sequential probes against the same client connection. |
| Data requirements | Node holds per-socket keep-alive state; the application holds none. |
| Business rules | Header behaviour is a runtime default, not a deliberate product decision; it must not be described as an application guarantee. |
| Data validation | Not applicable. |
| Security requirements | Loopback-only binding bounds the exposure of persistent connections. |
| Compliance requirements | None declared in the repository. |

### 2.2.3 F-003 Functional Requirements

#### F-003-RQ-001 — Publish a stable package identity

| Aspect | Detail |
|---|---|
| Acceptance criteria | `package.json` declares `name: "hello_world"`, `version: "1.0.0"`, `description: "Hello world in Node.js"`, `author: "hxu"`, `license: "MIT"`, and `package-lock.json` mirrors name, version and license on its root entry. |
| Priority / complexity | Should-Have / Low |
| Input parameters | None; the values are static manifest fields (`package.json` lines 2–4, 9–10). |
| Output / response | Identity as reported by `npm pkg get` and in `npm start`/`npm test` banner lines such as `hello_world@1.0.0 test`. |
| Performance criteria | Not applicable. |
| Data requirements | Two manifest files that must agree on name, version and license. |
| Business rules | Identity is the traceability anchor for the requirement baseline recorded in this section. |
| Data validation | Name and version must remain consistent between `package.json` and `package-lock.json`; they currently do. |
| Security requirements | No credential, registry token or private URL is stored in either manifest. |
| Compliance requirements | The declared `MIT` license is the only recorded obligation; redistribution must preserve its notice. |

#### F-003-RQ-002 — Install with zero packages resolved

| Aspect | Detail |
|---|---|
| Acceptance criteria | `npm ci` or `npm install` completes against `package-lock.json` without fetching a package; the lock file's `packages` map contains only the root `""` entry. |
| Priority / complexity | Must-Have / Low |
| Input parameters | The lock file (`lockfileVersion: 3`, `requires: true`). |
| Output / response | `node_modules` either absent or empty of dependencies; no transitive graph. |
| Performance criteria | Install is bounded by npm's metadata work only; no download occurs. |
| Data requirements | `package-lock.json` must stay in sync with `package.json`; both declare no dependency of any kind. |
| Business rules | The fixture must be provisionable in an offline or locked-down test environment. |
| Data validation | Any added dependency would invalidate this requirement and the supply-chain property it protects. |
| Security requirements | An empty graph removes third-party code from the runtime entirely. |
| Compliance requirements | No third-party license is introduced for review. |

#### F-003-RQ-003 — Launch the server through `npm start`

| Aspect | Detail |
|---|---|
| Acceptance criteria | `npm start` in the repository root starts the listener and prints `Server running at http://127.0.0.1:3000/`, identical to `node server.js`. |
| Priority / complexity | Should-Have / Low |
| Input parameters | The package name and version used in the npm banner; no `start` script is declared (`package.json` line 6–8 defines only `test`). |
| Output / response | npm's default script for a missing `start` entry, `node server.js`, followed by the readiness line. |
| Performance criteria | Startup latency equals that of direct invocation; npm adds only process-spawn overhead. |
| Data requirements | Requires `server.js` to remain at the repository root, since the fallback command names it by relative path. |
| Business rules | The launch command is a runtime convention supplied by npm, not a declaration in this manifest; adding an explicit `start` script would formalise it. |
| Data validation | Not applicable. |
| Security requirements | No lifecycle or install script runs, so `npm start` executes nothing beyond the repository's own entry file. |
| Compliance requirements | None declared in the repository. |

#### F-003-RQ-004 — Keep `npm test` failing deterministically while no suite exists

| Aspect | Detail |
|---|---|
| Acceptance criteria | `npm test` prints `Error: no test specified` and exits with code 1 on every run. |
| Priority / complexity | Could-Have / Low |
| Input parameters | The `scripts.test` value `echo "Error: no test specified" && exit 1` (`package.json` line 7). |
| Output / response | Deterministic failure with exit status 1. |
| Performance criteria | Instant; no test runner is invoked. |
| Data requirements | None; no test file, fixture or framework exists in the repository. |
| Business rules | The placeholder must not be replaced by a silently passing stub, which would misrepresent coverage. Any pipeline consuming this repository must treat this failure as "no suite defined", not as a regression. |
| Data validation | Not applicable. |
| Security requirements | Not applicable. |
| Compliance requirements | None declared in the repository. The manifest's declared entry point, `main: "index.js"` (`package.json` line 5), refers to a file that does not exist — recorded as a constraint in §2.4.3 and excluded from the requirement set because no intended behaviour can be inferred from it. |


## 2.3 Feature Relationships

The three features are not independent modules with interfaces; they are three observable properties of one 15-line script and its manifest. The relationships below are therefore process- and file-level, and each is drawn directly from the source rather than inferred.

### 2.3.1 Feature Dependency Map

F-001 owns the socket and the handler that produces F-002's reply, so F-002 cannot be satisfied without F-001. F-003 forms no runtime prerequisite — `node server.js` starts the fixture without npm — but its launch path is the conventional way a harness enters F-001, and its manifest carries the identity that the requirement baseline in §2.2 is versioned against.

```mermaid
flowchart TB
    subgraph F3["F-003 Packaging and Launch Contract"]
        Manifest[package.json + package-lock.json<br/>identity · empty install graph]
        NpmStart[npm start → node server.js]
    end
    subgraph F1["F-001 Loopback HTTP Listener Lifecycle"]
        Bind[server.listen<br/>127.0.0.1:3000]
        Ready[Readiness line on stdout]
        BindFail[EADDRINUSE<br/>exit code 1]
    end
    subgraph F2["F-002 Uniform Fixed-Response HTTP Contract"]
        Handler[Inline request handler<br/>req never inspected]
        Reply[200 · text/plain<br/>Hello, World!\n]
    end
    Supervisor[Host shell or process supervisor]
    Probe[Probe client on the same host]
    Manifest -.-> NpmStart
    NpmStart --> Bind
    Bind --> Ready
    Bind --> BindFail
    Bind --> Handler
    Handler --> Reply
    Reply --> Probe
    Ready --> Supervisor
    BindFail --> Supervisor
```

| Relationship | Nature | Evidence |
|---|---|---|
| F-002 → F-001 | Hard prerequisite: the handler is the listener's callback; no socket, no reply | `server.js` line 6 (`http.createServer((req, res) => …)`), line 12 |
| F-001 → F-002 | Containment: F-001's only observable output after readiness is F-002's reply | `server.js` lines 7–9 inside the handler |
| F-003 ⇢ F-001 | Launch path, not a runtime dependency: `npm start` spawns `node server.js`; direct invocation bypasses F-003 entirely | `npm start` observed printing `> node server.js`; no `start` key in `package.json` |
| F-003 ⇢ F-002 | None beyond identity: the manifest declares no route, status or body | `package.json` defines no runtime configuration of any kind |

### 2.3.2 Integration Points

Four integration points exist, all of them process-boundary rather than code-level. There is no outbound integration: `server.js` imports only Node's built-in `http` module (line 1), and no tracked file names an external host, service, queue or datastore.

| Integration point | Direction | Consumer | Evidence |
|---|---|---|---|
| HTTP over TCP `127.0.0.1:3000` | Inbound | Integration harness, `curl`, or a same-host browser | `server.js` lines 3–4, 12; replies observed for `GET`, `POST`, `HEAD` |
| Startup readiness line on stdout | Outbound (stream) | Shell, supervisor or CI log scraper | `server.js` lines 12–14; observed `Server running at http://127.0.0.1:3000/` |
| Process exit status | Outbound (signal) | Supervisor or pipeline step | Unhandled `'error'` event; observed exit code 1 on `EADDRINUSE` |
| npm CLI (`ci`, `start`, `test`) | Inbound (tooling) | Operator or pipeline | `package.json` lines 6–8; `package-lock.json` empty `packages` map |

### 2.3.3 Shared Components

| Shared component | Shared by | Evidence |
|---|---|---|
| `hostname` and `port` constants | The listener bind and the readiness line, which is why the logged URL always matches the bound socket | `server.js` lines 3–4 used at lines 12 and 13 |
| `server` constant | `http.createServer(...)` and `server.listen(...)`, the single lifecycle object of the process | `server.js` lines 6, 12 |
| `server.js` | `npm start`'s fallback command and direct `node server.js` invocation — the same artefact, one entry path | `server.js` as a whole; `npm start` observed running `node server.js` |
| Node's `http` module | Request dispatch (F-001) and response framing such as `Content-Length: 14` (F-002) | `server.js` line 1, sole import |

No shared library, helper module, configuration object or utility function exists, because the repository contains only one executable file.

### 2.3.4 Common Services

| Common service | Role for the features | Evidence |
|---|---|---|
| Node.js runtime | Supplies the `http` module, the event loop that serves requests and the exit-status behaviour on failure; satisfies F-001, F-002 and F-003-RQ-003 | `server.js` line 1; `package.json` declares no `engines` range |
| npm CLI | Resolves the empty install graph, launches the default start command and reports the placeholder test failure | `package.json` lines 6–8; `package-lock.json` |
| Host TCP/IP stack | Provides loopback transport; its port-3000 state decides whether F-001 starts or aborts | `server.js` lines 3–4, 12; observed `EADDRINUSE` |
| External supervisor | Owns process lifetime, since no shutdown or restart logic exists in the code | `server.js` lines 6–14; no `SIGTERM`, `SIGINT` or `close(` match in any tracked file |


## 2.4 Implementation Considerations

The considerations below apply to the implemented system. Because every feature is delivered by the same 15-line script and one npm manifest, several constraints recur across features; they are stated once per feature where they bear on that feature's requirements and are not repeated as general advice.

Two assumptions govern all three features and should be re-checked before any run: a Node.js runtime is available and new enough for arrow functions, template literals and `const` (no `engines` range enforces a version; observed working on Node v22.23.5), and `127.0.0.1:3000` is free on the host. A third assumption is procedural rather than technical — `README.md` line 2 states `test project for backprop integration. Do not touch!`, so any functional change to `server.js` invalidates the fixture's premise and the requirement baseline in §2.2.

### 2.4.1 F-001 Implementation Considerations

| Aspect | Detail |
|---|---|
| Technical constraints | Address and port are compile-time constants (`server.js` lines 3–4); there is no `process.env` read, CLI parsing or config file anywhere in the repository, so repositioning the listener requires a source edit. The bind is synchronous with startup: no retry, backoff or fallback port exists. |
| Performance requirements | None defined. The accept path performs no I/O and no logging, so per-request overhead is Node's HTTP parsing only. The only timing property asserted is that readiness is logged after the socket is accepting, which the listen callback guarantees. |
| Scalability considerations | Concurrency is whatever the event loop provides for a synchronous handler; there is no worker, cluster, connection limit or queue. Vertical scale-out is meaningless for a loopback fixture, and horizontal duplication on one host is impossible without editing the port — a second instance fails with `EADDRINUSE`. |
| Security implications | The loopback bind (`server.js` line 3) is the only control and it is load-bearing: the listener accepts unauthenticated plaintext HTTP from any process on the host, so binding a routable interface would expose it to the network. No TLS, no rate limiting, no host allow-list and no request-size limit exist; the last is tolerable only because request bodies are never read. |
| Maintenance requirements | Any Node.js version bump must be validated by starting the process, since no `engines` range and no test suite exist to catch a regression. Changes to the readiness line break harness parsing and are treated as contract changes (§2.2.1, F-001-RQ-002). Adding an `'error'` handler would convert the current loud failure into a handled path and must be weighed against F-001-RQ-003. |

### 2.4.2 F-002 Implementation Considerations

| Aspect | Detail |
|---|---|
| Technical constraints | The handler is a closure over literals: status `200`, `Content-Type: text/plain`, body `Hello, World!\n` (`server.js` lines 7–9). Nothing is parameterised, so no content negotiation, serialisation, templating or localisation is possible without new code. The trailing newline and the absence of a charset parameter are both part of the observable contract. |
| Performance requirements | No throughput, latency or concurrency target is defined. The response is a single `res.end` of a 14-byte string, so the cost is one write per request and Node computes `Content-Length: 14` without chunking. Any load-test figure observed belongs to the host, not to a documented objective. |
| Scalability considerations | The fixed reply scales trivially by construction — identical work for every request — but there is no instrumentation to measure it and no pooling, caching or compression to tune. Connection reuse (`Connection: keep-alive`, `Keep-Alive: timeout=5`) comes from Node's defaults rather than from application design. |
| Security implications | Absence of request parsing removes the injection, deserialisation and path-traversal surfaces a routed service would carry, and the static body reflects no input, so no response-splitting or disclosure path exists. The trade-off is that the system also offers no authentication, authorisation, security headers or TLS; it must remain loopback-bound and unexposed. |
| Maintenance requirements | Every harness assertion depends on the exact status, media type and byte sequence, so these must be treated as a frozen contract; the requirement IDs in §2.2.2 are the record of that contract. Any future change to the body or headers requires a coordinated update of consumers, not a local edit. |

### 2.4.3 F-003 Implementation Considerations

| Aspect | Detail |
|---|---|
| Technical constraints | The manifest is minimal: `name`, `version`, `description`, `main`, `scripts.test`, `author`, `license` (`package.json`). Two defects are intrinsic. First, `main` declares `index.js`, which does not exist — `require('./')` fails with `MODULE_NOT_FOUND`, so the repository cannot be consumed as a library even though the field implies it. Second, `scripts.test` is npm's placeholder `echo "Error: no test specified" && exit 1`, which fails on every run. There is also no declared `start` script; `npm start` works only because npm falls back to `node server.js`. |
| Performance requirements | Install and launch must stay effectively instantaneous: the lock graph resolves zero packages, so `npm ci` performs metadata work only, and `npm start` adds nothing beyond one process spawn over direct invocation. No build, transpile or bundling step exists to budget for. |
| Scalability considerations | Not applicable. There is no distribution channel (`private` unset but no `repository` or `files` field), no versioned release process beyond a single git commit, and no artefact to scale. The one scaling-relevant property is that an empty dependency graph keeps environment provisioning O(1) in packages. |
| Security implications | Zero dependencies remove third-party code and transitive license or vulnerability exposure; no install, post-install or lifecycle script runs; and no credential, registry token or private URL is present in either manifest. The residual risk is procedural: anyone adding a dependency would silently remove these properties. |
| Maintenance requirements | `package.json` and `package-lock.json` must stay in agreement on name, version and license, as they currently do. `main` should either be corrected to `server.js` or removed once the fixture's immutability constraint is lifted; until then, no consumer may rely on it. `npm test` must not be replaced by a passing stub, because a green result would misrepresent the absence of a suite (§2.2.3, F-003-RQ-004). |


## 2.5 Requirements Traceability Matrix

The matrix below links every requirement to the feature that delivers it, the observation that verifies it, and the specification section that states the corresponding scope decision. Requirements are tracked at version `1.0.0`, revision 1, against the single commit `28e5918`; no earlier revision exists and no superseded baseline is recorded, because the repository has one commit and no `TODO`, roadmap or changelog file.

| Requirement ID | Feature | Verification anchor (observed) | Specification reference |
|---|---|---|---|
| F-001-RQ-001 | F-001 | Listener reachable at `http://127.0.0.1:3000/`; no non-loopback bind | §1.2.2 capabilities; §1.3.1 core features |
| F-001-RQ-002 | F-001 | Stdout `Server running at http://127.0.0.1:3000/` | §1.2.3 measurable objectives |
| F-001-RQ-003 | F-001 | Second instance exits 1 with `EADDRINUSE` | §1.2.1 limitations; §1.2.3 bind conflict |
| F-001-RQ-004 | F-001 | Process resident until terminated; no shutdown output | §1.3.2 resilience and lifecycle row |
| F-002-RQ-001 | F-002 | `200 OK` for `GET /`, `POST /nope?q=1`, `HEAD /anything` | §1.2.2 answer every request |
| F-002-RQ-002 | F-002 | Header `Content-Type: text/plain` on every reply | §1.3.1 fixed uniform response |
| F-002-RQ-003 | F-002 | `Content-Length: 14`; body `Hello, World!\n` byte-exact | §1.1 fixed response contract |
| F-002-RQ-004 | F-002 | Byte-identical reply across methods, paths, headers and body | §1.3.2 routing and request parsing excluded |
| F-002-RQ-005 | F-002 | `Connection: keep-alive`, `Keep-Alive: timeout=5`, no `Server` header | §1.2.2 core technical approach |
| F-003-RQ-001 | F-003 | Manifest and lock agree: `hello_world` 1.0.0, MIT, `hxu` | §1.2.1 project context |
| F-003-RQ-002 | F-003 | `package-lock.json` `packages` holds only the root `""` entry | §1.2.3 zero-dependency installation |
| F-003-RQ-003 | F-003 | `npm start` runs `node server.js` and prints the readiness line | §1.3.1 start workflow |
| F-003-RQ-004 | F-003 | `npm test` prints `Error: no test specified` and exits 1 | §1.3.2 automated testing excluded |

Candidate requirements that were considered and deliberately not raised, because the code has no such behaviour and §1.3.2 places them outside scope:

| Candidate | Decision | Reason |
|---|---|---|
| Routing, multiple endpoints, `404` handling | Excluded | The handler never reads `req.url`; every path returns the same body |
| Request parsing, validation, error responses | Excluded | No body reader, query parser or header inspection exists |
| Configuration and port override | Excluded | No `process.env`, config file or CLI parsing anywhere in the tree |
| Authentication, authorisation, TLS | Excluded | Plain HTTP on loopback; no credential, token or certificate handling |
| Metrics, tracing, health endpoint | Excluded | The only output is one startup line on stdout |
| Graceful shutdown, retries, circuit breaking | Excluded | No `'error'` listener, timeout or signal handler exists |
| Test suite or CI job | Excluded | The sole test hook is a failing placeholder; no framework or workflow file is tracked |

Process-flow references: the request path from socket acceptance to fixed reply is shown in the flowchart in §1.2.2; the feature dependency and process relationships are shown in the flowchart in §2.3.1.


## 2.6 References

- `server.js` — sole executable artefact (15 lines, 342 bytes). Establishes every requirement in §2.2.1 and §2.2.2: built-in `http` import (line 1), hard-coded `hostname`/`port` (lines 3–4), `http.createServer` with the inline handler whose `req` is never read (line 6), the `200` / `text/plain` / `Hello, World!\n` reply (lines 7–9), and the `server.listen` call whose callback logs the readiness line (lines 12–14).
- `package.json` — npm manifest (`hello_world` v1.0.0, MIT, author `hxu`). Establishes §2.2.3: the identity fields (lines 2–4, 9–10), the `main: "index.js"` entry point that does not exist (line 5), the placeholder `scripts.test` that fails with exit 1 (line 7), and the absence of any `start` script, dependency or `engines` range.
- `package-lock.json` — lock file with `lockfileVersion: 3`, `requires: true`, and a `packages` map holding only the root `""`; establishes that the install graph resolves to zero packages (F-003-RQ-002).
- `README.md` — two-line front page (`# hao-backprop-test`; `test project for backprop integration. Do not touch!`); establishes the fixture's stated purpose and the immutability constraint recorded in the assumptions of §2.4.
- `.blitzyignore.txt` — zero-byte ignore-list file; establishes that no repository path is excluded from analysis, and why the file is not catalogued as a feature in §2.1.
- `test.blitzyignore.txt` — zero-byte ignore-list file; likewise excludes nothing and carries no product behaviour.
- `/` (repository root) — flat layout of six files with no sub-folders; establishes that the feature set in §2.1 is closed and that no module, test suite, build pipeline or documentation set exists to catalogue.

No external or web sources were used; every statement in this section is drawn from the files above and from direct observation of a running instance of `server.js` on Node v22.23.5, covering `GET /`, `POST /nonexistent?q=1` with a JSON body and `Accept: application/json`, `HEAD /anything`, byte inspection of the response body, a deliberate second instance to observe `EADDRINUSE` and exit code 1, `npm start`, `npm test`, and `require('./')` against the declared `main`.


# 3. Technology Stack

## 3.1 Programming Languages

The stack contains exactly one programming language. Every executable byte in the repository is JavaScript interpreted by Node.js; the two JSON files are npm metadata and the README is Markdown prose. No second language, generated source, template, shell script or embedded code block appears anywhere in the six tracked files (`git ls-tree -r HEAD`).

### 3.1.1 Component-to-Language Mapping

| Component | Language | Language level | Runtime / executor | Evidence |
|---|---|---|---|---|
| HTTP fixture (`server.js`) | JavaScript (ECMAScript) | ES2015 syntax — `const`, arrow functions, template literals; no pinned edition, no transpilation | Node.js, verified on v22.23.5 (V8 12.4.254.21-node.57) | `server.js` lines 1, 3–6, 12–13 |
| Package metadata (`package.json`, `package-lock.json`) | JSON | npm manifest and `lockfileVersion: 3` lock format | npm, verified on 11.21.3 | `package.json` lines 1–11; `package-lock.json` lines 1–13 |
| Documentation (`README.md`) | Markdown | ATX heading plus plain prose | none — never executed | `README.md` lines 1–2 |

There is no platform split to record: no mobile, native, desktop or browser target exists, so the language list has one runtime row rather than one per platform.

### 3.1.2 Selection Criteria

The language was inherited rather than selected. `package.json` line 4 describes the artefact as `Hello world in Node.js`, and `README.md` line 2 states `test project for backprop integration. Do not touch!`, so no language evaluation occurred inside this repository. The criteria below are the ones the existing choice actually satisfies, and they are the properties a reviewer should preserve if the fixture constraint is ever lifted.

| Criterion | How JavaScript on Node.js satisfies it | Evidence |
|---|---|---|
| Self-sufficiency of the runtime | Node's core `http` module supplies the accept loop and the response object, so the sole required behaviour needs no library at all | `server.js` line 1 — the only `require` in the repository |
| Zero-install startup | The process needs the Node binary and nothing else; `npm ci` resolves zero packages | `package-lock.json` lines 6–12 (`packages` holds only the root `""`) |
| No build step | The tracked `.js` file is the executed artefact, so the running code cannot drift from the source under review | `server.js` lines 1–14; no bundler, transpiler or task-runner configuration exists (§3.6) |
| No interop surface | A single language means no FFI, marshalling or cross-language boundary to specify, test or secure | the whole codebase is `server.js` |
| Total inspectability | The complete language surface of the system is 14 lines of plain JavaScript, which is what makes the fixture's behaviour provably fixed | `server.js` lines 1–14; `README.md` line 2 |

Alternatives are ruled out by the repository's own constraints rather than by preference. TypeScript would require a compiler, a `devDependencies` entry and a build output, each contradicting the empty dependency graph in §3.3. Python with Flask, or any JVM, Swift, Kotlin or Objective-C component, would change both the runtime prerequisite and the source file, contradicting `README.md` line 2. None of those languages is present in any form: the tracked tree holds no `.ts`, `.py`, `.swift`, `.kt`, `.m`, `.java` or `.sh` file.

### 3.1.3 Language Constraints and Dependencies

| Constraint | Detail | Evidence |
|---|---|---|
| No enforced version floor | `package.json` declares no `engines` field, so npm cannot reject an unsuitable runtime. The only implicit floor is the syntax used — ES2015 `const`, arrow functions and template literals — plus core HTTP APIs that have been stable for the entire modern Node line | `package.json` lines 1–11; `server.js` lines 1–13 |
| Verified runtime | Node.js v22.23.5 with V8 12.4.254.21-node.57; `node --check server.js` parses cleanly on it | observed in the checked-out environment |
| Runtime support posture | Node.js 22 is Maintenance LTS (Active LTS from 29 October 2024, Maintenance from 21 October 2025, end of life 30 April 2027). No repository artefact records or constrains this posture | [web] Node.js release schedule; `package.json` has no `engines` key |
| CommonJS module system | `require('http')` at line 1, no `"type": "module"` key in the manifest and no `import`/`export` anywhere, so the script loads as CommonJS. Converting to ESM would need a `.mjs` extension or a manifest change | `server.js` line 1; `package.json` lines 1–11 |
| No type system | No TypeScript, no `.d.ts` and no JSDoc annotations exist; static assurance is limited to `node --check` | tracked-file inventory |
| ASCII-only text handling | The response body and the startup line are ASCII literals, and the reply carries no charset parameter, so no localisation or encoding mechanism exists | `server.js` lines 9, 13 |
| Platform independence | Pure JavaScript with no native addon or OS-specific call, so it runs on every OS and architecture Node supports. The single environment coupling is the compile-time loopback address and port | `server.js` lines 3–4 |

The one dependency the language choice introduces is the Node.js runtime itself, and the specific core API surface it must provide is enumerated in §3.2.3.


## 3.2 Frameworks & Libraries

No application framework and no third-party library is present. The entire HTTP layer is Node's built-in `http` module (`server.js` line 1), which ships inside the runtime and therefore never appears as a declared dependency, a lock-file entry or a `node_modules` path.

### 3.2.1 Core Framework and Supporting Libraries

| Layer | Selected component | Version | Evidence | Note |
|---|---|---|---|---|
| HTTP server | Node.js core `http` module | Tracks the runtime — v22.23.5 verified (V8 12.4.254.21-node.57) | `server.js` line 1 | Built-in module, confirmed via `require('module').isBuiltin('http')`; not a package |
| Web framework / router | None | — | `package.json` lines 1–11 declare no `dependencies`; `package-lock.json` `packages` holds only the root `""` | The handler never inspects `req`, so routing has no consumer |
| Middleware, body parsing, validation | None | — | `server.js` line 6 — `req` is accepted but unused | No request attribute is ever read |
| Templating / serialisation | None | — | `server.js` line 9 — the body is a string literal | No dynamic content exists |
| Logging library | None | — | `server.js` line 13 — a single `console.log` | Output is one line to stdout |
| Test framework / assertion library | None | — | `package.json` line 7 — npm's placeholder `exit 1` | `npm test` fails unconditionally |
| Build, transpile, bundle | None | — | No configuration file of any kind in `git ls-tree -r HEAD` | The source file is the artefact |
| Lint, format, type-check | None | — | No configuration or dependency | `node --check` is the only available check |
| UI / mobile / desktop frameworks (React, React Native, TailwindCSS, ElectronJS) | None | — | No dependency, no JSX, no markup, no stylesheet, no asset folder | The system has no user interface |
| Other-language frameworks (Flask, Swift/Kotlin/Objective-C SDKs, LangChain) | None | — | No source file in any of those languages exists in the tracked tree | See §3.2.2 |

`npm ls --all` on a clean checkout prints `hello_world@1.0.0` with `(empty)` beneath it, confirming that no library is resolved at any depth.

### 3.2.2 Justification of Framework Choices

**A framework would have no consumer.** `server.js` lines 7–9 set a status, one header and a literal body, and nothing in those three statements depends on the request. Everything a web framework supplies — route matching, parameter parsing, middleware chaining, content negotiation, response helpers — presumes request inspection that this handler never performs, so adopting one would add surface without adding capability. The same argument removes supporting libraries: the reply is a constant, so serialisation and templating libraries have nothing to do.

**Zero-framework is what makes the repository's other guarantees true.** The empty install graph (§3.3), the absence of install-time lifecycle scripts, and the property that `npm ci` resolves and fetches no package all follow from having no dependency. §2.4.3 records that adding a dependency would silently remove these properties, and §1.3 treats the closed capability list as intentional. A framework such as Express would introduce a transitive dependency tree, a lock file that must be kept in sync, a version-upgrade obligation and a supply-chain review surface — costs paid against a 14-byte fixed response.

**The repository also forbids the change.** `README.md` line 2 states `Do not touch!`. Framework adoption is therefore not a deferred design option but a change that requires the fixture constraint itself to be lifted, exactly as §1.3.2 frames every out-of-scope capability.

**What would justify a framework.** Only a requirement that reads the request: path-based responses, body handling, error middleware or content negotiation. Each of those is explicitly out of scope in §1.3.2, and none is traced in the requirement set of §2.2.

### 3.2.3 Compatibility Requirements

The runtime must expose the following core API surface. Every member is long-standing Node core; none is experimental, and none requires a native addon.

| Core API used | Location | Compatibility requirement it imposes |
|---|---|---|
| `require('http')` | `server.js` line 1 | Core modules must resolve under CommonJS loading |
| `http.createServer(requestListener)` | `server.js` line 6 | The module must return a server whose listener receives an `IncomingMessage` and a `ServerResponse` |
| `res.statusCode = 200` | `server.js` line 7 | A writable status field honoured when the response is flushed |
| `res.setHeader('Content-Type', 'text/plain')` | `server.js` line 8 | Single-value header assignment applied before `end` |
| `res.end('Hello, World!\n')` | `server.js` line 9 | Single-chunk body write, from which Node derives `Content-Length: 14` |
| `server.listen(port, hostname, callback)` | `server.js` lines 12–14 | The three-argument overload that invokes the callback once the socket is bound |
| `console.log` with a template literal | `server.js` line 13 | Ordinary stdout, no logging configuration |

| Compatibility dimension | Finding | Evidence |
|---|---|---|
| Declared runtime range | None — no `engines` field, so no range is enforced or even stated | `package.json` lines 1–11 |
| Module-specifier form | `require('http')` uses the bare name, not the `node:http` prefix, so the script does not require a release that supports the prefix | `server.js` line 1 |
| Native / ABI constraints | None — no native addon, no `peerDependencies`, no `optionalDependencies`, so no ABI, libc or CPU-architecture constraint | `package.json`, `package-lock.json` |
| Framework-version compatibility | Not applicable — there is no framework or library whose version could conflict | empty install graph |
| Protocol behaviour | HTTP/1.1 as implemented by Node's core server, including keep-alive defaults; no framework overrides apply | `server.js` line 6; §2.4.2 |
| Verified environment | Node.js v22.23.5 / npm 11.21.3, where `node --check server.js` passes and `npm start` serves the fixed reply | observed run in the checked-out environment |

The practical consequence is that the stack has no library compatibility matrix to maintain. The only compatibility question a deployer must answer is whether a Node.js runtime capable of the API surface above is available, and whether `127.0.0.1:3000` is free (§3.6).


## 3.3 Open Source Dependencies

The open-source dependency set is empty at every level. There is no direct, development, peer, optional or bundled dependency, and the lock file records an install graph whose only node is the package itself.

### 3.3.1 Declared Dependencies and Lock Graph

| Dependency category | Declared in manifest | Resolved in lock file | Evidence |
|---|---|---|---|
| `dependencies` | None | None | `package.json` lines 1–11 contain no such key; `package-lock.json` `packages` map holds only the root `""` |
| `devDependencies` | None | None | Same files |
| `peerDependencies` / `optionalDependencies` / `bundledDependencies` | None | None | Same files; a case-sensitive `git grep` across the whole HEAD tree for these key names returns no match |
| Transitive packages | — | None | No package entry carries `dependencies` or `requires` maps; no `resolved`, `integrity` or `https://` string appears anywhere in `package-lock.json` |

The lock file is `lockfileVersion: 3` with `requires: true`, and its single `packages` entry mirrors the manifest exactly — `name: "hello_world"`, `version: "1.0.0"`, `license: "MIT"` (`package-lock.json` lines 3–11). Observed install behaviour matches the recorded graph:

| Command | Observed output | Implication |
|---|---|---|
| `npm ci` | `up to date, audited 1 package in 194ms`, `found 0 vulnerabilities` | No package is downloaded and no `node_modules` directory is created |
| `npm ls --all` | `hello_world@1.0.0` followed by `(empty)` | Nothing resolves at any depth |

`npm ci` therefore works as a reproducibility guarantee rather than a dependency installation: it verifies that the manifest and lock agree on an empty graph. Any dependency added without regenerating the lock file breaks that guarantee immediately (§3.3.4 shows a recorded instance of exactly this).

### 3.3.2 Registries, Versions and Pinning

| Aspect | Finding | Evidence |
|---|---|---|
| Registry referenced by the repository | None — no registry URL, scope, dist-tag, tarball URL, `.npmrc` or auth token appears in either manifest | `package.json` lines 1–11; `package-lock.json` lines 1–13; no `.npmrc` in `git ls-tree -r HEAD` |
| Registry used by the toolchain | npm's default public registry, `https://registry.npmjs.org/`, observed as the configured registry of the environment | `npm config get registry` |
| Version ranges | None — no semver range is expressed anywhere, because no dependency is declared | manifest and lock |
| Versions actually recorded | The package's own version `1.0.0` (`package.json` line 3; `package-lock.json` lines 3, 9) and the lock format version `3` | same |
| Lock format provenance | `lockfileVersion: 3` is the format npm 9 and later write (npm 7–8 committed locks are version 2, and version 3 remains readable back to npm 7). Node.js 22.23.5 bundles npm 10.9.9; the environment additionally had npm 11.21.3 installed | [web] npm `package-lock.json` documentation; Node.js distribution index |
| Reproducibility | `package-lock.json` and `package.json` agree on name, version and licence, so `npm ci` succeeds without rewriting either file | observed `npm ci` run |

Nothing needs pinning, and nothing is pinned. The stack has no version-management obligation beyond keeping the manifest and lock file in agreement if the fixture constraint is ever lifted.

### 3.3.3 Licence Obligations and Supply-Chain Posture

| Aspect | Detail | Evidence |
|---|---|---|
| Declared licence | MIT, at the package level | `package.json` line 10; mirrored at `package-lock.json` line 10 |
| Licence text in repository | None — no `LICENSE`, `COPYING` or `NOTICE` file is tracked, so the manifest field is the only licence record | `git ls-tree -r HEAD` lists six files, none of them a licence |
| Third-party attribution | None required, because the dependency graph contains no third-party package | §3.3.1 |
| Install-time code execution | None — no dependency means no lifecycle, install or post-install script can run | empty graph |
| Vulnerabilities | `npm audit` reported `found 0 vulnerabilities`; this reflects the absence of any auditable package, not an assessment of the fixture's own code | observed `npm ci` output |
| Supply-chain exposure | Zero declared packages, zero transitive packages, zero registry artefacts and zero credentials, so there is no third-party code to review or update | §3.3.1 |
| Residual risk | Procedural only: any future dependency addition silently removes every property above | §2.4.3, F-003 |

The host-supplied Node.js runtime is the one piece of open-source software the system executes, and it is provisioned by the environment, not declared by this repository — which is why no `engines` range, runtime pin or runtime advisory tracking exists here.

### 3.3.4 Conflicting Evidence: Unmerged Express Variant in Repository History

Repository history contains a dependency declaration that the checked-out tree does not. Three commits on the remote branch `origin/blitzy-dd3b5910-97dd-4a50-9643-0333d609f49b` — `51b2bd0 Declare express ^5.0.0 as the sole dependency in package.json`, `52641bc Serve GET /good-evening from an Express app`, and `47b95b1 Return the listener to the specified app.listen signature` — describe an Express-based variant of this fixture.

That variant is not part of the system documented here, for three verified reasons:

| Reason | Evidence |
|---|---|
| It is unreachable from the checked-out commit | HEAD is `28e5918`; `git grep -n express HEAD` returns no match, and `server.js` at HEAD imports only `http` |
| Its manifest and lock file disagree | Commit `51b2bd0` adds `"dependencies": { "express": "^5.0.0" }` to `package.json` but leaves `package-lock.json` at the root-only graph, so `npm ci` would fail on a lock out of sync |
| It contradicts the fixture constraint | `README.md` line 2 forbids modification, and §1.3 records the capability set as closed |

The authoritative statement for this specification is therefore the empty dependency graph of §3.3.1: Express ^5.0.0 appears nowhere in the running stack.


## 3.4 Third-Party Services

The system integrates with no third-party service. It makes no outbound call, holds no credential, and reports to no telemetry backend. Its only inbound surface is the loopback HTTP listener created at `server.js` line 12.

### 3.4.1 Integration Inventory

| Category | Service | Status | Evidence |
|---|---|---|---|
| External APIs / outbound HTTP | Any | None | A `git grep` across the HEAD tree for `https.`, `fetch(`, `axios`, `net.connect`, `dns.`, `tls.`, `grpc` and `.connect(` returns no match; the sole `require` in the repository is `http` at `server.js` line 1 |
| Authentication / identity provider | Auth0 or equivalent | None | No token, session, credential or auth-header handling exists; the handler never inspects `req` (`server.js` line 6) |
| Monitoring / APM / telemetry SaaS | Any | None | The only output is one `console.log` to stdout (`server.js` line 13); no metrics endpoint, no trace exporter, no agent initialisation |
| Cloud services | AWS or any provider | None | No SDK, endpoint, region, account or IAM reference appears in any tracked file |
| Message broker / queue / event bus / webhook | Any | None | No client library and no connection string exists |
| Object or CDN storage | Any | None | No storage client, bucket name or signed-URL logic exists |
| DNS / TLS / certificate provider | Any | None | Plain HTTP on a literal loopback address; no hostname resolution, no certificate, no ACME client |
| Package registry | Public npm registry | Build-time metadata contact only | `https://registry.npmjs.org/` is the configured toolchain registry; the manifests name no registry and `npm ci` downloads nothing (§3.3.2) |

### 3.4.2 Authentication and Identity

Authentication is absent at every layer, not merely unconfigured. There is no login route, no token issuance or validation, no session store, no API-key check and no authorisation rule, because there is no request handling that could evaluate one: `server.js` line 6 binds `req` and never reads it, so no header, cookie or body could influence the outcome. The reference-stack choice of Auth0 does not apply, as no identity flow exists to delegate.

The compensating control is network reachability rather than identity: the listener binds `127.0.0.1` (`server.js` line 3), so only processes on the same host can reach it.

### 3.4.3 Monitoring and Observability Services

No monitoring tool, agent or SaaS integration exists. The system's entire diagnostic output is the single readiness line printed from the listen callback (`server.js` line 13). There is no request logging, no metrics counter, no health endpoint, no structured log format and no error reporting hook — a bind failure surfaces only as an unhandled `'error'` event that terminates the process with a stack trace on stderr (§1.2.3).

Any verdict about the fixture's health therefore belongs to the external harness that starts it and probes it, not to the process itself.

### 3.4.4 Cloud Services and Outbound Networking

No cloud service is used and no egress exists. A keyword scan of the complete HEAD tree for AWS, Terraform, Kubernetes, Docker and the other entries of the reference stack returns no match, and the egress API scan in §3.4.1 confirms nothing in the code can open an outbound connection or read an environment variable. The only literal URL-like string in the repository is the loopback readiness message at `server.js` line 13.

Two operational consequences follow. First, the process needs no egress firewall allowance, no proxy configuration and no DNS resolution to function. Second, because the listener is loopback-bound, it also provides nothing that could serve as a public or cross-host endpoint — the reference-stack expectation of a load-balanced, cloud-hosted service does not apply.

### 3.4.5 Security Implications of the Absent Integrations

| Implication | Consequence for the stack |
|---|---|
| No credentials or secrets anywhere | No secret manager, rotation policy, vault binding or environment-injection step is required; there is nothing to leak |
| No third-party trust boundary | No API key scope, no OAuth client registration, no vendor rate limit, no webhook signature verification and no vendor SLA to track |
| No data leaves the host | Privacy and data-residency review of third-party processors is not applicable |
| No outbound latency or failure modes | The only dependency in the request path is local process and TCP work, so third-party outage cannot affect a response |
| Residual risk | The unauthenticated loopback listener accepts plaintext HTTP from any process on the host; the control that keeps this acceptable is the `127.0.0.1` bind at `server.js` line 3 and nothing else (§2.4.1, §2.4.2) |

### 3.4.6 Boundary of Responsibility

Anything that would integrate with the outside world — a container orchestrator probing the port, a CI job asserting the response body, an operator watching the startup line — sits outside the system boundary described in §1.3.1. The system neither initiates nor observes those interactions; it only accepts a connection on loopback and answers it with a fixed 14-byte body.


## 3.5 Databases & Storage

The system has no database and no storage dependency of any kind. It never opens a connection, never reads or writes a file, and holds no state that outlives the process.

### 3.5.1 Storage Inventory

| Storage category | Provisioned | Evidence |
|---|---|---|
| Primary relational database | None | No driver, ORM or SQL string in the tree; a keyword scan for postgres, sqlite, mysql and Mongo across HEAD returns no match |
| Secondary / document database | None | No MongoDB dependency, connection string or collection reference — the reference-stack MongoDB choice does not apply |
| Key-value store / cache | None | No Redis or equivalent client |
| Object / blob storage | None | No storage SDK, bucket or path construction |
| Search index | None | No index client or query DSL |
| Message store / queue | None | No broker client or topic name |
| Local file persistence | None | No `require('fs')`, no path module use and no file path literal in `server.js`; the script performs no I/O |
| Embedded database (SQLite, LevelDB, etc.) | None | No dependency and no data directory |

### 3.5.2 Persistence and State Strategy

Persistence strategy is deliberately absent. All state is established once when the module loads and is never mutated:

| State | Kind | Lifetime | Evidence |
|---|---|---|---|
| `http` module reference | Module-level binding | Process | `server.js` line 1 |
| `hostname = '127.0.0.1'` | Module-level constant | Process | `server.js` line 3 |
| `port = 3000` | Module-level constant | Process | `server.js` line 4 |
| `server` | Module-level server object holding the listening socket | Process | `server.js` line 6 |
| Response body, status and header | Literals inside the request handler | Per request, immutable | `server.js` lines 7–9 |

Consequences for a reader designing around this system:

- **Nothing is durable.** Terminating the process discards all state; restarting it reproduces exactly the same state, because that state is source code.
- **Nothing is shared.** The handler is a closure over literals with no counter, cache or accumulator, so concurrent requests cannot observe or affect one another.
- **No data domain exists.** There is no schema, table, collection, migration, seed script or transaction boundary to describe, and no backup, restore, replication or retention obligation to specify.
- **No connection lifecycle.** With no data store there is no pool, timeout, retry or credential rotation to configure, and no startup dependency ordering to manage.

### 3.5.3 Caching

No application cache exists — there is nothing to cache, since the reply is recomputed from literals at zero cost. The response carries only `Content-Type: text/plain` (`server.js` line 8): no `Cache-Control`, `ETag`, `Last-Modified` or `Expires` header is set, so no cache semantics are declared by the application. In practice no cache is involved either, because the response is produced by a local loopback process with no intermediary in the path; connection reuse across requests comes from Node's HTTP server defaults rather than from any caching design (§2.4.2).

### 3.5.4 What the Repository Actually Persists

The persisted artefacts are the tracked files themselves, not runtime data:

| Artefact | Storage role | Evidence |
|---|---|---|
| `server.js` | The executable definition of all system state | 14 lines, 342 bytes |
| `package.json` | Identity, entry-point declaration, test hook | 10 lines, 251 bytes |
| `package-lock.json` | Record that the install graph is empty | 13 lines, 247 bytes; `packages` holds only the root `""` |
| `README.md` | Purpose statement and change prohibition | 2 lines, 73 bytes |
| `.blitzyignore.txt`, `test.blitzyignore.txt` | Analysis-tool configuration, both zero bytes | tracked, empty |

No build output, data directory, log file or generated artefact is written at any point, which is why `npm ci` leaves the working tree unchanged apart from creating no `node_modules` directory at all.


## 3.6 Development & Deployment

Development and deployment require no toolchain beyond a Node.js runtime and npm. There is no build, no packaging step, no container definition and no pipeline; the checked-out source file is the deployed artefact.

### 3.6.1 Development Tools

| Tool | Version observed | Role in this repository | Evidence |
|---|---|---|---|
| Node.js | v22.23.5; no `engines` field constrains it | The runtime that executes the whole system. 22.x is Maintenance LTS (Active LTS from 29 October 2024, Maintenance from 21 October 2025, end of life 30 April 2027) | `server.js` lines 1–14; `package.json` lines 1–11; [web] Node.js release schedule |
| npm | 11.21.3 in the observed environment; Node.js 22.23.5 itself bundles npm 10.9.9 | Lifecycle runner and owner of the lock format; both versions handle `lockfileVersion: 3` | `package-lock.json` line 4; [web] Node.js distribution index |
| V8 | 12.4.254.21-node.57 | JavaScript engine embedded in Node.js | `process.versions` on the verified runtime |
| Git | 2.43.0 | Version control; the checkout is the single commit `28e5918` | `git log` |
| `node --check` | Bundled with the runtime | The only static verification available; passes on `server.js` | observed run |
| Editor / shell | Any | No editor configuration, debugging configuration or task runner is tracked | `git ls-tree -r HEAD` |

No linter, formatter, bundler, transpiler, type checker, debugger configuration, task runner or `.gitignore` is present. The missing `.gitignore` is harmless here precisely because installs produce nothing to ignore: `npm ci` resolves zero packages and creates no `node_modules` directory.

### 3.6.2 Build System

There is no build system. Nothing is compiled, transpiled, bundled or minified, so the source under review is byte-identical to the code that runs.

| Stage | Command | Result | Evidence |
|---|---|---|---|
| Provision dependencies | `npm ci` | `up to date, audited 1 package in 194ms`; no `node_modules` directory is created | observed run; `package-lock.json` lines 6–12 |
| Compile / bundle | None | No artefact is produced and no output directory exists | no build configuration in `git ls-tree -r HEAD` |
| Static check | `node --check server.js` | Exit 0 — the file parses cleanly | observed run |
| Test | `npm test` | Prints `Error: no test specified` and exits 1 — npm's placeholder, wiring up no suite | `package.json` line 7; observed exit code 1 |
| Run | `node server.js`, or `npm start`, which npm resolves to `node server.js` because no `start` script is defined | Listener bound; readiness line printed | observed `npm start` output showing `> node server.js` |

Because the artefact is the source file, release management reduces to the Git commit: rolling back means checking out a different commit, and there is no artefact registry, version stamp or promotion step involved.

### 3.6.3 Containerisation and Deployment Unit

| Aspect | Finding | Evidence |
|---|---|---|
| Container definition | None — no `Dockerfile`, `.dockerignore`, Compose file, Helm chart, Kubernetes manifest or Buildpacks descriptor | `git ls-tree -r HEAD` lists six files, none of them a container or orchestration artefact |
| Deployment unit | One OS process running `node server.js` on a host that has a Node.js runtime | `server.js` lines 1–14 |
| Process supervision contract | The process logs `Server running at http://127.0.0.1:3000/` after the socket is bound and stays in the foreground; a bind conflict terminates it with exit code 1 | `server.js` lines 12–14; observed `EADDRINUSE` |
| Shutdown contract | None — no `SIGTERM`/`SIGINT` handler, so termination is abrupt and the port is released only when the process exits | `server.js` lines 6–14 |
| Instance cardinality | One instance per host, because address and port are compile-time constants; a second instance fails on the same port | `server.js` lines 3–4; §2.4.1 |
| Configuration injection | None — no environment variable, CLI argument or config file is read, so per-environment deployment means editing the two constants | `server.js` lines 3–4 |

The `127.0.0.1` bind has a direct deployment consequence worth stating explicitly: publishing a container's port 3000 would not make the listener reachable from outside that container, because the socket is bound to the container's own loopback interface. A containerised deployment would therefore need the probe to run inside the same container or network namespace, or a source change to the `hostname` constant — a change `README.md` line 2 currently prohibits. The reference-stack defaults of Docker on AWS with Terraform therefore do not describe this system's deployment.

### 3.6.4 CI/CD Requirements

No pipeline definition exists: the tracked tree contains no workflow directory, no `*.yml` or `*.yaml` file, no Jenkinsfile, no pipeline script and no Makefile, which a keyword scan of the complete HEAD tree confirms. The requirements below are what any pipeline must satisfy to exercise this system correctly, derived from the code rather than from an existing implementation.

| # | Step | Command | Expected result | Why the step is required |
|---|---|---|---|---|
| 1 | Provision a runtime | Install any Node.js release satisfying §3.2.3; v22.23.5 is the verified one | `node --version` succeeds | No `engines` range exists to select or validate a version |
| 2 | Reproducible install | `npm ci` | `audited 1 package`, no packages fetched | Confirms manifest and lock agreement on an empty graph |
| 3 | Static check | `node --check server.js` | Exit 0 | The only static verification the repository supports |
| 4 | Start the fixture | `node server.js` in the background | Readiness line `Server running at http://127.0.0.1:3000/` | The readiness line is the only start signal the process emits |
| 5 | Probe the contract | `curl -sf http://127.0.0.1:3000/` and compare the body bytes | Status `200`, `Content-Type: text/plain`, body `Hello, World!` with its trailing newline | This is the entire functional contract (§2.2.2) |
| 6 | Tear down | Terminate the process | Port 3000 released with the process | No shutdown hook exists to close the socket gracefully |

| Constraint on any pipeline | Detail | Evidence |
|---|---|---|
| Do not gate on `npm test` | It exits 1 unconditionally, so a passing run is impossible through it; a pipeline must skip it or expect the non-zero exit rather than treat it as a regression | `package.json` line 7; §2.4.3, F-003-RQ-004 |
| Exclusive ownership of the port | The job must own `127.0.0.1:3000` for its duration; a concurrent job binding the same port fails with exit 1 | `server.js` lines 3–4; observed `EADDRINUSE` |
| Same-host probing | The probe must execute on the host or runner that runs the process | `server.js` line 3 |
| No secrets or credentials | No secret, token or cloud credential needs injecting; there is nothing to authenticate to | §3.4 |
| No network egress after runtime provisioning | `npm ci` fetches no package, so the job needs no registry access beyond npm's own metadata call | §3.3.1 |
| No build cache needed | Nothing is compiled and no artefact is produced, so caching would save nothing | §3.6.2 |

### 3.6.5 Component Integration Requirements

| Component A | Component B | Integration requirement | Failure mode if violated |
|---|---|---|---|
| `server.js` | Node.js core `http` | The runtime must supply the API surface listed in §3.2.3 | The server cannot be created; the process throws at load |
| `server.js` | Host TCP stack | `127.0.0.1:3000` must be free and bindable | Unhandled `'error'` event terminates the process with exit code 1 |
| `server.js` filename | `npm start` | npm's default start command is `node server.js`, so the file must keep that name; the manifest's `main` field is irrelevant to it | `npm start` cannot find an entry script; separately, `require('./')` fails because `main` names the absent `index.js` |
| `package.json` | `package-lock.json` | Must agree on name, version and licence | `npm ci` rejects a lock file out of sync with the manifest |
| Process stdout | Operator or harness | The readiness line must remain the documented signal, emitted only after the bind | The harness cannot distinguish "starting" from "listening" |
| Response literals | Probe assertions | Exact status, media type and byte sequence, including the trailing newline and the absent charset parameter | Assertions fail in a way that looks like a system defect rather than a contract change |
| Probe | Host | Must originate on the same host as the process | Connection refused from any other host |

### 3.6.6 Runtime and Dependency Topology

The diagram below shows the whole delivery path from checkout to probe. Every stage is either a no-op or a direct execution of the tracked source; the only integration surfaces are the loopback socket and the process's stdout.

```mermaid
flowchart TB
    Dev[Developer checkout<br/>six tracked files, no sub-folders]
    Probe[Integration probe<br/>curl, browser or test client on the same host]

    subgraph Setup["Provisioning - install resolves to nothing"]
        CIStep[npm ci<br/>lockfileVersion 3 - 0 packages]
        CheckStep[node --check server.js]
    end

    subgraph Proc["Runtime process - node server.js"]
        Entry[server.js<br/>CommonJS - require http]
        Listen[server.listen<br/>127.0.0.1:3000]
        Ready[console.log readiness line]
        Handler[Request handler<br/>req never inspected]
        Reply[Response<br/>200 - text/plain - Hello, World!]
    end

    subgraph Host["Host boundary"]
        Socket[(Loopback TCP socket<br/>port 3000)]
        Out[(Process stdout)]
    end

    Dev --> CIStep
    Dev --> CheckStep
    CIStep --> Entry
    CheckStep --> Entry
    Entry --> Listen
    Listen --> Socket
    Listen --> Ready
    Ready --> Out
    Socket --> Handler
    Handler --> Reply
    Reply --> Socket
    Socket --> Probe
```


## 3.7 References

- `server.js` — sole executable artefact, 14 lines / 342 bytes; lines 1–14 establish the CommonJS `require('http')`, the `hostname`/`port` constants (lines 3–4), the request handler and its literal response (lines 6–10), and the `listen` call with readiness log (lines 12–14)
- `package.json` — 10-line npm manifest of `hello_world@1.0.0`; evidences the absent `dependencies`/`devDependencies`/`engines` keys, `main: "index.js"` (line 5), the placeholder `scripts.test` that exits 1 (line 7), MIT licence (line 10) and author `hxu` (line 9)
- `package-lock.json` — 13-line lock file evidencing `lockfileVersion: 3` (line 4), `requires: true` (line 5) and a `packages` map holding only the root `""` entry (lines 6–12), with no `resolved`, `integrity` or registry URL
- `README.md` — lines 1–2 give the repository title `hao-backprop-test` and the `test project for backprop integration. Do not touch!` constraint that governs every stack decision
- `.blitzyignore.txt` — zero-byte ignore list; excludes nothing, so no repository file was withheld from this analysis
- `test.blitzyignore.txt` — zero-byte ignore list; same effect
- repository root (`""`) — flat six-file tree with no sub-folders, established via folder listing and `git ls-tree -r HEAD`
- Git objects examined: `28e5918` (HEAD, "Add files via upload", the state documented here); `51b2bd0` ("Declare express ^5.0.0 as the sole dependency"), `52641bc` ("Serve GET /good-evening from an Express app") and `47b95b1` ("Return the listener to the specified app.listen signature") on the unmerged remote branch `origin/blitzy-dd3b5910-97dd-4a50-9643-0333d609f49b`, recorded in §3.3.4
- [web] Node.js Release Working Group schedule — confirmed Node.js 22 entered Active LTS on 29 October 2024, moved to Maintenance LTS on 21 October 2025, and reaches end of life on 30 April 2027
- [web] npm `package-lock.json` documentation — confirmed `lockfileVersion: 3` is the format written by npm 9 and later and remains readable back to npm 7
- [web] Node.js distribution index — confirmed Node.js 22.23.5 bundles npm 10.9.9, while npm 11.21.3 was the version present in the verified environment


# 4. Process Flowchart

## 4.1 Workflow Scope, Actors and Notation

The repository implements no business domain: there are no domain entities, no user accounts, no records to persist and no monetary or transactional operations. Every workflow in this section is therefore an infrastructure workflow — the lifecycle of one OS process, one loopback socket and one fixed HTTP reply. All application behaviour lives in the 15 lines of `server.js`, and the thirteen requirements in §2.2 enumerate every step those lines take. The diagrams below report the behaviour of commit `28e5918`, which `README.md` line 2 protects with the instruction `Do not touch!`.

**Workflow inventory.** Four workflows cover the entire system. Nothing else executes: the tracked tree contains no scheduler, no queue consumer, no background job and no second entry point.

| Workflow | Trigger | Terminal state | Requirements | Diagram |
|---|---|---|---|---|
| W-1 Launch | Operator or CI invokes `npm start` or `node server.js` | Shell hands control to the `node` process | F-003-RQ-001 … F-003-RQ-004 | §4.3.1 |
| W-2 Startup and bind | Module evaluation reaches `server.listen(port, hostname, callback)` | Listening socket plus readiness line, or exit code 1 | F-001-RQ-001 … F-001-RQ-004 | §4.3.2 |
| W-3 Request and response | TCP connection accepted on `127.0.0.1:3000` | Response ended; socket kept alive or torn down | F-002-RQ-001 … F-002-RQ-005 | §4.3.3 |
| W-4 Termination | `SIGTERM`, `SIGINT` or `SIGKILL` from the host | Process gone, port released, no shutdown output | F-001-RQ-004 | §4.3.4 |

**Actors and system boundaries.** Six actors participate. Only one of them — the `node` process — is inside the system boundary; the rest either drive it or are provided by the runtime.

| Actor | Boundary position | Role in the flows | Touchpoints |
|---|---|---|---|
| Operator or CI harness | Outside the process, same host | Owns port 3000, launches the process, waits for readiness, probes the contract, terminates | npm CLI, stdout, HTTP |
| npm CLI | Host process, parent of `node` | Resolves the absent `start` script to `node server.js`; prints its banner | `package.json` |
| `node` process running `server.js` | The system boundary | Loads the module, binds the socket, serves the fixed reply | Loopback socket, stdout |
| Node HTTP server and parser | Runtime library inside the process | Frames requests, rejects malformed ones, emits `'request'`, frames responses, enforces timeouts | Loopback socket |
| HTTP client or probe | Outside the process, same host only | Sends the request, receives the reply | Loopback socket |
| Host TCP stack, signal delivery and stdio | Kernel and OS | Provides `127.0.0.1:3000`, delivers signals, carries stdout | Socket, signals, pipe |

Because `server.js` binds `127.0.0.1` (`server.js` line 3), the outermost integration boundary is the host itself: no lane in any diagram below crosses a network interface, and no actor outside the host can reach the process.

**Notation conventions.** Read every diagram in this section against these rules.

- A plain rectangle is a step the application performs — one of the statements in `server.js` lines 3–14.
- A step labelled `runtime` is behaviour the application inherits by configuring nothing: request framing, `400`/`408`/`431` rejections, keep-alive defaults, header limits and timeouts all come from Node.js, not from this code.
- Every diamond is a decision point, and all of them are catalogued with their selectable branches in §4.5.1.
- Paths that do not exist — routing, authentication, authorisation, persistence, caching, retry, fallback, batch and event processing — are stated as absent in §4.4.3, §4.6, §4.7 and §4.8 rather than drawn.
- Timing figures were observed on a running process under Node.js v22.23.5 with npm 11.21.3. `package.json` declares no `engines` range, so a different runtime may shift the inherited limits quoted in §4.5.2.

There is no conventional end-to-end user journey to trace, because the system has no end user: the only human in any flow is the operator or the CI job that launches and probes the fixture. The closest equivalent is the operator journey in §4.2, and it consists entirely of start, probe and stop.


## 4.2 High-Level System Workflow

The whole system reduces to one journey: a harness provisions a runtime, launches the process, waits for a readiness line, sends one HTTP request, asserts a fixed reply and terminates the process. The diagram partitions that journey across the four actors that act on it, and shows the only two ways it can end badly — a bind failure during startup, or a reply that fails the assertion.

### 4.2.1 Swim-Lane Workflow Diagram

```mermaid
flowchart TB
    subgraph LaneHarness["Swim lane 1 - Operator or CI harness"]
        O1(["Start: job begins on the host"])
        O2["Provision Node.js runtime<br/>npm ci resolves 0 packages"]
        O3["Launch: npm start or node server.js"]
        O4["Wait for readiness line on stdout"]
        O5{"Readiness line seen<br/>or non-zero exit code?"}
        O6["Probe: HTTP request to 127.0.0.1:3000"]
        O7{"Status 200, text/plain<br/>and 14-byte body?"}
        O8["Record pass"]
        O9["Teardown: SIGTERM the process"]
        O10(["End: port 3000 released"])
        O11["Fail fast: read stderr and exit code"]
    end

    subgraph LaneNpm["Swim lane 2 - npm CLI"]
        N1["Read package.json<br/>no start script declared"]
        N2["Apply built-in default start = node server.js"]
        N3["Print banner hello_world@1.0.0 start"]
    end

    subgraph LaneNode["Swim lane 3 - node process running server.js"]
        P1["Load server.js<br/>require http"]
        P2["Evaluate constants<br/>hostname 127.0.0.1, port 3000"]
        P3["http.createServer registers inline handler"]
        P4["server.listen port 3000 on 127.0.0.1"]
        P5{"Bind succeeds?"}
        P6["Unhandled error event<br/>EADDRINUSE"]
        P7["Log readiness line"]
        P8["Handler runs 3 statements<br/>status, content type, body"]
        P9["Exit code 1"]
    end

    subgraph LaneHost["Swim lane 4 - host socket, stdio and signals"]
        H1[("Loopback TCP socket<br/>127.0.0.1:3000")]
        H2[("stdout pipe")]
        H3["Signal delivery<br/>SIGTERM / SIGINT"]
    end

    O1 --> O2 --> O3 --> N1 --> N2 --> N3 --> P1 --> P2 --> P3 --> P4 --> P5
    P5 -- "no" --> P6 --> P9 --> O11
    P5 -- "yes" --> H1
    P5 -- "yes" --> P7 --> H2 --> O4 --> O5
    O5 -- "non-zero exit" --> O11
    O5 -- "line seen" --> O6 --> H1
    H1 --> P8 --> O7
    O7 -- "match" --> O8 --> O9 --> H3 --> O10
    O7 -- "mismatch" --> O11
    O11 --> O10
```

**Reading the diagram.** The lanes make four handoffs visible, and each one is a place where a real integration run fails.

1. **Harness to npm (or directly to node).** `npm start` succeeds only because npm substitutes its default `node server.js` for the absent `start` script (`package.json` lines 6–8 define only `test`). The direct form `node server.js` skips lane 2 entirely and reaches the same lane-3 entry point.
2. **Node to the host socket.** `server.listen(port, hostname, callback)` is the only operation that can fail at startup. On success the socket exists before the callback runs, so the readiness line is a genuine readiness signal rather than an optimistic one.
3. **Harness to node over loopback.** The request and the reply cross `H1`; the handler at `server.js` lines 6–10 is reached only through that socket, so a probe from another host cannot enter lane 3 at all.
4. **Harness to the process via signals.** Teardown is a `SIGTERM` and nothing else: the code registers no signal handler, so the process dies under the default disposition and the port is released by process exit (§4.3.4).

Notice what the diagram cannot show, because it does not exist: there is no branch inside lane 3 that depends on the request. `P8` runs the same three statements for every input, so the only decision downstream of the socket belongs to the harness (`O7`), which is where all assertion logic lives.

### 4.2.2 Start and End Points, System Boundaries and User Touchpoints

| Element | Detail | Evidence |
|---|---|---|
| Primary start point | The CI job or operator begins on the host that will also probe the process | `server.js` line 3 binds loopback only |
| Alternative start point | Direct `node server.js`, bypassing npm; both forms converge on lane-3 entry | `package.json` has no `start` script; `npm start` observed running `node server.js` |
| Normal end point | Harness records a pass, sends `SIGTERM`, and port 3000 is released with the process | `server.js` lines 12–14; `SIGTERM` observed ending the process |
| Failure end point — startup | `EADDRINUSE` surfaces as an unhandled `'error'` event; process exits 1 before any readiness line | Observed `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000`, exit code 1 |
| Failure end point — assertion | A reply that is not `200`/`text/plain`/`Hello, World!` plus newline ends the run even though the process stays healthy | `server.js` lines 7–9; §2.2 F-002-RQ-001…003 |
| System boundary | The `node` process; everything it needs beyond the runtime is the loopback socket and stdout | `server.js` line 1 (single import, built in) |
| Host boundary | Nothing crosses it: no outbound call, no registry fetch at run time, no remote actor | §3.3 empty dependency graph; §3.4 no third-party service |
| User touchpoint 1 | The launch command (`npm start` or `node server.js`) | `package.json` line 6–8 |
| User touchpoint 2 | The single readiness line `Server running at http://127.0.0.1:3000/` on stdout | `server.js` line 13 |
| User touchpoint 3 | The HTTP reply: status, `Content-Type`, and the 14-byte body | `server.js` lines 7–9 |
| User touchpoint 4 | The exit status and stderr, the only failure channel the process exposes | Observed exit code 1 with stack trace on stderr |

The four touchpoints are the complete surface an operator can observe. There is no health endpoint, no metrics port, no log file and no administrative channel — `console.log` at `server.js` line 13 is the sole logging statement in the entire tracked tree.


## 4.3 Core Business Process Flows

Three of the four workflows map one-to-one onto the catalogued features: W-1 to F-003 (packaging and launch, §2.1.3), W-2 to F-001 (loopback listener lifecycle, §2.1.1) and W-3 to F-002 (uniform fixed response, §2.1.2). W-4 exists because shutdown was deliberately left out of the feature set — F-001-RQ-004 states the process serves until terminated, with no shutdown logic. Each flow below carries its own diagram, step table and failure handling; every decision diamond is consolidated in §4.5.1.

### 4.3.1 Launch Process Flow — Packaging and Launch (F-003)

```mermaid
flowchart TD
    A0(["Start W-1: operator or CI runs a launch command"]) --> A1{"Which command form?"}
    A1 -- "npm start" --> A2["npm reads the scripts block of package.json"]
    A1 -- "node server.js" --> A6["node resolves ./server.js from the repository root"]
    A2 --> A3{"start script declared?"}
    A3 -- "no" --> A4["npm substitutes its default: node server.js"]
    A3 -- "yes" --> A5["Run the declared script - a branch this manifest does not take"]
    A4 --> A7["npm prints banner hello_world@1.0.0 start"]
    A5 --> A7
    A7 --> A6
    A6 --> A8{"server.js resolvable in the working directory?"}
    A8 -- "no" --> A9["Exit code 1 with Cannot find module<br/>nothing binds, no readiness line"]
    A8 -- "yes" --> A10["Node parses and executes server.js"]
    A10 --> A11["main index.js is never consulted on this path"]
    A11 --> A12(["End W-1: hand off to startup and bind W-2"])
    A9 --> A13(["End: launch failure surfaced to the harness"])
```

| Step | What happens | Evidence |
|---|---|---|
| Command resolution | `npm start` has no declared script, so npm runs its built-in default `node server.js`; the banner `> hello_world@1.0.0 start` then `> node server.js` precedes any server output | `package.json` lines 6–8; observed `npm start` output |
| Entry-file resolution | The file must be named `server.js` at the repository root, because the fallback command names it by relative path | `server.js` exists at root; a wrong path produced `Error: Cannot find module` with exit 1 |
| Manifest `main` field | `main: "index.js"` points at a file that does not exist, but direct execution never reads it; only `require('./')` would fail with `MODULE_NOT_FOUND` | `package.json` line 5; absent `index.js` |
| Identity values | `name: hello_world`, `version: 1.0.0`, `license: MIT`, `author: hxu` supply the banner text used in logs and reports | `package.json` lines 2–4, 9–10 |
| Not part of this flow | `npm test` is npm's failing placeholder and never gates a launch; a pipeline must not treat its exit 1 as a regression | `package.json` line 7; §3.6.4 |

**Decision points.** Two are reachable (`A1`, `A3`) and one is conditional on the working directory (`A8`). `A3` is the flow's quiet oddity: the manifest declares no `start` script, so the launch succeeds through an npm convention rather than through a repository declaration — adding an explicit `start` script would move the flow down branch `A5` with no behavioural change.

**Error states and recovery.** Launch fails only when the entry file is unreachable (`A9`). Recovery is a corrected working directory or checkout; nothing in the repository retries, and no wrapper script exists to do it.

### 4.3.2 Startup and Bind Process Flow — Loopback Listener Lifecycle (F-001)

```mermaid
flowchart TD
    B0(["Start W-2: node begins executing server.js"]) --> B1["require http - the only import, built in"]
    B1 --> B2["Evaluate constants hostname 127.0.0.1 and port 3000"]
    B2 --> B3["http.createServer registers the inline request handler"]
    B3 --> B4["server.listen port 3000 on 127.0.0.1"]
    B4 --> B5{"Kernel bind on the loopback interface succeeds?"}
    B5 -- "no - port already held" --> B6["Unhandled error event EADDRINUSE"]
    B5 -- "no - address unavailable" --> B7["Unhandled error event EADDRNOTAVAIL"]
    B6 --> B8["Node writes the stack trace to stderr"]
    B7 --> B8
    B8 --> B9(["End: process exits code 1, no readiness line printed"])
    B5 -- "yes" --> B10[("Socket listening, connect backlog open")]
    B10 --> B11["Listen callback invoked exactly once"]
    B11 --> B12["console.log readiness line on stdout"]
    B12 --> B13(["End W-2: steady state, serving until terminated"])
```

| Step | What happens | Evidence |
|---|---|---|
| Module evaluation | A single `require('http')`; no dependency is installed or resolved | `server.js` line 1; empty lock graph |
| Constants | `hostname = '127.0.0.1'` and `port = 3000` are compile-time values, with no environment variable, argument or config file able to override them | `server.js` lines 3–4 |
| Handler registration | `http.createServer((req, res) => …)` stores the listener on the module-level `server` constant; the handler is never named or exported | `server.js` lines 6–10 |
| Bind | `server.listen(port, hostname, callback)` opens the listening socket; the callback runs only after the bind succeeds | `server.js` line 12 |
| Readiness signal | One `console.log` line, `Server running at http://127.0.0.1:3000/`, built from the same constants that bound the socket, so it cannot advertise an address the socket does not hold | `server.js` lines 12–14 |
| Failure | No `'error'` listener exists, so a bind failure is an unhandled event that terminates the process before the readiness line | Observed exit code 1 with `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000` |

**Decision points and timing.** `B5` is the only decision in startup. In observed runs the socket accepted connections within the first second of process spawn, and the readiness line appeared at the same moment as the successful bind — never earlier, because it is emitted from the listen callback.

**Error states and recovery.** Both failure branches end the process with exit code 1 and a stderr trace. Recovery is operator-driven: find the incumbent listener on `127.0.0.1:3000`, terminate it, then relaunch. The code contains no retry, no backoff, no fallback port and no re-bind attempt — `setTimeout`, `setInterval` and any retry construct are absent from every tracked file.

**Instance cardinality.** Because the address and port are constants, one host admits exactly one instance: a second process takes branch `B6` and dies immediately. There is no cluster mode, no `SO_REUSEPORT` option and no worker fork.

### 4.3.3 Request and Response Process Flow — Uniform Fixed-Response Contract (F-002)

```mermaid
flowchart TD
    C0(["Start W-3: TCP connection accepted on 127.0.0.1:3000"]) --> C1["runtime: HTTP parser consumes request bytes"]
    C1 --> C2{"Valid HTTP framing?"}
    C2 -- "malformed request line" --> C3["runtime replies 400 Bad Request with empty body"]
    C2 -- "header block above 16 KB" --> C4["runtime replies 431 Request Header Fields Too Large"]
    C2 -- "headers incomplete after 60 s" --> C5["runtime replies 408 Request Timeout"]
    C3 --> C6(["End: connection closed, handler never invoked"])
    C4 --> C6
    C5 --> C6
    C2 -- "yes" --> C7["runtime emits request event with req and res"]
    C7 --> C8["handler never reads req: method, path, query, headers and body ignored"]
    C8 --> C9["res.statusCode = 200"]
    C9 --> C10["res.setHeader Content-Type text/plain"]
    C10 --> C11["res.end Hello, World! plus newline"]
    C11 --> C12{"Method HEAD?"}
    C12 -- "yes" --> C13["runtime sends status and content type only - no body, no Content-Length"]
    C12 -- "no" --> C14["runtime writes Content-Length 14 and the 14-byte body"]
    C13 --> C15{"Persistent connection negotiated?"}
    C14 --> C15
    C15 -- "HTTP/1.1 without close" --> C16["Connection keep-alive - idle socket closed after 5 s"]
    C15 -- "close requested or HTTP/1.0" --> C17["Connection close - socket torn down"]
    C16 --> C18(["End W-3: reply delivered"])
    C17 --> C18
```

| Step | What happens | Evidence |
|---|---|---|
| Framing | Node's HTTP parser validates the request line and headers before the application sees anything; the three rejections at `C3`–`C5` happen entirely in the runtime | Observed `400`, `431` and `408` responses; the handler never runs on those connections |
| Handler entry | The `'request'` event invokes the inline listener at `server.js` line 6; `req` is accepted and never dereferenced | `server.js` line 6; §2.2 F-002-RQ-004 |
| Response construction | Three statements set the status, one header and the body; the body literal includes its trailing newline | `server.js` lines 7–9 |
| Framing of the reply | `Content-Length: 14` is written where the runtime sends a body on a reusable connection; `HEAD` and HTTP/1.0 replies omit it, and the HTTP/1.0 reply always closes | Repeat probes on Node v22.23.5 |
| Connection handling | Idle keep-alive sockets are closed after about 5 s; a client that sends `Connection: close` gets `Connection: close` in the reply | Observed `Keep-Alive: timeout=5`; socket closed at ~6.0 s |

**Observed input/output matrix.** Every reply below came from the same running process; the application never varies.

| Request sent | Status | Content-Type | Content-Length | Body | Connection |
|---|---|---|---|---|---|
| `GET /` (HTTP/1.1) | 200 | `text/plain` | 14 | `Hello, World!` + newline | `keep-alive` |
| `POST /nonexistent?q=1` with JSON body and `Accept: application/json` | 200 | `text/plain` | 14 | identical | `keep-alive` |
| `DELETE /` | 200 | `text/plain` | 14 | identical | `keep-alive` |
| `HEAD /p` | 200 | `text/plain` | absent | none | `keep-alive` |
| `GET /` (HTTP/1.0, with or without `Connection: keep-alive`) | 200 | `text/plain` | absent | `Hello, World!` + newline | `close` |
| Request line `GARBAGE` | 400 | absent | absent | empty | `close` |
| Header block padded to ~20 KB | 431 | absent | absent | empty | `close` |
| Headers opened but never terminated | 408 after 60.1 s | absent | absent | empty | `close` |

**Request body handling.** The handler responds without waiting for the body: a `POST` that declared `Content-Length: 100` and sent no body received the full `200` reply immediately. The unread body does not corrupt connection reuse — a `POST` followed by a `GET` on the same socket produced two clean `200` replies, because the runtime drains the request stream once the response ends.

**Timing.** The handler performs no I/O, no allocation beyond the reply literal and no branching on input, so reply latency is the cost of one socket write. Concurrency is unmanaged: six simultaneous requests each received `200` because the handler completes synchronously on the event loop, not because any pooling or queuing exists.

### 4.3.4 Termination Process Flow

```mermaid
flowchart TD
    D0(["Start W-4: process in steady state"]) --> D1{"Termination trigger"}
    D1 -- "SIGTERM" --> D2["No handler registered - default disposition ends the process"]
    D1 -- "SIGINT" --> D2
    D1 -- "SIGKILL" --> D3["Kernel ends the process, signal cannot be caught"]
    D1 -- "earlier bind failure in W-2" --> D4["Process already exited with code 1"]
    D2 --> D5["In-flight sockets dropped - no drain phase"]
    D3 --> D5
    D4 --> D6(["End: no listener was ever created"])
    D5 --> D7["Port 3000 released as the process exits"]
    D7 --> D8(["End: no shutdown log, no close callback, no exit code from the application"])
```

| Aspect | Behaviour | Evidence |
|---|---|---|
| Signal handling | None: `SIGTERM`, `SIGINT`, `process.on`, `close(` and `try`/`catch` produce no match anywhere in the tracked tree | `git grep` over HEAD; `server.js` lines 6–14 |
| Termination result | `SIGTERM` ends the process with signal `SIGTERM` and no application exit code; stdout carries no shutdown message | Observed child process exit `{ code: null, signal: 'SIGTERM' }` |
| Connection drain | No drain: nothing stops the listener first, so accepted connections die with the process | Absence of shutdown logic (F-001-RQ-004) |
| Port release | Released by process exit, not by an application `close()` call | Port was free immediately after termination in every probe |
| Startup-race duplicate | A second instance terminated before it ever listened, so its teardown is a no-op | `EADDRINUSE` exit 1 |

**Timing and SLA.** Termination is bounded only by the host's signal delivery and process reaping; there is no grace period to configure and no in-flight request completion guarantee. A harness that needs a clean stop must therefore wait for the process to disappear rather than for a shutdown message, which the system never emits.

**Recovery.** Restart is the only recovery: relaunch `node server.js` (or `npm start`) on the same host. Because no state is persisted anywhere, a restart loses nothing and resumes the identical contract.


## 4.4 Integration Workflows

The system has exactly one integration: an inbound HTTP request over the loopback interface. Everything an enterprise integration landscape would normally require — outbound calls, a message broker, a webhook receiver, a scheduled job — is absent, which the empty dependency graph in §3.3 and the zero third-party services in §3.4 already establish at the packaging level and which §4.4.3 confirms at the code level.

### 4.4.1 Inbound HTTP API Interaction Sequence

The sequence below is the complete API interaction the repository supports. One operation exists, it accepts no parameters, and it performs no authentication.

```mermaid
sequenceDiagram
    autonumber
    participant Harness as CI harness or probe on same host
    participant Kernel as Host TCP stack
    participant Parser as Node HTTP parser (runtime)
    participant Handler as Inline handler (server.js lines 6-10)
    participant Stream as Response stream (runtime)
    Harness->>Kernel: connect to 127.0.0.1:3000
    Kernel->>Parser: accepted socket handed to HTTP server
    alt Framing valid
        Parser->>Handler: request event with req and res
        Note over Handler: req is never read - no body consumption, no routing, no auth check
        Handler->>Stream: statusCode = 200
        Handler->>Stream: setHeader Content-Type text/plain
        Handler->>Stream: end Hello, World! with trailing newline
        Stream-->>Harness: 200 OK - 14-byte body - keep-alive
    else Malformed, oversize or stalled headers
        Parser-->>Harness: 400 or 431 or 408 - Connection close - no body
    end
    opt Second request inside the 5 s idle window
        Harness->>Kernel: reuse the same socket
        Kernel-->>Harness: identical 200 reply
    end
```

| Interaction aspect | Value | Evidence |
|---|---|---|
| Operations exposed | One: any method, any path, answered identically | `server.js` line 6; observed `GET`, `POST`, `DELETE`, `HEAD` |
| Request fields consumed | None — method, path, query, headers and body are all ignored | `server.js` lines 6–10; `req` unused |
| Response fields produced by the application | Status `200`, `Content-Type: text/plain`, body `Hello, World!` + newline | `server.js` lines 7–9 |
| Response fields produced by the runtime | `Date`, `Content-Length: 14` (when a body is written), `Connection`, `Keep-Alive: timeout=5` | Observed raw responses |
| Authentication | None; loopback binding (`server.js` line 3) is the only access control | §4.6.3 |
| Idempotency | Inherent — the reply derives from literals, so repetition cannot change state | No mutable state exists (§4.7) |
| Error contract at the API level | No application error status is reachable; only the parser can reject a request | Observed `400`/`408`/`431` emitted by the runtime |

### 4.4.2 Data Flow Between Systems

Four data flows exist, all of them local to the host. None reaches a second system, and none is stored anywhere.

| Flow | Producer | Consumer | Payload | Timing |
|---|---|---|---|---|
| Request bytes | Harness or HTTP client | Node HTTP parser | Arbitrary HTTP/1.x request, ignored after framing | On demand |
| Response bytes | Handler and runtime | Harness | `200`, `text/plain`, 14-byte body | Immediately after framing |
| Readiness line | `node` process stdout | Operator, supervisor or CI log collector | 41 bytes including newline: `Server running at http://127.0.0.1:3000/` | Once, after a successful bind |
| Exit status and stderr | `node` process | Operator or supervisor | Exit code 1 plus a stack trace on bind failure; signal `SIGTERM` on termination | At process end |

| Persistence question | Answer | Evidence |
|---|---|---|
| Where does request data go? | Nowhere — no file, database, cache or log receives it | No `fs.`, no datastore client, no per-request logging (`git grep` over HEAD) |
| Where does the response body come from? | A string literal at `server.js` line 9 | `server.js` line 9 |
| Is any state shared between requests? | No — the handler closes over nothing mutable | `server.js` lines 6–10 |
| Is the conversation durably recorded? | No — stdout carries one line per process, and stderr only on failure | `server.js` line 13 |

Because no data is persisted, the system cannot be audited after the fact and cannot replay or resume anything. That is consistent with its purpose as an integration fixture (§1.2) rather than a data-processing service.

### 4.4.3 Event Processing and Batch Sequences

Neither exists. The only event in the system is Node's `'request'` event emitted per framed request; there is no application-level event bus, no subscription, no timer and no batch window.

| Mechanism | Present? | Evidence |
|---|---|---|
| Emitted application events | No | `git grep` finds no `emit(`, no `EventEmitter`, no `subscribe` in the tracked tree |
| Consumed application events | No | The only listener is the anonymous request handler passed to `http.createServer` (`server.js` line 6) |
| Timers and schedulers | No | No `setTimeout`, `setInterval`, `setImmediate` or `cron`; the process performs no periodic work |
| Queue or bus clients | No | No broker dependency in `package-lock.json`; no `amqp`, `kafka` or similar identifier anywhere |
| Batch processing | No | Nothing aggregates, buffers or flushes; each request is answered and forgotten |
| Webhook or callback outbound flow | No | No outbound HTTP client is imported; the only import is the `http` server module (`server.js` line 1) |

A practical consequence for integration planning: the fixture emits no telemetry, no event and no completion notification. A harness must poll the HTTP contract or read the single readiness line; there is nothing to subscribe to.


## 4.5 Flowchart Requirements: Decision Points, Timing and SLA

Every decision in the system belongs to the harness, to npm, to process startup or to Node's HTTP runtime. None belongs to the request handler: `server.js` contains no `if`, no loop, no ternary and no `try`/`catch` — a text search across the tracked tree finds those keywords only in `README.md` prose and in the `&&` of the `scripts.test` placeholder.

### 4.5.1 Decision Point Register

| ID and location | Decision and branches | Outcome | Requirement |
|---|---|---|---|
| DP-01 — §4.3.1 `A1` | Which launch command form? `npm start` or `node server.js` | Both converge on the same lane-3 entry; npm only adds a banner and one process layer | F-003-RQ-003 |
| DP-02 — §4.3.1 `A3` | Is a `start` script declared? | No → npm substitutes `node server.js`; Yes → declared script runs (a branch this manifest never takes, since only `test` is declared) | F-003-RQ-003 |
| DP-03 — §4.3.1 `A8` | Is `server.js` resolvable in the working directory? | Yes → startup begins; No → `Cannot find module`, exit 1, no socket, no readiness line | F-003-RQ-003 |
| DP-04 — §4.3.2 `B5` | Does the kernel bind on `127.0.0.1:3000` succeed? | Yes → listening socket, then the readiness line; No → unhandled `'error'` event, exit 1 before any output | F-001-RQ-001, F-001-RQ-003 |
| DP-05 — §4.3.3 `C2` | Is the request framed validly? | Yes → handler invoked; No → the runtime answers `400`, `431` or `408` and closes, handler never runs | F-002-RQ-004 |
| DP-06 — §4.3.3 `C12` | Is the method `HEAD`? | Yes → status and `Content-Type` only, no body, no `Content-Length`; No → body plus `Content-Length: 14` | F-002-RQ-001, F-002-RQ-002 |
| DP-07 — §4.3.3 `C15` | Is a persistent connection negotiated? | HTTP/1.1 without `close` → keep-alive, idle socket dropped after ~5 s; otherwise → `Connection: close` | F-002-RQ-005 |
| DP-08 — §4.3.4 `D1` | Which termination trigger arrives? | `SIGTERM`/`SIGINT` → default disposition ends the process at once; `SIGKILL` → kernel kill; earlier bind failure → already exited | F-001-RQ-004 |
| DP-09 — §4.2.1 `O5`, `O7` | Did the readiness line appear, and did the reply match the assertion? | Pass or fail is recorded by the harness; the system never evaluates either condition | §2.2 F-002-RQ-001 … F-002-RQ-003 |

Two consequences follow. First, no diamond exists between socket acceptance and response, which is why the contract is identical for every method and path. Second, the only decisions with recovery value for an operator are DP-03 and DP-04: both end in a non-zero exit that a supervisor can act on.

### 4.5.2 Timing Constraints and SLA Considerations

| Constraint | Value | Enforced by | Evidence |
|---|---|---|---|
| Readiness emission | Immediately after a successful bind | Application, from the listen callback | Socket accepted connections within the first second of spawn; the line prints once and never repeats |
| Reply latency | One socket write; no I/O, no branch, no allocation beyond the literal | Application | All eight request shapes in §4.3.3 answered without measurable delay |
| Keep-alive idle window | 5000 ms, advertised as `Keep-Alive: timeout=5` | Runtime default (`keepAliveTimeout`) | Idle socket closed at ~6003 ms |
| Header-completion deadline | 60000 ms | Runtime default (`headersTimeout`) | `408 Request Timeout` returned at 60.1 s |
| Whole-request deadline | 300000 ms | Runtime default (`requestTimeout`) | Not exercised: the reply is sent without awaiting the body (a `Content-Length: 100` request with no body got `200` at once) |
| Maximum header block | 16384 bytes (`http.maxHeaderSize`) | Runtime default | `431 Request Header Fields Too Large` for a ~20 KB header block |
| Socket inactivity timeout | 0, disabled | Runtime default (`server.timeout`) | No inactivity kill exists beyond the keep-alive close |
| Requests per socket | 0, unlimited | Runtime default (`maxRequestsPerSocket`) | Two sequential requests served on one socket |
| Graceful shutdown window | None | Application | `SIGTERM` ended the process immediately, with no drain |
| Latency, throughput or availability objective | None defined | — | No KPI, no SLO, no metrics endpoint anywhere in the repository |

The system therefore publishes no SLA of its own, and none of the numbers above is a performance target — each is a boundary the runtime happens to enforce. Any service level in an integration run is owned by the harness that launches and probes the fixture (§1.2.3): the system can only be "reachable and matching" or not. Two constraints are operationally decisive: a probe must reuse a connection within 5 seconds, and a client that stalls mid-header receives a `408` rather than the fixed `200`.

### 4.5.3 Error States and Recovery Paths

| ID and error state | Signal and detecting layer | Recovery path (owner) | Requirement |
|---|---|---|---|
| ES-01 — Port 3000 already held | `Error: listen EADDRINUSE` on stderr, exit code 1, at startup (runtime) | Find and terminate the incumbent listener, then relaunch (operator) | F-001-RQ-003 |
| ES-02 — Loopback address unavailable | Unhandled `'error'` event, exit code 1 (runtime) | Fix host networking or the runtime environment, then relaunch (operator) | F-001-RQ-003 |
| ES-03 — Entry file missing | `Error: Cannot find module` on stderr, exit code 1 (Node loader) | Correct the working directory or checkout (operator) | F-003-RQ-003 |
| ES-04 — Malformed request line | `400 Bad Request`, `Connection: close`, empty body (runtime parser) | Client resends a well-formed request; the server needs no action | F-002-RQ-004 |
| ES-05 — Header block above 16 KB | `431 Request Header Fields Too Large`, `Connection: close` (runtime parser) | Client reduces header volume, e.g. cookie size | F-002-RQ-004 |
| ES-06 — Headers never completed | `408 Request Timeout` at 60 s, `Connection: close` (runtime parser) | Client completes the header block or opens a new connection | F-002-RQ-004 |
| ES-07 — Client aborts or resets the connection | Nothing emitted: no stderr, no extra stdout, process keeps serving (runtime) | None needed; 32 abortive cycles including mid-header resets left the process healthy | F-001-RQ-004 |
| ES-08 — Application-level `4xx` or `5xx` | Unreachable: no code path sets any status other than `200` | Not applicable — the state cannot occur | F-002-RQ-001 |
| ES-09 — `npm test` reports failure | `Error: no test specified`, exit code 1 from npm | Pipeline must treat this as "no suite defined", never as a regression | F-003-RQ-004 |
| ES-10 — Abrupt kill | Process gone, port released, no shutdown output (host kernel) | Relaunch; no state to recover because nothing is persisted | F-001-RQ-004 |
| ES-11 — Reply fails the harness assertion | Mismatch observed by the harness, not by the system | Inspect the surrounding plumbing: reachability, proxying, port ownership, response framing | §2.2 F-002-RQ-001 … F-002-RQ-003 |

Read the table by owner. ES-01 to ES-03 and ES-10 are operator-recoverable and always surface as a non-zero exit; ES-04 to ES-07 are handled entirely by the runtime without application involvement; ES-08 is unreachable by construction; ES-11 is the only failure mode where the process is healthy and the verdict belongs to the harness. No error state in the system triggers a retry, a fallback or an automated recovery.


## 4.6 Validation Rules

Validation in this system is minimal and entirely protocol-level. The HTTP runtime validates framing before the application is reached; the application validates nothing, because it reads nothing.

### 4.6.1 Business Rules at Each Step

| Step | Business rule | Enforced by | Requirement |
|---|---|---|---|
| W-1 launch | The launch path must not rely on the manifest's `main` field, which names an absent `index.js` | Convention — npm and Node ignore `main` for direct execution | F-003-RQ-003 |
| W-1 launch | No pipeline may gate on `npm test`; its failure means "no suite defined" | `package.json` line 7 (placeholder script) | F-003-RQ-004 |
| W-1 install | Installation must resolve zero packages, so the fixture works offline and adds no review burden | `package-lock.json` root-only `packages` map | F-003-RQ-002 |
| W-2 bind | The listener must bind the loopback interface only, making it unreachable from other hosts | `server.js` line 3 (`127.0.0.1`) | F-001-RQ-001 |
| W-2 bind | Exactly one instance per host, because address and port are compile-time constants | `server.js` lines 3–4 | F-001-RQ-001, F-001-RQ-003 |
| W-2 readiness | The readiness line must be emitted only after the socket accepts connections, and once only | `server.js` lines 12–14 (listen callback) | F-001-RQ-002 |
| W-3 reply | Every framed request must receive `200`, regardless of method, path, query, headers or body | `server.js` line 7 (unconditional assignment) | F-002-RQ-001, F-002-RQ-004 |
| W-3 reply | The media type must be exactly `text/plain`, with no charset parameter and no negotiation | `server.js` line 8 | F-002-RQ-002 |
| W-3 reply | The body must be the 14 bytes `Hello, World!` plus a newline; the trailing newline is part of the contract | `server.js` line 9 | F-002-RQ-003 |
| W-3 reply | No request-derived value may appear in the response, and nothing may be stored between requests | `server.js` lines 6–10 (`req` unused, no state) | F-002-RQ-004 |
| W-4 lifecycle | Lifecycle belongs to the supervisor; the process must not attempt a graceful shutdown | Absence of signal handlers | F-001-RQ-004 |
| All steps | The source must not be modified: `README.md` line 2 states `Do not touch!` | `README.md` line 2 | Repository premise (§1.2.1) |

### 4.6.2 Data Validation Requirements

| Input | Validated? | Rule and result | Layer |
|---|---|---|---|
| Request-line syntax | Yes | Must match HTTP token grammar; `GARBAGE` yields `400 Bad Request` | Runtime parser |
| Protocol version | Yes | HTTP/1.0 and HTTP/1.1 accepted; an HTTP/2 prior-knowledge preface (`PRI * HTTP/2.0`) yields `400 Bad Request`, so no `h2c` support exists | Runtime parser |
| Header block size | Yes | Total above 16384 bytes yields `431 Request Header Fields Too Large` | Runtime parser |
| Header completion | Yes | Incomplete header block yields `408 Request Timeout` at 60 s | Runtime parser |
| Header field count | No | No count limit is configured (`maxHeadersCount` unset, `maxRequestsPerSocket` 0) | Runtime default |
| URL path and query string | No | Never parsed; `/nonexistent?q=1` behaves exactly as `/` | Application (absent) |
| Request `Content-Type` and `Accept` | No | Ignored; a client requesting `application/json` still receives `text/plain` | Application (absent) |
| Request body | No | Never read and never awaited; no schema, no size check, no rejection path, so a declared `Content-Length` is irrelevant to the reply | Application (absent) |
| Headers such as cookies or authorisation | No | Never inspected | Application (absent) |
| Response body correctness | Not applicable | Fixed literal, so there is nothing to validate at run time | Application |

The single validation boundary that matters for integration is therefore the parser boundary: a well-framed request is guaranteed a `200`, and a badly framed one is guaranteed a `400`/`408`/`431` that never reaches the handler.

### 4.6.3 Authorization Checkpoints

| Checkpoint | Present? | Consequence |
|---|---|---|
| Network reachability control | Yes, implicitly | Binding `127.0.0.1` (`server.js` line 3) is the only access control; a probe must run on the same host |
| Authentication (credentials, tokens, API keys) | No | No header is read, so every request is anonymous; the search for `secret`, `token` and `password` across the tracked tree returns nothing |
| Authorisation or role checks | No | There is no route, resource or operation to authorise — one fixed reply exists |
| Transport security (TLS) | No | Plain HTTP on loopback; no certificate, key or HTTPS server is configured |
| Rate limiting or throttling | No | No counters, windows or per-connection caps; concurrent requests are unmanaged |
| CORS or origin policy | No | No `Access-Control-*` header is set |

Because no request-derived behaviour exists, there is nothing an authorisation layer could protect: the reply is a constant. The security posture rests entirely on the loopback bind, which is why §3.6.3 notes that a container publishing port 3000 would not expose this listener to another host — and why changing `hostname` would be a security-relevant change that `README.md` line 2 prohibits.

### 4.6.4 Regulatory Compliance Checks

| Obligation or control | Applies? | Evidence |
|---|---|---|
| Personal-data processing controls | No | No request data is read, stored or logged; the only datum written anywhere is the fixed literal at `server.js` line 9 |
| Audit logging or retention | No | One `console.log` at startup (`server.js` line 13); no per-request record exists to retain |
| Encryption-in-transit requirement | Not implemented | Plain HTTP on loopback only, no TLS configuration |
| Data-residency or cross-border control | No | No network egress and no data store |
| Licence obligations | Yes, minimal | `license: "MIT"` in `package.json` line 10 and mirrored in `package-lock.json`; redistribution must preserve the notice (§3.3) |
| Financial, medical or sector regulation | No | No domain data, no transaction, no regulated workflow exists in the tracked tree |

No compliance control is implemented in code, and none is needed for what the code actually does: it processes no data and records nothing. Any regulatory obligation in an integration run belongs to the surrounding pipeline or the environment that hosts the fixture, not to this repository.


## 4.7 State Management

The application holds no state. What exists is process state — the five states a `node` process moves through between spawn and exit — and per-connection state that belongs entirely to Node's HTTP runtime. No domain object, counter, session or cache is created, mutated or read anywhere in `server.js`.

### 4.7.1 State Transitions

```mermaid
stateDiagram-v2
    [*] --> Loading: node server.js or npm start
    Loading --> BindAttempt: module evaluated, handler registered
    Loading --> LoadFailed: module resolution error
    BindAttempt --> Listening: bind succeeds on 127.0.0.1:3000
    BindAttempt --> BindFailed: EADDRINUSE or EADDRNOTAVAIL
    Listening --> Serving: request framed, handler invoked
    Serving --> Listening: response ended, socket reusable
    Listening --> Terminated: SIGTERM or SIGINT
    Serving --> Terminated: SIGTERM or SIGINT
    BindFailed --> [*]: exit code 1
    LoadFailed --> [*]: exit code 1
    Terminated --> [*]: port released with the process
    note right of Listening
        Readiness line already emitted;
        no further output for the process lifetime
    end note
    note right of Terminated
        No drain, no close callback,
        no shutdown log
    end note
```

| State | Entered when | Observable evidence | Exit transitions |
|---|---|---|---|
| Loading | `node` starts executing `server.js` | Nothing yet — no output before the bind | `BindAttempt`, or `LoadFailed` if the file cannot be resolved |
| BindAttempt | `server.listen(port, hostname, callback)` is called | Nothing yet | `Listening` on success; `BindFailed` on an unhandled `'error'` event |
| Listening | The kernel bind succeeds; the listen callback runs | Socket accepts connections; `Server running at http://127.0.0.1:3000/` on stdout | `Serving` on each framed request; `Terminated` on a signal |
| Serving | The inline handler runs its three statements | The client receives `200`, `text/plain`, 14 bytes | Back to `Listening` once the response ends, whether the socket is reused or closed |
| Terminated | `SIGTERM` or `SIGINT` reaches the process | Process disappears; port 3000 is free; no output added | Terminal |
| BindFailed / LoadFailed | Bind error or module-resolution error | Stack trace on stderr; exit code 1 | Terminal (port never held) |

**Connection-level state.** Inside `Listening`, the runtime tracks each socket through its own cycle — idle keep-alive, request framing, response writing, then either back to idle keep-alive or closed. Three observed details pin that cycle down: an idle socket is dropped after about 5 s, a socket that never completes its headers is dropped at 60 s with `408`, and a socket whose framing is malformed is dropped at once with `400`. None of these transitions involves the application, and none leaves a trace in any log.

### 4.7.2 Data Persistence Points

| Candidate persistence point | Exists? | Evidence |
|---|---|---|
| Request record | No | `req` is never read, so nothing can be captured (`server.js` line 6) |
| Response template or fixture file | No | The body is an inline literal (`server.js` line 9) |
| File system writes | No | No `fs.`, `readFile` or `writeFile` anywhere in the tracked tree |
| Database, cache or queue connection | No | No client library is installed; the lock graph resolves zero packages |
| Session or cookie store | No | No cookie is read and no `Set-Cookie` header is emitted |
| Structured or per-request log | No | The only logging call is the startup line (`server.js` line 13) |

The practical effect: the process can be killed at any instant with no data loss, and two runs of the system are indistinguishable from each other. Nothing needs backing up, migrating or seeding before a test run.

### 4.7.3 Caching Requirements

| Caching aspect | Finding | Evidence |
|---|---|---|
| Application cache | None — no in-memory map, no memoisation, no lazy initialisation | `server.js` lines 1–14 |
| HTTP cache directives | None emitted: no `Cache-Control`, no `ETag`, no `Last-Modified`, no `Expires` | Observed raw response headers |
| Conditional request support | None — `If-None-Match` and `If-Modified-Since` are ignored because no header is read | `req` unused (`server.js` line 6) |
| CDN or reverse-proxy cache | Not applicable — loopback-only listener with no proxy in the flow | `server.js` line 3 |
| Client-side caching guidance | Absent; a client or proxy may apply its own heuristics, which the system neither enables nor forbids | No caching header present |

The fixed 14-byte body is trivially cacheable, but the system expresses no caching intent. Any caching in an integration run is imposed by the client or by infrastructure outside the repository.

### 4.7.4 Transaction Boundaries

| Aspect | Finding | Evidence |
|---|---|---|
| Transactional resources | None — no database, queue or external service participates | §3.4, §3.5 |
| Atomic unit of work | One response write: `res.end('Hello, World!\n')` either completes or does not | `server.js` line 9 |
| Begin / commit / rollback | Do not exist; no compensating action is possible or needed | No such construct in the code |
| Partial-failure state | Impossible: a client that aborts mid-response leaves nothing recorded anywhere | 32 abortive disconnects left the process healthy with no output |
| Multi-step mutation | None — the handler changes no shared object | `server.js` lines 6–10 |
| Idempotency | Absolute: repeating a request cannot change any state, because none exists | No mutable state (§4.7.2) |

Concurrency is a non-issue for the same reason. The handler runs to completion synchronously on the event loop and touches no shared resource, so there is no interleaving to protect and no lock to take. Observed concurrency is bounded only by the runtime's listener backlog, not by application-level coordination.


## 4.8 Error Handling Workflows

There is no error-handling code. Every error path is either generated by Node's HTTP parser, thrown by the module loader at startup, or an unhandled `'error'` event that terminates the process. That absence is the designed behaviour: F-001-RQ-003 requires a bind conflict to fail loudly rather than degrade quietly, and the fixture is meant to be probed by a harness that owns the verdict.

### 4.8.1 Error Handling Flowchart

```mermaid
flowchart TD
    E0(["Error condition arises"]) --> E1{"Which layer detects it?"}
    E1 -- "HTTP framing - runtime" --> E2["Runtime answers 400, 408 or 431<br/>Connection close, empty body"]
    E1 -- "Bind at startup - runtime" --> E3["Unhandled error event on the Server object"]
    E1 -- "Module load at startup - loader" --> E4["Throws Cannot find module"]
    E1 -- "Client abort - runtime" --> E5["Socket destroyed silently"]
    E1 -- "Handler execution - application" --> E6["No failing branch exists: constants only"]
    E2 --> E7["No log line, no notification, no retry"]
    E3 --> E8["Stack trace on stderr, exit code 1"]
    E4 --> E8
    E5 --> E9["Process unaffected, keeps serving"]
    E6 --> E10["Uniform 200 reply still produced"]
    E7 --> E11(["End: client observes the failure and decides"])
    E8 --> E12(["End: supervisor observes a non-zero exit"])
    E9 --> E13(["End: no recovery required"])
    E10 --> E14(["End: contract preserved"])
```

Read the diagram as three separate regimes. The application regime (`E6` → `E10`) has no failing branch at all: three assignments over string literals cannot throw, so a `5xx` is unreachable. The parser regime (`E2` → `E7`) answers the client directly and tells nobody else — no log, no metric, no counter. The startup regime (`E3`, `E4` → `E8`) is the only one that produces a machine-readable signal, the non-zero exit status a supervisor can act on.

### 4.8.2 Retry Mechanisms

| Retry layer | Present? | Detail |
|---|---|---|
| Application retry of a failed operation | No | The handler performs no operation that could fail |
| Bind retry or backoff | No | No `setTimeout`, `setInterval` or re-bind loop exists; a bind failure ends the process |
| Retry of request parsing | No | A malformed request is answered `400` and the connection closed |
| Supervisor-level restart | Not in the repository | Restart policy, if any, lives in the harness that launched the process (§3.6.4) |
| Client-level retry | Outside the system | Permitted and harmless: the reply is idempotent by construction, so a retried request cannot duplicate an effect |

The absence is deliberate and safe here precisely because there is nothing to retry — no write, no external call, no partial transaction. A retry loop in the code would only delay the loud failure the fixture depends on.

### 4.8.3 Fallback Processes

| Fallback candidate | Present? | Detail |
|---|---|---|
| Alternative port or host | No | `hostname` and `port` are constants; there is no second bind attempt (`server.js` lines 3–4) |
| Degraded response mode | No | One reply exists; nothing branches on health or load |
| Error page or error body | No | Parser rejections carry an empty body; the handler has no error branch |
| Secondary entry point | No | One script, one entry; `main: index.js` is absent and unused |
| Launch fallback | Yes, but not an error fallback | npm substitutes `node server.js` when no `start` script is declared — a launch-time default, not a runtime recovery path (§4.3.1 DP-02) |

A client that receives a `400`, `408` or `431` therefore has no in-system alternative: the only options are to correct the request and reuse the connection, or to open a new one.

### 4.8.4 Error Notification Flows

| Channel | Carries | Consumer | Evidence |
|---|---|---|---|
| stderr | Node stack trace for startup failures (`EADDRINUSE`, `EADDRNOTAVAIL`, `Cannot find module`) | Operator or CI log collector | Observed stack trace and exit code 1 |
| Exit status | `1` on startup failure; signal name on `SIGTERM`/`SIGINT` termination; no application exit code on signal | Supervisor or CI job | Observed `{ code: null, signal: 'SIGTERM' }` |
| stdout | Exactly one positive-path line, 41 bytes: `Server running at http://127.0.0.1:3000/` | Operator or CI log collector | `server.js` line 13 |
| HTTP response | `400`, `408` or `431` for framing failures; `200` otherwise | The requesting client only | Observed raw responses |
| Metrics, alerts, log files, health endpoints | Nothing — none exists | Nobody | No such construct in the tracked tree |

The notification gap is the operational crux: an integration harness never finds out about a parser rejection at `400`/`408`/`431` unless it is the client that caused it. Startup failures are the exception, because the exit status and stderr carry them outward.

### 4.8.5 Recovery Procedures

| Step | Action | Expected signal | Applies to |
|---|---|---|---|
| 1. Detect | Observe a non-zero exit, absent readiness line, or `404`-free connection refusal | stderr trace, no stdout line, or `ECONNREFUSED` from the probe | ES-01 to ES-03, ES-10 |
| 2. Diagnose | For `EADDRINUSE`, identify the process holding `127.0.0.1:3000`; for `Cannot find module`, check the working directory | stderr message is the discriminator | ES-01, ES-03 |
| 3. Clear | Terminate the incumbent listener or correct the checkout directory | Port becomes free, or `server.js` resolves | ES-01, ES-03 |
| 4. Relaunch | Run `npm start` or `node server.js` from the repository root | Readiness line appears once | All restart scenarios |
| 5. Verify | Probe `http://127.0.0.1:3000/` and compare status, media type and the 14-byte body including its trailing newline | `200`, `text/plain`, `Hello, World!` + newline | All scenarios |
| 6. Re-establish the flow | Client resends with complete headers, smaller headers, or valid framing as the error indicated | `200` on the retried request | ES-04 to ES-06 |
| 7. Stop | Send `SIGTERM` and wait for the process to vanish, not for a shutdown message | Process gone, port free | Every run |

Recovery has no state dimension: there is nothing to restore, replay or reconcile, so steps 1 to 5 are the whole procedure and the recovery time is bounded by one relaunch. Two operational cautions follow from the absence of a drain phase and of any notification path — a harness must reap the process rather than assume a graceful stop, and it must treat a missing readiness line as the authoritative startup-failure signal, since nothing else is emitted.


## 4.9 References

- `server.js` — the sole executable artefact; source of every application step in §4.3 (constants at lines 3–4, handler at lines 6–10, listen and readiness line at lines 12–14), and the basis for the no-state, no-error-handling and no-shutdown findings in §4.7 and §4.8.
- `package.json` — launch contract for W-1: absent `start` script (lines 6–8), `main: "index.js"` defect (line 5), placeholder `test` script (line 7), identity fields (lines 2–4, 9–10).
- `package-lock.json` — `lockfileVersion: 3` with a root-only `packages` map, establishing the zero-package provisioning step of the launch flow.
- `README.md` — repository identity `hao-backprop-test` and the `Do not touch!` constraint (line 2) that makes every flow documented here a description of commit `28e5918`.
- `.blitzyignore.txt` — empty (0 bytes), confirming that no path was excluded from the evidence base.
- `test.blitzyignore.txt` — empty (0 bytes); tooling configuration with no bearing on any workflow.
- Repository root (`""`) — flat structure of six files with no sub-folders, which is why the workflow inventory in §4.1 is closed at four flows.

No web source was used for this section. HTTP statuses, header framing, connection reuse, timeout boundaries, exit codes and signal behaviour were observed directly against a running instance of `server.js` on Node.js v22.23.5 with npm 11.21.3, and the inherited server limits quoted in §4.5.2 were read from a bare `http.createServer()` on that same runtime. Related sections: §1.2 (system overview and success criteria), §2.1 and §2.2 (features F-001 … F-003 and requirements F-001-RQ-001 … F-003-RQ-004 cross-referenced throughout), §3.3 to §3.5 (empty dependency, service and storage landscape), §3.6 (deployment and CI contract that the flows in §4.2 and §4.3 implement).


# 5. System Architecture

## 5.1 High-Level Architecture

The system is one Node.js process running `server.js`, which binds a single loopback TCP socket and answers every request it accepts with the same fourteen bytes. Everything below describes the architecture that actually exists in the checkout at commit `28e5918`; where a capability is absent, the absence is stated as a finding rather than left implicit.

### 5.1.1 System Overview

**Architecture style.** The system is a single-process, single-threaded, event-driven monolith with no internal module decomposition. `server.js` is the only executable artefact: 15 lines, 342 bytes, whose sole import is the Node built-in `http` module (`server.js` line 1). There is no router, no controller, no service layer, no data-access layer, no shared library, and no second source file. The whole application is four executable statements — create a server, set a status code, set a content type, write a body — wrapped in a listener call and a listen call. §1.2 System Overview characterises the same artefact as "a fixed response contract delivered over loopback TCP"; the architectural name for it is a **fixed-response HTTP appliance**.

**Rationale for that style.** The style is not an under-build of a larger design; it follows from the repository's declared purpose. `README.md` line 1 names the checkout `hao-backprop-test` and line 2 states `test project for backprop integration. Do not touch!`. The minimum viable artefact for that purpose is a process that starts, binds a known port, and returns a known payload. Nothing in the tracked tree contradicts the reading: the lock file resolves to a single root entry (`package-lock.json` `packages` holds only `""`), and `npm ls --all` prints `hello_world@1.0.0` followed by `└── (empty)`, so the install graph is genuinely zero packages rather than merely undocumented. A layered or modular structure would add files, dependencies and failure modes with no observable behaviour to justify them.

**Key architectural principles.** These are the properties the code exhibits consistently; the first five are observable in `server.js` alone, the sixth and seventh emerge from the runtime's defaults.

| Principle | How the code enforces it | Evidence |
|---|---|---|
| P-1 Zero external dependencies | Only `node:http` is imported; no relative import exists | `server.js` line 1; empty `packages` map in `package-lock.json` |
| P-2 Input-independent response contract | The listener never reads `req`; status, header and body are literals | `server.js` lines 6–10; identical `200`/`text/plain`/14-byte replies measured for `GET /`, `GET /anything?x=1`, `POST /a`, `PUT /`, `DELETE /x`, `HEAD /` |
| P-3 Configuration fixed at authoring time | `hostname` and `port` are module-level `const`s; no `process.env`, `argv` or config file is read | `server.js` lines 3–4 |
| P-4 Synchronous, I/O-free request path | The handler performs no await, read, write or network call, so it runs to completion inside one event-loop turn | `server.js` lines 7–9 |
| P-5 Protocol semantics delegated to the runtime | Request parsing, response framing, timeouts and error statuses come from `node:http`, not from application code | No test, comparison, loop or `try` construct appears anywhere in `server.js`; parser-level `400`, `408`, `431` replies measured with an empty application log |
| P-6 Isolated network surface | The listener binds `127.0.0.1` only | `server.js` line 3; connection to the host LAN address on port 3000 refused |
| P-7 Fail-fast, unsupervised lifecycle | No `'error'` listener, no `SIGTERM`/`SIGINT` handler, no shutdown sequence | `server.js` lines 6–14; bind conflict raises an unhandled `'error'` event and exits 1; `SIGTERM` ends the process with signal `SIGTERM` and no shutdown log |

**Patterns deliberately absent.** The architecture contains no layered or hexagonal structure, no MVC separation, no middleware pipeline, no dependency-injection container, no repository or unit-of-work pattern, no event-driven or message-oriented pattern, no CQRS or saga, and no caching or circuit-breaker layer. The supporting evidence is structural rather than stylistic: a whole-tree search for `if`, `else`, `switch`, `for`, `while`, `try`, `catch` and ternary operators hits only `README.md` prose and the `&&` inside the `package.json` test script, so `server.js` has no conditional, loop or exception construct at all. A middleware pipeline would require a framework; the history of a sibling branch once contained one (`51b2bd0` declared `express ^5.0.0`, `52641bc` served a `/good-evening` route through `app.get`), but the documented checkout has neither the dependency nor the routing.

**System boundaries.** The process boundary is the whole system boundary. Four interfaces cross it, and no others exist.

| Interface | Direction | Contract |
|---|---|---|
| HTTP over TCP on `127.0.0.1:3000` | Inbound | HTTP/1.1 request in, fixed `200`/`text/plain`/`Hello, World!\n` response out; method, path, query, headers and body are ignored |
| Process launch (`node server.js`, or `npm start` resolving to npm's default) | Inbound at start-up | Exit 0 path is "stays running"; bind failure is exit 1 with a stack trace on stderr |
| `stdout` | Outbound, once | The single readiness line `Server running at http://127.0.0.1:3000/` |
| `stderr` plus process exit status | Outbound, on failure | An uncaught `Error: listen EADDRINUSE …` and exit code 1 |

Three boundaries that a typical service would show are absent: there is no persistence boundary (no `fs`, database or cache call anywhere), no outbound network boundary (no HTTP client, DNS lookup or broker connection), and no administrative boundary (no health endpoint, metrics port, management socket or log file). The `npm` manifest forms a build-time boundary only: `package.json` carries identity, an entry-point declaration and one script hook, and the lock file exists so `npm ci` can reproduce an empty graph.

```mermaid
flowchart LR
    subgraph Actors["External actors"]
        Client["HTTP client<br/>curl, browser, integration probe"]
        Harness["Operator or CI harness<br/>process supervisor"]
        NpmCli["npm CLI<br/>install and start"]
    end

    subgraph Proc["node server.js - single OS process"]
        Entry["Module evaluation<br/>constants hostname, port"]
        Srv["http.createServer<br/>listener registered"]
        Sock[("Loopback TCP socket<br/>127.0.0.1:3000")]
        Handler["Inline request handler<br/>3 statements, req unused"]
        Out["stdout<br/>readiness line"]
    end

    Client -- "HTTP/1.1 request" --> Sock
    Sock --> Handler
    Handler -- "200 text/plain, 14 bytes" --> Sock
    Sock -- "HTTP/1.1 response" --> Client
    Harness -- "launch, SIGTERM" --> Entry
    NpmCli -- "resolves default start script" --> Entry
    Entry --> Srv --> Sock
    Srv --> Out --> Harness
    Harness -. "exit code 1 on bind failure" .-> Srv
```

### 5.1.2 Core Components

Six components account for the entire runtime and build surface. Two of them are supplied by the host rather than authored in the repository, which is why the component count is larger than the file count.

| Component Name | Primary Responsibility | Key Dependencies | Integration Points |
|---|---|---|---|
| C-1 HTTP runtime (`node:http` over `node:net`) | Parse request bytes, emit the `request` event, serialize the response, own connection and timeout policy | Node.js runtime binary; nothing from npm | Invoked in-process by `server.js` line 1; drives C-4 |
| C-2 Entry module `server.js` | Declare `hostname`/`port`, register the listener, start listening, log readiness | C-1 only | Evaluated by the Node loader; calls C-4 |
| C-3 Inline request listener | Produce the fixed status, content type and body for every accepted request | C-1 `ServerResponse` API | Reached only through C-4; calls nothing downstream |
| C-4 Loopback listener socket | Accept inbound TCP connections on `127.0.0.1:3000` | Host kernel networking; free port 3000 | Inbound edge for C-5 callers; C-1 accepts on it on behalf of C-3 |
| C-5 Host I/O channels (`stdout`, `stderr`, exit status, signals) | Carry readiness, failure diagnostics and run outcome | Host stdio, process signal disposition | Read by operators and CI harnesses; receives C-2's log line and C-1's uncaught exception |
| C-6 npm manifest and lock (`package.json`, `package-lock.json`) | Declare identity, entry point, test hook and the empty install graph | npm CLI | Read at install and launch time; no runtime involvement |

The same six components, viewed through the attributes that decide how safely each one can be operated:

| Component Name | Critical Considerations | Architectural Consequence |
|---|---|---|
| C-1 HTTP runtime | Version-dependent defaults (timeouts, header limits) are inherited, not configured; declared `engines` is absent so no version is enforced | Behaviour varies with the host runtime; the application owns no protocol policy |
| C-2 Entry module | Loads configuration from source constants and has no export, so it cannot be reused as a library | The artefact is launchable but not embeddable |
| C-3 Inline request listener | One code path for every input, no branch, no error handling, no logging | Zero routing surface, therefore zero routing defects and zero extensibility |
| C-4 Loopback listener | Port 3000 is fixed and must be free; conflict terminates the process | One instance per host; horizontal scaling is impossible without editing source |
| C-5 Host I/O channels | Readiness exists; liveness, request counts and errors do not | Supervision must be external and output-based |
| C-6 npm manifest and lock | `main` points at `index.js`, which does not exist, and `scripts.test` fails by design | `require('./')` fails; `npm test` can never pass; launch must name `server.js` explicitly or rely on npm's default |

`README.md` is a seventh tracked artefact but carries no architectural role: it records the fixture's purpose and the `Do not touch!` constraint. `.blitzyignore.txt` and `test.blitzyignore.txt` are zero-byte tooling configuration and exclude nothing.

### 5.1.3 Data Flow Description

**Flow 1 — start-up.** The Node loader evaluates `server.js` top to bottom: it resolves the built-in `http` module (line 1), assigns the two constants (lines 3–4), calls `http.createServer` with an inline arrow function, which registers the handler and returns a `Server` object bound to the module-level constant (lines 6–10), then calls `server.listen(port, hostname, callback)` (line 12). Only that last call can fail. On success the bind completes before the callback runs, so the emitted line `Server running at http://127.0.0.1:3000/` (line 13) is a genuine readiness signal rather than an optimistic one — a distinction the harness depends on (§4.2). Nothing else happens at start-up: no dependency is loaded, no file is read, no environment variable is consulted.

**Flow 2 — inbound request.** A client connects to `127.0.0.1:3000`; the kernel completes the handshake and hands the socket to the listener; `node:http` (C-1) parses the request head and emits `request` with `IncomingMessage` and `ServerResponse` objects; the inline listener (C-3) executes three statements in order — `res.statusCode = 200`, `res.setHeader('Content-Type', 'text/plain')`, `res.end('Hello, World!\n')`. The runtime then adds `Date`, decides connection persistence, computes framing, serializes the head and writes the body to the socket. Because the handler reads neither `req` nor the body, a request declaring `Content-Length: 100` with no body still receives its reply immediately, and no request payload is ever buffered by application code.

**Flow 3 — connection reuse and framing.** The runtime, not the code, decides each response's shape. Measured on Node v22.23.5: an HTTP/1.1 `GET` receives `Content-Length: 14` with `Connection: keep-alive` and `Keep-Alive: timeout=5`; a second request on the same socket is served and the socket is then closed; an `HTTP/1.0` request receives `HTTP/1.1 200 OK` with `Content-Type`, the body, no `Content-Length`, and `Connection: close`; a `HEAD` receives the status and `Content-Type` with no body and no `Content-Length`. Idle keep-alive sockets closed after roughly 6.0 s, and a request whose header block never terminated received `408 Request Timeout` at 60.1 s, matching the inherited `keepAliveTimeout` of 5000 ms and `headersTimeout` of 60000 ms. These are the only timing boundaries in the system, and `server.js` sets none of them.

**Flow 4 — parser-level rejection.** Malformed input never reaches application code. An invalid request line (`GARBAGE`) produced `HTTP/1.1 400 Bad Request` with `Connection: close`; an HTTP/2 prior-knowledge preface (`PRI * HTTP/2.0`) produced the same `400`; a header block padded past the 16384-byte `maxHeaderSize` produced `431 Request Header Fields Too Large`. In all three cases the response came from C-1, the handler was never invoked, and `stdout` gained no line — the only evidence was the wire reply.

**Flow 5 — failure.** A second process attempting the same bind emits `'error'` on the server; no listener is registered for it, so Node treats it as an uncaught exception, writes the stack trace to `stderr` and exits 1 before any readiness line. Abortive client disconnects are handled silently by the runtime: 32 forced disconnects, including resets mid-headers, left the process alive and serving with empty `stderr`.

**Data transformation points.** Five transformations exist, and the application authors only the last two.

| Stage | Input to Output | Performed by |
|---|---|---|
| T-1 Parse | Raw TCP bytes to `IncomingMessage` (method, URL, headers, stream) | C-1, before the handler runs |
| T-2 Discard | The parsed request object to nothing — no field is read | C-3, implicitly (`req` unused) |
| T-3 Encode | The constant string `Hello, World!\n` to 14 UTF-8 bytes | `res.end` in C-3 |
| T-4 Frame | Status, header set and body to HTTP/1.1 wire format, plus `Date`, persistence decision and `Content-Length`/`Connection` | C-1 |
| T-5 Log | Template literal to the single readiness line on `stdout` | C-2, line 13 |

**Key data stores and caches.** None. There is no database, no file store, no log file, no in-memory cache, no session store and no shared state between requests; a whole-tree search for `fs.`, `readFile`, `writeFile`, `sql`, `mongo`, `redis`, `memcach`, `cache`, `etag`, `last-modified`, `session` and `transaction` returns nothing. The only state in the running system is the module-level constants, which never change, and per-socket connection state owned by the runtime. Every request is therefore processed against identical, immutable inputs, which is what makes the response byte-identical across all callers.

**Integration patterns and protocols.** Exactly one: synchronous HTTP/1.1 request–response over TCP/IPv4 on the loopback interface, with connection persistence negotiated per request by the runtime. There is no TLS (`node:https` and `node:tls` are never imported), no HTTP/2 (the prior-knowledge preface is rejected with `400`), no WebSocket upgrade, no gRPC, no message queue, no scheduler and no batch path.

### 5.1.4 External Integration Points

The system has **one** external integration: the HTTP probe that drives it. Every row below is either an external actor reaching the process or a channel the process exposes; no row represents an outbound call, because none exists.

| System Name | Integration Type & Data Exchange Pattern | Protocol / Format | SLA Requirements |
|---|---|---|---|
| HTTP client or integration probe (`curl`, CI harness, host browser) | Inbound synchronous request–response; one request elicits one fixed reply regardless of method, path, headers or body; the client owns all assertion logic | HTTP/1.1 over TCP on `127.0.0.1:3000`; `text/plain` body of 14 bytes; no charset parameter, no `Server` header | None defined. Observed contract: reachable once the readiness line is printed, reply within one event-loop turn, six concurrent probes each returned `200` |
| Operator or CI harness (process supervisor) | Lifecycle and outcome exchange; launch, wait for readiness text, then terminate by `SIGTERM` | POSIX process spawn and signals; `stdout`/`stderr` text; numeric exit status | None defined. Readiness line is the only positive signal; bind failure must be detected as exit code 1 |
| npm CLI | Build-time and launch-time tooling; reads the manifest and lock, resolves a zero-package install graph, substitutes the default `node server.js` for the absent `start` script | `package.json` JSON; `package-lock.json` lockfileVersion 3; npm CLI defaults | None defined. `npm ci` completes in hundreds of milliseconds with zero packages fetched; `npm test` exits 1 by design and is not a usable gate |
| Host OS kernel | Resource provider: TCP/IPv4 loopback bind, socket accept, stdio pipes, signal delivery | Kernel socket and process interfaces | Implicit only: port 3000 must be free on `127.0.0.1`; a conflict ends the run with exit code 1 |

**Outbound integrations: none.** The process opens no client connection of any kind. The whole-tree import inventory is one line — `const http = require('http');` (`server.js` line 1) — and `node:https`, `node:tls`, `node:dns`, `node:net` as a client, and every third-party HTTP library are absent, as are database drivers, message brokers, cloud SDKs and identity providers. A probe hosted anywhere other than the process's own machine has no path in at all: a connect attempt to the host's LAN address on port 3000 was refused, because `hostname` is the literal `127.0.0.1` on `server.js` line 3.


## 5.2 Component Details

The repository's component detail is exhausted by three authored artifacts and three host-provided ones (§5.1.2). Each authored component is described below in terms of purpose, technology, interface, persistence and scaling; the host channels appear where they carry a contract the operator depends on.

### 5.2.1 Server Process and HTTP Listener (C-1, C-2, C-4)

**Purpose and responsibilities.** This component owns the process and its single listening socket. It evaluates the module, records the two constants, registers the request callback, performs the one bind operation that can fail, and emits the readiness line. Its responsibilities end there: it does not accept connections itself (the runtime does), does not inspect requests, and does not react to shutdown requests.

**Technologies and frameworks.** Plain Node.js with the built-in `node:http` module over `node:net` — no framework, no transpiler, no bundler, no task runner. The module format is CommonJS (`require`, `server.js` line 1), and the language surface used is minimal: `const` declarations (lines 3, 4, 6), two arrow functions (the request listener at line 6 and the listen callback at line 12), one template literal (line 13), and one method call chain (`res.setHeader`/`res.end`). `node --check server.js` passes. Because the manifest declares no `engines` range, the effective runtime contract is whatever Node the host supplies; the observed environment is Node v22.23.5 with npm 11.21.3, and every behaviour recorded in this section was measured there.

**Key interfaces.** Only three call sites constitute the component's interface; everything else it exposes is inherited from `node:http` and never used.

| Interface | Form in the code | Behaviour |
|---|---|---|
| Module evaluation | top-level statements, `server.js` lines 1–14 | Side-effecting; the module exports nothing, so it cannot be imported as a library (`require('./')` fails anyway, for a different reason — see §5.2.3) |
| Server construction | `http.createServer((req, res) => {…})` | Registers the request callback; returns a `http.Server` stored in a module-level constant, never referenced again except by `listen` |
| Bind and report | `server.listen(port, hostname, callback)` | Binds IPv4 loopback port 3000; the callback fires only after the bind succeeds, so its log line is a real readiness signal |

The inherited event surface (`'error'`, `'close'`, `'listening'`, and the underlying `'connection'`) is available but unused — `server.on` appears nowhere and no `try`/`catch` exists in the file. Two consequences follow: a bind conflict reaches the process as an unhandled exception, and shutdown is whatever the operating system's default signal disposition does.

**Runtime limits inherited rather than configured.** Because `server.js` sets none of these, the values below are the `http.Server` defaults of the observed runtime and are the only guardrails on the listening side.

| Limit | Observed value | Effect on the system |
|---|---|---|
| `keepAliveTimeout` | 5000 ms | Emitted as `Keep-Alive: timeout=5`; measured idle socket close at about 6.0 s |
| `headersTimeout` | 60000 ms | A request whose header block never terminates receives `408 Request Timeout` and the socket closes at 60.1 s |
| `requestTimeout` | 300000 ms | Ceiling for receiving a complete request, far beyond any need of a handler that reads no body |
| `server.timeout` | 0 | No inactivity timeout of the application's own |
| `http.maxHeaderSize` | 16384 bytes | Oversized headers receive `431 Request Header Fields Too Large` |
| `maxConnections` / `maxRequestsPerSocket` | `null` / 0 (unlimited) | No application-level concurrency or per-socket request cap |

**Data persistence requirements.** None. The component reads no file, opens no store and writes only to `stdout` (one line, once). It has no durable state, so a restart loses nothing that a restart could preserve.

**Scaling considerations.** The process is single-instance and single-threaded by construction: `cluster`, `worker_threads` and `child_process` are never imported, and `hostname`/`port` are literals, so a second instance on the same host cannot bind and exits 1. Vertical concurrency comes only from the event loop, which is adequate because the handler does no I/O — six concurrent probes were each served `200`. Horizontal scale-out is blocked by two hard facts rather than by policy: the fixed port prevents two instances per host, and the loopback binding means no external load balancer, ingress controller or sidecar can reach the process from another machine. Enabling either requires changing `server.js` lines 3–4, which `README.md` line 2 forbids.

### 5.2.2 Request Handler and Response Contract (C-3)

**Purpose and responsibilities.** The inline arrow function at `server.js` lines 6–10 is the entire application behaviour. It receives `(req, res)` and ignores `req` completely — no method, URL, header, query or body field is read, as confirmed by a whole-tree search for `req.url`, `req.method`, `req.headers`, `req.on`, `req.pipe`, `JSON.parse` and `URLSearchParams`, which returns nothing. Its only job is to stamp three values onto the response object and end it.

**Technologies and frameworks.** The `http.ServerResponse` API alone: the `statusCode` property, `setHeader`, and `end`. No template engine, no serializer, no content negotiation, no compression, no cookie or session helper.

**Key interfaces and the response contract.** The response is the system's external API, and it is fully specified by the following table; every row is either an explicit assignment in the handler or a value the runtime derives from it.

| Response element | Value | Origin |
|---|---|---|
| Status line | `HTTP/1.1 200 OK` with reason phrase supplied by the runtime | `res.statusCode = 200` (line 7) |
| `Content-Type` | `text/plain`, no charset parameter | `res.setHeader('Content-Type', 'text/plain')` (line 8) |
| Body | `Hello, World!` followed by `\n` — 14 UTF-8 bytes | `res.end('Hello, World!\n')` (line 9) |
| Framing and metadata | `Date`, `Connection: keep-alive` with `Keep-Alive: timeout=5` and `Content-Length: 14` on HTTP/1.1 requests that receive a body; `Connection: close` and no `Content-Length` for HTTP/1.0, and no `Content-Length` for `HEAD` | Generated by `node:http`; the code sets no framing header |
| Absent headers | No `Server`, no `Set-Cookie`, no cache validators, no CORS or security headers, no charset declaration | Nothing in the handler emits them |

Because the handler is branch-free, the contract is invariant across input. Measured on one running instance: `GET /`, `GET /anything?x=1`, `POST /a` with a body, `PUT /`, `DELETE /x` and `HEAD /` each received status `200`; the `POST` reply was byte-identical to the `GET` reply, and a `POST` declaring `Content-Length: 100` whose body was never sent still received the complete 14-byte response immediately.

**Data persistence requirements.** None. The handler holds no state between invocations, writes nothing, and caches nothing — it cannot, since no store is imported.

**Scaling considerations.** The handler performs no I/O, no allocation of consequence and no computation that depends on input, so its cost is constant per request and it completes within a single event-loop turn. Its scalability limits therefore belong entirely to C-1 (socket and connection handling) rather than to this component. The counterpart of that simplicity is zero extensibility: adding a second route requires either introducing a conditional into the handler or adopting a router, and the sibling history that did the latter (`52641bc`, an Express application serving `/` and `/good-evening`) is not part of this checkout.

### 5.2.3 Package Manifest and Runtime Bindings (C-6)

**Purpose and responsibilities.** `package.json` and `package-lock.json` are non-runtime artifacts: they declare the package's identity, its declared entry point, its test hook and its — empty — resolved dependency graph, and they are read by npm at install and launch time only. No tracked file reads them at runtime.

| Manifest field | Value | Architectural effect |
|---|---|---|
| `name`, `version` | `hello_world`, `1.0.0` | Package identity used in npm banners (`> hello_world@1.0.0 start`) and by the lock file |
| `description`, `author`, `license` | `Hello world in Node.js`, `hxu`, `MIT` | Metadata only; `license` is mirrored in `package-lock.json` |
| `main` | `index.js` | Incorrect: no such file exists, so `require('./')` fails with `MODULE_NOT_FOUND`; the real entry point must be named explicitly as `server.js` |
| `scripts.test` | `echo "Error: no test specified" && exit 1` | Fails unconditionally by design; there is no test harness, so `npm test` cannot serve as a quality gate |
| `scripts.start`, `build`, `lint` | absent | `npm start` still launches the service because npm substitutes its built-in default `node server.js`; there is no build step and no artifact to produce |
| `dependencies`, `devDependencies`, `peerDependencies`, `optionalDependencies`, `engines`, `private` | absent | Zero supply chain; no Node version is enforced or documented in the manifest |

| Lock-file property | Value | Architectural effect |
|---|---|---|
| `lockfileVersion` | 3 | Format written by npm 9 and later; readable by npm 7 and later |
| `packages` map | single entry, the root under key `""` | Reproducible install of nothing: no `resolved` or `integrity` URL appears in the file |
| Verification | `npm ci` reports the tree up to date, audited 1 package, 0 vulnerabilities; `npm ls --all` prints `└── (empty)` | No registry fetch, no `node_modules` content, no transitive surface to review |

**Interfaces and configuration resolution.** The component exposes no API; it is a static declaration consumed by npm. Every configuration mechanism a service usually offers is absent, which matters more here than the field list itself: there is no `process.env` read, no `process.argv` parsing, no `.env` file, no JSON or INI config file, and no CLI flag — a whole-tree search finds no instance of any of them. The two runtime values that would otherwise be configurable are source constants at `server.js` lines 3–4, so changing host or port requires editing code.

**Data persistence requirements.** None. **Scaling considerations.** Not applicable: the manifest neither limits nor supports replication, and its only scaling-relevant fact is that a zero-dependency graph makes provisioning deterministic and instantaneous.

### 5.2.4 Component Interaction Diagram

The diagram wires the six components of §5.1.2 together. Its purpose is to show that only two code statements carry runtime topology — the `require` at line 1 and the `listen` at line 12 — and that every inbound path funnels through exactly one callback.

```mermaid
flowchart TB
    subgraph Process["OS process: node server.js"]
        C2["C-2 Entry module server.js"]
        C1["C-1 HTTP runtime node:http over node:net"]
        C3["C-3 Inline request listener"]
        C4[("C-4 Loopback socket 127.0.0.1:3000")]
        C5["C-5 stdout, stderr, exit status"]
    end

    C6["C-6 package.json and package-lock.json"]
    NpmCli["npm CLI"]
    Harness["Operator or CI harness"]
    Client["HTTP client"]
    Kernel["Host kernel network stack"]

    C6 -- "manifest and empty lock graph" --> NpmCli
    NpmCli -- "evaluates the entry script" --> C2
    C2 -- "require http, line 1" --> C1
    C2 -- "http.createServer handler, lines 6-10" --> C1
    C1 -- "registers callback" --> C3
    C2 -- "server.listen 3000 on 127.0.0.1, line 12" --> C4
    C4 -- "bind and accept" --> Kernel
    Client -- "TCP connect" --> Kernel
    Kernel -- "accepted connection" --> C4
    C4 -- "request event" --> C1
    C1 -- "IncomingMessage and ServerResponse" --> C3
    C3 -- "statusCode, setHeader, end" --> C1
    C1 -- "serialized HTTP/1.1 response" --> C4
    C2 -- "console.log readiness, line 13" --> C5
    C1 -- "uncaught error event on bind failure" --> C5
    C5 -- "readiness line, exit code" --> Harness
```

Two features of the topology are worth naming. First, C-3 has no outbound edge: it cannot call a database, a cache or a peer service even in principle, because the process imports nothing that would let it. Second, C-5 is the only observability path, and it is written to by two producers — the readiness line from C-2 and the uncaught `'error'` event from C-1 — with nothing in between that could classify, buffer or enrich either.

### 5.2.5 Server Lifecycle State Transition Diagram

The process has one successful path and one failure path, and the model below contains no draining, warming or degraded state because the code implements none.

```mermaid
stateDiagram-v2
    [*] --> NotRunning
    NotRunning --> Loaded: node server.js, or npm start default
    Loaded --> Binding: createServer then listen 3000 on 127.0.0.1
    Binding --> BindFailed: EADDRINUSE with no error listener
    BindFailed --> [*]: stack trace on stderr, exit code 1
    Binding --> Ready: bind succeeds, listen callback runs
    Ready --> Ready: request accepted, 200 text/plain 14 bytes
    Ready --> Ready: malformed input, 400 or 408 or 431 from the runtime
    Ready --> Stopped: SIGTERM or SIGINT under default disposition
    Stopped --> [*]: port released by process exit
```

The transitions that are absent define the operational profile. There is no `Ready → Draining` edge: no `SIGTERM` handler exists, so termination is immediate and in-flight sockets are closed by process exit. There is no `Ready → BindFailed` or recovery edge: once listening, the process has no failure mode the code reacts to, and 32 abortive client disconnects (including resets mid-headers) left it alive, serving, with empty `stderr`. There is no restart edge: nothing in the repository supervises the process, so recovery from either terminal state is an external harness concern (§4.3.4, §4.8).

### 5.2.6 Request Handling Sequence Diagram

The sequence below covers the complete journey of one integration run: launch, readiness, one probe, assertion and teardown, with the bind-failure branch alongside it.

```mermaid
sequenceDiagram
    autonumber
    participant H as Operator or CI harness
    participant N as npm CLI
    participant P as node process running server.js
    participant R as node:http runtime
    participant S as Loopback socket 127.0.0.1:3000
    participant C as HTTP client

    H->>N: npm start, or node server.js directly
    N->>P: default start script node server.js
    P->>R: require http
    P->>R: http.createServer with inline handler
    P->>S: server.listen 3000 on 127.0.0.1
    S-->>P: listening, callback fires
    alt bind fails with EADDRINUSE
        R-->>P: error event with no registered listener
        P-->>H: stack trace on stderr, exit code 1
    else bind succeeds
        P-->>H: stdout readiness line
        H->>C: start probe
        C->>S: TCP connect and HTTP/1.1 request
        S->>R: raw request bytes
        R->>R: parse request head
        Note over R: malformed input answered 400 or 431 without invoking the handler
        R->>P: request event with req and res
        P->>R: statusCode 200, setHeader text/plain, end body
        R-->>S: 200 OK, Content-Length 14, 14-byte body
        S-->>C: Hello, World!
        C-->>H: assert status, content type and body
        H->>P: SIGTERM
        P-->>H: process ends with signal SIGTERM, no shutdown log
    end
```

Read the diagram for the two places where responsibility for the outcome changes hands. Protocol correctness is decided inside R before P is ever invoked, so an invalid request is answered correctly by the runtime while the application remains unaware of it. Assertion correctness is decided entirely by H after C receives the bytes: the process reports nothing about the requests it served, so the only record of a run is the harness's own verdict.


## 5.3 Technical Decisions

Each decision below is recorded as it exists in the code, with the alternatives that were available and the cost accepted. Because the repository carries no design document, the rationale is reconstructed from the artifact and its history; where the code is silent, the tradeoff is stated as a consequence rather than as a stated intent.

### 5.3.1 Architecture Style: Single-Process Fixed-Response Appliance

**Decision.** Implement the whole service as one Node.js process executing one file, with no internal layers, no service boundaries and no build step.

| Option | Fit for this repository | Outcome |
|---|---|---|
| Single-file `node:http` appliance | Exactly matches the probe contract: one listener, one payload, no shared state | **Adopted** — `server.js` lines 1–14 |
| Framework application with route handlers | Adds a dependency and a routing layer for a contract that has one route | **Rejected in the checkout**; a sibling branch once took this path (`52641bc` served `/` and `/good-evening` via Express) |
| Layered modular design (controller, service, repository) | Each layer would be a pass-through because no layer has behaviour of its own | Rejected — no second file exists in the tracked tree |
| Serverless function or container entry point | Requires a deployment platform, handler signature and packaging that the repository does not contain | Rejected — no Dockerfile, workflow, manifest target or IaC file exists |

**Tradeoffs accepted.** The gain is total behavioural transparency: 14 lines of logic, no control flow, no hidden framework semantics, nothing to configure. The costs are equally definite — zero extensibility without restructuring, no reusable library surface (nothing is exported, and the manifest's `main` is wrong anyway), no place to put cross-cutting logic such as validation, auth or logging, and no unit-test seam because the handler is anonymous and captured inside `http.createServer`. For a fixture whose value is that it cannot behave surprisingly, those costs are the point.

### 5.3.2 Runtime and Dependency Decisions

**Decision.** Use Node's built-in `http` module and declare no dependencies of any kind; pin no runtime version.

| Option | Fit for this repository | Outcome |
|---|---|---|
| `node:http` (standard library) | Provides the listener, parser, serializer and timeout policy needed by a fixed-response service | **Adopted** — the only import, `server.js` line 1 |
| Express 5 | Convenient routing and middleware, none of which a single fixed response requires | Rejected; `express ^5.0.0` exists only in a sibling branch's manifest, and the lock file here has no dependency entries at all |
| Any other framework or helper library | Adds supply-chain surface and a version-coupling risk with no functional gain | Absent — a whole-tree search finds no `dependencies` key in `package.json` |
| Pin a runtime via `engines` | Would document and enforce the minimum Node version | Rejected — `engines` is absent, so no version is declared or enforced |

**Tradeoffs accepted.** The empty graph makes provisioning deterministic and instantaneous: `npm ci` audits one package, fetches nothing, and resolves no transitive license or CVE review. The costs are three: every framework service must be re-implemented if ever needed; runtime behaviour is inherited rather than owned, so the timeouts and limits in §5.2.1 move with whatever Node version the host supplies (the values recorded here are Node v22.23.5 defaults); and the missing `engines` field means nothing warns an operator running an incompatible or end-of-life runtime.

### 5.3.3 Communication Pattern and Network Binding

**Decision.** Serve stateless HTTP/1.1 request–response over TCP on the loopback interface at a fixed port, with connection persistence left to the runtime default.

| Option | Fit for this repository | Outcome |
|---|---|---|
| HTTP/1.1 over TCP | Universal client support (`curl`, browsers, CI probes); parsed and framed by `node:http` | **Adopted** — measured across `GET`, `HEAD`, `POST`, `PUT`, `DELETE` |
| HTTP/2 | Prefaced with `PRI * HTTP/2.0`, the server answers `400 Bad Request`; no `node:http2` import exists | Rejected |
| TLS termination | No certificate, key or ACME material exists, and the socket never leaves the host | Rejected — plaintext loopback only |
| Raw TCP, WebSocket, gRPC or a message queue | No probe would interoperate with raw bytes, and no upgrade, stream or broker code exists | Absent |
| Bind `127.0.0.1` | Restricts the listener to same-host callers | **Adopted** — `server.js` line 3 |
| Bind `0.0.0.0` or a routable interface | Would expose the service to the network and allow an external probe or load balancer | Rejected — a connect to the host's LAN address on port 3000 was refused |
| Fixed port `3000` | Gives the harness a stable target with no discovery step | **Adopted** — `server.js` line 4 |
| Configurable host and port (`env`, `argv`, config file) | Would permit relocation and multiple instances per host | Rejected — none of these mechanisms appears anywhere in the tree |

**Tradeoffs accepted.** A fixed loopback endpoint is the smallest possible attack and configuration surface, and it makes the readiness line self-describing (`http://127.0.0.1:3000/`). The costs are operational: exactly one instance per host, no option to relocate when 3000 is taken (a conflict ends the run with exit code 1 rather than falling back), and no path in for any probe hosted elsewhere — including a sidecar or an ingress controller.

### 5.3.4 Data Storage and Caching Decisions

**Decision.** Introduce no data store, no file persistence and no cache tier.

| Option | Fit for this repository | Outcome |
|---|---|---|
| Relational or document database | No data to store; the response is a constant computed from a string literal | Absent — no driver import, no connection string, no schema |
| File-backed state or log file | Diagnostics already flow to `stdout`; a file would add a permission and rotation concern | Absent — no `fs` usage anywhere |
| In-process cache or session store | Nothing varies between requests, so a cache could only return the same constant it already has | Absent |
| HTTP caching contract (`Cache-Control`, `ETag`, `Last-Modified`) | Would let clients and intermediaries cache a constant reply | Absent — the response carries no validator or freshness directive, so no explicit cacheability contract is declared |

**Tradeoffs accepted.** With no store, there is no persistence failure mode, no migration, no backup, no connection pool and no consistency question — a restart is always safe. The cost is that the process cannot answer any question that depends on history, and that the absence of cache headers leaves caching behaviour to client heuristics rather than to the service's intent.

### 5.3.5 Security Mechanism Selection

The security posture here is produced almost entirely by exposure rather than by controls: the service authenticates nobody, encrypts nothing, validates no input, and limits no caller, yet it presents a very small attack surface because it consumes no input and reaches no network.

| Control area | Implemented state | Consequence and residual risk |
|---|---|---|
| Network exposure | Loopback bind on `127.0.0.1:3000` (`server.js` line 3) | Strongest control in the system: any process on the host can reach it, no process on another host can. Risk appears only if source were changed to a routable interface |
| Authentication | None — no credentials are issued, checked or referenced | Acceptable because there is nothing protected and no caller identity matters; the service is openly callable by any local process |
| Authorization | None — every caller receives the same reply | No privilege model to bypass, and no tenant or role concept to enforce |
| Transport encryption | None; plaintext HTTP | Adequate while the socket stays on loopback; would require TLS before any non-loopback bind |
| Input handling | No input is read, so no parsing, deserialization, query construction or `eval` exists | Eliminates the injection class outright; the only input constraints are the runtime's own (16384-byte header limit, `400`/`408`/`431` rejections) |
| Secrets and credentials | Zero secrets in the tree; no `process.env`, `.env` or credential file read | No secret-rotation or leakage surface at all |
| Supply chain | Zero npm packages; lock file resolves only the root entry | No third-party CVE exposure through dependencies |
| Abuse resistance | No rate limit, no `maxConnections` cap, no request-size policy of the application's own | A local caller can open many connections; the exposure control limits who can, not how much |
| Response hardening | No `Server`, CORS, CSP, HSTS or `X-Content-Type-Options` headers | No browser-facing hardening, which is consistent with a non-browser probe target but would be a gap for any UI consumer |

### 5.3.6 Decision Tree and Architecture Decision Records

The tree records the decisions in the order they were necessarily taken: the shape of the contract first, then the dependency and exposure choices, then state, then lifecycle. Each "no" branch terminates in the architecture that exists.

```mermaid
flowchart TD
    A{"Contract fixed and known in advance, driven by an integration probe?"} -->|"Yes"| B{"Any response must depend on method, path, headers or body?"}
    A -->|"No"| A1["Routing and state are required<br/>introduce a framework and routes"]
    B -->|"No"| C{"Anything needed outside the Node standard library?"}
    B -->|"Yes"| B1["Method and path dispatch<br/>Express app.get handlers, populated lock graph"]
    C -->|"No"| D{"Must another host reach the service?"}
    C -->|"Yes"| C1["Declare dependencies and commit a real lock graph<br/>supply-chain review follows"]
    D -->|"No, same-host probe only"| E["Bind 127.0.0.1 on a fixed port<br/>node:http, one file, zero dependencies"]
    D -->|"Yes"| D1["Bind a routable interface, add TLS or a proxy<br/>and a host and port configuration surface"]
    E --> F{"Any state, history or cache to keep?"}
    F -->|"No"| G["No data layer, no persistence, no cache tier"]
    F -->|"Yes"| F1["Introduce a store, connection lifecycle and migrations"]
    G --> H{"Should the process own its own lifecycle?"}
    H -->|"No, the harness supervises it"| I["No signal handling, no internal recovery<br/>fail fast at startup, external teardown"]
    H -->|"Yes"| H1["Signal handlers, graceful drain, readiness and liveness endpoints"]
```

The resulting records, all with status **Accepted (as built)**:

| ADR | Decision | Rationale | Consequences |
|---|---|---|---|
| ADR-001 | Single-file, single-process appliance with no module decomposition | The contract is one fixed reply; layering would add pass-through code and files | No extensibility or library reuse; one deployment unit per host |
| ADR-002 | Standard library only; zero npm dependencies; no `engines` pin | Removes supply-chain review, install time and version coupling | Framework services must be hand-built; runtime defaults drift with the host Node version |
| ADR-003 | Bind `127.0.0.1` port `3000`, both as source constants | Smallest exposure and a stable probe target with no discovery | One instance per host; unreachable off-host; port conflict terminates the process |
| ADR-004 | Fixed response contract; `req` never inspected | Guarantees byte-identical replies and removes every input-driven defect class | No routing, content negotiation or per-request behaviour can be added without restructuring |
| ADR-005 | No persistence, no cache, no HTTP cache headers | Nothing varies between requests, so no state is needed | Cannot serve anything history-dependent; cacheability left to client heuristics |
| ADR-006 | Delegate protocol policy to runtime defaults (`keepAliveTimeout`, `headersTimeout`, `requestTimeout`, `maxHeaderSize`) | No configuration surface to maintain, and the runtime's defaults are sound for local probes | Limits are implicit and version-dependent; the service owns no timeout policy of its own |
| ADR-007 | Lifecycle delegated to the harness: no `'error'` listener, no signal handlers, fail fast on bind | The harness already owns launch and teardown, so in-process recovery would duplicate it | Bind conflict surfaces as an uncaught exception with exit code 1; `SIGTERM` gives no drain |
| ADR-008 | Minimal manifest: placeholder `test`, no `start` script, `main` left at `index.js` | The manifest exists to identify the package and record an empty install graph | `npm test` always fails and cannot gate anything; `require('./')` fails; launch must name `server.js` or rely on npm's default |

ADR-006 and ADR-007 deserve the explicit note that they are recorded as *as-built* rather than as *validated* choices: they describe the absence of code where a production service would have some. A hardened successor to this fixture would keep ADR-001 through ADR-005 unchanged and revisit these two first, because they are the only decisions whose cost appears as an operational surprise — a silent 60-second stall on a truncated request, or a port conflict that terminates an otherwise healthy run.


## 5.4 Cross-Cutting Concerns

The cross-cutting concerns of a system this small are mostly defined by what it omits. Each sub-section below states the implementation as it exists, then the operational consequence of that implementation.

### 5.4.1 Monitoring and Observability

The process exposes no metrics endpoint, no health or readiness endpoint, no status page, no APM instrumentation and no OpenTelemetry SDK — no such import exists in the tree, and there is no HTTP route other than the fixed reply. Observability is limited to three signals, all of them outside the HTTP surface.

| Signal | Where it appears | What it establishes | Limitation |
|---|---|---|---|
| Readiness line | `stdout`, once, from the listen callback (`server.js` lines 12–13) | The bind succeeded and the socket was listening before the line was written | Emitted once; says nothing about later health |
| Exit status | Process termination code | `1` on bind failure; signal termination on `SIGTERM`/`SIGINT`; a live process otherwise | No code path reports a failure after start-up |
| `stderr` text | Uncaught exception stack from the runtime | The cause of a start-up failure (`EADDRINUSE` plus address and port) | Silent during normal operation, including on client-side protocol errors |

The consequence is that **liveness is observable only by probing**. Nothing inside the process reports that it is still serving: there is no counter of served requests, no error counter, no timing histogram and no periodic heartbeat. Any monitoring of this service must therefore be an external probe that repeats the same kind of request the harness makes and asserts the same response (§4.2). Two gaps are worth recording plainly because they are the ones an operator will hit first: a half-open or wedged listener cannot be detected from the process's own output, and a restart is invisible in the logs except as a new readiness line with no timestamp to distinguish it from the previous one.

### 5.4.2 Logging and Tracing

**Logging.** The entire logging implementation is one statement: `console.log(\`Server running at http://${hostname}:${port}/\`)` (`server.js` line 13). It is unstructured plain text written to the process's `stdout` stream, with no timestamp, no level, no component field, no request identifier and no correlation value. There is no logging library, no logger configuration, no log destination other than the inherited stream, and no log file. Per-request logging is absent by design: the handler writes nothing, so a run of a thousand requests produces exactly the same single line as a run of zero. Fatal diagnostics come from the runtime rather than the application — an uncaught `'error'` from the bind produces Node's own multi-line stack on `stderr`, which is the only error text the system ever emits.

| Logging concern | Implementation | Effect |
|---|---|---|
| Levels (debug/info/warn/error) | None | All output is a single informational line, plus runtime-generated stack traces |
| Structure (JSON, key-value) | None — a template literal | Consumers must parse a fixed English sentence or match a substring |
| Timestamps | None in the application line; only the client-visible `Date` header | Log correlation with external events relies on the reader's own clock |
| Request context (id, path, status) | None | Individual requests are untraceable; `stdout` is identical for any traffic pattern |
| Destination and rotation | Inherited `stdout`/`stderr` pipes; no file, no rotation | Retention is entirely the supervisor's concern |

**Tracing.** There is none. No tracing SDK is imported, no span is created, and — because the handler never reads `req.headers` — an inbound `traceparent` or any other correlation header is discarded unread. A distributed trace cannot be started, propagated or joined at this service. The only latency evidence available to a caller is its own client-side measurement of the request–response exchange.

### 5.4.3 Error Handling Patterns

Three patterns coexist, and none of them is implemented in application code.

**Pattern 1 — fail fast by omission at start-up.** No `'error'` listener is registered on the server, so a bind failure becomes an uncaught exception: Node prints the stack to `stderr` and exits with code 1 before any readiness line is emitted. This is loud and immediate, but it is the runtime's behaviour rather than a designed error path — there is no retry, no fallback port, no degraded mode and no structured diagnostic.

**Pattern 2 — delegate protocol errors to the runtime.** Malformed or out-of-policy requests never reach the handler. Measured outcomes: an invalid request line and an HTTP/2 prior-knowledge preface each received `400 Bad Request` with `Connection: close`; headers padded beyond 16384 bytes received `431 Request Header Fields Too Large`; a header block that never terminated received `408 Request Timeout` at 60.1 s. In every case the application was unaware and logged nothing.

**Pattern 3 — absorb transport failures silently.** Client disconnects, including resets mid-headers, are handled inside `node:http`. Thirty-two forced abortive disconnects left the process alive and serving, `stderr` empty and `stdout` limited to the start-up line.

There is no fourth pattern: the repository contains no `try`, `catch`, `finally`, `process.on`, `uncaughtException` or `unhandledRejection` handler anywhere. If a future edit introduced a throw inside the listener, the process would terminate as an uncaught exception, because nothing would catch it.

```mermaid
flowchart TD
    Start(["Request bytes arrive on 127.0.0.1:3000"]) --> Parse{"node:http parses the request head"}
    Parse -- "malformed request line or HTTP/2 preface" --> R400["400 Bad Request plus Connection close<br/>handler never invoked"]
    Parse -- "header block above 16384 bytes" --> R431["431 Request Header Fields Too Large<br/>handler never invoked"]
    Parse -- "header block never terminated" --> R408["408 Request Timeout at 60.1 s<br/>socket closed by the runtime"]
    Parse -- "parsed successfully" --> Handler["Inline listener executes three statements"]
    Handler --> Send["statusCode 200, Content-Type text/plain, end body"]
    Send --> OK["200 OK with Content-Length 14 and 14-byte body"]
    Handler -. "any uncaught throw inside the handler" .-> Crash["Uncaught exception<br/>stack trace on stderr, exit code 1"]
    Send -. "client disconnects mid-response" .-> Absorb["Runtime absorbs the socket error<br/>process stays alive and serving"]
    Boot(["Startup: server.listen 3000 on 127.0.0.1"]) --> Bind{"Bind succeeds?"}
    Bind -- "yes" --> Ready["Readiness line on stdout"]
    Bind -- "no, EADDRINUSE" --> Uncaught["Unhandled error event<br/>stack trace on stderr, exit code 1"]
    OK --> End(["Harness asserts the reply"])
```

The diagram makes the division of responsibility explicit: every status other than `200` is produced by the runtime before or around the handler, and every failure that terminates the process originates outside application logic. Recovery, retry and fallback therefore belong entirely to the supervising harness (§4.8).

### 5.4.4 Authentication and Authorization

Neither exists in any form. The service issues no credentials, accepts no `Authorization` header (it reads no headers at all), validates no token, keeps no session, and applies no role, scope or permission check. Every caller that can open a TCP connection to `127.0.0.1:3000` receives an identical, fully authorized `200` response.

| Concern | State | Bearing on risk |
|---|---|---|
| Identity of the caller | Not established | Any local user, process or container sharing the network namespace is indistinguishable from any other |
| Credential handling | None — no secret, key, token or certificate in the tree | No credential to leak, rotate or expire |
| Transport confidentiality | None — plaintext HTTP on loopback | Acceptable only while the socket remains on the host |
| Access control on the endpoint | Loopback binding is the sole control (`server.js` line 3) | The security boundary is host membership, enforced by the kernel rather than the application |

This is coherent with the fixture's purpose: the endpoint returns a public constant, so there is nothing to protect and no caller whose identity would change the reply. The risk it carries is situational rather than intrinsic — on a host shared with untrusted processes, any of them can consume the listener; and if `hostname` were ever changed to a routable address without adding TLS and authentication, the service would become an unauthenticated cleartext endpoint on the network.

### 5.4.5 Performance Requirements and SLAs

**No SLA, SLO, KPI, throughput target or latency budget is defined anywhere in the repository** — no benchmark, no performance test, no threshold and no monitoring rule. What can be stated is the performance shape that follows from the design, together with the boundaries measured on Node v22.23.5.

| Attribute | Observed or derived behaviour | Basis |
|---|---|---|
| Start-up to readiness | One module evaluation, one bind syscall, then the callback — no dependency loading, file read or warm-up | `server.js` lines 1–13; empty install graph |
| Per-request work | Constant: three statements, no I/O, no allocation proportional to input, no body buffering | `server.js` lines 7–9; a `POST` with an unsent 100-byte body still replied immediately |
| Concurrency | Bounded by the single event loop and the socket layer, not by application logic; `maxConnections` and `maxRequestsPerSocket` are unlimited | Six concurrent probes each received `200`; no cap is configured |
| CPU parallelism | One core per process: `cluster` and `worker_threads` are never imported | Whole-tree search |
| Idle connection lifetime | Keep-alive socket closed at about 6.0 s (`Keep-Alive: timeout=5`) | Measured |
| Slow-header tolerance | 60.1 s before `408 Request Timeout` | Measured, matching inherited `headersTimeout` 60000 ms |
| Request completion ceiling | 300000 ms inherited `requestTimeout` | Runtime default, unset by the code |
| Horizontal capacity | One instance per host, unreachable from other hosts | Literal `127.0.0.1` and port `3000` |

The practical reading is that this service has no performance risk to manage and no performance guarantee to offer. Its response time is dominated by the client's own connection setup, its throughput by one CPU core, and its only latency-relevant configuration — the inherited timeouts — exists to bound misbehaving clients rather than to meet a target. Any performance requirement introduced for a successor system would have to be stated for the first time; nothing here can be inherited.

### 5.4.6 Disaster Recovery Procedures

**Recovery position.** The service holds no durable state, so there is nothing to back up, restore, replicate or reconcile; recovery is always "start the process again". That makes the recovery point objective effectively zero-loss (no data exists to lose) and the recovery time objective the time to launch a Node process and complete one bind, since no dependency installation or warm-up stands between the two. No backup schedule, restore runbook, failover topology, replication factor or RTO/RPO figure is declared in the repository.

| Failure scenario | Impact | Recovery path available today |
|---|---|---|
| Port 3000 already in use | Process exits 1 with `EADDRINUSE` before readiness; no fallback port exists | Identify and stop the holder, then relaunch; a retry loop belongs to the harness, not the service |
| Uncaught exception inside the process | Process terminates (no handler catches it) | Relaunch; the supervisor must detect the exit, since nothing reports it in-band |
| Host reboot or runtime upgrade | Listener and process gone; inherited timeout and header defaults may change with the new Node version | Relaunch with the same command; re-verify the contract, because limits in §5.2.1 are runtime defaults |
| Stray edit to `server.js` | Behaviour changes silently; the manifest and `package.json` would not reveal it; `npm test` cannot detect it (it always exits 1) | Restore the file from Git; `README.md` line 2's `Do not touch!` is the only procedural guard in the repository |
| Accidental duplicate launch | Second instance dies immediately with exit 1; the first continues serving | None needed beyond ignoring the failed launch |
| Loss of the working copy | Nothing is lost but the six tracked files, all reproducible from the single commit | Clone the repository; no package fetch is required to run it |

Two properties make these procedures simple, and both are consequences of decisions recorded in §5.3: the absence of state removes every restore path, and the absence of dependencies removes every supply-chain failure mode from recovery. The compensating weakness is that nothing in the system supervises itself — no auto-restart, no watchdog, no health check, no graceful drain — so every row in the table above ends with the same external action: an operator or harness notices and launches the process again.


## 5.5 Architectural Assumptions and Constraints

The architecture documented in §5.1 through §5.4 rests on the assumptions and constraints below. Each is stated with its basis in the repository and the effect on the architecture if it does not hold.

**Documented baseline.** This section describes the checkout at commit `28e5918` (`Add files via upload`) on branch `QA-win-vm-15-dec`. A sibling branch's history contains an Express-based variant of the same file (`51b2bd0` declared `express ^5.0.0`, `52641bc` added an `app.get('/good-evening')` route, `90c07bd` added bind-failure handling). Those commits are **not** part of this architecture; where they matter they are cited as rejected or absent alternatives. Runtime limits quoted throughout are the `http.Server` defaults observed on Node v22.23.5, and a different Node release may report different values.

| ID | Assumption or constraint | Basis | Effect if it does not hold |
|---|---|---|---|
| A-1 | A Node.js runtime providing `node:http` is installed on the host | `server.js` line 1; observed Node v22.23.5, npm 11.21.3 | Nothing runs; no fallback runtime or build output exists |
| A-2 | Loopback port 3000 is free when the process starts | `hostname`/`port` literals at `server.js` lines 3–4 | Unhandled `EADDRINUSE`, exit code 1, no readiness line, no retry |
| A-3 | The caller shares the host or its network namespace with the process | `127.0.0.1` bind | No external caller can reach the service; a LAN-address connect is refused |
| A-4 | Process supervision, restart and teardown belong to an external harness | No `'error'`, signal or exit handling in `server.js` | Failures go unreported in-band and the port can remain held until the process is reaped |
| A-5 | The fixed reply — `200`, `text/plain`, `Hello, World!\n` — is the acceptance criterion | Only behaviour the code implements; no other contract is documented | No alternative acceptance rule exists in the repository to fall back on |
| A-6 | Consumers tolerate a body with no charset parameter and a response with no cache or security headers | Handler sets only `Content-Type` (`server.js` line 8) | A stricter client would need header changes the `Do not touch!` rule forbids |
| A-7 | The trajectory under test is one-shot or short-lived, not long-running production traffic | `README.md` line 2 fixture framing; no supervision, metrics or health surface | Long-running use accumulates the operational gaps of §5.4.1 and §5.4.6 |
| C-1 | `server.js` and the manifest are immutable | `README.md` line 2 states `Do not touch!` | Changing host, port, routes or the reply invalidates the fixture's premise |
| C-2 | One process, one port, one configuration, fixed in source | `server.js` lines 3–4; no `process.env`, `argv` or config file anywhere | Relocation, multi-instance operation or environment-specific behaviour is impossible without source edits |
| C-3 | No persistence of any kind | No `fs`, database or cache usage in the tree | Any stateful requirement forces a redesign, not a configuration change |
| C-4 | Verification happens only through external probes | `package.json` `scripts.test` exits 1 by design; no test framework or CI workflow exists | There is no in-repo quality gate; correctness is whatever the harness asserts |
| C-5 | Manifest metadata is not a reliable description of the artefact | `main` points at the missing `index.js`; no `start` script; no `engines` | Tooling that trusts `main` fails with `MODULE_NOT_FOUND`; runtime version is unenforced |
| C-6 | No third-party dependency may be introduced | Empty dependency graph and lock file; `README.md` line 2 | Adding a package changes the supply-chain, install-time and review posture of the whole repository |

Two boundary statements close the section. First, the architecture has **no undocumented interfaces**: the four interfaces in §5.1.1 (HTTP on loopback, process launch, `stdout`, `stderr` plus exit status) are the complete set, because a whole-tree search finds no other import, no file access, no environment read and no outbound call. Second, the architecture has **no scaling or resilience mechanism to describe**: single process, single core, no replication, no supervision, no persistence and no graceful shutdown. Any reader looking for those capabilities in this repository will not find them, and their absence is recorded here as a property of the as-built system rather than as an omission from this document.


## 5.6 References

- `server.js` - the entire application: `require('http')` (line 1), constants `127.0.0.1`/`3000` (lines 3–4), the inline request listener with `statusCode`/`setHeader`/`end` (lines 6–10), `server.listen` with the readiness log (lines 12–14); establishes the architecture style, the component set, the response contract and the absence of error, signal, routing and logging code.
- `package.json` - package identity (`hello_world` 1.0.0), description, `main: index.js` mismatch, placeholder `scripts.test` that exits 1, `author`, `license: MIT`; establishes the missing `start` script, missing `engines` field and the zero-dependency declaration.
- `package-lock.json` - `lockfileVersion: 3`, `requires: true`, single root `""` entry with no `resolved` or `integrity` URL; establishes the reproducible empty install graph.
- `README.md` - `# hao-backprop-test` and `test project for backprop integration. Do not touch!`; establishes the fixture rationale and the immutability constraint (C-1).
- `.blitzyignore.txt` - zero bytes, so no repository path is excluded from analysis.
- `test.blitzyignore.txt` - zero bytes, so no repository path is excluded from analysis.
- Repository root (folder `""`) - flat structure of six tracked files with no sub-folders; establishes that no module, layer, service, container definition, CI workflow, configuration file or test suite exists anywhere in the tree.
- Git history of branch `QA-win-vm-15-dec` and its siblings - HEAD `28e5918` (documented baseline); `51b2bd0`, `52641bc`, `90c07bd`, `47b95b1` (Express variant and bind-failure handling, present only in sibling history and cited as rejected alternatives in §5.3).
- Runtime observation of `node server.js` on Node v22.23.5 / npm 11.21.3 - measured response headers and body, method-invariant replies, loopback-only reachability, `EADDRINUSE` exit code 1, `SIGTERM` termination, parser-level `400`/`408`/`431` replies, abortive-disconnect survival, and the `http.Server` defaults (`keepAliveTimeout` 5000 ms, `headersTimeout` 60000 ms, `requestTimeout` 300000 ms, `server.timeout` 0, `maxHeaderSize` 16384 bytes).
- `npm ls --all`, `npm ci`, `npm test`, `npm start` - confirmation of the empty dependency graph, the failing placeholder test hook, and npm's default `node server.js` start behaviour.

No external web sources were used for this section; every statement rests on the files and runtime observations listed above.


# 6. SYSTEM COMPONENTS DESIGN

## 6.1 Core Services Architecture

### 6.1.1 Applicability Determination

**Finding: Core Services Architecture is not applicable for this system.**

The checkout at commit `28e5918` contains exactly one deployable unit — a single OS process executing `server.js` — and nothing that could be treated as a service, a service boundary or a service topology. There is no second process, no internal network boundary, no outbound integration, no framework and no declared dependency. The tracked tree holds six files in the repository root and no sub-folders, so there is no module tree to divide into services either.

**The four structural facts that decide the finding.** Each is directly verifiable in the source, not inferred from absence of documentation.

| Fact | What the repository shows | Why it precludes a services architecture | Evidence |
|---|---|---|---|
| One executable artefact | `server.js` (342 bytes) is the only code file; the remaining files are a README, two manifests and two empty ignore lists | A service boundary needs at least two deployable units; there is one | `server.js` lines 1–14; `git ls-files` |
| One inbound interface, inbound only | A single `http.Server` bound to `127.0.0.1:3000` answers every request with the same 14-byte body | No other endpoint, route or protocol exists to expose as a service contract | `server.js` lines 6–12; identical `200` measured for `/`, `/health`, `/arbitrary/path?x=1`, `POST` and `HEAD` |
| No outbound interface | The sole import is the Node built-in `http`; the install graph resolves to zero packages | With no client, driver or broker, there is no inter-service edge to design | `server.js` line 1; `package-lock.json` `packages` map holding only the `""` root |
| No configuration surface | Host and port are source literals; no `process.env`, `argv` or config file is read anywhere | Instances cannot be differentiated, discovered or relocated, which every distributed design depends on | `server.js` lines 3–4; whole-tree search for `process.env`, `argv` and config reads returns nothing |

**Why the omission is deliberate rather than unfinished.** `README.md` line 2 declares the checkout a backprop-integration test project and states `Do not touch!`. For that purpose the minimum viable artefact is a process that starts, binds a known port and returns a known payload. Splitting it into services would add network edges, discovery, balancing and failure modes while adding no observable behaviour — the single reply is already the entire functional contract. The architecture recorded in §5.1 reaches the same conclusion from the component view, and §5.5 records the immutable-source constraint (C-1) that keeps the topology as it is.

**How the prompt's areas resolve for a single-unit system.** They are answered here as precise absences, because a reader must be able to see that no capability is hiding elsewhere in the tree.

| Prompt area | Where answered | Finding in one line |
|---|---|---|
| Service components, communication, discovery, balancing, circuit breaking, retry | §6.1.2 | One unit, one interface; no peer service exists to discover, balance, break-circuit against or retry |
| Scalability design | §6.1.3 | Event-loop concurrency on one core per process; no scaling trigger, no scaler, no horizontal path off the host |
| Resilience patterns | §6.1.4 | Inherited runtime timeouts and runtime-produced error statuses are the only fault tolerance; recovery is a relaunch by an external harness |

**Scope and reading guide.** The three diagrams the section requires appear where their subject is discussed: the service interaction diagram in §6.1.2.4, the scalability architecture in §6.1.3.5 and the resilience pattern implementation in §6.1.4.4. Component-level inventory is owned by §5.1.2 and §5.2, observability and error handling by §5.4.1–§5.4.3, deployment and supervision by §3.6.3 and §3.6.5, and workflow-level recovery by §4.8; this section does not restate them, and refers to them where the services view depends on them.


### 6.1.2 Service Components

The services view of this system has a single member: the process. The sub-sections below record its boundary and responsibility, then the five distributed-system mechanisms the prompt asks about, each stated as an absence with the evidence that establishes it.

#### 6.1.2.1 Service Boundaries and Responsibilities

The process boundary is the entire system boundary. There is no boundary inside the process either: `server.js` is one module with no exports, so it cannot be invoked as a library — `require('./')` fails with `MODULE_NOT_FOUND` because the manifest's `main` names an `index.js` that does not exist (`package.json` line 5). The unit is launchable but not embeddable, which removes the last possible way a second component could enter the topology.

| Deployable unit | Responsibility | Interface exposed | Internal decomposition |
|---|---|---|---|
| `node server.js` — one OS process | Bind `127.0.0.1:3000`, answer every accepted request with the fixed reply, print one readiness line, exit on failure | HTTP/1.1 over loopback TCP; `stdout`/`stderr`; process exit status | None — one module, one request callback, two inline arrow functions |

The unit's whole responsibility is four statements in `server.js`: construct the server (lines 6–10), bind it (line 12), log readiness in the bind callback (line 13), and let the runtime terminate it. There is no request routing to own, because the handler never reads `req`; the service's entire API is therefore defined by input-independent literals, and the boundary cannot be widened without editing source.

| Request aspect | Effect on the reply | Evidence |
|---|---|---|
| Method, path, query | None — `GET`, `POST`, `PUT`, `DELETE` and `HEAD` on `/`, `/health` and `/arbitrary/path?x=1` all returned status `200` with the same 14-byte body | measured on Node v22.23.5 |
| Headers | None read; no request header influences status, framing or body | `server.js` lines 6–10 |
| Body | Never buffered or awaited; a `POST` declaring `Content-Length: 100` with no body sent still received its reply immediately | `server.js` lines 7–9 |

The only access control at this boundary is the literal loopback address on `server.js` line 3, enforced by the kernel rather than the application (§5.4.4). That is the boundary's sole non-functional property, and it also fixes the boundary's reach: a connect attempt to the host's LAN address on port 3000 is refused.

#### 6.1.2.2 Inter-Service Communication and Service Discovery

There is no inter-service communication, because there is no second service and no outbound capability in the process. The complete set of channels crossing the process boundary is the table below; three are inbound or lifecycle-only, and the fourth is the absence that matters.

| Communication path | Direction | Mechanism and contract | Evidence |
|---|---|---|---|
| Client request–response | Inbound | HTTP/1.1 over TCP on `127.0.0.1:3000`; one request elicits one fixed `200`/`text/plain`/14-byte reply; caller owns all assertion logic | `server.js` lines 6–12; measured replies |
| Process lifecycle control | Inbound at start-up and shutdown | Spawn `node server.js` (or `npm start`, which npm resolves to the same command); read the readiness line; terminate with `SIGTERM` under default disposition | `server.js` lines 12–14; measured exit status 143 on `SIGTERM` |
| Manifest and lockfile | Build and launch time | `package.json` identity and script hook plus `package-lock.json` describing a zero-package install graph | `package.json` lines 1–11; `package-lock.json` lines 1–13 |
| Outbound call to any peer | — | None exists: no HTTP client, DNS lookup, message broker, database driver or SDK is imported, and the install graph is empty | `server.js` line 1 is the only import |

**Service discovery: none, by three separate mechanisms.** A multi-service system resolves peers through a registry, through DNS, or through an address injected by its environment. None of the three has a foothold here. The address is a pair of source literals (`server.js` lines 3–4), so it cannot be injected; there is no registry or DNS client in the tree, and the only import is `node:http`; and no path returns a status distinct from any other, so even a discovery agent probing for health receives the same body it would receive for `/health` — measured, and consistent with §5.4.1. The consequence is that a consumer must hardcode `127.0.0.1:3000`, and relocating the service means editing source, which `README.md` line 2 forbids.

| Discovery mechanism | Standard role | State in this system |
|---|---|---|
| Service registry or catalog | Publish and look up instance addresses | Absent — no registry client, no registration call, nothing to publish |
| DNS-based resolution | Resolve a stable name to a live address | Absent — no lookup; the peer address is the literal `127.0.0.1` |
| Environment-injected configuration | Supply address per environment | Absent — no `process.env`, `argv` or config file read anywhere in the tree |

#### 6.1.2.3 Load Balancing, Circuit Breaking, Retry and Fallback

Each of the four mechanisms exists to manage a relationship the system does not have. The table states what is present in each case — usually nothing, and in two cases a mechanism that plays a related but different role.

| Capability | State | What exists in its place | Evidence |
|---|---|---|---|
| Load balancing | Absent | One instance per host, bound to loopback; no proxy, VIP or ingress can reach the listener from another machine, and a second instance on the same host cannot bind at all | `server.js` lines 3–4; second-instance `EADDRINUSE` exit 1 measured |
| Health or readiness signal for a balancer | Absent | A single `stdout` line written after the bind succeeds; no path answers differently, so a probe cannot distinguish readiness from serving | `server.js` lines 12–13; identical `/health` reply measured |
| Circuit breaker | Absent, and inapplicable | Breaking a circuit protects a caller from a failing dependency; the handler invokes no downstream code, so there is no dependency whose failure could be shielded | `server.js` lines 7–9 |
| Retry and backoff | Absent | A bind conflict is fatal on the first attempt: the unhandled `'error'` event ends the process with exit code 1. No retry loop, no backoff, no fallback port | measured `Error: listen EADDRINUSE …` then exit 1 |
| Timeouts | Present, inherited rather than configured | `headersTimeout` 60 s, `keepAliveTimeout` 5 s, `requestTimeout` 300 s, `maxHeaderSize` 16 384 bytes — all runtime defaults (§5.2.1), bounding misbehaving clients rather than downstream calls | measured 408 at 60.1 s, keep-alive close at ~6.0 s, 431 above 16 KiB |
| Fallback response | Absent | No degraded reply path exists in code; a failure is observed as connection refusal or as process exit with code 1, never as a substitute body | `server.js` lines 6–14 contain no conditional or exception construct |
| Idempotency and session affinity | Not applicable | The handler holds no state between invocations, so requests are mutually independent and affinity has nothing to protect; it would only matter with more than one instance | `server.js` lines 7–9; no store in the tree |

The operational consequence is a shift of responsibility rather than a gap in behaviour: retry, backoff and any decision to relaunch the process belong to the caller and the supervising harness, because nothing inside the process can retry a bind or substitute a reply. §4.8 documents those recovery steps from the workflow side.

#### 6.1.2.4 Service Interaction Diagram

The diagram shows every path that crosses the process boundary, and names the components that a services architecture would place around it, all of which are absent.

```mermaid
flowchart LR
    subgraph Actors["Actors sharing the host"]
        Probe["HTTP client or integration probe"]
        Harness["Operator or CI harness"]
    end

    subgraph Unit["Only deployable unit - one OS process running server.js"]
        Runtime["node:http runtime<br/>parse, frame, timeout, error statuses"]
        Handler["Inline request listener<br/>statusCode 200, text/plain, 14 bytes"]
        Stdio["stdout, stderr, exit status"]
    end

    Socket[("Loopback TCP socket<br/>127.0.0.1:3000")]
    Absent["No load balancer, no registry,<br/>no peer service, no data store"]

    Probe -- "HTTP/1.1 request on any path" --> Socket
    Socket --> Runtime
    Runtime -- "IncomingMessage and ServerResponse" --> Handler
    Handler -- "200 text/plain, Hello, World!" --> Runtime
    Runtime -- "serialized response" --> Socket
    Socket -- "same reply for every input" --> Probe
    Harness -- "node server.js, or npm start" --> Runtime
    Stdio -- "readiness line, stack trace, exit code" --> Harness
    Socket -. "no implemented edge" .- Absent
```

Two features of the diagram carry the argument. Every inbound path funnels through one socket and one callback, so there is no place where a second endpoint, protocol or peer could attach without a source change; and the dotted edge terminates on a single node that stands for the balancer, registry, peer services and data stores a service topology would contain — none of which exists, so no solid edge leaves the process. §5.2.4 shows the complementary internal wiring of the same process.


### 6.1.3 Scalability Design

Scalability in this system is a property of a single process on a single host. The sub-sections below give the scaling approach the code actually supports, the absence of any automatic scaling mechanism, the performance properties the design already yields, and the planning rules that follow from the inherited runtime limits.

#### 6.1.3.1 Scaling Approach

Scaling is vertical only, and only within the limits of one Node.js event loop. `cluster`, `worker_threads` and `child_process` are never imported anywhere in the tree, so a second instance cannot be forked inside the process, and the two source literals for host and port prevent a second process from binding alongside the first.

| Scaling axis | Feasible today | Binding constraint | Evidence |
|---|---|---|---|
| More concurrent work in the existing process | Yes | Event-loop concurrency only, one core | Six concurrent probes each received `200`; no `maxConnections` cap |
| Parallelism inside the process | No | No worker threads, no child processes, no cluster module | Whole-tree search for `cluster`, `worker_threads`, `child_process` returns nothing |
| Second process on the same host | No | Fixed port `3000` on `127.0.0.1`, so the second bind fails | Measured `EADDRINUSE`, unhandled `'error'`, exit code 1 |
| Additional hosts behind a balancer | No | Loopback literal on `server.js` line 3 means no off-host caller can reach the listener | Connect to the host's LAN address on port 3000 refused |
| Environment-specific or relocated instance | No | No `process.env`, `argv` or config read; moving the address requires a source edit the fixture forbids | `server.js` lines 3–4; `README.md` line 2 |

The effective scaling unit is therefore *one host, one process, one core, one exclusive port*. Additional capacity comes only from provisioning a further host that runs its own copy and serves its own local callers — not from scaling the existing deployment, and not from raising a replica count.

#### 6.1.3.2 Auto-Scaling Triggers and Resource Allocation

No auto-scaling mechanism exists, and none could be triggered, because every input an autoscaler consumes is missing.

| Signal an autoscaler requires | Available here | Evidence |
|---|---|---|
| Resource or throughput metric to compare against a threshold | No — no metrics endpoint, no counters, no per-request log line; three requests produced exactly one `stdout` line | `server.js` line 13 is the only log statement |
| Health or readiness probe that distinguishes a serving instance | No — `/health` returns the same `200` and body as any other path, so a probe cannot discriminate | Measured on Node v22.23.5 |
| Orchestration descriptor declaring replicas, resources or probes | No — no `Dockerfile`, Compose file, Helm chart or Kubernetes manifest in the tree | `git ls-files` lists six root files |
| Configuration injection to place a new instance | No — address is a source literal, so instances cannot differ | `server.js` lines 3–4 |

Resource allocation is likewise undeclared: the manifest has no `engines` field, and there is no container, cgroup or runtime flag setting CPU or memory limits anywhere in the tree. What the process actually consumes is small and fixed.

| Resource | Declared allocation | Actual consumption |
|---|---|---|
| CPU | None | One core: the single event loop; additional host cores are not used by this process |
| Memory | None | A constant resident set plus per-connection socket state; no per-request buffering, since the body is never read |
| TCP port | Fixed by source | `127.0.0.1:3000` held exclusively for the process lifetime |
| File descriptors | None | One per open connection; idle keep-alive sockets are closed by the runtime after about 6 s |
| libuv thread pool | Never configured | Not exercised — the process performs no filesystem, DNS or crypto work |

#### 6.1.3.3 Performance Optimisation Techniques

The system carries no tuning, but it does carry several performance properties by construction, and they explain why per-request cost is effectively constant.

| Technique | Implementation | Effect on capacity |
|---|---|---|
| Zero-dependency cold start | Empty install graph; the only import is a built-in module (`server.js` line 1) | Readiness follows one module evaluation and one bind — no dependency loading, no warm-up |
| Constant-cost handler | Three statements with no branch, loop, allocation proportional to input or I/O (`server.js` lines 7–9) | Per-request work is independent of method, path, headers and body size |
| No request buffering | `req` is never read, so no payload is accumulated | Memory per connection stays flat even for a client that never sends the body it declared |
| Runtime-managed connection reuse | Inherited keep-alive with `Keep-Alive: timeout=5` | Handshakes are amortised across a probing client's successive requests |
| Pre-composed response | A literal body and a literal header value, no serializer or template engine | No encoding cost beyond writing 14 UTF-8 bytes |

Optimisations a reader might look for are absent, and their absence is expected rather than a defect to fix: no HTTP/2 support (an HTTP/2 prior-knowledge preface is answered `400`), no compression (no `Content-Encoding` is ever set), no caching layer or validators (no `ETag`, `Last-Modified` or `Cache-Control`), no connection pooling (there is no downstream connection to pool), no response streaming and no edge caching (the listener is loopback-only). No benchmark, load test or profiling result exists in the repository, so none of these properties is quantified here; §5.4.5 records the same position for performance requirements and SLAs.

#### 6.1.3.4 Capacity Planning Guidelines

Capacity planning reduces to concurrency counting on one core, plus reserving the port. The inherited limits in the table are the only boundaries the system enforces, and `server.js` sets none of them.

| Inherited limit | Value | Planning implication |
|---|---|---|
| `keepAliveTimeout` | 5 000 ms | Probing clients that reuse a socket must send again within about 5 s or the runtime closes it (~6.0 s measured) |
| `headersTimeout` | 60 000 ms | A stalled or slow-header client occupies a socket for up to 60 s before `408` — plan for the worst case when counting concurrent slots |
| `requestTimeout` | 300 000 ms | Upper bound for receiving a complete request; far beyond anything the handler needs |
| `http.maxHeaderSize` | 16 384 bytes | Requests above the limit receive `431`; leave headroom for headers a proxy might add |
| `maxConnections` / `maxRequestsPerSocket` | unlimited / unlimited | No application-level concurrency ceiling exists; the socket table and host limits are the real bound |

Guidelines that follow from the design:

1. **Size by concurrent probing clients, not by throughput.** Per-request cost is constant and no I/O occurs, so capacity is bounded by open sockets and event-loop turns rather than by CPU work per request.
2. **Reserve `127.0.0.1:3000` exclusively for the duration of a run.** A co-located job that binds the same port terminates this instance at launch with exit code 1; concurrency planning must therefore include port ownership, not only CPU.
3. **Budget one core per instance.** Extra cores on the host do not raise this process's capacity, so a host sized for parallelism wastes the difference.
4. **Plan per host, not per fleet.** Because the bind is loopback, a second host serves only the callers on that host; there is no shared front door whose capacity can be summed.
5. **Assume input-independent latency.** No data-dependent path exists, so a latency budget can be stated once for all requests rather than per operation.
6. **Do not plan growth by configuration.** Raising capacity or moving the address requires editing `server.js` lines 3–4, which `README.md` line 2 prohibits; growth beyond one host is a redesign, not a parameter change.

#### 6.1.3.5 Scalability Architecture Diagram

The diagram pairs the supported topology — one process, one core, one exclusive loopback port — with the four scaling attempts a reader would normally consider, and the reason each one fails today.

```mermaid
flowchart TB
    subgraph Host["Host - one process, one core, one fixed port"]
        Caller["Local caller or integration probe"]
        Socket[("Loopback socket<br/>127.0.0.1:3000 - exclusive")]
        Loop["Single event loop<br/>branch-free handler, no I/O"]
        Caller -- "HTTP/1.1 request" --> Socket
        Socket --> Loop
        Loop -- "200 text/plain, 14 bytes" --> Socket
        Socket --> Caller
    end

    subgraph Attempts["Scaling attempts considered"]
        Second["Second instance on the same host"]
        Remote["Balancer or caller on another host"]
        Scaler["Autoscaler adding replicas"]
        Bigger["Host upgrade: more cores, more memory"]
    end

    Second -- "binds the same literal port" --> Fail1["EADDRINUSE<br/>unhandled error, exit 1"]
    Remote -- "listener bound to loopback only" --> Fail2["Connection refused<br/>no route in from off-host"]
    Scaler -- "needs metrics, a health path and a descriptor" --> Fail3["No signal, no endpoint<br/>nothing to scale against"]
    Bigger -- "one core used, nothing buffered" --> Fail4["No measurable gain<br/>capacity unchanged"]
```

The left half is the whole supported architecture; the right half records why the three conventional routes to more capacity — replicas on the host, replicas across hosts, and automatic scaling — are closed by two source literals and the absence of any telemetry surface.


### 6.1.4 Resilience Patterns

Resilience here is supplied almost entirely by the host runtime and by whatever supervises the process; the application contributes no recovery logic. Each sub-section records one layer of that division of responsibility.

#### 6.1.4.1 Fault Tolerance Mechanisms

Two mechanisms exist, and both are inherited: the runtime's input-validation statuses and its timeout and size limits. Every entry below was exercised against a running instance on Node v22.23.5.

| Failure mode | Detection and handling | Outcome |
|---|---|---|
| Port 3000 already bound | Runtime raises `'error'` at bind; no listener is registered, so Node treats it as an uncaught exception | Stack trace on `stderr`, exit code 1, no readiness line, no retry and no fallback port |
| Malformed request line or unsupported protocol preface | `node:http` parser rejects the request before the handler is invoked | `400 Bad Request` with `Connection: close`; process unaffected |
| Header block over 16 384 bytes | Runtime size limit | `431 Request Header Fields Too Large`; process unaffected |
| Header block that never terminates | `headersTimeout` (60 000 ms) | `408 Request Timeout` at 60.1 s, socket closed by the runtime |
| Client abort or reset, including mid-headers | Socket layer absorbs the error silently | Process stays alive and serving; 32 abortive disconnects left `stderr` empty |
| Idle keep-alive connection | `keepAliveTimeout` (5 000 ms) | Socket closed at about 6.0 s; nothing leaks |
| Uncaught throw inside the handler | Nothing catches it — no `try`, `catch`, `process.on`, `uncaughtException` or `unhandledRejection` handler exists in the tree | Would terminate the process; no such path exists today because the handler performs no I/O and no branch |

The important property is what the two mechanisms cannot do. Neither reports anything: a parse rejection or a `408` produces no log line, so an operator sees the wire reply only if a client records it. Neither retries: a failed bind is final on the first attempt. Neither restarts: no watchdog, self-check or supervision loop exists inside the process. Supervision, restart and retry are external obligations (§3.6.3, §5.5 A-4), and §5.4.3 documents the same division from the code-behaviour side.

#### 6.1.4.2 Disaster Recovery Procedures and Data Redundancy

**Data redundancy: none, because there is no data.** A whole-tree search finds no filesystem access, database driver, cache, session store or queue, so the system has no durable state to replicate, snapshot or reconcile. The practical RPO is therefore zero-loss in the only sense available — there is nothing that a recovery could fail to restore — and the RTO reduces to the time to launch a Node process and complete one bind, with no dependency installation or warm-up in between.

| Recovery dimension | Position in this system | Basis |
|---|---|---|
| Durable state requiring backup | None | No store, file, cache or session anywhere in the tree |
| Backup, snapshot or restore tooling | None | Nothing to schedule; recovery is a relaunch, not a restore |
| Replication of the running service | None | Single instance bound to a fixed loopback port; a standby cannot co-bind |
| Artefact reconstruction | Git checkout of the single commit `28e5918` | Six tracked files, zero packages to fetch |
| Configuration to rebuild | Two source literals only | `server.js` lines 3–4; no secrets, environment values or config files |
| Runbook or automation in the repository | None | No script, pipeline, IaC or procedure document is tracked |
| Recovery point / recovery time objective | Not declared | No RTO, RPO or DR plan appears in the repository |

The scenario-by-scenario recovery table and the operating procedure belong to §5.4.6; the services-level statement is that redundancy is absent by design, so disaster recovery is a relaunch performed outside the system rather than a failover performed inside it.

#### 6.1.4.3 Failover Configuration and Service Degradation

No failover is configured, and no element a failover needs is available.

| Failover element | Requirement | State here | Evidence |
|---|---|---|---|
| Active/standby pair | A second instance able to bind a distinct or shared address | Impossible: the port and loopback address are source literals | `server.js` lines 3–4; second-instance `EADDRINUSE` exit 1 |
| Health-checked rotation | A probe that distinguishes a serving instance from a wedged one | Absent: every path returns the same `200`, and no health endpoint exists | Measured `/health` reply identical to `/` |
| DNS or virtual-address failover | A routable bind plus a discovery mechanism | Absent: loopback binding, no DNS or registry client, no address injection | `server.js` lines 3–4; whole-tree search |
| Restart on exit | A supervisor watching the process | Not in the repository; owned by the operator or CI harness | No supervisor, watchdog or pipeline definition in the tree (§3.6.4) |
| Graceful drain before replacement | A `SIGTERM`/`SIGINT` handler that stops accepting and closes sockets | Absent: default signal disposition ends the process immediately, status 143 measured, no shutdown log | `server.js` lines 6–14 |

**Service degradation: no policy is implemented, and none is defined.** There is no partial-response mode, no load shedding, no read-only mode, no cached-stale fallback and no `503` path in application code — the handler contains no conditional at all, so the reply cannot shrink, queue or change under pressure. Load behaviour is whatever the runtime's accept queue and the single event loop do; the application has no opinion and no lever. Because the response body is a constant, there is also nothing a degraded mode could omit: availability is binary, either the socket answers with the same 14 bytes or the caller gets a refused connection.

That binary property shapes what a caller can do. A client of this service experiences failure as connection refused (the process is gone) or as an absent readiness line (the launch failed), never as a `5xx` from the service, so client-side tolerance reduces to deciding whether to retry after a refusal. Those steps are documented as workflow-level recovery in §4.8.

#### 6.1.4.4 Resilience Pattern Implementation Diagram

The diagram traces every failure surface to its handler and shows that the sole recovery edge leaves the process entirely.

```mermaid
flowchart TD
    Start(["Inbound request or lifecycle event"]) --> Which{"Which failure surface?"}

    Which -- "malformed, oversized or stalled input" --> Parser["node:http rejects before the handler<br/>400, 408 or 431"]
    Which -- "client reset or abort" --> Absorb["Runtime closes the socket<br/>process keeps serving"]
    Which -- "request reaches the handler" --> Reply["200 text/plain, 14 bytes<br/>no branch that could fail"]
    Which -- "start-up: bind 127.0.0.1:3000" --> Bind{"Bind succeeds?"}

    Bind -- "yes" --> Ready["Readiness line on stdout"]
    Bind -- "no, EADDRINUSE" --> Dead["Unhandled error event<br/>stderr stack, exit 1"]

    Ready --> Term["SIGTERM or SIGINT arrives"]
    Term --> Abrupt["Default disposition<br/>no drain, port released on exit"]

    Parser --> Absorb
    Reply --> Absorb
    Absorb --> End(["Caller observes the reply"])

    Dead -. "external harness reads exit code" .-> Relaunch["Relaunch by operator or CI<br/>retry, backoff and failover live here"]
    Abrupt -. "next run" .-> Relaunch
    Relaunch --> Bind

    AbsentPatterns["Absent inside the process:<br/>circuit breaker, retry and backoff,<br/>fallback reply, failover, degraded mode"]
    Relaunch -. "every recovery path is external" .- AbsentPatterns
```

Read from top to bottom, the diagram has one continuous path for each input-side failure, all of which end with the process unharmed, and two terminal failures — a failed bind and a signal — that both leave the process. The only edge that returns an instance to service originates outside the system, which is why the pattern list on the diagram is empty: the mechanisms exist, but they live in the harness and the operator's procedure, not in the code.


### 6.1.5 References

Every statement in this section rests on the tracked files of the checkout at commit `28e5918`, or on probes run against that checkout on Node v22.23.5. No external web source was consulted for this section.

**Repository files and folders**

- `` (repository root) — flat tree of exactly six files with no sub-folders, establishing that no second deployable unit, module, container definition, pipeline or data store exists anywhere in the repository.
- `server.js` — the only executable artefact (342 bytes); `require('http')` on line 1, `hostname` and `port` literals on lines 3–4, the three-statement request handler on lines 6–10, and `server.listen` with its readiness callback on lines 12–13. Establishes the single service boundary, the input-independent response, the absence of routing, error handling, shutdown hooks and per-request logging, and the loopback-only bind.
- `package.json` — package identity, the `main` field naming an absent `index.js` (line 5), and the placeholder `scripts.test` (line 7); confirms no dependencies, no `start` script and no `engines` constraint, so no runtime version or resource allocation is declared.
- `package-lock.json` — `lockfileVersion` 3 with a single `packages` entry for the root under key `""`, confirming the install graph resolves to zero packages and therefore no framework or client that could carry an inter-service edge.
- `README.md` — names the checkout `hao-backprop-test` and states `test project for backprop integration. Do not touch!` (line 2), the constraint that makes the fixed topology and fixed address deliberate rather than an omission.
- `.blitzyignore.txt` and `test.blitzyignore.txt` — both zero bytes, so no repository path was excluded from the evidence gathered above.

**Runtime probes against the checkout**

- Identical `200`/`text/plain`/14-byte replies for `GET /`, `GET /health`, `GET /arbitrary/path?x=1`, `POST /` and `HEAD /` — establishes that no route, health endpoint or content-typed path exists for a balancer or discovery agent to use.
- A second concurrent `node server.js` failing with an unhandled `'error'` event (`Error: listen EADDRINUSE … 127.0.0.1:3000`) and exit code 1 — establishes the single-instance-per-host limit and the absence of retry or fallback binding.
- `SIGTERM` ending the process under default disposition with status 143 and no shutdown output — establishes the absence of graceful drain and of any in-process failover hand-off.
- Three requests producing exactly one `stdout` line — establishes the absence of any per-request metric or counter that an autoscaler could trigger on.

**Cross-referenced specification sections**

§3.6.3 and §3.6.5 (deployment unit, supervision and shutdown contract), §4.8 (workflow-level error handling and recovery), §5.1.1 and §5.1.2 (architecture style and component inventory), §5.2.1–§5.2.3 (listener limits, response contract, manifest), §5.4.1–§5.4.6 (observability, logging, error handling, access control, performance and disaster recovery), and §5.5 (assumptions A-1 to A-7 and constraints C-1 to C-6, including the immutable-source rule).


## 6.2 Database Design

### 6.2.1 Applicability Determination

**Finding: Database Design is not applicable to this system.**

The checkout at commit `28e5918` contains no database, no persistence layer and no persistent storage interaction of any kind. Nothing in the tracked tree opens a connection, issues a query, defines a table, collection or view, declares a migration, or reads or writes a file. The whole runtime state is two module-level constants plus one literal response body in `server.js`; the durable artefact set is six tracked files, and what persists them is Git rather than the application.

**The four structural facts that decide the finding.** Each is verifiable in the source rather than inferred from missing documentation.

| Fact | What the repository shows | Why it precludes a database design | Evidence |
|---|---|---|---|
| Zero dependencies | The install graph resolves to no packages at all | No driver, ORM, query builder or connection-pool library can be present, since none is installed | `package-lock.json` lines 6–12 hold only the root `""` entry; `npm ls --all` prints `hello_world@1.0.0` then `└── (empty)` |
| One import, and it is not I/O | `const http = require('http');` is the only import in the tree | The process has no API through which a data store could be reached | `server.js` line 1; import scan returns that single line |
| No schema, query or DDL text | A 30-term scan for SQL, driver, ORM, migration, index, constraint, cache, pool, replica and backup vocabulary across all six files returned no true match | Nothing in the repository defines or manipulates persisted structure | full-tree keyword scan; the only hit was `"main": "index.js"` matching the `index` alternative as a filename |
| The handler never reads its input | `req` is unused; method, path, headers, query and body do not affect the reply | Not even the transient request is captured, so there is no record a store could hold | `server.js` lines 6–10; identical `200`/`text/plain`/14-byte replies measured for `GET /`, `GET /some/deep/path?x=1`, `POST` with a body and `HEAD` |

**Why the omission is deliberate rather than unfinished.** `README.md` line 2 declares the checkout a backprop-integration test project and states `Do not touch!`. For that purpose the minimum viable artefact is a process that starts, binds a known port and returns a known payload. A store would add connection lifecycle, credential handling, migration and backup obligations while producing rows that no code path ever reads — persistent data with no producer and no consumer. §3.5 reaches the same conclusion from the storage view, §4.7 from state management, and §5.1.1 from the architecture view.

**How the prompt's areas resolve for a system with no store.** Each is answered in place as a precise, evidenced absence, because a reader must be able to confirm that no capability is hidden elsewhere in the tree.

| Prompt area | Where answered | Finding in one line |
|---|---|---|
| Schema design — entities, models, indexing, partitioning, replication, backup | §6.2.2 | Zero tables and collections, therefore zero indexes, zero partitions, zero replicas and zero backup jobs; the only persisted structured data is the npm lock graph, documented in full |
| Data management — migrations, versioning, archival, retrieval, caching | §6.2.3 | No migration tool and no schema-version table; the only version identifiers are `1.0.0` and `lockfileVersion` 3; nothing to archive, and retrieval is a memory read of a literal |
| Compliance — retention, backup and fault tolerance, privacy, audit, access control | §6.2.4 | No data outlives the process, so no retention schedule applies; one kernel-enforced access control, no audit trail, and no PII ever captured |
| Performance — query optimisation, caching, pooling, read/write splitting, batching | §6.2.5 | No query to optimise and no connection to pool; the only reuse mechanism in the system is inherited HTTP keep-alive |
| Required diagrams — schema, data flow, replication | §6.2.2.1, §6.2.2.3, §6.2.3.3 | The ERD covers the only real schema; the data-flow diagram shows the absent persistence edges; the replication view shows artefact copying with no data stream |

**Scope and reading guide.** Section ownership is split deliberately. The storage inventory belongs to §3.5, process and connection state to §4.7, the runtime data path to §5.1.3, and disaster recovery to §6.1.4.2 and §5.4.6. This section owns the schema, contract and lifecycle questions a database design normally answers, together with the roadmap implied by their absence, and it does not restate those sections.


### 6.2.2 Schema Design

There is no application schema, so this sub-section documents the three tiers of schema-shaped structure the repository actually has: an empty application persistence schema, a runtime model made of source literals, and the only persisted structured data in the checkout — the two npm JSON documents. Documenting the last tier in full is what lets a reader verify the schema, index and constraint inventory rather than take its emptiness on trust.

#### 6.2.2.1 Entity Relationships and Data Models

Three tiers exist, and only the third is durable.

```mermaid
flowchart TB
    Surface["Schema surface of this system"]
    Surface --> App["Application persistence schema"]
    Surface --> Runtime["Runtime data model"]
    Surface --> Disk["On-disk structured artefacts"]

    App --> AppDetail["0 tables, 0 collections, 0 views<br/>0 indexes, 0 partitions, 0 relations"]
    Runtime --> RuntimeDetail["Module-level constants hostname and port<br/>plus 3 response literals in the handler"]
    Disk --> DiskDetail["package.json and package-lock.json<br/>2 documents, 3 populated records total"]
```

**Tier 1 — application persistence schema: empty.** No entity, relationship, attribute or cardinality exists to model. The absence is total rather than partial: there is no database file, no DDL script, no ORM model module, no JSON schema and no validation schema anywhere among the six tracked files.

**Tier 2 — runtime data model: the fixed response contract.** What would be a row in a database is here a set of literals, and its complete definition is the table below.

| Field | Value | Held as | Mutability |
|---|---|---|---|
| Status code | `200` | Literal assignment in the request handler | Constant per response, never derived |
| Content type | `text/plain` | Literal header value | Constant; no charset parameter is added |
| Body | `Hello, World!\n` (14 UTF-8 bytes) | Literal string passed to `res.end` | Constant; assembled from no input |
| Framing and transport fields | `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14` | Generated by the `node:http` runtime | Per response, client- and protocol-dependent |
| Host and port | `127.0.0.1`, `3000` | Module-level `const` declarations | Immutable for the process lifetime |

**Tier 3 — the only persisted structured data.** `package-lock.json` is the one durable structure in the repository with genuine relational shape: a single lockfile record owning a map of package entries keyed by install path, of which exactly one entry — the root, under the empty-string key — is populated. The ERD below is the complete schema of that structure. It is the whole of the system's persisted data model.

```mermaid
erDiagram
    PACKAGE_MANIFEST ||--|| LOCKFILE : "described by"
    LOCKFILE ||--|| ROOT_PACKAGE_ENTRY : "packages map, key empty string"
    ROOT_PACKAGE_ENTRY ||--o{ DEPENDENCY_ENTRY : "zero rows in this checkout"

    PACKAGE_MANIFEST {
        string name "hello_world"
        string version "1.0.0"
        string main "index.js, a file that does not exist"
        string scripts_test "exit 1 by design"
        string author "hxu"
        string license "MIT"
    }

    LOCKFILE {
        int lockfileVersion "3"
        boolean requires "true"
    }

    ROOT_PACKAGE_ENTRY {
        string installPathKey "the only key present: empty string"
        string name "hello_world"
        string version "1.0.0"
        string license "MIT"
    }

    DEPENDENCY_ENTRY {
        string installPathKey "no row present"
        string resolved "no row present"
    }
```

| Entity | Rows in this checkout | Populated attributes | Cardinality note |
|---|---|---|---|
| `PACKAGE_MANIFEST` (`package.json`) | 1 | `name`, `version`, `description`, `main`, `scripts.test`, `author`, `license` | One manifest describes one lockfile |
| `LOCKFILE` (`package-lock.json`) | 1 | `name`, `version`, `lockfileVersion`, `requires`, `packages` | One lockfile owns exactly one `packages` map |
| `ROOT_PACKAGE_ENTRY` | 1 | Key `""` with `name`, `version`, `license` | The map's sole member; denotes the install root |
| `DEPENDENCY_ENTRY` | 0 | none | The format allows many; this checkout instantiates none, matching the empty install graph |

The practical consequence is that "every row in the database" is three records totalling 913 bytes of tracked text, and a full export is `git archive`. §3.5.4 records the same artefact set from the storage angle.

#### 6.2.2.2 Indexing Strategy and Constraints

**Indexes: none.** An index presupposes rows to find; with no tables and three static records read once at install time, no access path exists that an index could accelerate.

| Index kind | Present | Reasoning |
|---|---|---|
| Primary key | No | No table declares one; the lockfile has no identity column, since a lockfile is the whole record |
| Secondary or unique index | No | No store to attach one to; uniqueness in this system is enforced by the kernel, not by an index (see below) |
| Composite or covering index | No | No multi-column predicate exists anywhere; no predicate exists at all |
| Full-text, partial or expression index | No | No search field, no filter condition and no query is ever constructed |

The nearest structure to an index is the lockfile's `packages` map, which is a keyed lookup keyed by install path — a hash structure rather than a database index. It carries exactly one key, the empty string denoting the install root, so its selectivity is trivial and it is consulted only by the npm CLI.

**Constraints that do exist.** The system enforces four invariants, all of them outside any database engine, plus one referential defect worth recording explicitly.

| Constraint | Mechanism that enforces it | Behaviour on violation |
|---|---|---|
| Uniqueness of the listener address `(127.0.0.1, 3000)` | Exclusive kernel bind requested by `server.listen` in `server.js` line 12 | Second bind raises `EADDRINUSE`; no `'error'` listener is registered, so the process exits 1 before any readiness line |
| Immutability of `hostname` and `port` | `const` declarations on `server.js` lines 3–4 | Reassignment would throw at first execution; no runtime configuration path exists to change them |
| Single value per module-level binding | Node's module cache, which evaluates `server.js` once per process | A reload requires a new process, so there is no second definition to reconcile |
| Response self-consistency | `node:http` computes `Content-Length` from the 14 UTF-8 bytes actually written | Cannot be violated by the code, since the body is a literal and no length is set by hand |
| Referential integrity from `main` to `index.js` | **Declared but not satisfied** — `package.json` line 5 names an entry file that does not exist in the tree | `require('./')` fails with `MODULE_NOT_FOUND`; launch must name `server.js` explicitly or rely on npm's default start script |

Every relational constraint a database would carry is absent for a structural reason: no `NOT NULL`, `CHECK`, `FOREIGN KEY` or `ON DELETE` rule can be declared because there is no table, no column and no parent-child relation. It is also worth stating what the application validates — nothing. The handler performs no `CHECK`-equivalent test on any input, because it reads no input, so a database's input-constraint layer has no counterpart here either. The `main` defect above is the only dangling reference in the system, and §5.1.2 records it as a property of component C-6.

#### 6.2.2.3 Partitioning, Replication and Backup Architecture

**Partitioning: absent, and unnecessary.** The whole persisted dataset is 913 bytes across six files, with the largest document at 247 bytes. Every partitioning strategy a schema would consider is inapplicable at that size, and none is implemented.

| Partitioning approach | State | Comment |
|---|---|---|
| Range, hash or list partitioning | None | No table to partition; no partition key exists in any document |
| Time-based or rolling-window partitioning | None | No timestamped row is ever written, so there is no time dimension to partition on |
| Sharding across nodes | None | One repository, one checkout, one process; no shard map, key or router |
| Schema-level separation (database per tenant) | None | No tenant concept; no caller identity is established at all |

**Replication architecture: artefact copies, with no data stream.** The only thing that replicates is the repository itself: one commit, fetched into independent working copies, each of which runs its own isolated process. Nothing is replicated between the running processes, because no process holds data another could need.

```mermaid
flowchart LR
    Commit[("Git commit 28e5918<br/>6 files, 913 bytes")]

    subgraph HostA["Host A"]
        CloneA["Working copy"] --> ProcA["node server.js<br/>binds 127.0.0.1:3000"]
    end

    subgraph HostB["Host B"]
        CloneB["Working copy"] --> ProcB["node server.js<br/>binds 127.0.0.1:3000"]
    end

    Commit -- "clone or fetch" --> CloneA
    Commit -- "clone or fetch" --> CloneB

    ProcA -. "no data stream exists between instances" .- ProcB

    Absent["Absent: primary, standby, write-ahead log,<br/>log shipping, quorum, failover promotion"]
    ProcA -. "no implemented edge" .- Absent
    ProcB -. "no implemented edge" .- Absent
```

Each host's instance serves only callers on that host, because the bind address is the literal `127.0.0.1` on `server.js` line 3. Two instances are therefore not replicas of one another in any meaningful sense: they share an identical, read-only program and share no state, so a divergence between them is impossible except by editing source on one host.

| Replication concept | State | Basis |
|---|---|---|
| Primary and replica roles | None | No node is writable, so the roles have nothing to distinguish |
| Logical or physical replication stream | None | No change stream, no WAL, no binlog, no subscriber |
| Replica lag, promotion or failover | None | No standby exists to promote; recovery is a relaunch (§6.1.4.2) |
| Cross-region or cross-zone copy | None | No deployment descriptor, cloud resource or IaC definition in the tree |

**Backup architecture: Git, and only Git.** There is no backup job, schedule, snapshot, dump, export or restore script in the repository, because the only durable state is the tracked source itself.

| Backup concern | Position | Basis |
|---|---|---|
| What must be recoverable | The six tracked files at commit `28e5918` | They define all system behaviour; no runtime data exists to recover |
| Backup mechanism | Version control history | One commit holds the complete, self-sufficient state of the system |
| Backup frequency and retention | Not declared | No schedule, policy or backup artefact appears in the tree |
| Restore procedure and verification | Clone the repository, launch, assert the 14-byte reply | No dependency install or warm-up stands between clone and readiness |
| Recovery point / time objective | RPO zero in the only available sense; RTO is one process launch and one bind | Nothing exists that a restore could fail to reproduce (§6.1.4.2, §5.4.6) |

Ownership of every row in that table rests outside the system: the operator or CI harness owns the copy, the schedule and the restore decision, and §6.1.4.2 records the same division from the resilience side.


### 6.2.3 Data Management

Data management for this system reduces to the lifecycle of its source files, because no runtime data is ever written. The sub-sections below record that reduction for each of the five management concerns, and identify the only version, archive and retrieval mechanisms that exist.

#### 6.2.3.1 Migration Procedures and Versioning Strategy

**No migration mechanism exists.** There is no migrations directory, no ORM with a migration generator, no migration runner, and no schema-version table — nothing records that a change was applied, so nothing could record that it was rolled back.

| Migration concern | State | Evidence |
|---|---|---|
| DDL scripts or schema diffs | None | No `.sql` file, DDL statement or model definition anywhere in the six tracked files |
| Migration runner and ordering | None | No tool, no `scripts` entry beyond the placeholder `test` hook (`package.json` line 7) |
| Applied-version ledger | None | No table, file or journal recording applied changes; the lockfile records packages only |
| Forward and backward pairs, rollback | None | Recovery from a bad change is restoring the file from Git (§5.4.6), not executing a down-migration |
| Seed, fixture or reference data | None | Nothing to seed; `npm ci` leaves the tree unchanged and creates no data directory |
| Environment promotion of schema | None | No environment concept: host and port are source literals (`server.js` lines 3–4) |

**Versioning exists at four independent layers**, and none of them versions data.

| Versioned artefact | Identifier | Where it is fixed |
|---|---|---|
| Package identity | `hello_world` version `1.0.0` | `package.json` line 3, mirrored in the lockfile root entry |
| Lock format | `lockfileVersion` 3 | `package-lock.json` line 4 |
| Source revision | Commit `28e5918`, the only commit in the history | Git history of the checkout |
| Runtime | Not declared | No `engines` field in `package.json`, so behaviour inherits whatever Node defaults the host provides (§5.2.1) |

The consequence for a reader planning change: because there is no stored state, there is no data to migrate, and a "schema change" to this system is a source edit plus a commit. The commit id is the only compatibility lever, and there is no downgrade path other than checking out an earlier file. §5.4.6 records the same position as a recovery property.

#### 6.2.3.2 Archival Policies and Data Lifecycle

**Nothing is archived, because nothing durable is produced.** There is no archive directory, no cold-storage target, no purge job and no time-to-live setting; the full set of data classes is short and none of them is retained by the application.

| Data class | Produced when | Retained by | Lifetime |
|---|---|---|---|
| Request line, headers, query and body | Parsed by the runtime per request | Nobody — the handler never reads `req`, so the parsed data is discarded | Until the socket is closed |
| Response body and headers | Every request | Nobody — the body is a source literal, recomputed rather than stored | Process lifetime, as code |
| Readiness line | Once per successful bind | The supervisor's `stdout` pipe, if one is attached; the application writes no file | Until the pipe is closed or dropped |
| Bind-failure stack trace | Once, on exit code 1 | The supervisor's `stderr` pipe, generated by the runtime | Until the pipe is closed or dropped |
| Per-connection socket state | Per accepted connection | The `node:http` runtime | About 6 s idle, then closed |
| Source, manifests and README | Once, at the commit | Git, outside the application | Indefinite |

**Note on artefact sizes.** The measured sizes are 251 bytes for `package.json`, 247 bytes for `package-lock.json`, 342 bytes for `server.js` and 73 bytes for `README.md`, totalling 913 bytes; `server.js` is the largest file and `package.json` the largest JSON document. The figure of 247 bytes quoted for the largest document in §6.2.2.3 is corrected here.

**Lifecycle stages.** A conventional data lifecycle has four stages; this system implements two, and both concern source rather than data.

| Lifecycle stage | Implemented | How |
|---|---|---|
| Create | Yes | The commit captures the six files; nothing is created at runtime |
| Read and serve | Yes | The process loads the module once and answers from memory |
| Archive | No | No archival tier, no compaction, no export; the dataset is already a single commit |
| Delete or purge | Effectively yes | Terminating the process discards all runtime state, since none of it was ever written |

#### 6.2.3.3 Data Storage, Retrieval and Caching

**The single retrieval mechanism is a memory read of a source literal.** Every store technology a reader might ask about is absent, and the table names each one explicitly so the absence is verifiable rather than assumed.

| Storage or retrieval mechanism | Present | Evidence |
|---|---|---|
| SQL statement execution | No | No SQL text in any file; no driver and no client in the empty install graph |
| Key-value or document lookup | No | No Redis, Mongo or equivalent client; no connection string or bucket name |
| File read or write | No | No `fs`, `node:fs`, `readFile`, `writeFile` or path literal anywhere in `server.js` |
| Object or blob store request | No | No storage SDK, URL or credential in the tree |
| In-memory literal read | **Yes** | `res.end('Hello, World!\n')` on `server.js` line 9 reads a constant from the code segment |

The data flow below traces a request from arrival to reply and shows that it never crosses into a persistence tier; the dotted edges mark the read, write and log operations that a stored-data system would perform and that this one does not.

```mermaid
flowchart TD
    Client["Integration client or probe"]
    subgraph Proc["node server.js - one process, nothing persisted"]
        Parser["node:http parses request head<br/>transformation T-1"]
        Discard["Request discarded unread<br/>transformation T-2, req unused"]
        Body["Literal body in code segment<br/>Hello, World! 14 bytes, T-3"]
        Frame["Runtime frames the response<br/>status, Date, length, T-4"]
        Ready["Readiness line once on stdout<br/>transformation T-5"]
    end
    subgraph Missing["Persistence tier - not provisioned"]
        Rdb["Relational store<br/>no driver, no DDL"]
        Kv["Key-value store or cache<br/>no client"]
        Files["Filesystem or object store<br/>no fs call"]
    end

    Client -- "HTTP/1.1 request" --> Parser
    Parser --> Discard
    Discard -- "input has no effect on the reply" --> Body
    Body --> Frame
    Frame -- "200 text/plain, 14 bytes" --> Client
    Discard -. "no SELECT, no INSERT, no UPDATE" .-> Rdb
    Body -. "no write-back or cache fill" .-> Kv
    Ready -. "no log file or audit record" .-> Files
```

**Caching policies: none are expressed.** No cache exists at any tier, and — importantly — the application does not even enable caching for a body that is entirely constant.

| Cache tier | State | Evidence |
|---|---|---|
| In-process application cache | None | No map, memoisation or lazy initialisation in `server.js`; the body is a literal, so there is nothing to cache |
| HTTP cache validators and directives | None | Measured headers carry only `Content-Type`, `Date`, `Connection`, `Keep-Alive` and `Content-Length`; no `ETag`, `Cache-Control`, `Expires` or `Last-Modified` |
| Conditional request handling | Unsupported | `If-None-Match` and `If-Modified-Since` are ignored, because the handler reads no request header at all |
| Shared cache, CDN or reverse proxy | None in the path | The listener binds the literal `127.0.0.1`, so no intermediary can be placed in front of it |
| Cache invalidation policy | Not applicable | Nothing is cached, so nothing can go stale |

One property is often mistaken for caching and is not: the runtime's keep-alive behaviour. A response carries `Connection: keep-alive` with `Keep-Alive: timeout=5`, and an idle socket is closed after roughly 6 s. That reuses the TCP connection and caches no content — it amortises handshakes for a client that sends repeatedly. §4.7.3 reaches the same conclusion from the state-management side, and §3.5.3 from the storage side.


### 6.2.4 Compliance Considerations

Compliance obligations attach to stored data. This system stores none, so every control in this sub-section resolves to the same root cause: there is no data store over which a control could be exercised.

| Compliance concern | Position in this system | Operational consequence |
|---|---|---|
| Data retention rules | None defined, and none applicable | Nothing outlives the process, so no ageing, purge or legal-hold procedure is required or possible |
| Backup and fault tolerance | No backup exists; fault tolerance is entirely inherited from the runtime | Recovery is a relaunch, not a restore (§6.1.4.2) |
| Privacy controls | No personal data is captured, stored or transmitted | No data-subject request can be served or violated, because no record exists to disclose or erase |
| Audit mechanisms | None | No access trail, no change trail and no timestamped request record is produced |
| Access controls | One control: the loopback bind address, enforced by the kernel | Any local process that can reach the socket is fully authorised |

**Data retention rules: none required.** There is no stored record with an age, so no retention period, expiry rule, purge schedule or deletion-request workflow exists. The only durable objects are the six tracked files, retained indefinitely by version control under the repository owner's policy rather than the application's. A corollary worth stating plainly: because the system cannot delete a record, it also cannot fail to delete one.

**Backup and fault tolerance policies: absent by construction.** No backup schedule, restore runbook, replication factor, snapshot job or RTO/RPO figure is declared anywhere in the tree. Fault tolerance is limited to what `node:http` supplies without configuration — inherited `headersTimeout` of 60 000 ms, `keepAliveTimeout` of 5 000 ms, `requestTimeout` of 300 000 ms and a 16 384-byte header limit — all of which bound misbehaving clients rather than protect stored data. §6.1.4.1 and §5.4.6 own those measurements.

**Privacy controls: nothing to protect, and no egress path.** Privacy exposure is governed by what the system can observe and where it can send it, and both answers are favourable by design rather than by policy.

| Privacy question | Answer | Evidence |
|---|---|---|
| What request data is captured? | None — the handler never reads `req`, so URL, headers, query, cookies and body are parsed by the runtime and then discarded unread | `server.js` lines 6–10; a request declaring a 100-byte body received its reply without the body being buffered |
| What is stored about a caller? | Nothing — no session, no cookie and no identifier | No `Set-Cookie` header measured on any response; no store in the tree |
| Where can data leave the process? | Only back to the socket that sent the request, over loopback | Literal `127.0.0.1` bind; no HTTP client, DNS lookup, broker or SDK imported anywhere |
| What remains to be protected? | Two constants and one literal string | `server.js` lines 3–4 and line 9 |

The absence of any outbound capability is the strongest privacy property the system holds: with no client library in an empty install graph, there is no code path by which a request could be forwarded to a third party. The only text a caller could influence in any output is none, since the reply is a constant; a stack trace on `stderr` is generated by the runtime at start-up, before any request is served.

**Audit mechanisms: none.** The system produces no access log, no change log, no event stream and no record that an interaction happened. The complete audit surface is one unstructured line on `stdout`, and it is written once at start-up rather than once per request.

| Audit requirement | Present | Evidence |
|---|---|---|
| Per-request record (caller, path, status, time) | No | The only log statement is the readiness line on `server.js` line 13; a thousand requests produce the same single line as zero |
| Timestamped, attributable event | No | The line carries no timestamp, level, component or correlation id; the `Date` response header is generated per reply and never recorded |
| Change history for behaviour | Only the Git history, which holds a single commit | `28e5918` is the whole history, so no change can be diffed against a predecessor |
| Tamper resistance or log retention policy | No | Logs are inherited pipes; retention, rotation and protection belong to the supervisor |

**Access controls: one mechanism, host-level.** The application authenticates no caller, authorises no operation, validates no token and holds no credential or secret of any kind. The only barrier is the bind address on `server.js` line 3, which restricts reachability to processes on the same host and is enforced by the kernel rather than by application logic. Consequently the security boundary is host membership: on a shared host, any local user or container in the same network namespace receives a fully authorised `200`, and from any other host the connection is refused. There is no transport encryption (neither `node:https` nor `node:tls` is imported) and, because nothing is at rest, no encryption-at-rest configuration. §5.4.4 owns the full authentication assessment.

**Compliance exposure for a successor system.** No compliance regime requiring retention schedules, data-subject access or erasure, audit trails, encryption at rest or in transit, or role-based access has an implementation surface here. That is a clean position rather than a satisfied one: if a later system introduces a store, every such control must be designed from first principles, because nothing in this checkout — no schema to extend, no migration history to honour, no access-control framework to inherit — carries over.


### 6.2.5 Performance Optimization

Every optimisation in this sub-section addresses a cost the system does not incur. The table records each technique the prompt asks about, whether it applies, and what plays its role — if anything — in the code that exists.

| Optimisation area | Applies | What exists in its place |
|---|---|---|
| Query optimisation | No | No query is constructed; the response is a literal read from the code segment |
| Caching strategy | No | No cache at any tier and no HTTP cache directives |
| Connection pooling | No | No downstream connection to pool; the nearest mechanism is inherited HTTP keep-alive |
| Read/write splitting | No | No read or write operation exists, so there is nothing to route and no node to route to |
| Batch processing | No | One request produces one response; no bulk endpoint, scheduler or queue consumer |

**Query optimisation patterns: none.** There is no query planner to satisfy because there is no query language in the tree and no engine to interpret one. The work a query normally costs — parse, plan, execute, fetch, deserialise — has a single counterpart here, and it is the cheapest available: reading a constant string out of the process's own code segment and writing its 14 UTF-8 bytes to a socket. The handler holds no branch, no loop and no allocation proportional to input, so per-request cost is identical for every caller and every payload (§6.1.3.3). N+1 avoidance, index hints, predicate pushdown, join strategy and result pagination are all inapplicable rather than merely unimplemented.

**Caching strategy: none, at any tier.** §6.2.3.3 documents the evidence in full: no in-process map or memoisation, no `ETag`, `Cache-Control`, `Expires` or `Last-Modified` on any response, and no conditional-request handling because no request header is read. The connection-level behaviour that is sometimes mistaken for caching is keep-alive, which reuses the TCP connection while caching no content. No tuning decision is left open here, since there is no cache to size, warm, invalidate or bound.

**Connection pooling: no pool, because there is no pooled resource.** A pool's whole vocabulary — minimum and maximum size, acquire and idle timeouts, validation query, leak detection, credential rotation — has no counterpart, since the process opens no outbound connection at all. Three related facts complete the picture.

| Pooling concern | State | Evidence |
|---|---|---|
| Downstream pool size, timeouts, health checks | None | No client library in the empty install graph; the sole import is `node:http` |
| Upstream connection reuse | Present, inherited: `Connection: keep-alive` with `Keep-Alive: timeout=5`, idle sockets closed at about 6 s | Measured response headers; §5.2.1 |
| Concurrency ceiling on accepted connections | Unlimited — `maxConnections` and `maxRequestsPerSocket` are unset | No configuration surface in `server.js` |
| libuv thread pool | Never exercised | No filesystem, DNS or crypto work is performed, so the pool carries no load |

**Read/write splitting: not applicable.** Splitting presupposes a write path and a read path against a replicated store. This system has neither: it performs no read against stored data and produces no write of any kind, so there is no statement to classify, no routing rule to author and no replica to direct a read towards. The single node it runs on is both the only reader and the only writer, and neither role does anything.

**Batch processing: absent.** No endpoint accepts a collection, no loop aggregates records, no scheduled or queued workload exists, and no aggregation step runs.

| Batch mechanism | State | Evidence |
|---|---|---|
| Bulk or multi-record request endpoint | None | One URL-independent handler; every path returns the same single reply |
| Scheduler, cron or timer | None | No timer, interval or scheduling call in `server.js` |
| Queue or stream consumer | None | No broker client installed; no topic or subscription reference |
| Aggregation or report generation | None | Nothing is accumulated across requests, so no aggregate could be computed |

**What actually bounds performance.** With every storage-side lever removed, performance is decided by the runtime alone: a single event loop on one core, a constant-cost handler, and inherited limits that bound misbehaving clients rather than protect a store — 60 000 ms `headersTimeout`, 5 000 ms `keepAliveTimeout`, 300 000 ms `requestTimeout` and a 16 384-byte header cap. No benchmark, load test or profiled latency figure exists in the repository, so no performance claim is quantified here; §6.1.3.4 covers capacity planning and §5.4.5 records the absence of any SLA.


### 6.2.6 References

Every statement in this section rests on the tracked files of the checkout at commit `28e5918`, or on probes run against that checkout. No external web source was consulted, and no external dependency documentation was needed, because the repository declares no dependencies.

**Repository files and folders**

- `` (repository root) — flat tree of exactly six files and no sub-folders, establishing that no migrations directory, schema file, data directory, seed script, backup job or deployment descriptor exists anywhere in the repository.
- `server.js` — the only executable artefact, 14 lines and 342 bytes: `require('http')` as the sole import (line 1), the `hostname` and `port` constants (lines 3–4), the three-statement request handler whose `req` argument is never read (lines 6–10), and `server.listen` with its readiness callback (lines 12–14). Establishes the absence of any storage client, query, file I/O, cache, session, credential or configuration read, and fixes the only enforced uniqueness constraint — the exclusive loopback bind.
- `package.json` — 10 lines and 251 bytes: name, version `1.0.0`, description, `main` naming a non-existent `index.js` (line 5), the placeholder `scripts.test` that exits 1 (line 7), author and MIT licence. Establishes that no DB driver or ORM is declared, that no `engines` field pins a runtime, and the one dangling reference in the system.
- `package-lock.json` — 13 lines and 247 bytes: `lockfileVersion` 3, `requires: true`, and a `packages` map whose only entry is the root under key `""`. Establishes that the install graph resolves to zero packages, and is the sole persisted structure documented in the ERD (§6.2.2.1).
- `README.md` — 2 lines and 73 bytes: `# hao-backprop-test` and `test project for backprop integration. Do not touch!`. Establishes the fixture purpose and the immutable-source constraint that makes the absence of persistence deliberate.
- `.blitzyignore.txt` — zero bytes, so no repository path was excluded from the evidence gathered above.
- `test.blitzyignore.txt` — zero bytes, likewise excluding nothing.

**Runtime probes against the checkout**

- `GET /`, `GET /some/deep/path?x=1` and `POST` with a form body, each returning `200 OK` with only `Content-Type: text/plain`, `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5` and `Content-Length: 14` — establishes the total response contract, the absence of every HTTP cache validator and directive, and the absence of `Set-Cookie` and therefore of any session or cookie state.
- A `POST` declaring a body that the handler never buffers, answered immediately — establishes that no request data is captured and therefore that there is no record any store could hold.
- `npm ls --all` printing `hello_world@1.0.0` followed by `└── (empty)` — establishes that the install graph is genuinely zero packages, so no driver, ORM, cache client or connection pool can be present.
- A full-tree keyword scan for SQL, driver, ORM, migration, schema, index, constraint, cache, pool, replica, backup, archive, retention, audit and encryption vocabulary, returning no true match across all six files — establishes the completeness of the absence rather than merely the lack of an obvious hit.

**Cross-referenced specification sections**

§3.5.1–§3.5.4 (storage inventory, persistence strategy, caching and the persisted artefact set), §4.7.2–§4.7.4 (persistence points, caching requirements and transaction boundaries), §5.1.3 (runtime data flow and the absent data stores), §5.2.1 (inherited listener limits), §5.4.2 and §5.4.4 (logging, tracing and access control), §5.4.5 (performance position), §5.4.6 and §6.1.4.2 (disaster recovery and data redundancy), §6.1.3.3–§6.1.3.4 (performance techniques and capacity planning), and §6.1.4.1 (fault tolerance mechanisms).


## 6.3 Integration Architecture

### 6.3.1 Applicability Determination

**Finding: Integration Architecture is not applicable for this system.**

The checkout at commit `28e5918` neither consumes nor is composed of any external system. It declares zero dependencies, opens no outbound connection, has no legacy adapter, no gateway, no broker and no third-party contract. What does exist is a single inbound HTTP/1.1 endpoint on the loopback interface, and a consumer must integrate against it, so this section documents that one contract exhaustively — §6.3.2 for the API surface, §6.3.3 for the message semantics it does and does not implement, §6.3.4 for the external-system position — rather than leaving the absence implicit.

**The four structural facts that decide the finding.** Each is verifiable in the source, not inferred from missing documentation.

| Fact | What the repository shows | Why it settles the finding | Evidence |
|---|---|---|---|
| Zero packages installed | The lock file resolves to a single root entry and `npm ls --all` prints `hello_world@1.0.0` then `└── (empty)` | No SDK, client library, gateway agent, broker driver or identity library can be present, because none is installed | `package-lock.json` lines 6–12; `package.json` has no `dependencies` key |
| One import, and it is a server module | `const http = require('http');` is the only import in the tree | The process has no API through which it could call, subscribe to or publish to anything | `server.js` line 1 |
| One interface, inbound only | A single listener bound to the literal `127.0.0.1:3000`; every method and every path receive the same 14-byte reply | There is no second endpoint, protocol or route to expose as a contract, and no address a remote system could reach | `server.js` lines 3–4, 12; identical `200` measured for `/`, `/api/v1/hello`, `/admin`, `/openapi.json`, `OPTIONS`, `TRACE` |
| No integration artefacts in the tree | Six tracked files at the repository root, no sub-folders | No OpenAPI document, WSDL, AsyncAPI file, gateway route table, message schema or adapter module exists anywhere | `git ls-files`; whole-tree search for `openapi`, `swagger`, `wsdl`, `asyncapi`, `kafka`, `amqp`, `webhook`, `retry` returns no match |

**Why the omission is deliberate rather than unfinished.** `README.md` line 2 declares the checkout a backprop-integration test project and states `Do not touch!`. A fixture of that kind needs one reachable port and one fixed payload; an outbound integration would add credentials, egress paths, partner contracts and failure modes that no probe would exercise. §4.4 reaches the same conclusion from the workflow side, §3.4 from the service inventory, and §6.1.1 from the services view.

**How the prompt's areas resolve for a system with no external integration.** Each area is answered in place as an evidenced absence, so a reader can confirm that no capability is hiding elsewhere in the tree.

| Prompt area | Where answered | Finding in one line |
|---|---|---|
| API design — protocol, authentication, authorization, rate limiting, versioning, documentation | §6.3.2 | One HTTP/1.1 operation exists; authentication, authorization, rate limiting and version negotiation are all absent, and no API document exists in any format |
| Message processing — events, queues, streams, batches, error handling | §6.3.3 | The only event is the runtime's `'request'`; there is no broker, no stream operator, no scheduler and no batch path; error handling is entirely the runtime's parser and timeout policy |
| External systems — third-party patterns, legacy interfaces, gateway, contracts | §6.3.4 | No third-party system, no legacy interface and no gateway are configured; the only contracts are the inbound HTTP reply and the process lifecycle |
| Required diagrams — integration flow, API architecture, message flow | §6.3.4.6, §6.3.2.7, §6.3.3.6 | Three diagrams, plus a sequence diagram of a credential-and-version integration attempt in §6.3.2.8 |

**Scope and reading guide.** Section ownership is split deliberately: the inbound request sequence belongs to §4.4.1, cross-cutting security to §5.4.4, deployment and supervision to §3.6, workflow-level recovery to §4.8, and process-level resilience to §6.1.4. This section owns the integration-facing contract — what a calling system may send, what it will receive, and which integration mechanisms are absent — and does not restate those sections.


### 6.3.2 API Design

The system exposes one API operation and no API tier. There is no gateway, no authentication filter, no authorization check, no limiter, no version router and no schema validator between the socket and the handler; the request the runtime parses is handed straight to a three-statement callback that writes a constant. The sub-sections below specify the protocol precisely enough for a client to integrate against it, then record each conventional API concern as an absence with the measurement that establishes it.

#### 6.3.2.1 Protocol Specifications

**Stack.** HTTP/1.1 over TCP/IPv4 on the loopback interface, in plaintext. Both address components are source literals — `hostname = '127.0.0.1'` and `port = 3000` (`server.js` lines 3–4) — and the listener is created by `node:http` alone (`server.js` line 1). `node:https`, `node:tls` and the HTTP/2 module are never imported, so there is no transport security layer and no second protocol on the port.

**Operation register.** The repository implements exactly one operation, and it is parameterless.

| ID | Accepted request | Reply | Origin |
|---|---|---|---|
| OP-1 | Any path, with or without query string, using `GET`, `HEAD`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS` or `TRACE` | `200 OK`, `Content-Type: text/plain`, body `Hello, World!` + newline (14 bytes) | Application (`server.js` lines 7–9) |
| OP-2 | A method token outside the runtime's method table, e.g. `FOO` | `400 Bad Request`, `Connection: close`, empty body | Runtime parser; handler never invoked |
| OP-3 | Malformed request line, HTTP/2 prior-knowledge preface (`PRI * HTTP/2.0`) or TLS bytes on the port | `400 Bad Request`, `Connection: close`, empty body | Runtime parser |
| OP-4 | Header block larger than 16 384 bytes | `431 Request Header Fields Too Large`, `Connection: close` | Runtime (`http.maxHeaderSize` default) |
| OP-5 | Header block that never terminates | `408 Request Timeout` after 60.1 s, then socket close | Runtime (`headersTimeout` default) |

Only OP-1 reaches application code. The other four are produced by the parser before the handler runs, which is why the application can neither vary them nor add an error envelope to them.

**Response contract.** Every successful reply is composed of three application literals and four runtime-generated fields.

| Field | Value | Produced by |
|---|---|---|
| Status line | `HTTP/1.1 200 OK` | Application sets `200`; runtime writes the reason phrase |
| `Content-Type` | `text/plain` (no charset parameter) | Application, `server.js` line 8 |
| Body | `Hello, World!` followed by one newline, 14 UTF-8 bytes | Application, `server.js` line 9 |
| `Content-Length` | `14` on `GET`/`POST`/`PUT`/`PATCH`/`DELETE`/`OPTIONS`/`TRACE`; absent on `HEAD` and on any HTTP/1.0 reply | Runtime, computed from the bytes written |
| `Date` | RFC 7231 date of the reply | Runtime |
| `Connection` / `Keep-Alive` | `keep-alive` with `timeout=5`, or `close` when the client asked for close, used HTTP/1.0, or the request was rejected | Runtime |

No `Server` header, no `X-Request-Id`, no `X-Powered-By`, no cache validator and no CORS header is ever emitted; the measured header set is exactly the six fields above.

**Protocol capabilities.** Each capability is stated with what a client will actually observe.

| Capability | State | Observed behaviour |
|---|---|---|
| HTTP/1.1 persistent connections | Present, runtime-managed | Idle keep-alive socket closed after roughly 6 s (`Keep-Alive: timeout=5`); second request on the same socket served normally |
| Pipelining | Present, runtime-managed | Two `GET`s written in one packet received two ordered replies; first `Connection: keep-alive`, second `Connection: close` |
| `Expect: 100-continue` | Present, runtime-managed | Runtime writes `HTTP/1.1 100 Continue` unprompted, then the fixed `200` |
| Chunked request bodies | Accepted but never consumed | A `Transfer-Encoding: chunked` body received its reply before the body was read |
| WebSocket upgrade | Not supported | An `Upgrade: websocket` request with a valid `Sec-WebSocket-Key` received the ordinary `200` reply; no `101 Switching Protocols` was sent |
| HTTP/2 | Not supported | Prior-knowledge preface answered `400` |
| TLS | Not supported | A TLS ClientHello on the port answered `400 Bad Request` in plaintext HTTP |
| Content negotiation | Not supported | `Accept: application/json` and `Accept: application/xml` both return `text/plain` with the same 14-byte body |
| Compression | Not supported | No `Content-Encoding` is ever set |
| Conditional requests | Not supported | No `ETag` or `Last-Modified` is emitted, and request conditionals are unread |

**Timing and size boundaries.** No limit is configured in code; all are inherited from the runtime and bound misbehaving clients rather than downstream calls. §5.2.1 records the same values from the component side.

| Boundary | Inherited value | Client-visible effect |
|---|---|---|
| `headersTimeout` | 60 000 ms | A client that never completes its header block waits 60.1 s for a `408` |
| `keepAliveTimeout` | 5 000 ms | An idle persistent connection is closed at about 6.0 s |
| `requestTimeout` | 300 000 ms | Upper bound for a complete request; never reached by the handler |
| `http.maxHeaderSize` | 16 384 bytes | Oversized header blocks receive `431` |
| `maxConnections`, `maxRequestsPerSocket` | Unset (unlimited) | No application-level concurrency or reuse ceiling exists |

#### 6.3.2.2 Authentication Methods

**None.** The application authenticates nothing. `req` is passed to the listener and never read (`server.js` line 6), so no header, cookie, query parameter or certificate can influence the reply; the credential check that would normally gate an operation has no code path in the tree.

| Mechanism | Present | Evidence |
|---|---|---|
| Bearer or OAuth 2.0 access token | No | `Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.e30.x` returned the identical `200`/14-byte reply |
| API key header | No | `X-API-Key: abc123` returned the identical reply |
| HTTP Basic credentials | No | A malformed `Authorization: Basic !!!notbase64` was answered `200`, never `400` or `401` |
| JWT validation or signature check | No | No crypto import, no key material, no `crypto` or `jose` dependency anywhere |
| Mutual TLS / client certificate | Impossible | No TLS listener: `node:https` and `node:tls` are never imported, and a ClientHello is rejected as malformed HTTP |
| HMAC request signing | No | No header is read, so no signature could be verified |
| Session cookie or server-side session | No | `Cookie` ignored; no `Set-Cookie` is ever emitted; no session store exists |
| Credential or secret storage | None | No environment variable, config file or secret literal is read or present |

**The only barrier is network reachability, not authentication.** The listener binds the literal `127.0.0.1` (`server.js` line 3), so the kernel refuses connections from any other host, and any process on the same host is fully authorised. That is a host-level reachability constraint with no identity, no credential and no audit consequence: a successful `401` is unreachable in this system, and a caller cannot present credentials that would change an outcome. §5.4.4 owns the full access-control assessment; §6.2.4 records the same position for stored data.

#### 6.3.2.3 Authorization Framework

**None, and no authorization decision exists to make.** The system defines no principal, no resource owned by a principal and no action to permit or deny, so a framework would have nothing to evaluate. Every path — including administrative-looking and internal-looking paths — receives the same reply, which removes the last place a policy could be enforced.

| Framework element | Present | Evidence |
|---|---|---|
| Roles, groups or claims | No | No identity is established, so no role could be attached |
| Scopes or permissions | No | No operation set exists to scope: one parameterless operation answers every request |
| Policy engine or decision point | No | No policy file, Rego/Cedar document or interceptor in the tree |
| Access-control lists or tenancy | No | No tenant, owner or account concept exists |
| Path- or method-based authorization | No | `/admin`, `/metrics`, `/_internal/config`, `DELETE` and `TRACE` all returned the same `200` as `/` |
| Denial response (`403`) | Unreachable | The handler sets only `200`; the parser emits only `400`, `408` and `431` |

Because authorization is absent, `TRACE` succeeds where most deployments refuse it, and `OPTIONS` returns the ordinary body rather than an allowance list. Neither is a policy choice expressed in code — no method filter exists — so a consumer must not read these replies as permission grants. The effective authorization boundary is the same one described in §6.3.2.2: host membership, enforced by the kernel, identical for every caller on the machine.

#### 6.3.2.4 Rate Limiting Strategy

**None is implemented, and none could be triggered.** There is no counter, window, bucket, quota or client identity to key a limit on, and no status the system can return to signal one.

| Limiter concept | State | Evidence |
|---|---|---|
| Fixed-window, sliding-window or token-bucket counter | None | No counter, timer or mutable state in `server.js`; the handler closes over nothing mutable |
| Per-client identity to key a limit on | None | No header or address is read, so no caller can be distinguished |
| `429 Too Many Requests` path | Unreachable | Only status the application sets is `200` (`server.js` line 7) |
| `Retry-After` or `RateLimit-*` header | Never emitted | Measured header set contains none of them |
| Quota or plan configuration | None | No config file, environment read or gateway policy in the tree |

**Measured throughput behaviour.** 300 sequential requests completed in 1.554 s — process-spawn overhead of `curl` included — with 300 `200` responses and no throttling; 50 concurrent requests all returned `200`. Nothing in the system observes request volume, so a caller can drive it as hard as the host allows and will never be told to slow down.

**What plays the limiter's role, and why it is not one.** Three inherited runtime properties bound socket occupancy rather than request rate: the 60 000 ms `headersTimeout` evicts a client that stalls mid-header (the closest protection to a slow-client attack), the 5 000 ms `keepAliveTimeout` recycles idle connections, and the single event loop serialises handler execution. None of these counts requests, none returns a throttling status, and none can be tuned from application code. §6.1.3.4 records the capacity-planning consequences.

#### 6.3.2.5 Versioning Approach

**No version negotiation of any kind.** The version of the API is not expressible in a request: no path segment is parsed, no header is read and no query parameter is interpreted, so every addressing convention a client might try resolves to the same fixed operation.

| Versioning mechanism | Present | Evidence |
|---|---|---|
| URI path version segment | No | `/v1/hello`, `/api/v1/hello`, `/api/hello` and `/2.0/hello` all returned the identical `200`/14-byte reply |
| Query parameter version (`?version=`) | No | The query string is never read; `/nonexistent?q=1` answered identically to `/` |
| Custom media type or `Accept-Version` header | No | `Content-Type` is the fixed literal `text/plain`; `Accept` is ignored |
| Deprecation or sunset headers | No | No `Deprecation`, `Sunset` or `Link` header is emitted |
| Version exposed on the wire | No | No `X-Api-Version`, no version in the body, no `Server` header |

**The version identifiers that do exist are not on the wire.** `package.json` line 3 declares package version `1.0.0`, `package-lock.json` line 4 declares `lockfileVersion` 3, and Git records commit `28e5918`. All three are build-time or source-control metadata; a client cannot observe any of them, and none of them influences a reply.

**Consequence for consumers.** Compatibility is by convention rather than by contract: the reply a client receives today is the reply it must keep receiving, because it has no way to request an older behaviour. Changing the contract therefore means a source edit plus a commit — which `README.md` line 2 prohibits — and there is no side-by-side version to migrate towards. §6.2.3.1 records the same four version layers from the persistence angle.

#### 6.3.2.6 Documentation Standards

**No API documentation exists in any format.** Every documentation artefact an integration consumer would look for is absent, and the requests that would retrieve one return the Hello payload instead.

| Documentation artefact | Present | Evidence |
|---|---|---|
| OpenAPI / Swagger document | No | `/openapi.json` and `/swagger.json` returned `200 text/plain` with the 14-byte body |
| Browsable API reference (Swagger UI, Redoc, `/docs`) | No | `/docs` and `/api-docs` returned the same body; no static asset directory exists |
| AsyncAPI, JSON Schema, GraphQL SDL or Postman collection | No | No such file among the six tracked files; no `.yaml`, `.yml` or schema file in the tree |
| README API reference, `docs/` folder or changelog | No | `README.md` is two lines; the root has no sub-folders |
| Inline annotation standard (JSDoc, TSDoc) | No | `server.js` carries no comment of any kind |

The only documentation in the repository is `README.md` — a title and the sentence `test project for backprop integration. Do not touch!` (`README.md` lines 1–2) — plus the source itself. For a consumer, the authoritative contract is therefore the measured wire behaviour: the tables in §6.3.2.1 are the specification, and `Content-Length: 14` with `Content-Type: text/plain` is the closest thing to a schema the system offers. There is no contract-test, schema-lint or documentation gate in the repository either; `scripts.test` in `package.json` line 7 is npm's placeholder that exits 1 unconditionally.

#### 6.3.2.7 API Architecture Diagram

The diagram shows the complete API path that exists and places the entire middleware tier beside it as an unconnected block, so a reader can see that nothing sits between the socket and the handler.

```mermaid
flowchart LR
    Client["Integration client or probe<br/>curl, CI job, host browser"]

    subgraph Proc["node server.js - single process"]
        direction TB
        Sock[("Loopback TCP socket<br/>127.0.0.1:3000")]
        Parser["node:http parser<br/>framing and method validation"]
        Handler["Inline listener<br/>server.js lines 6-10"]
        Reply["Fixed reply<br/>200, text/plain, 14 bytes"]
        Sock --> Parser --> Handler --> Reply --> Sock
    end

    subgraph Absent["API tier components - all absent"]
        direction TB
        Gw["API gateway or reverse proxy"]
        Authn["Authentication<br/>no token, key or certificate"]
        Authz["Authorization<br/>no role, scope or policy"]
        Limit["Rate limiter<br/>no counter, no 429"]
        VerRouter["Version router<br/>no path or header version"]
        Schema["Request validation<br/>no parameter, body never read"]
    end

    Client -- "HTTP/1.1 request, any method and any path" --> Sock
    Sock -- "response bytes" --> Client
    Client -. "no implemented edge" .-> Gw
    Gw -. "no implemented edge" .-> Authn
    Authn -. "no implemented edge" .-> Handler
    VerRouter -. "no implemented edge" .-> Handler
    Limit -. "no implemented edge" .-> Handler
    Schema -. "no implemented edge" .-> Handler
```

The solid path is short enough to state in one sentence: bytes arrive on one socket, the runtime frames them, three statements run, the reply goes back. The dashed edges terminate on the handler and enter it from nowhere, which is the point — each named component would have to be a code artefact, and no such artefact exists in the six-file tree. §5.2.4 shows the complementary internal wiring of the same process, and §6.1.2.4 places it in the services view.

#### 6.3.2.8 Integration Handshake Sequence

The sequence below is the integration handshake a client would perform against a conventional authenticated, versioned API, annotated with what this system actually does at each step. It is the flow a consumer's onboarding checklist would exercise, and it shows why that checklist degenerates to a single probe.

```mermaid
sequenceDiagram
    autonumber
    participant C as Integration client
    participant K as Host TCP stack
    participant P as node:http parser
    participant H as Inline handler
    C->>K: connect to 127.0.0.1:3000
    C->>P: GET /api/v1/resource with Authorization Bearer token
    Note over P: No TLS handshake, no key lookup,<br/>no route match attempted
    P->>H: request event emitted, req never read
    Note over H: No token validation, no scope check,<br/>no quota counter, no version branch
    H-->>C: 200 OK, text/plain, Hello, World!
    C->>P: same path with no credentials at all
    P->>H: request event emitted
    H-->>C: byte-identical 200 reply
    Note over C,H: Credentials and version prefix changed nothing
```

| Onboarding step | Conventional mechanism | What happens in this system |
|---|---|---|
| Credential exchange | Token endpoint, key issue, certificate enrolment | Nothing to call; no identity issuer exists |
| Authenticated call | Credential presented and verified per request | Reply independent of any credential presented |
| Version selection | Path segment, media type or header pin | Prefix ignored; reply is version-independent |
| Contract validation | Schema or sandbox probe compared to a specification | Consumer asserts the status, `Content-Type` and 14-byte body directly |
| Failure rehearsal | Forced `401`, `403`, `429` and `5xx` cases | None reachable; only parser `400`/`408`/`431` and connection refusal |

§4.4.1 documents the same exchange from the workflow angle without the credential and version attempts, and §4.6.3 records the authorization checkpoint position for workflow validation.


### 6.3.3 Message Processing

The system processes no messages in any integration sense. It has no broker, no topic, no stream operator, no scheduler and no batch window; it emits no application event and consumes none. What it does have is one synchronous request–response exchange, framed and policed entirely by the Node.js HTTP runtime. The sub-sections below specify that exchange's semantics and record each message-processing mechanism as a measured absence.

#### 6.3.3.1 Event Processing Patterns

**The only event in the system is the runtime's `'request'` event.** `http.createServer((req, res) => …)` (`server.js` line 6) registers one anonymous listener on that event and the module registers nothing else: no `'error'` listener, no `'upgrade'`, no `'connect'`, no `'close'`, no signal handler. Nothing is published, nothing is consumed asynchronously, and no state changes as a result of any event.

| Pattern | Present | Evidence |
|---|---|---|
| Publish/subscribe or topic fan-out | No | No `EventEmitter` in application code; no `emit(`, `subscribe` or `publish` token anywhere in the tree |
| Event notification or webhook emission | No | No outbound client; `/proc/<pid>` held only the listening socket after roughly 400 requests |
| Event-carried state transfer | No | The reply carries no state — it is a source literal, identical for every event |
| Event sourcing or audit log of events | No | No store, no append-only file, and one `stdout` line per process rather than per request |
| CQRS or process manager / saga | No | No command model, no state machine, no compensating action |
| Change-data-capture or domain events | No | No data store to capture from and no domain model to emit |
| Scheduled or timer-driven events | No | No `setTimeout`, `setInterval`, `setImmediate`, cron expression or scheduler call in `server.js` |

A consequence worth stating for an integrator: because ~400 requests produced exactly one `stdout` line and zero `stderr` bytes, the system emits no telemetry, no completion notification and no failure event. A harness has nothing to subscribe to and must poll the HTTP contract or read the single readiness line. §4.4.3 records the same finding from the workflow side.

#### 6.3.3.2 Message Queue Architecture

**No queue architecture exists** — no broker product, no client library, no producer, no consumer, no queue or topic declaration, and no queueing semantics at the application level. The install graph resolves to zero packages, so a broker client cannot be present even accidentally.

| Queue element | State | Evidence |
|---|---|---|
| Broker product (Kafka, RabbitMQ, SQS, NATS, Redis Streams, IBM MQ) | None | Whole-tree search for `kafka`, `rabbit`, `amqp`, `sqs`, `nats`, `mqtt`, `broker` returns no match |
| Producer or consumer implementation | None | No publish, send, subscribe, poll or acknowledge call exists in the tree |
| Topic, queue or subscription declaration | None | No configuration file, no channel name, no binding |
| Delivery guarantees, ordering, acknowledgement, visibility timeout | Not applicable | No message is ever enqueued, so no guarantee could be stated |
| Dead-letter queue, poison-message handling, redelivery | None | No failure branch exists to route a message to a DLQ |
| Broker connection, credentials or endpoint | None | No host, port, URI or credential for any broker appears anywhere |

The nearest queue-like behaviour in the running system belongs to the operating system and the runtime, not to the design: the kernel's TCP accept backlog holds pending connections for the listener, and the HTTP runtime buffers socket read and write data. Neither is a message queue — both are transient, connection-scoped and unobservable to a client — and neither survives a socket close. §5.1.3 records the same absence from the data-flow side.

#### 6.3.3.3 Stream Processing Design

**No stream processing is implemented in application code.** `req` is a `Readable` and `res` a `Writable` supplied by the runtime, but the handler never reads the first and writes the second exactly once and ends it (`server.js` lines 7–9); no `pipe`, no `data` handler, no `async` iteration and no transform appears anywhere.

| Stream element | State | Evidence |
|---|---|---|
| Application stream operators (`pipe`, `Transform`, `pipeline`) | None | No stream API reference in `server.js`; no `node:stream` import |
| Request-body consumption | None | A `Transfer-Encoding: chunked` body was answered before being read; a declared `Content-Length` was never awaited |
| Backpressure handling | None, and never needed | With no consumer of `req`, no `pause`/`resume`/`drain` logic can exist; unread payload is discarded by the runtime when the response ends |
| Streaming or chunked responses | None | Every reply is a single fully materialised 14-byte body with a computed `Content-Length`; no `Transfer-Encoding` is emitted |
| Windowing, watermarking, checkpointing, exactly-once state | Not applicable | No stream, no state and no checkpoint exists to define them |

The practical consequence is favourable for a fixture and worth stating precisely: because no request payload is ever buffered by application code, memory per connection stays flat even for a client that declares a body it never finishes sending, and a slow or stalled upload cannot stall the handler. Pipelining and connection reuse are handled by the runtime (§6.3.2.1); the application contributes neither.

#### 6.3.3.4 Batch Processing Flows

**No batch path exists.** There is no bulk endpoint, no scheduled job, no accumulator, no flush window and no job ledger; each request is answered and forgotten, and no work is deferred.

| Batch mechanism | State | Evidence |
|---|---|---|
| Bulk or multi-record endpoint | None | One path-independent handler; every request produces one fixed reply |
| Scheduler, cron entry or timer | None | No timer construct and no external scheduler descriptor in the tree |
| Accumulator or buffer flushed on a window or threshold | None | The handler holds no state between invocations, so nothing could accumulate |
| Bulk import, export or reconciliation job | None | No file read or write, no store, no report generation |
| Job status, batch identifier or completion notification | None | No identifier is emitted and no status endpoint exists |

This matters to an integration plan in one specific way: a consumer cannot amortise work by submitting a collection, cannot ask for the result of a previous submission, and cannot rely on any deferred processing to make progress. Everything the system will ever do is determined inside the single event-loop turn that follows request framing.

#### 6.3.3.5 Error Handling Strategy

**Error handling is entirely the runtime's, with no application layer above it.** `server.js` contains no `try`, no `catch`, no `if`, no `process.on('uncaughtException')` and no `'error'` listener — a whole-tree search confirms the absence of every conditional and exception construct. So the error taxonomy is exactly the set of failures `node:http` produces, plus one fatal start-up failure that nothing handles.

| Error class | Emitted by | Client-visible result | Recovery path |
|---|---|---|---|
| Unknown method token, malformed request line, HTTP/2 preface, TLS bytes | Runtime parser, before the handler | `400 Bad Request` with `Connection: close`, empty body | None; caller must correct the request; process unaffected |
| Header block over 16 384 bytes | Runtime size limit | `431 Request Header Fields Too Large`, connection closed | None; caller must shorten headers |
| Header block never completed | Runtime `headersTimeout` (60 000 ms) | `408 Request Timeout` at 60.1 s, socket closed | None; caller must retry from a new connection |
| Client abort or connection reset, including mid-header | Kernel and runtime socket layer | No reply; socket torn down | Absorbed silently; 32 forced aborts left the process serving with empty `stderr` |
| Port 3000 already bound at start-up | Runtime `'error'` event with no listener registered | No readiness line; stack trace on `stderr`; exit code 1 | External relaunch by operator or CI harness; no in-process retry or fallback port |
| Uncaught exception inside the handler | Nothing would catch it | Would terminate the process | No such path exists today: the handler performs no I/O and holds no branch |
| Downstream timeout, upstream `5xx`, retry exhaustion | — | Not applicable | No downstream call exists, so no retry, backoff, circuit breaker or fallback body could apply |

**What the strategy deliberately omits.** There is no error envelope (no JSON or structured body on any failure), no correlation identifier to tie a failure to a caller, no retry, no backoff, no dead-letter path and no compensating action; there is also no idempotency key mechanism, because the operation is inherently idempotent — repeating a request cannot change any state, since no state exists. An integrator must therefore treat failures as transport-level facts: a refusal means the process is gone, and a `4xx` means the client's own framing was rejected. §4.8 owns the workflow-level recovery procedure and §6.1.4.1 the resilience view of the same mechanisms.

#### 6.3.3.6 Message Flow Diagram

The diagram traces every message path the system supports — one synchronous request, one reply, two runtime-generated rejections — and shows that no produce, consume, stream, batch or retry edge leaves the handler.

```mermaid
flowchart TD
    Start(["Client sends request bytes"]) --> Parse{"Parser validates request line,<br/>method token and header size"}
    Parse -- "invalid token, oversize headers,<br/>HTTP/2 preface or TLS bytes" --> Reject["400 or 431 from the runtime<br/>Connection close, empty body"]
    Parse -- "valid framing" --> Handler["Inline listener runs three statements"]
    Handler --> Cont{"Expect 100-continue<br/>on the request?"}
    Cont -- "yes" --> Interim["Runtime writes 100 Continue first"]
    Cont -- "no" --> Body
    Interim --> Body["200 text/plain, 14-byte body written"]
    Body --> Done(["Reply returned on the same socket"])

    subgraph AbsentPath["No message-processing path exists"]
        Broker["Broker, topic or queue"]
        Stream["Stream operator or pipeline"]
        Batch["Scheduler, batch window or job"]
        Dlq["Retry, backoff or dead-letter queue"]
    end

    Handler -. "no produce or consume edge" .-> Broker
    Handler -. "no stream edge" .-> Stream
    Handler -. "no batch edge" .-> Batch
    Reject -. "no retry edge" .-> Dlq
```

Read top to bottom, every branch terminates at the caller within the same socket session. The four nodes in the dashed block are the components a message-oriented design would place around the handler; no solid edge reaches any of them, and none of their names appears in the tracked tree.


### 6.3.4 External Systems

The system has no external systems. It calls none, is called by none over a network, and is registered with no gateway, broker or identity provider. The external surface is limited to three host-local relationships: a client process connecting to the loopback socket, a supervisor launching and terminating the process, and the host kernel providing the TCP stack. The sub-sections below document each external-system concern as an evidence-backed absence, then state the two contracts that remain binding on anyone integrating with it.

#### 6.3.4.1 Third-Party Integration Patterns

**No third-party integration exists in any pattern.** The install graph is empty, so no vendor SDK, connector or client library is present; the sole import is the Node built-in `http` module (`server.js` line 1), and that module is used only to create a server, never to issue a request.

| Integration pattern | Present | Evidence |
|---|---|---|
| Synchronous outbound request/response to a third-party API | No | No HTTP client, no `http.request`, no `fetch`, no `axios`, no socket write outside the response stream |
| Asynchronous callback or webhook delivery | No | No outbound call of any kind; no URL, endpoint or retry policy in the tree |
| Scheduled polling of a partner system | No | No timer or scheduler construct exists to poll on |
| File-based exchange or ETL feed | No | No `fs` import, no file read or write, no watched directory |
| Embedded vendor SDK or connector | No | Zero packages in the lock file; `npm ls --all` prints `└── (empty)` |
| Identity federation with an IdP | No | No OAuth, SAML, OIDC or token endpoint reference anywhere |
| Payment, messaging, notification or observability SaaS | No | No API key, endpoint or vendor name in the tree |

Process evidence supports the static finding: after roughly 400 requests the process held exactly one socket, a `LISTEN` entry on `127.0.0.1:3000` with no peer, so no client connection had ever been opened. §3.4 records the same zero-service position from the technology-stack side.

#### 6.3.4.2 Legacy System Interfaces

**No legacy interface is implemented or consumed.** There is no adapter layer, no translation or mapping module, and no protocol other than HTTP/1.1 anywhere in the tree.

| Legacy interface kind | State | Evidence |
|---|---|---|
| SOAP/XML web service with WSDL | None | No `.wsdl`, `.xsd` or XML file; no XML parser import |
| EDI (X12, EDIFACT) or fixed-width flat file | None | No data file, no layout definition, no parser |
| FTP, SFTP or shared-directory drop | None | No client library in the empty install graph; no path literal in code |
| Direct database link, ODBC/JDBC bridge or stored procedure | None | No driver, no connection string, no SQL text |
| Message-queue bridge or enterprise service bus | None | No broker client; no queue or topic declared (§6.3.3.2) |
| CORBA, RPC or screen-scraping adapter | None | No protocol client beyond `node:http`, and that only as a server |

The consequence for a modernisation programme is that nothing here is a legacy dependency in the technical sense: the repository is a self-contained Node.js script with a single commit history (`28e5918`), so there is no inherited interface, no data format and no adapter to preserve or retire.

#### 6.3.4.3 API Gateway Configuration

**No gateway, proxy or ingress exists, and none could front the listener without a source change.** The repository contains no gateway configuration and no deployment descriptor of any kind: no `Dockerfile`, Compose file, Kubernetes manifest, Helm chart, Ingress resource, nginx or Envoy configuration, API-gateway definition or infrastructure-as-code file.

| Gateway capability | Configured | Why not |
|---|---|---|
| Route or upstream definition | No | There is no descriptor to hold one, and the only upstream is a hard-coded `127.0.0.1:3000` |
| TLS termination or certificate management | No | `node:https`/`node:tls` are never imported; a TLS ClientHello on the port is answered `400` |
| Authentication or quota offload | No | No gateway agent, plugin or policy file exists in the tree |
| Request/response transformation, header injection, CORS | No | No middleware layer; measured replies carry no injected or CORS headers |
| Access logging, tracing or metrics collection at an edge | No | No edge exists; the application emits one start-up line and nothing per request |

The binding constraint is the loopback bind itself. Because `hostname` is the literal `127.0.0.1` (`server.js` line 3), a gateway — whether on another host or in another container — cannot reach the listener, so an integrator must connect from the same machine and cannot place a managed front door in the path. §6.1.2.3 records the same consequence for load balancing.

#### 6.3.4.4 External Service Contracts

**There is no external service contract** — no partner agreement, no SLA, no rate-limit or availability commitment, no data-processing term and no authentication agreement. What binds a consumer instead is the observed behaviour of two interfaces, both of them unilateral and both documented here as the contract of record.

| Contract ID | Provider and consumer | Terms | Evidence |
|---|---|---|---|
| `IC-1` Inbound HTTP interface | Process as provider; client or probe on the same host as consumer | Any method, any path; `200` with `Content-Type: text/plain` and a 14-byte body; keep-alive idle close near 6 s; `408` at 60 s for an unterminated header block; no authentication required | `server.js` lines 6–12; measured raw responses |
| `IC-2` Process lifecycle interface | Process as provider; operator or CI harness as consumer | One `stdout` readiness line after a successful bind; exit code 1 plus a `stderr` stack trace on bind failure; default signal disposition with exit 143 on `SIGTERM` | `server.js` lines 12–14; measured start-up, bind conflict and `SIGTERM` |

| Contract dimension | Position | Basis |
|---|---|---|
| Availability or uptime commitment | None stated; availability is binary — the socket answers or the connection is refused | No SLA, SLO or KPI appears in the repository |
| Rate, quota or volume commitment | None | No limiter, no quota, no usage plan (§6.3.2.4) |
| Data handling or privacy terms | None needed — no request data is captured and nothing leaves the process | `req` never read; no outbound client (§6.2.4) |
| Change notification or deprecation notice | None; the implicit policy is immutability under `README.md` line 2 | No changelog, no version exposed on the wire (§6.3.2.5) |
| Support or escalation path | Not defined | No contact, owner or runbook recorded in the tree |

The asymmetry is deliberate for a fixture: the consumer holds all the risk and all the assertion logic, while the provider makes no promise beyond what the runtime does by default. Any integration test built on this system should therefore assert `IC-1` structurally — status, media type and exact 14-byte body — rather than treat the reply as a negotiated service response.

#### 6.3.4.5 External Dependency Register

The complete set of external dependencies is short and contains no third-party service. Each entry is either supplied by the host platform or is the consumer itself.

| Dependency | Category | Version observed | Evidence |
|---|---|---|---|
| Node.js runtime | Platform — executes the only source file | v22.23.5 on the probe host; no `engines` field, so no version is declared or enforced | `server.js` line 1; `package.json` has no `engines` |
| npm CLI | Build and launch tooling — resolves the empty install graph and substitutes the default start command | 11.21.3 observed; lock format `lockfileVersion` 3 | `package-lock.json` line 4; `npm start` runs `node server.js` |
| Git | Source distribution — the only durable artefact transport | Commit `28e5918`, single commit, six files | Git history of the checkout |
| Host kernel TCP/IP and loopback interface | Infrastructure — provides bind, accept and refusal semantics | Platform-supplied, unversioned | `server.js` lines 3–4, 12; bind conflict raises `EADDRINUSE` |
| Consuming client, probe or CI harness | Client system — supplies all assertion and retry logic | Not declared in the repository | No client code in the tree; loopback-only reachability |

| Dependency class not present | Confirmation |
|---|---|
| Cloud provider service (compute, storage, queue, secret manager) | No SDK, credential, endpoint or IaC file in the tree |
| Identity provider or authorisation server | No token endpoint, no client registration, no OIDC discovery URL |
| Broker, cache or database as a service | Empty install graph; no connection string anywhere |
| Observability, APM or error-reporting SaaS | No agent, DSN, API key or exporter in the tree |
| Package registry at run time | Nothing is fetched: `npm ci` reports `up to date` with zero packages |

#### 6.3.4.6 Integration Flow Diagram

The diagram places the only integration inside the host and leaves every external system unconnected, which is the accurate picture of this system's integration landscape.

```mermaid
flowchart LR
    subgraph Host["Host - the whole integration landscape"]
        Probe["Integration probe or test client"]
        Harness["Operator or CI harness"]
        Kernel["Host kernel TCP stack"]
    end

    subgraph Proc["node server.js - one process, one port"]
        Listen[("127.0.0.1:3000<br/>LISTEN")]
        Handler["Fixed reply<br/>200, text/plain, 14 bytes"]
        Stdio["stdout readiness line<br/>stderr and exit status"]
    end

    subgraph Ext["External systems - none connected"]
        Saas["Third-party SaaS or cloud API"]
        Legacy["Legacy system or mainframe"]
        Gw["API gateway or reverse proxy"]
        Broker["Broker, queue or event bus"]
        Idp["Identity provider"]
    end

    Probe -- "HTTP/1.1 request" --> Kernel
    Kernel --> Listen
    Listen --> Handler
    Handler -- "response bytes" --> Kernel
    Kernel -- "response" --> Probe
    Harness -- "spawn, read readiness, SIGTERM" --> Stdio
    Listen -. "no outbound edge" .-> Saas
    Listen -. "no outbound edge" .-> Legacy
    Listen -. "no outbound edge" .-> Gw
    Listen -. "no outbound edge" .-> Broker
    Listen -. "no outbound edge" .-> Idp
```

Every solid edge stays inside the host rectangle: the probe reaches the process through the local kernel, and the harness reaches it through stdio and signals. The five external systems are drawn to make the absence explicit — no solid edge leaves the host, and the process holds no outbound socket at all, which the single `LISTEN` entry in its file-descriptor table confirms. §5.1.4 records the same integration-point inventory from the architecture side.


### 6.3.5 References

Every statement in this section rests on the six tracked files of the checkout at commit `28e5918`, on probes run against that checkout on Node v22.23.5, or on measurements already recorded in the cross-referenced sections. No external web source was consulted, and none was needed, because the repository declares no dependency and integrates with no external system.

**Repository files and folders**

- `` (repository root) — flat tree of exactly six files and no sub-folders, establishing that no gateway descriptor, OpenAPI or AsyncAPI document, broker configuration, adapter module, deployment manifest or infrastructure file exists anywhere in the repository.
- `server.js` — the only executable artefact (342 bytes, 14 lines): `const http = require('http')` as the sole import (line 1), the `hostname = '127.0.0.1'` and `port = 3000` literals (lines 3–4), the three-statement request listener whose `req` argument is never read (lines 6–10), and `server.listen` with its readiness callback (lines 12–14). Establishes the single inbound operation, the fixed response contract, the absence of authentication, authorization, rate limiting, version routing, routing of any kind, error handling and outbound calls, and the loopback-only bind that prevents any gateway from fronting it.
- `package.json` — 251 bytes, 10 lines: name `hello_world`, version `1.0.0` (line 3), `main` naming an absent `index.js` (line 5), the placeholder `scripts.test` that exits 1 (line 7), author and MIT licence; no `dependencies`, no `engines`, no `start` script. Establishes the empty dependency graph at the manifest level, the package version that is the only version identifier in the system, and the absence of any declared runtime platform version.
- `package-lock.json` — 247 bytes, 13 lines: `lockfileVersion` 3 (line 4), `requires: true`, and a `packages` map whose only entry is the root under key `""` (lines 6–12). Establishes that the install graph resolves to zero packages, therefore that no client library, broker driver, gateway agent or identity SDK can be present.
- `README.md` — 73 bytes, two lines: `# hao-backprop-test` and `test project for backprop integration. Do not touch!` (line 2). Establishes the fixture purpose and the immutability constraint that makes the absent integration architecture and the unversioned wire contract deliberate rather than unfinished.
- `.blitzyignore.txt` — zero bytes, so no repository path was excluded from the evidence gathered above.
- `test.blitzyignore.txt` — zero bytes, likewise excluding nothing.

**Runtime probes against the checkout** (Node v22.23.5, listener on `127.0.0.1:3000`)

- `GET /` with no credential, with `Authorization: Bearer …`, with `X-API-Key` and `Cookie`, and with a malformed `Authorization: Basic !!!notbase64` — all returned the identical `200 OK`, `Content-Type: text/plain`, `Content-Length: 14`, body `Hello, World!`; establishes that no authentication method exists and that no `401` is reachable.
- Twelve paths — `/v1/hello`, `/api/v1/hello`, `/api/hello`, `/2.0/hello`, `/openapi.json`, `/swagger.json`, `/docs`, `/api-docs`, `/health`, `/metrics`, `/admin`, `/_internal/config` — each returned `200` with the same 14-byte `text/plain` body; establishes the absence of routing, of version segments, of authorization-protected paths and of any API documentation endpoint.
- Methods `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS` and `TRACE` all returned `200` with the 14-byte body, while the invented token `FOO` returned `400 Bad Request` with `Connection: close`; establishes that the accepted method set is the runtime's parser table rather than an application allow-list.
- `Accept: application/json` and `Accept: application/xml` requests, and an `OPTIONS` preflight carrying `Origin` and `Access-Control-Request-Method`, returned the same reply with zero `Access-Control-*` headers; establishes the absence of content negotiation and of CORS handling.
- 300 sequential requests completed in 1.554 s and 50 concurrent requests, all answered `200`, with no `Retry-After` or `RateLimit-*` header on any reply; establishes the absence of rate limiting and of any throttling signal.
- Raw-socket probes: two `GET`s written in one packet received two ordered replies (pipelining); a `Transfer-Encoding: chunked` request body was answered before being read; `Expect: 100-continue` produced a runtime-generated `100 Continue` followed by the fixed `200`; a WebSocket upgrade carrying `Sec-WebSocket-Key` and `Sec-WebSocket-Version: 13` received the ordinary `200` and no `101`; an HTTP/2 prior-knowledge preface and a TLS ClientHello each received `400 Bad Request` with `Connection: close`. Establishes exactly which protocol capabilities exist and that none is provided by application code.
- Process evidence after roughly 400 requests: stdout held exactly one line (the readiness line) and stderr zero bytes, so nothing is logged per request or per failure; `/proc/<pid>/fd` held exactly one socket, whose matching entry in `/proc/<pid>/net/tcp` is `LISTEN` on `127.0.0.1:3000` with no peer, so no outbound connection was ever opened; `SIGTERM` ended the process under default disposition with exit status 143 and no shutdown output.
- Measured response header set, on both credentialed and anonymous requests: `Content-Type`, `Date`, `Connection`, `Keep-Alive`, `Content-Length` — no `Server`, `X-Request-Id`, `X-Powered-By`, `ETag`, `Last-Modified` or CORS header.
- Header-size and stalled-header behaviour (`431` above 16 384 bytes; `408` at 60.1 s) is quoted from the probes recorded in §5.2.1 and §4.5.2 against the same checkout.

**Cross-referenced specification sections**

§1.2.1 (no enterprise integrations), §3.4 (zero third-party services), §3.6 (deployment and supervision), §4.4.1–§4.4.3 (inbound HTTP interaction, data flow, absent event and batch sequences), §4.5.2 (inherited timing constraints), §4.6.3 (authorization checkpoints), §4.8 (workflow-level error handling and recovery), §5.1.3–§5.1.4 (runtime data flow, integration points), §5.2.1 (listener limits and response framing), §5.4.4 (access control), §6.1.1–§6.1.4 (services applicability, communication, scalability, resilience), and §6.2.3.1–§6.2.4 (version layers, lifecycle and compliance position).


## 6.4 Security Architecture

### 6.4.1 Applicability Determination

**Finding: Detailed Security Architecture is not applicable for this system.**

The checkout at commit `28e5918` implements no authentication, no authorization, no session, no cryptographic operation, no secret, no audit trail and no transport encryption. It is a single 14-line CommonJS script that answers every request with one constant string, and `README.md` line 2 declares it a backprop-integration test fixture with the instruction `Do not touch!`. A security architecture would have no asset to protect, no principal to identify, no permission to evaluate and no data to encrypt, so this section records that position as an evidenced absence, states which standard practices do apply, and specifies the three required diagrams against the controls that actually exist.

**The four structural facts that decide the finding.** Each is verifiable in the source rather than inferred from absent documentation.

| Fact | What the repository shows | Why it settles the finding | Evidence |
|---|---|---|---|
| No security code of any kind | A 45-term keyword scan across all six files for authentication, token, session, cookie, credential, password, secret, crypto, TLS, hash, RBAC, role, permission, policy, audit, CSRF, CORS, sanitisation and configuration vocabulary returned two hits, both false positives | No identity provider, verifier, policy engine, cipher suite or logger is present, so there is no control to architect | Whole-tree `git grep`; only matches are `package.json` line 9 `"author": "hxu"` (matched `auth`) and `server.js` line 13 `console.log` (matched `log`) |
| One import, and it is a server module | `const http = require('http');` is the only import in the tree; `node:https`, `node:tls` and `node:crypto` are never referenced | There is no API in the process through which a credential could be verified, a token signed, a key unwrapped or a session stored | `server.js` line 1 |
| The request is never inspected | The handler's `req` argument is unused: no header, cookie, query, body, path or method is read | No input reaches a decision, so no authentication or authorization decision exists to enforce | `server.js` lines 6–10; byte-identical `200` replies measured for anonymous, Bearer, Basic, API-key, cookie and forwarded-header requests |
| Zero dependencies | The lock file resolves to a single root entry and `npm audit` reports `total: 0` | No crypto, JWT, helmet, CORS, passport, rate-limiter or logging library can be present, because none is installed | `package-lock.json` lines 6–12; `npm ls --all` prints `└── (empty)`; `npm audit --json` reports `{info:0,low:0,moderate:0,high:0,critical:0,total:0}` |

**Why the omission is deliberate rather than unfinished.** The fixture's purpose is to prove that a process starts, binds a known port and returns a known payload. Authentication would add a credential store, a verification path, a rotation procedure and a failure mode that no probe would exercise; authorization would add a policy artefact with nothing to permit or deny; TLS would add certificate provisioning while the listener stays on loopback. §5.4.4 reaches the same conclusion from the cross-cutting angle, §6.3.2.2 and §6.3.2.3 from the integration-contract angle, and §6.2.4 from the stored-data angle.

**Standard security practices followed instead.** The security posture of this system is the set of properties its design gives for free, plus the operational practices its operator must supply. Both are listed so a reader can see exactly what is covered and by what.

| Practice area | Measure in force | Basis |
|---|---|---|
| Reachability control | The listener binds the literal `127.0.0.1` (`server.js` line 3), so the kernel refuses every off-host peer; a connection to the host's LAN address fails immediately | Measured `ECONNREFUSED` (curl exit 7) against `100.64.48.20:3000`; the sole socket in the process's file-descriptor table is the loopback `LISTEN` entry |
| Data minimisation | `req` is never read, so no header, cookie, query or body is captured, logged or stored; the reply is a compile-time literal | `server.js` lines 6–10; a request declaring a 100-byte body is answered before the body is buffered |
| Absence of secret material | No environment variable, configuration file, key, certificate, token or password literal exists anywhere in the tree | Import and configuration scan: `process.env`, `argv`, `dotenv` and `config` all return no match |
| Supply-chain discipline | The install graph is empty and audited: `npm ls --all` resolves nothing and `npm audit` reports zero vulnerabilities at every severity | `package-lock.json`; `npm audit` |
| No egress channel | The sole import is used only to create a server; the process holds one listening socket and opens no outbound connection | `server.js` line 1; `/proc/<pid>/net/tcp` shows only the `LISTEN` entry with no peer |
| Source integrity | One commit (`28e5918`) holds the complete system, so any behavioural change is visible as a diff; `README.md` line 2 forbids edits | Git history; `README.md` |
| Host hardening (operator-owned) | Run the process as an unprivileged user, keep the bind literal on loopback, and restrict filesystem access to the checkout | Not expressible in the code: `server.js` performs no privilege drop, no capability reduction and no user switch, so the listener holds whatever privileges its launcher had |

**How the prompt's areas resolve for a system with no security surface.** Each is answered in place as a precise, evidenced absence, because a reader must be able to confirm that no capability is hidden elsewhere in the tree.

| Prompt area | Where answered | Finding in one line |
|---|---|---|
| Authentication — identity, MFA, sessions, tokens, passwords | §6.4.2 | No identity is established and no credential is accepted: the same `200` is returned whether a request carries a valid-looking Bearer token, a malformed Basic header, a cookie or nothing at all |
| Authorization — RBAC, permissions, resource authorization, enforcement points, audit | §6.4.3 | Every path and every method the parser accepts is authorized identically; `/admin`, `TRACE` and `/_internal/config`-style paths receive the fixture's reply, and nothing is recorded |
| Data protection — encryption, keys, masking, secure transport, compliance controls | §6.4.4 | Plaintext HTTP/1.1 on loopback, no cipher or key in the tree, no data captured that could need masking, and no egress path for data to leave by |
| Required diagrams — authentication flow, authorization flow, security zones | §6.4.5, §6.4.6, §6.4.7 | Three diagrams show the flow that exists and place every conventional security stage beside it as an unreachable block |
| Policy tables, control matrix, compliance | §6.4.8, §6.4.9 | A policy register, a control matrix and a threat-and-regime applicability assessment, each grounded in measured behaviour |

**Scope and reading guide.** Section ownership is split deliberately. Cross-cutting authentication, authorization and logging belong to §5.4.4 and §5.4.2; the wire-level credential and authorization contract belongs to §6.3.2.2 and §6.3.2.3; stored-data compliance, privacy and audit position to §6.2.4; transport and deployment constraints to §3.6; and process-level resilience to §6.1.4. This section owns the security architecture view — the policy register, the control state, the trust boundaries and the diagrams — and does not restate those sections.


### 6.4.2 Authentication Framework

The authentication framework of this system consists of one control and no identity operations. The control is the loopback bind address, enforced by the kernel; the identity operations are all absent. The sub-sections below state each conventional element as a measured absence, name what plays its role — where anything does — and record the policy that governs its re-introduction.

The single measurement that fixes the whole sub-section is this: `GET /` with no credential, with `Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.e30.sig`, with `X-API-Key: abc123` and `Cookie: session=deadbeef; role=admin`, and with the malformed header `Authorization: Basic !!!notbase64` each returned byte-identical responses — `HTTP/1.1 200 OK`, `Content-Type: text/plain`, `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14`, body `Hello, World!`. A `401` status is unreachable in this system, because the only status the application sets is `200` (`server.js` line 7) and the runtime's parser emits only `400`, `408` and `431`.

#### 6.4.2.1 Identity Management

**No identity is established, and no identity store exists.** There is no user directory, no account record, no subject identifier, no tenant and no claim of any kind in the tracked tree. The handler never reads `req`, so even a header explicitly named as an identity carrier is parsed into `req.headers` and then discarded when the response ends.

| Identity concern | Present | Evidence |
|---|---|---|
| Identity provider or user directory (LDAP, OIDC, SAML, database of accounts) | No | No such client in the empty install graph; no endpoint, realm or discovery URL anywhere in the tree |
| Subject identifier asserted per request (header, cookie, query, mTLS CN) | No | All five credential styles probed produced the identical reply; `req` is never dereferenced |
| Identity propagation to downstream systems | Not applicable | The process makes no outbound call, so there is no downstream hop to propagate to |
| Anonymous or guest handling | Implicit and total | Every caller is anonymous; there is no other class of caller |

**The loopback address is not an identity.** The bind literal `127.0.0.1` (`server.js` line 3) restricts *reachability*, not *who* the caller is. Every process sharing the host's network namespace is indistinguishable from every other, so a test harness, an unrelated daemon and an interactive user all present the same — empty — identity. This is why the design cannot be described as "trusted local callers": there is no caller model at all, only a network-namespace boundary.

**Policy governing change.** The repository's immutability constraint (`README.md` line 2) means identity cannot be introduced by configuration — there is no configuration surface to introduce it into. Any future identity management would require a source change, an identity provider, a credential store and a per-request verification step, and each of those would arrive as the first of its kind rather than as an extension of something present.

#### 6.4.2.2 Multi-Factor Authentication

**Not applicable, because there is no first factor.** MFA composes two or more independent credential classes over an identity that has already been asserted; with no credential accepted and no identity asserted, there is no factor to strengthen and no enrolment record to which a second factor could attach.

| MFA element | Present | Basis |
|---|---|---|
| Primary credential (password, key, certificate, assertion) | No | No credential is read or verified (`§6.4.2.4`) |
| Second factor (TOTP, push, WebAuthn, hardware token) | No | No TOTP secret, no authenticator registration, no public-key credential, no challenge endpoint |
| Enrolment, recovery codes, factor reset workflow | No | No user record exists to enrol against or reset |
| Step-up authentication for sensitive operations | No | No operation is classed as sensitive: `GET` and `TRACE` on any path receive the same reply |

The evaluative summary is that a reader must not treat the absence of MFA as a gap to be closed by adding a factor; the prerequisite abstraction — an identity with credentials — does not exist, and adding it is the larger of the two changes.

#### 6.4.2.3 Session Management

**No session exists at any tier.** No session is created, no identifier is generated, no `Set-Cookie` header is ever emitted, and no store holds server-side session state. `req` is never read, so an inbound `Cookie` header is not parsed and cannot be correlated with anything.

| Session concern | State | Evidence |
|---|---|---|
| Cookie issuance | None | Header inventory of a reply contains no `Set-Cookie`; grep for `set-cookie`, `www-authenticate`, `strict-transport-security`, `x-content-type-options`, `x-frame-options`, `content-security-policy`, `referrer-policy`, `permissions-policy`, `x-request-id` and `server:` returned zero matches |
| Session identifier generation and validation | None | No random source, no HMAC, no signing key, no comparison of any kind in `server.js` |
| Server-side session store | None | No map, no cache, no datastore and no file write; the module holds two constants and one server handle |
| Session expiry, renewal, revocation, logout | Not applicable | Nothing to expire, renew or revoke; the nearest lifecycle is the TCP socket, closed after roughly 6 s idle |
| Cross-site request forgery exposure | Not applicable in substance | No cookie, no ambient credential and no state-changing operation exist, so a forged request would be indistinguishable from a legitimate one and would achieve the same constant reply |

**Keep-alive is not a session.** A reply carries `Connection: keep-alive` with `Keep-Alive: timeout=5`, and an idle socket is closed at about 6.0 s. That is runtime-managed TCP connection reuse with no identifier, no server-side state and no authentication meaning attached to it; treating it as a session would attribute statefulness the process does not have.

#### 6.4.2.4 Token Handling

**No token is issued, accepted, validated, stored or rotated.** The credential carriers most commonly used by HTTP APIs were each presented and each was ignored: a well-formed three-part Bearer token, an API-key header, a session cookie carrying a `role=admin` claim, and a deliberately malformed Basic credential all produced the identical `200`.

| Token concern | Present | Evidence |
|---|---|---|
| Token issuance or authority endpoint | No | No endpoint exists other than the fixed reply; every path returns it, including `/token`-style paths |
| JWT parsing, signature verification, claim inspection | No | `node:crypto` is never imported, no key material exists, no JWT library is installed |
| Token storage server-side | No | No store, no cache and no file write in the tree |
| Transport of a token over a protected channel | No protected channel | The port does not speak TLS: a ClientHello written to it was answered `HTTP/1.1 400 Bad Request` in plaintext |
| Expiry, revocation, rotation, key identifiers | Not applicable | No token exists whose lifetime or signature could be managed |
| Replay protection or nonce tracking | Not applicable | Nothing is compared against a prior value, because nothing is recorded |

**Policy governing change.** Because no verification path exists, a token presented to this service has no security meaning: a caller cannot gain privilege by forging one, but equally cannot authenticate by holding a valid one. Any future token handling would have to bring its own verification, key management and clock discipline, none of which the checkout supplies.

#### 6.4.2.5 Password Policies

**No password policy applies, because no password, secret or credential of any kind exists in the system.** No account is provisioned, no hash is computed, no salt is generated and no comparison is performed; `node:crypto` is never imported and the install graph contains no hashing library.

| Policy element | State | Consequence |
|---|---|---|
| Credential strength rules (length, complexity, blocklist) | Not applicable | No credential is stored or verified, so there is nothing to constrain |
| Hash algorithm and work factor (Argon2id, bcrypt, scrypt, PBKDF2) | None applied | No stored verifier exists; no algorithm is selected, configured or versioned |
| Rotation, expiry and reuse history | Not applicable | Nothing to rotate or compare against history |
| Lockout and throttling after failed attempts | None | 200 sequential requests carrying distinct invalid Bearer tokens each returned `200`; no `401`, no `429`, no `Retry-After`, no lockout counter |
| Committed-secret hygiene | Satisfied trivially | The keyword scan found no key, token, password or environment read anywhere in the tree, so no secret is exposed through the repository |

**The standing policy for this fixture** is therefore a prohibition rather than a configuration: no credential, key or token may be added to the tracked files, because the checkout has no safe storage for one — no environment-variable read, no secret manager client, no encryption key and no file outside source control. `§6.4.4.2` records the same position as the key-management policy.


### 6.4.3 Authorization System

No authorization decision exists in this system, and none could be expressed. The process defines no principal, no resource owned by a principal and no action to permit or deny; the handler holds no branch, so there is no code path in which a decision could be made. What exists instead is a degenerate access model: a single anonymous principal with every permission, reachable only from the host. The sub-sections below document each conventional authorization element against that model, and record the one enforcement point that is real.

#### 6.4.3.1 Role-Based Access Control

**No roles, no role assignments and no role store.** RBAC requires a subject to bind to a role; with no identity established (`§6.4.2.1`) there is no subject, and the whole model collapses to one implicit role with unrestricted rights.

| RBAC element | Present | Evidence |
|---|---|---|
| Role catalogue (admin, operator, reader, service) | None | No role name appears in the tree; the `role=admin` cookie value sent during probing was ignored |
| Subject-to-role assignment | None | No identity and no assignment record exist |
| Role-to-permission mapping | None | No permission set exists to map onto a role (`§6.4.3.2`) |
| Role resolution per request | Not implemented | `req` is never read, so a role claim could not be extracted even if one were sent |

**The effective model, stated precisely.** Every reachable caller holds the same authority: the ability to receive a constant string. That authority is not granted by a policy but by the kernel's decision to accept a loopback connection. The consequence for a reader evaluating risk is that role design is not a deferred task but an inapplicable one — there is no operation whose permitted set differs between roles, because there is only one operation and it is parameterless.

#### 6.4.3.2 Permission Management

**No permission set, no grant, revoke or delegation interface, and no administrative surface.** Permission management presupposes a catalogue of operations to grant; the system exposes exactly one operation (any method, any path, one fixed reply), so the catalogue has a single member that every caller already holds.

| Permission concern | State | Basis |
|---|---|---|
| Operation catalogue and scope definitions | None | One path-independent handler; no scope string, no route table, no method allow-list in application code |
| Grant, revoke, delegation and approval workflows | None | No write path, no store and no administrative endpoint |
| Effective-permission computation | Not applicable | With one caller class and one operation, every computation would return the same result |
| Privilege separation between operations | None | `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS` and `TRACE` all return the same `200`, so no method carries distinct authority |

**Method acceptance is the parser's decision, not a permission.** A token outside the runtime's method table (for example `FOO`) is rejected with `400 Bad Request` before the handler runs, while `TRACE` — which most deployments refuse — succeeds. Both outcomes come from `node:http` framing rules; neither is an expression of policy, and a consumer must not read the `TRACE` reply as a granted permission.

#### 6.4.3.3 Resource Authorization

**There are no protected resources and no per-resource authorization outcome.** The reply is identical for `/`, `/admin`, `/metrics`, `/_internal/config`, `/secret-admin?token=abc` and every other path, which removes the last place a resource-level decision could be observed.

| Request class probed | Authorization outcome | Evidence |
|---|---|---|
| Root and arbitrary paths (`/`, `/some/deep/path?x=1`) | `200` with the 14-byte body | `server.js` lines 6–10 |
| Administrative-looking paths (`/admin`, `/_internal/config`) | Identical `200`; the leading path segment has no meaning | Measured |
| Every accepted method, including `TRACE` and `OPTIONS` | Identical `200` | Measured |
| Requests asserting privilege (`Cookie: role=admin`, `Authorization: Basic` admin credentials, `X-Forwarded-For` spoofing) | Identical `200`; the claims are not consulted | Raw-socket probe |
| Denial paths (`401`, `403`, `429`) | Unreachable | The handler sets only `200`; the parser emits only `400`, `408` and `431` |

**No concept of resource ownership or tenancy exists.** There is no tenant, account, owner or namespace dimension in the code or in any configuration, so no row-level or object-level rule could be written. The single "resource" the system has is the socket itself, and its authorization rule is the bind address.

#### 6.4.3.4 Policy Enforcement Points

**One enforcement point exists, and it is outside the application.** The candidate enforcement points in the request path are few enough to enumerate exhaustively; the table records which of them performs a security decision.

| Candidate enforcement point | Performs a decision | Basis |
|---|---|---|
| Host kernel / network namespace boundary | **Yes** — admits loopback peers, refuses all others | Bind to literal `127.0.0.1` (`server.js` line 3); off-host connection refused (curl exit 7) |
| `node:http` parser | Framing only — rejects an unknown method token, an oversized header block or an unfinished header block | `400`, `431`, `408` measured; none is an identity or permission decision |
| Application middleware or interceptor | **Nothing to decide** — no middleware layer exists | No middleware construct, no route table and no policy hook in `server.js` |
| Handler (`server.js` lines 6–10) | No | Sets `200`, one header and one literal body; reads nothing from `req` |
| External policy engine or gateway | No | No gateway descriptor, policy file, agent or SDK in the tree; a loopback listener cannot be fronted from another host |

**The enforcement boundary is therefore host membership.** Any process on the host that can open a TCP connection to `127.0.0.1:3000` is fully authorized; any process elsewhere is refused before HTTP is spoken. This makes the security perimeter a property of the operating system and the deployment, not of the code — which is why the operator-owned practices in `§6.4.1` (unprivileged launch user, filesystem permissions, host firewall, keeping the bind literal) carry the entire burden.

#### 6.4.3.5 Audit Logging

**No audit trail is produced.** The complete logging implementation is one unstructured statement executed once per process: `console.log(\`Server running at http://${hostname}:${port}/\`)` (`server.js` line 13). After 270+ requests across anonymous, credentialed, malformed, TLS, HTTP/2, pipelined and forced-abort probes, the process's `stdout` held exactly that one line and `stderr` held zero bytes.

| Audit event class | Recorded | Evidence |
|---|---|---|
| Authentication success or failure | No | No authentication occurs (`§6.4.2`); no per-request log statement exists |
| Authorization decision or denial | No | No decision is made (`§6.4.3.4`); nothing is emitted per request |
| Administrative or configuration change | No | No configuration surface exists, and the sole change channel is a Git commit |
| Process start, stop and bind failure | Partially | One readiness line on a successful bind; a bind failure produces the runtime's `stderr` stack and exit code 1; `SIGTERM` ends the process with no shutdown record |
| Request metadata (caller, path, method, status, time) | No | The handler writes nothing; the `Date` response header is generated per reply and never recorded |

**Attributes absent from the one line that exists.** It carries no timestamp, no severity level, no component field, no request or correlation identifier and no structured encoding, so it cannot be aggregated, filtered or correlated with an external clock without the reader's own instrumentation. Retention, rotation and tamper protection belong entirely to whatever supervisor captures the pipe; the application writes no file and holds no log destination.

**The security consequence, stated plainly.** A request that is refused at the kernel leaves no trace in the application; a request that is served leaves no trace either. Detection of unusual volume, credential probing or path scanning must therefore be performed outside this process — by a host-level monitor observing socket connections — because nothing inside it observes, counts or reports caller behaviour.


### 6.4.4 Data Protection

Data protection in this system is settled by three properties: it holds no data at rest, it captures no data from requests, and it emits no data other than a compile-time constant. The only data that crosses the process boundary is the request head the runtime parses for framing and the 14-byte reply. The sub-sections below record the encryption, key-management, masking, transport and compliance-control position against that inventory, including the one genuine exposure: the reply travels in plaintext.

#### 6.4.4.1 Encryption Standards

**No encryption is performed, configured or required.** No cipher suite is selected, no key length is chosen, no hash function is used and no `node:crypto` call exists — the module is available in the runtime but never imported (`server.js` line 1 imports `http` and nothing else).

| Data state | Protection | Basis |
|---|---|---|
| In transit between client and process | None — plaintext HTTP/1.1 over the loopback interface, no TLS layer | A TLS ClientHello written to port 3000 was answered `HTTP/1.1 400 Bad Request` in plaintext; `node:tls` and `node:https` are never imported |
| At rest in a store | Not applicable — no store exists | No database driver, no cache client, no file write; `§6.2.3.3` |
| In process memory | Not applicable — the only resident values are two address constants and one body literal | `server.js` lines 3–4, 9 |
| In logs | Not applicable — no request data is logged | One readiness line per process, `§6.4.3.5` |
| Key material or certificates | None present | No key, certificate, keystore or PEM block anywhere in the six tracked files |

**Two facts make the absence proportionate, and one makes it conditional.** Proportionate: the payload is the public constant `Hello, World!` and the channel never leaves the host, so there is no confidentiality, integrity or non-repudiation requirement that cleartext violates. Conditional: the guarantee is entirely the bind address. If `hostname` were ever changed from the literal `127.0.0.1` to a routable address, the service would become an unauthenticated cleartext endpoint — and because `node:https` is not imported, TLS could not be enabled by configuration; it would require a source change to swap the listener module.

**Standard that would apply on change.** Should this service ever carry a non-public payload or leave loopback, the applicable baseline would be TLS 1.2 minimum with TLS 1.3 preferred, AEAD cipher suites only, and HSTS on any routable origin. None of these is configured today; `strict-transport-security` is absent from the measured header set, as are `content-security-policy`, `x-content-type-options`, `x-frame-options`, `referrer-policy` and `permissions-policy`.

#### 6.4.4.2 Key Management

**There is no key to manage.** No symmetric key, asymmetric key pair, certificate, signing secret, HMAC key or password exists in the repository, and no mechanism exists to receive one at run time: `process.env`, `argv`, `dotenv` and any configuration read return no match across all six files.

| Key-management concern | State | Evidence |
|---|---|---|
| Key generation, storage and escrow | None | No key material in the tree; no generation call |
| Key distribution to the process | No channel | No environment variable read, no config file, no secret-manager client in the empty install graph |
| Rotation, expiry and revocation | Not applicable | Nothing to rotate; no versioned key identifier exists |
| Certificate lifecycle (issue, renew, staple) | Not applicable | No TLS listener exists to bind a certificate to |
| Exposure of secrets through source control | None found | The 45-term keyword scan found no credential, token, password or API-key literal; `package.json` line 9 `"author": "hxu"` is the only near-match and is an author name |

**The standing policy is a prohibition, and it is enforceable by inspection.** Because the checkout has no secret storage, no environment read and no file outside source control, any credential committed here would be permanent and public. The rule that follows is that no secret may enter the tracked files, and that a future integration requiring one must first acquire a delivery mechanism — an environment read or a client for a secret store — which does not exist today.

#### 6.4.4.3 Data Masking Rules

**No masking rule applies, because the system neither captures nor emits variable data.** The reply body is a source literal (`server.js` line 9) and the header values are two literals plus runtime-generated framing fields, so no caller-supplied or personal value can appear in any output.

| Data class | Captured by the process | Present in output | Masking required |
|---|---|---|---|
| Request line, path, query string | No — parsed by the runtime, never read by the handler | No | None |
| Headers (including `Authorization`, `Cookie`, `X-Forwarded-For`) | No — parsed into `req.headers`, discarded unread | No | None |
| Request body | No — a request declaring a 100-byte body was answered before it was buffered | No | None |
| Response body | Not applicable — constant `Hello, World!` | Yes, unchanged and identical for every caller | None |
| Response headers | Runtime framing only (`Date`, `Content-Type`, `Connection`, `Keep-Alive`, `Content-Length`) | Yes | None |
| Log output | Only the readiness line, which contains two source constants | Yes, once per process | None |

**Two consequences are worth recording for a reviewer.** First, there is no PII anywhere in the system to mask: no field, no store and no log entry can hold a personal value, so a data-subject request would have nothing to act on. Second, there is no reflection surface at all — the handler never echoes an input, so the usual masking-adjacent risk of echoed parameters, stack traces containing request data, or error envelopes quoting caller input does not arise. The only error text the system ever emits is the runtime's own start-up stack on `stderr`, generated before any request is served; `§6.3.3.5` records the full error taxonomy.

#### 6.4.4.4 Secure Communication

**The only communication channel is plaintext and host-local.** The listener is bound to the literal `127.0.0.1` on port `3000` (`server.js` lines 3–4), speaks HTTP/1.1 with no encryption and no authentication, and cannot be reached from another host or fronted by a gateway.

| Communication control | State | Evidence |
|---|---|---|
| Transport encryption (TLS/HTTPS) | None | ClientHello answered `HTTP/1.1 400 Bad Request`; `node:https` and `node:tls` never imported |
| Mutual TLS or client certificate authentication | None | No TLS layer exists, so no certificate is ever requested |
| Host restriction | **Enforced** — loopback literal | Connecting to the host's LAN address on port 3000 failed with curl exit 7 |
| Host-header validation (DNS-rebinding defence) | None | `Host: evil.example` returned the ordinary `200` reply; the header is never read |
| CORS policy | None configured | An `OPTIONS` preflight carrying `Origin` and `Access-Control-Request-Method` returned the ordinary reply with zero `Access-Control-*` headers |
| Security response headers | None | Zero matches for HSTS, CSP, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy` and `Server` |
| Outbound egress | Impossible | Sole import used only as a server; the process held one listening socket and no outbound connection |

**The residual risk is worth stating precisely, because it is the one exposure this system has.** A browser on the host can be induced by a page from any origin to send requests to `http://127.0.0.1:3000`, and the server will answer each one with `200`, since no `Host` allow-list and no `Origin` check exist. The mitigating facts are that no credential travels with those requests, no state changes as a result, and the reply's contents are a public constant — so the practical impact is limited to confirming that the fixture is running. It would become materially worse only if authentication or state were added without also adding `Host` validation and CORS policy.

#### 6.4.4.5 Compliance Controls

**Every data-protection control resolves to the same root cause: there is no data store and no captured data over which the control would be exercised.** The table records each control, its status, and the property that settles it; `§6.4.9` covers regime applicability and the obligations that remain.

| Data-protection control | Status | Settling property |
|---|---|---|
| Data classification and inventory | Satisfied trivially | Two address constants and one body literal constitute the whole data inventory |
| Purpose limitation and minimisation | Satisfied by design | `req` is never read, so nothing beyond the request head is observed and nothing is retained |
| Retention and deletion | Not applicable | No record outlives the process; termination discards all runtime state |
| Encryption in transit | Not implemented | Plaintext HTTP on loopback only — acceptable while host-local, invalid the moment the bind address changes |
| Encryption at rest | Not applicable | Nothing is written; `§6.2.3.3` |
| Access control over captured data | Not applicable | No captured data exists; the only access control is the bind address |
| Breach detection and notification | Not implemented | No logging, no monitoring and no data to exfiltrate; detection must come from a host-level monitor |
| Third-party data sharing | Impossible | No outbound capability exists anywhere in the tree |

**The contractual position follows from the technical one.** With no personal data processed, no processor relationship and no cross-border transfer, a data-processing agreement, a records-of-processing entry or a transfer-impact assessment would have no subject matter. The compensating obligation is the reverse of the usual one: because nothing is stored, the fixture also cannot satisfy a retention obligation, an audit request or a deletion request by any means other than "there is no record" — which is a truthful and complete answer only for as long as the design stays as it is.


### 6.4.5 Authentication Flow Diagram

The diagram traces a request from connection to reply along the path that exists, and places every authentication stage a conventional design would insert beside it as an unreachable block. The solid path is the whole authentication flow of this system: the kernel admits a loopback peer, the runtime frames the request, the handler writes a constant. The dashed edges terminate on stages that would have to be code artefacts, and none of their names appears in the tracked tree.

```mermaid
flowchart TD
    Caller(["Caller on the host: curl, test harness, browser, any local process"]) --> Conn["TCP connect to 127.0.0.1:3000"]
    Conn --> Reach{"Kernel check: peer address<br/>inside the loopback range?"}
    Reach -- "no, request from another host" --> Refused["ECONNREFUSED<br/>no HTTP status, no log record"]
    Reach -- "yes, any local process" --> Accepted["Socket accepted<br/>node:http parses request head"]
    Accepted --> Cred{"Credential presented<br/>on the request?"}
    Cred -- "none at all" --> Handler
    Cred -- "Bearer, Basic, API key,<br/>cookie, client certificate" --> Parsed["Value stored in req.headers<br/>req is never read"]
    Parsed --> Handler["Inline listener, server.js lines 6-10<br/>status 200, text/plain, 14-byte body"]
    Handler --> Reply(["Identical 200 reply<br/>whichever credential was sent"])

    subgraph AbsentAuthn["Authentication stages - all absent"]
        direction TB
        IdP["Identity store or user directory"]
        Verify["Credential verification<br/>no crypto, no key material"]
        Mfa["Second factor, OTP, WebAuthn"]
        Session["Session store and Set-Cookie"]
        Token["Token issue, signature check, expiry"]
    end

    Parsed -. "no implemented edge" .-> Verify
    Verify -. "no implemented edge" .-> IdP
    Verify -. "no implemented edge" .-> Mfa
    Verify -. "no implemented edge" .-> Session
    Verify -. "no implemented edge" .-> Token
```

**Reading the flow step by step.** Each row states what a conventional authenticated service does at that point and what this system does instead.

| Step | Conventional mechanism | What happens here |
|---|---|---|
| Reach the listener | TLS handshake, then HTTP | Plaintext TCP connect; no handshake, no certificate exchanged |
| Establish the peer | Network admission control at a gateway | Kernel refuses non-loopback peers; a local process is admitted with no identity |
| Present a credential | Bearer token, API key, session cookie, client certificate | Value lands in `req.headers` and is never dereferenced; a malformed credential is not even rejected |
| Verify the credential | Signature check, hash comparison, key lookup | Nothing is verified; no hash, key or comparison exists in the tree |
| Establish a session | Session identifier issued and stored server-side | No `Set-Cookie` is emitted; no session record exists |
| Authorise the operation | Policy decision against the principal | Not reached — `§6.4.6` covers the authorization flow |
| Serve the request | Personalised or protected response | Constant `200` with a 14-byte body, identical for every caller |

**The two branches that matter operationally.** The refusal branch produces no HTTP status and no application record: an off-host caller receives `ECONNREFUSED` and the process emits nothing, so the event is visible only to a host-level observer. The admission branch produces no credential check at all: the first and only gate is the address the kernel saw, which is why `§6.4.1` classifies host membership as the system's sole access control.


### 6.4.6 Authorization Flow Diagram

The authorization flow has one real decision point and it belongs to the HTTP parser: whether the method token is one the runtime recognizes. Everything the parser accepts reaches the handler unchanged, and every stage a policy-driven service would place between them is drawn as an unreachable block.

```mermaid
flowchart TD
    Req(["Request arrives on an accepted socket"]) --> Parse{"Method token in the<br/>runtime parser table?"}
    Parse -- "no, e.g. FOO" --> P400["400 Bad Request<br/>Connection close, empty body"]
    Parse -- "GET POST PUT PATCH<br/>DELETE OPTIONS TRACE" --> Identify["Principal identification stage"]

    subgraph AbsentAuthz["Authorization stages - all absent"]
        direction TB
        Principal["Principal: no identity, no role, no tenant"]
        Policy["Policy decision point<br/>no policy file, no Rego or Cedar"]
        Scope["Permission and scope table"]
        Enforce["Policy enforcement point<br/>no interceptor or middleware"]
        Denial["401, 403 or 429 denial paths"]
    end

    Identify -. "no implemented edge" .-> Principal
    Principal -. "no implemented edge" .-> Policy
    Policy -. "no implemented edge" .-> Scope
    Scope -. "no implemented edge" .-> Enforce
    Enforce -. "no implemented edge" .-> Denial

    Identify -- "passes through unchanged" --> Handler["Inline listener runs unconditionally<br/>server.js lines 6-10"]
    Handler --> Ok["200 OK, text/plain, 14-byte body<br/>for every path, including /admin and TRACE"]
    Ok --> Trail(["Reply returned<br/>no audit record written"])
```

**Reading the flow step by step.** The right-hand column of the table is the complete set of authorization outcomes the system can produce.

| Step | Conventional mechanism | What happens here |
|---|---|---|
| Determine the principal | Session or token resolved to a subject with roles | No principal: no identity is established (`§6.4.2.1`) |
| Resolve the requested resource | Route matched to a protected object or action | No route match; the path is never read, so `/admin` and `/` are the same request |
| Evaluate policy | Decision point returns permit or deny | No policy engine, policy file or rule set exists |
| Enforce the decision | Enforcement point allows, or returns `401`/`403` | No enforcement point exists; the handler runs unconditionally |
| Restrict method or rate | Method allow-list, quota, `429` | Methods are the parser's table, not a policy; no limiter exists |
| Record the decision | Audit entry with principal, resource, outcome | Nothing is written; the process emits no per-request output |
| Respond | Authorised payload, or a denial envelope | Constant `200` with the 14-byte body |

**Two behaviours that a reviewer must not misread as policy.** `TRACE` succeeds on this service, where most deployments refuse it — that is the parser's method table, not a granted permission. And an unknown token such as `FOO` returns `400` before the handler runs, which is framing validation with no relationship to the caller's authority. Neither branch consults a principal, and neither writes an audit record, so the audit column of the table is empty for every outcome.


### 6.4.7 Security Zone Diagram

The zone diagram partitions the deployment into four trust zones and marks the single boundary that is enforced. Zones 0 and 3 are drawn to make their separation explicit: the off-host network cannot reach the listener at all, and the data zone holds only literals. The one solid boundary crossing is from local processes into the listening socket, and it carries no credential.

```mermaid
flowchart LR
    subgraph ZoneNet["Zone 0 - Off-host network: untrusted and unreachable"]
        Remote["Remote host, container or scanner"]
        Gateway["Gateway, proxy or ingress<br/>cannot front a loopback literal"]
    end

    subgraph ZoneHostKernel["Zone 1 - Host kernel boundary: the only control"]
        LocalProc["Other local users and processes<br/>same network namespace"]
        subgraph ZoneProc["Zone 2 - Process zone: no internal controls"]
            Socket[("127.0.0.1:3000<br/>LISTEN, plaintext HTTP")]
            Handler["Handler: no authn, no authz,<br/>no validation, no rate limit"]
            Stdio["stdout readiness line<br/>stderr stack on bind failure"]
        end
    end

    subgraph ZoneData["Zone 3 - Data: literals in the code segment"]
        Literals["hostname, port and the 14-byte body<br/>no store, no secret, no PII"]
    end

    Remote -. "refused by bind address<br/>ECONNREFUSED" .-> Socket
    Gateway -. "no route to a loopback listener" .-> Socket
    LocalProc -- "accepted and fully authorised" --> Socket
    Socket --> Handler
    Handler --> Literals
    Handler --> Stdio
```

**Zone register.** Each zone is stated with its contents, the control that separates it from its neighbour, and the measurement that establishes the separation.

| Zone | Contents and trust level | Control at the boundary | Evidence |
|---|---|---|---|
| Zone 0 — Off-host network | Any remote host, container or scanner; untrusted | Kernel refuses non-loopback peers by bind address | Connection to the host LAN address on port 3000 failed (curl exit 7); the listener table shows only `127.0.0.1:3000` |
| Zone 1 — Host boundary | Other local users, processes and containers in the same network namespace; implicitly trusted | None beyond namespace membership — the boundary is the control, and it authenticates nobody | Any local process receives the same reply; no credential is checked |
| Zone 2 — Process zone | The single Node process, its event loop and its socket; no internal segmentation | None: no authentication, authorization, validation, rate limiting or audit exists inside it | `server.js` lines 1–14 in full; zero security keywords in the tree |
| Zone 3 — Data | Two address constants, two response header literals and one body literal, all in the code segment | None needed: nothing is at rest and nothing is secret | `server.js` lines 3–4, 8–9; no store, no file write, no key material |

**What the diagram establishes about defence in depth.** There is exactly one layer — the host boundary — and everything behind it is a single undivided zone. No internal boundary separates the socket from the handler, the handler from the reply literal, or the process from its log stream, so a caller that reaches the socket needs no second step to reach everything the process can do. That is acceptable only because the process can do nothing but return a constant; the moment the handler acquires state, credentials or an outbound call, the missing internal boundaries become the dominant risk.

**Where the zones would have to move.** If the bind address were changed to a routable one, Zone 0 would become reachable and the enforced boundary would disappear entirely, leaving an unauthenticated cleartext endpoint. Restoring an equivalent guarantee would require either TLS with client authentication, or a fronting gateway with its own authentication — and neither can be added by configuration, because the listener module is fixed in source and no gateway descriptor exists in the tree.


### 6.4.8 Security Control Matrix

This sub-section consolidates the policy statements and control states from `§6.4.2`–`§6.4.7` into matrices a reviewer can use directly. Each row is grounded in a measured behaviour or a source line, not in a documented intention; where a control is absent, the row says so rather than describing an aspiration.

**Security policy register.** These are the policies that govern this system. Two are enforced by code or the kernel; the rest are constraints that follow from what the checkout lacks.

| Policy ID | Policy statement | Enforcement mechanism | Evidence |
|---|---|---|---|
| `SEC-P-01` | The listener must bind a loopback address only, and must never be exposed on a routable interface | Source literal `127.0.0.1` at `server.js` line 3; kernel refuses all other peers | Off-host connection refused; single `LISTEN` entry in the socket table |
| `SEC-P-02` | No credential, token, key, certificate or password may be added to the tracked files | Absence of any secret store, environment read or configuration channel makes any committed secret permanent and public | 45-term keyword scan found no secret; `process.env` and `dotenv` return no match |
| `SEC-P-03` | No request data may be captured, logged or persisted | `req` is never read; the only output line contains two source constants | `server.js` lines 6–10, 13; 270+ requests produced one `stdout` line |
| `SEC-P-04` | The dependency graph must stay empty and audited | Zero packages declared and resolved; audit run at zero findings | `npm ls --all` → `(empty)`; `npm audit` → `total: 0` |
| `SEC-P-05` | The reply contract is immutable: `200`, `text/plain`, 14 bytes, for every accepted request | No branch, loop or input read in the handler; `README.md` line 2 forbids edits | `server.js` lines 7–9; identical replies across every probe |
| `SEC-P-06` | The process must run as an unprivileged user under a supervising harness that captures its streams | Operator-owned; the code performs no privilege drop, so the listener inherits its launcher's privileges | `server.js` contains no `setuid`, capability or user-switch call |

**Control matrix by domain.** A row per control domain, with the standard practice named, the state here, and the property that decides the state.

| Control domain | Standard practice | State in this system | Basis |
|---|---|---|---|
| Authentication | Every caller identified and verified | Absent — no credential is read | Identical `200` for no credential and for Bearer, Basic, API-key and cookie credentials |
| Authorization | Per-operation permission decision against a principal | Absent — no principal, no policy, no enforcement point | `/admin`, `/_internal/config` and `TRACE` all return the ordinary reply |
| Session security | Server-side session with expiry and revocation | Absent — no session, no `Set-Cookie` | Zero `Set-Cookie` headers measured; no session store |
| Credential and key management | Secret storage, rotation, least exposure | Not applicable — no secret exists | No key, token, certificate or environment read anywhere |
| Transport protection | TLS with AEAD suites on any non-local hop | Absent — plaintext HTTP, loopback only | ClientHello answered `400` in plaintext; off-host connect refused |
| Input validation | Validate path, method, headers and body | Absent — nothing is read, so nothing is validated | `req` never dereferenced in the handler |
| Rate limiting and DoS control | Per-client quotas and a `429` path | Absent — no counter, no `429`; only inherited `408` and `431` bound slow or oversized headers | 200 sequential invalid-token requests all returned `200` |
| Audit and monitoring | Per-request record plus security-event alerting | Absent — one readiness line per process | `stdout` one line, `stderr` zero bytes after all probes |
| Supply chain | Minimal, pinned, scanned dependencies | **Satisfied** — empty and audited graph | `npm audit` reports zeros at every severity |
| Host boundary | Restrict exposure to the minimum reachable set | **Satisfied** — loopback literal bind | Off-host connection refused; single listening socket |
| Error handling hygiene | Fail closed without leaking internals | Partially satisfied — the runtime emits bare `400`/`408`/`431` with empty bodies; the bind failure prints a stack to `stderr` | Measured parser responses; uncaught `EADDRINUSE` stack and exit code 1 |

**Threat exposure register.** Each threat is assessed against what the system actually does, and the residual risk is stated after the loopback boundary is taken into account.

| Threat | Applicable here | Current disposition | Residual risk |
|---|---|---|---|
| Credential theft or replay | No credential exists to steal | Nothing to intercept on the host; plaintext channel carries no secret | Nil while no authentication is added |
| Privilege escalation via forged token or role claim | No privilege model exists | A forged `role=admin` cookie and an admin Basic credential changed nothing | Nil — there is no privileged outcome to reach |
| Broken access control on sensitive paths | Only for a system with sensitive paths | Every path returns the same public constant | Information disclosure limited to "the fixture is running" |
| Injection (SQL, command, template, header) | No input reaches a sink | No query, no shell, no template and no reflected value anywhere | Nil |
| Data exfiltration or egress | No outbound capability | Sole import used as a server; no outbound socket ever opened | Nil |
| Dependency compromise | No dependency to compromise | Empty install graph; audit clean | Nil, and it would change with the first added package |
| Cross-origin request forgery from a host browser | **Yes** — no `Host` allow-list and no CORS policy | Requests are delivered and answered; no credential travels and no state changes | Low: blind request delivery against a constant reply |
| Local host compromise by another user or process | **Yes** — host membership is the only gate | Any local process is fully authorised | Bounded by the process's own privileges and by operator hardening |
| Denial of service | Partially — no limiter, but no costly work either | Single event loop; inherited timeouts bound stalled clients; no concurrency cap | Low: the handler's cost is constant and small |
| Log evasion or repudiation | **Yes** — nothing is recorded | No per-request record exists at any layer of the application | Detection depends entirely on host-level monitoring |

**OWASP Top 10 coverage position.** The table records each category against the code that exists, which is more informative than a compliance claim for a fixture of this size.

| OWASP category | Position here | Reasoning |
|---|---|---|
| A01 Broken access control | Structurally present, materially inert | No access control exists, but the only reachable outcome is a public constant |
| A02 Cryptographic failures | Not applicable | No cryptography, no secret and no protected data; plaintext is confined to loopback |
| A03 Injection | Not applicable | No input is read and no interpreter is invoked |
| A05 Security misconfiguration | Minimal surface | No configuration file, no environment read, no framework defaults; the two hard-coded constants are the whole configuration |
| A06 Vulnerable and outdated components | Satisfied | Zero dependencies; audit reports no findings |
| A09 Logging and monitoring failures | Present | No per-request logging or alerting exists; `§6.4.3.5` |
| A04, A07, A08, A10 | Not applicable | No insecure design artefact, no identification failure to detect (no identification exists), no deserialisation and no server-side request forgery capability |


### 6.4.9 Compliance Requirements

No compliance programme, certification target or regulatory scope is declared anywhere in the repository, and no regime attaches to a system that processes no personal, financial or health data and stores nothing. This sub-section records the applicability determination per regime, then states the obligations that do bind the system's operation, and finally names what a successor system would have to build rather than inherit.

**Regime applicability.** Each regime is assessed against the data classes and capabilities the checkout actually has, not against the absence of documentation.

| Regime | Data or activity in scope | Applicability | Basis |
|---|---|---|---|
| GDPR / UK GDPR | Personal data of data subjects | Not applicable — no personal data is collected, derived, stored or transferred | `req` never read; no store; no egress; reply is a source constant |
| CCPA / CPRA | Consumer personal information, sale or sharing of it | Not applicable — no personal information is processed and no sharing capability exists | No outbound client in an empty install graph |
| PCI DSS | Cardholder data or a channel handling it | Not applicable — no payment data and no data-entry surface | One parameterless operation returning a fixed string |
| HIPAA / HITRUST | Protected health information | Not applicable — no health data is received or stored | No request body is buffered; no store exists |
| SOC 2 / ISO 27001 | Organisational controls over a service organisation | Out of scope for this artefact — no control environment, policy set, change process or monitoring is declared | Six tracked files, single commit, no CI, no monitoring (`§6.4.3.5`) |
| OWASP ASVS | Application security verification requirements | Predominantly not applicable — the authentication, session, access-control and cryptography chapters have no implementation surface | `§6.4.8` control matrix |
| CIS benchmark for the runtime | Host and runtime hardening | Operator scope only — nothing in the repository configures the process, the user, the filesystem or the host | No service descriptor, no unit file, no container manifest in the tree |

**Obligations that do bind the system despite the absent regimes.** These are operational requirements rather than regulatory ones, and each has a concrete enforcement path available today.

| Obligation | Requirement | Who discharges it | Evidence of feasibility |
|---|---|---|---|
| Host-boundary integrity | The bind address must remain the loopback literal; no routable exposure | Whoever changes the source, plus the operator reviewing the diff | `server.js` line 3; `SEC-P-01` |
| Process privilege | Launch under an unprivileged account with access only to the checkout | Operator or supervising harness | The code performs no privilege drop, so this is entirely a launch-time decision |
| Secret prohibition | Never commit a credential, key or token | Any contributor; verifiable by the keyword scan that found none | `SEC-P-02`; keyword scan result |
| Dependency discipline | Keep the graph empty, or pin and audit any addition before merging | Any contributor; `npm audit` is the gate | Zero-package lock file; `npm audit` total 0 |
| Source immutability | Treat the fixture as read-only during integration testing | Any contributor; `README.md` line 2 | `README.md` line 2; single commit `28e5918` |
| Detection responsibility | Monitor socket connections and process restarts at the host level, because the application reports neither | Operator | One `stdout` line per process; no per-request output |

**What a successor system cannot inherit.** Every control a compliance regime would demand must be designed from first principles here, because no framework, policy engine, logging pipeline, key store or identity provider exists to extend. The specific gaps, in the order a compliance programme would encounter them, are: no identity or access-control framework (`§6.4.2`, `§6.4.3`); no audit trail whose completeness or tamper-resistance could be assessed (`§6.4.3.5`); no transport encryption or key management (`§6.4.4.1`, `§6.4.4.2`); no monitoring, alerting or incident-detection capability (`§5.4.1`); and no change-management or verification gate, since `scripts.test` in `package.json` line 7 is npm's placeholder that exits 1 by design and no CI configuration exists.

**The compensating strength.** The one compliance-relevant property this system holds unconditionally is data minimisation: no personal data is captured, no record survives the process and no egress path exists, so the categories of obligation that usually dominate a compliance programme — retention schedules, subject-access fulfilment, erasure, transfer safeguards, processor agreements and breach notification over stored records — have no subject matter. Any successor design that preserves that property will start from a materially easier compliance position than one that adds a store first and a control framework afterwards.


### 6.4.10 References

Every statement in this section rests on the six tracked files of the checkout at commit `28e5918`, on probes run against that checkout on Node v22.23.5 with npm 11.21.3, or on measurements already recorded in the cross-referenced sections. No external web source was consulted, because the repository declares no dependency and no security product whose documentation would be needed.

**Repository files and folders**

- `` (repository root) — flat tree of exactly six files and no sub-folders, established by `git ls-files` and `find -type d`; confirms that no policy file, key store, certificate, middleware module, gateway descriptor, container manifest or CI configuration exists anywhere in the repository, and that the whole security surface is one source file.
- `server.js` — the only executable artefact, 14 lines and 342 bytes: `require('http')` as the sole import (line 1), the `hostname = '127.0.0.1'` and `port = 3000` literals (lines 3–4), the three-statement listener whose `req` argument is never read (lines 6–10), and `server.listen` with the readiness callback (lines 12–14). Establishes the single access control (the loopback bind), the total absence of authentication, authorization, session, token, password, crypto and logging code, the fixed response contract, and the absence of any privilege-drop or capability-reduction call.
- `package.json` — 10 lines and 251 bytes: name `hello_world`, version `1.0.0`, `main` naming an absent `index.js`, the placeholder `scripts.test` that exits 1 (line 7), `"author": "hxu"` (line 9, the only near-match in the security keyword scan), and MIT licence; no `dependencies`, no `devDependencies`, no `engines`. Establishes the empty declared dependency graph, the absence of any security tooling hook, and the absence of a runtime version constraint.
- `package-lock.json` — 13 lines and 247 bytes: `lockfileVersion` 3, `requires: true`, and a `packages` map whose only entry is the root under key `""` (lines 6–12). Establishes that the install graph resolves to zero packages, therefore that no crypto, JWT, CORS, authentication, rate-limiting or audit library can be present.
- `README.md` — 2 lines and 73 bytes: `# hao-backprop-test` and `test project for backprop integration. Do not touch!` (line 2). Establishes the fixture purpose and the immutability constraint that makes the absent security architecture deliberate rather than unfinished.
- `.blitzyignore.txt` — zero bytes, so no repository path was excluded from the evidence gathered above.
- `test.blitzyignore.txt` — zero bytes, likewise excluding nothing.

**Static scans against the checkout**

- Whole-tree `git grep -nIiE` across all six files for authentication, authorization, credential, token, session, cookie, JWT, OAuth, SAML, OIDC, password, secret, API-key, Bearer, HMAC, signature, crypto, TLS, SSL, certificate, encryption, cipher, hash, bcrypt, Argon2, scrypt, salt, nonce, CSRF, XSS, sanitisation, escape, helmet, CORS, ACL, RBAC, ABAC, role, permission, scope, policy, principal, tenant, audit, logging, `process.env`, `dotenv` and `config` vocabulary — returned exactly two hits, `package.json` line 9 `"author": "hxu"` and `server.js` line 13 `console.log`. Establishes that no security control exists in any file, rather than merely that no obvious one was noticed.
- Import scan: `server.js` line 1 is the only `require` or `import` statement in the tree, and `node:https`, `node:tls` and `node:crypto` appear nowhere. Establishes that the process has no API for encryption, certificate handling or signing, even though those built-ins are available in the runtime.
- Configuration scan: `process.env`, `process.argv`, `process.exit`, `process.on`, `dotenv`, `.env` and `config` return no match. Establishes that no secret or setting can be injected at run time.
- `npm ls --all` printing `hello_world@1.0.0` then `└── (empty)`, and `npm audit --json` reporting `{info:0, low:0, moderate:0, high:0, critical:0, total:0}`. Establishes the empty, audited supply chain that `SEC-P-04` depends on.

**Runtime probes against the checkout** (copy of `server.js` run on Node v22.23.5, listener `127.0.0.1:3000`)

- Anonymous `GET /`, `Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.e30.sig`, `X-API-Key: abc123` with `Cookie: session=deadbeef; role=admin`, and the malformed `Authorization: Basic !!!notbase64` — each returned the identical `HTTP/1.1 200 OK`, `Content-Type: text/plain`, `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14`, body `Hello, World!`. Establishes the absence of every authentication method, of session issuance and of any credential validation.
- Raw-socket `GET /secret-admin?token=abc` carrying `Authorization: Basic YWRtaW46YWRtaW4=`, `X-Forwarded-For: 10.0.0.9` and `Cookie: sid=1` — same `200`/14-byte reply. Establishes the absence of trusted-proxy handling and of any path- or claim-based authorization.
- `TRACE /` and an `OPTIONS` preflight with `Origin` and `Access-Control-Request-Method` — `200` with zero `Access-Control-*` headers. Establishes that method acceptance is the parser's table, not a policy, and that no CORS policy is configured.
- Response header inventory grep for `set-cookie`, `www-authenticate`, `strict-transport-security`, `x-content-type-options`, `x-frame-options`, `content-security-policy`, `referrer-policy`, `permissions-policy`, `x-request-id` and `server:` — zero matches. Establishes the absence of session cookies, authentication challenges, HSTS and every common security response header.
- 200 sequential requests carrying distinct invalid Bearer tokens — 200 responses, no `401`, no `429`, no `Retry-After`. Establishes the absence of credential throttling, lockout and any quota path.
- A TLS ClientHello written to port 3000 and an HTTP/2 prior-knowledge preface — each answered `HTTP/1.1 400 Bad Request\r\nConnection: close` in plaintext. Establishes that the port speaks neither TLS nor HTTP/2 and that no certificate is presented.
- `Host: evil.example` with `X-HTTP-Method-Override: DELETE` and a `__proto__` header — ordinary `200` reply. Establishes the absence of `Host` allow-listing and of header-based override handling.
- Connection from the host's LAN address `100.64.48.20:3000` — curl exit 7 (connection refused); `/proc/<pid>/net/tcp` shows a single `LISTEN` entry on `0100007F:0BB8` (`127.0.0.1:3000`) with no peer; `/proc/<pid>/fd` held one socket when idle. Establishes the loopback-only exposure and the absence of outbound connections.
- Process output after 270+ requests including TLS, HTTP/2, pipelined and forced-abort probes — `stdout` held exactly one line (`Server running at http://127.0.0.1:3000/`) and `stderr` zero bytes. Establishes the absence of per-request and security-event logging.
- Diagram validation: the three Mermaid diagrams in `§6.4.5`–`§6.4.7` were rendered with mermaid-cli 12.2.0 (`mmdc`) and compiled without parse errors.

**Cross-referenced specification sections**

§3.6 (deployment and supervision), §5.2.1 (inherited listener limits and response framing), §5.4.1–§5.4.4 (observability, logging, error handling and the cross-cutting access-control position), §5.4.6 (recovery), §6.1.4 (resilience), §6.2.3.3 and §6.2.4 (storage, caching, privacy, audit and access-control positions for data), §6.3.2.2–§6.3.2.4 (wire-level authentication, authorization and rate-limiting contract), and §6.3.3.5 (error taxonomy).


## 6.5 Monitoring and Observability

### 6.5.1 Applicability Determination

**Finding: Detailed Monitoring Architecture is not applicable for this system.**

The checkout at commit `28e5918` exposes no metrics surface, emits no structured log, starts no span, answers no health path and owns no alert channel. It is a single 14-line CommonJS script (`server.js`) that binds `127.0.0.1:3000` and answers every accepted request with the constant `Hello, World!\n`, and `README.md` line 2 declares it a backprop-integration test fixture with the instruction `Do not touch!`. There is no component to instrument, no endpoint an exporter could live behind, no configuration channel through which a collector could be pointed at the process, and — because the process opens no outbound socket — no path by which a notification could ever leave it. This section therefore records that position as an evidenced absence, states the basic monitoring practices that replace it, and specifies the three required diagrams, the metric definitions and the alert thresholds against the surface that actually exists.

**The five structural facts that decide the finding.** Each is verifiable in the source or by measurement against a running copy, not inferred from missing documentation.

| Fact | What the repository shows | Why it settles the finding | Evidence |
|---|---|---|---|
| No telemetry code of any kind | A 40-term scan across all six tracked files for metric, Prometheus, StatsD, OpenTelemetry, instrumentation, telemetry, tracing, span, alert, alarm, dashboard, Grafana, PagerDuty, Opsgenie, Sentry, Datadog, New Relic, threshold, SLO, SLA, heartbeat, watchdog and monitor vocabulary returned exactly one hit | No client library, exporter, agent, instrumentation hook or telemetry configuration exists to architect around | Whole-tree `git grep -nIiE`; the sole match is `server.js` line 13 `console.log` |
| No distinct status or path exists | `/`, `/metrics`, `/health`, `/healthz`, `/readyz`, `/livez`, `/status`, `/debug/vars`, `/metrics.json`, `/-/health` and `/admin` each returned `HTTP 200` with a 14-byte body; `GET`, `HEAD`, `POST`, `PUT`, `DELETE`, `OPTIONS` and `TRACE` each returned `200` | A health check cannot discriminate a serving instance from a wedged one, and no scrape endpoint can be added without a source change | Measured on Node v22.23.5; `server.js` lines 6–10 |
| Traffic leaves no record | After 6,000+ requests — including 5,000 at 100-way parallelism and 500 at 50-way — `stdout` still held exactly 1 line of 41 bytes and `stderr` 0 bytes | No counter, no per-request event, no sampled trace and no error tally exists at any layer of the application | Measured; `stdout` 41 bytes / 1 line after every load run |
| No sender, no sink and no scheduling hook | The only import is `node:http`; the install graph is empty; `process.env`, `argv`, config reads, `setInterval`, `perf_hooks`, `process.memoryUsage`, `process.cpuUsage`, `diagnostics_channel` and `AsyncLocalStorage` all return no match | There is no periodic reporter to sample, no configuration channel to point a collector at, and no destination a metric or log record could be written to | `server.js` line 1; `npm ls --all` → `(empty)`; `npm audit` → `total: 0`; runtime-hook scan |
| The artefact is immutable by policy | One commit holds the complete system, and `README.md` line 2 forbids edits | Monitoring cannot be added by configuration, deployment manifest or sidecar descriptor, because none exists and none may be introduced | Git history; `README.md` line 2 |

**Why the omission is deliberate rather than unfinished.** The fixture's only purpose is to prove that a process starts, binds a known port and returns a known payload — the six-step integration sequence in §3.6.4 is the entire expected use. Instrumentation would add a sampling loop, a scrape endpoint, a log schema and a notification path, none of which any probe would exercise, while the payload observed stays the same 14 bytes. §5.4.1 reaches the same conclusion from the cross-cutting angle, §6.1.3.2 from the auto-scaling angle (an autoscaler has no metric to read), and §6.4.3.5 from the audit angle.

**Basic monitoring practices followed instead.** Monitoring of this system is entirely external and entirely derived from four signals the process already produces: the TCP socket, the 41-byte readiness line, the exit status and the runtime's `stderr` stack. The table is the complete monitoring programme available today; each row is executable against a running instance and needs no change to the repository.

| Practice | Mechanism | Cadence | Basis |
|---|---|---|---|
| Liveness assertion | `GET http://127.0.0.1:3000/` asserting status `200`, `Content-Type: text/plain`, and exactly 14 body bytes | Every probe interval | `server.js` lines 7–9; identical reply measured for every path and method |
| Launch readiness gate | Read `stdout` for the line `Server running at http://127.0.0.1:3000/` before the first probe; it is written inside the `listen` callback, so it proves the bind succeeded | Once per launch | `server.js` lines 12–13; line observed 26–32 ms after spawn across five runs |
| Exit-status watch | Record the process exit code; `1` means the bind failed, `143` a `SIGTERM`, `130` a `SIGINT` | On every exit | Measured `EADDRINUSE` → exit 1 with an empty `stdout`; `SIGTERM` → 143; `SIGINT` → 130 |
| `stderr` capture | Keep `stderr` separate and treat any non-zero byte count as a start-up failure signal | Continuous | Zero bytes in normal operation across every load run; the runtime's `EADDRINUSE` stack on failure |
| Restart accounting | Count readiness lines in the captured stream; each occurrence is one successful start | On each restart | The line is byte-identical on every start, with 0 timestamp-pattern matches measured — only line counting separates starts |
| Host-level socket observation | Count connections to `127.0.0.1:3000` from the host's socket table, because the process reports neither connections nor requests | When investigating | `/proc/<pid>/net/tcp` shows the fixture `LISTEN` on `0100007F:0BB8`; `stdout` unchanged after all probes |
| Contract-drift check | Re-assert the exact status, media type and 14-byte body after any change, since no test suite exists (`npm test` is npm's placeholder and exits 1) | Per change or CI run | `package.json` line 7; §3.6.4 steps 3–6 |
| Process footprint sampling | Read RSS, file-descriptor count and thread count from `/proc/<pid>` | Periodically, during sustained load | 47,456 kB RSS, 22 fds and 7 threads when idle; 62,320 kB RSS after 5,000 requests, still 62,328 kB after 2 s idle |

**How the prompt's areas resolve for a system with no telemetry surface.** Each is answered in place as a precise absence, so a reader can confirm that no capability is hidden elsewhere in the tree.

| Prompt area | Where answered | Finding in one line |
|---|---|---|
| Metrics collection, log aggregation, distributed tracing, alert management, dashboard design | §6.5.2 | No metrics are collected or exposed, no log is aggregated or shipped, no span exists, nothing evaluates a threshold or sends a notification, and no dashboard has a data source to bind to |
| Health checks, performance metrics, business metrics, SLA monitoring, capacity tracking | §6.5.3 | Liveness is observable only by probing the fixed reply; latency and footprint are client- and `/proc`-derived only; no business transaction exists; no SLA is declared or metered; capacity is one core on one exclusive port |
| Monitoring architecture, alert flow, dashboard layouts | §6.5.4, §6.5.5, §6.5.6 | Three diagrams show the external probe-and-supervisor programme that exists and place every in-process telemetry component beside it as an unreachable block |
| Metric definitions, alert threshold matrix, SLA requirements | §6.5.5, §6.5.8 | Detection conditions with thresholds derived from measured baselines, and a requirement set that is stated for the first time rather than inherited |
| Alert routing, escalation, runbooks, post-mortems, improvement tracking | §6.5.7 | All five are operator-owned obligations; the repository supplies neither a severity model nor a procedure document nor an issue ledger |

**Scope and reading guide.** Section ownership is split deliberately. The cross-cutting observability position — the three signals and the fact that liveness is observable only by probing — belongs to §5.4.1; logging and tracing internals to §5.4.2; the runtime error taxonomy (`400`, `408`, `431`) to §5.4.3; the absence of any performance target or SLA declaration to §5.4.5; recovery procedure to §5.4.6; process-level resilience and the exit-code-only failure signal to §6.1.4; the CI probe contract that the basic practices above reuse to §3.6.4; and the audit position to §6.4.3.5. This section owns the monitoring and observability architecture view — the metric and log inventories, the health-check contract, the alert thresholds, the dashboard and incident-response designs, and the SLA requirement set — and refers to those sections rather than restating them.


### 6.5.2 Monitoring Infrastructure

The monitoring infrastructure of this system is five layers deep in every conventional design and zero layers deep here. There is no collection agent, no aggregation tier, no trace collector, no alert evaluator and no dashboard backend; the process contributes a listening socket, one readiness line, an exit status and the runtime's `stderr`. The sub-sections below record each layer against the code and against measurement.

| Layer | Standard components | State in this system | Evidence |
|---|---|---|---|
| Instrumentation | Metrics, logging and tracing libraries inside the process | Absent — nothing is imported beyond `node:http`, and the 40-term telemetry scan matched only `console.log` | `server.js` line 1, line 13; whole-tree scan |
| Export | Scrape endpoint, log shipper, OTLP exporter, StatsD agent | Absent — no exporter endpoint answers distinctly, no shipper is configured, no outbound socket is ever opened | `/metrics` returns the ordinary 14-byte reply; one socket (fd 21) held when idle |
| Aggregation and storage | Time-series database, log store, trace store | Absent — no client for any such store can be present in an empty install graph | `package-lock.json` lines 6–12; `npm ls --all` → `(empty)` |
| Evaluation | Alert rules, threshold engine, SLO calculation | Absent — no rule file, no threshold literal, no evaluator loop | Scan for threshold, alert, SLO and SLA vocabulary returned zero hits |
| Presentation | Dashboards, runbook links, status page | Absent — no dashboard descriptor, no status-page generator, no static HTML | `git ls-files` lists six root files, all reviewed individually |

#### 6.5.2.1 Metrics Collection

**No metric is collected, computed, stored or exposed.** The process holds no counter, gauge, histogram or summary; it registers no instrumentation hook; and it runs no periodic sampler — `setInterval`, `setTimeout`, `perf_hooks`, `process.memoryUsage`, `process.cpuUsage`, `process.hrtime`, `diagnostics_channel` and `AsyncLocalStorage` all return no match across the tracked tree. There is therefore no series that a scrape, a push gateway or an agent could retrieve.

| Metric class | Standard source | State here | Evidence |
|---|---|---|---|
| Request counters (total, by status, by path, by method) | Handler middleware or framework instrumentation | Absent — the handler writes nothing; `stdout` stayed at 1 line of 41 bytes through 6,000+ requests | `server.js` lines 6–10; measured |
| Latency histograms | Timer around the request lifecycle | Absent — no timer is created; no `perf_hooks` import | Runtime-hook scan |
| Error counters | Catch blocks or parser hooks | Absent — the parser's `400`, `408` and `431` never reach application code and are not counted anywhere | §5.4.3 |
| Resource gauges (RSS, heap, event-loop lag, fd count) | Periodic sampler or runtime metrics API | Absent — sampled only from outside via `/proc/<pid>` | 47,456 kB RSS / 22 fds / 7 threads, sampled externally |
| Exporter endpoint | `/metrics`, `/stats`, OTLP, StatsD | Absent — `/metrics`, `/metrics.json` and `/-/health` each return the fixed 14-byte reply with `Content-Type: text/plain` and no metrics media type | Measured header inventory |

**What can be measured, and by whom.** Every quantity available today is produced outside the process. The baselines in the table are the reference values a probe or an operator can compare against; they are client-observed and include connection setup and, in the parallel case, the harness's own process-spawn cost.

| Measurement | Instrument | Observed baseline | Caveat |
|---|---|---|---|
| Response latency | Client-side timer, 1,000 sequential requests over loopback | min 0.171 ms, p50 0.254 ms, p95 0.368 ms, p99 0.419 ms, max 0.631 ms | Includes client connect and read time; the server's own service time is unobservable |
| Throughput | 5,000 requests at 100-way parallel `curl` | 5,000 × `200` in 3.93 s wall (≈1,270 req/s) | Client process spawn dominates; a floor, not a ceiling |
| Start-up to readiness | Time from spawn to first byte of the readiness line, 5 runs | 26, 27, 26, 27, 32 ms | One module evaluation and one bind; no dependency loading |
| Failure detection latency | Connect to a dead loopback port | Refused in 0.089 ms (curl exit 7) | A dead listener refuses immediately, so probe timeouts need not absorb outage latency |
| Process footprint | `/proc/<pid>/status`, `/proc/<pid>/fd`, `/proc/<pid>/task` | RSS 47,456–48,784 kB idle; 58,096 kB after 500 requests; 62,320 kB after 5,000 | Retained after 2 s idle (62,328 kB); no in-process heap visibility |

**Three constraints that shape any future metric design.** First, no dimension exists in the data, so every label a series would carry — path, method, status class, probe origin — must be synthesized by the client that observed the exchange. Second, the response body's length is the only assertion that distinguishes this service from a generic `200` responder, and a `HEAD` probe cannot check it: `HEAD /` returns `200` with `Content-Type`, `Date`, `Connection` and `Keep-Alive` but no `Content-Length` and no body, while `GET /` carries `Content-Length: 14` and a 14-byte body. Third, adding a single counter means editing `server.js`, which `README.md` line 2 forbids; metrics are not a configuration task for this repository.

#### 6.5.2.2 Log Aggregation

**There is nothing to aggregate.** The entire logging implementation is one statement — `console.log(\`Server running at http://${hostname}:${port}/\`)` at `server.js` line 13 — executed once per successful bind. It is unstructured plain text on the process's `stdout` stream, exactly 41 bytes, and it is identical on every start of every instance.

| Field a log pipeline needs | Present in the one line | Consequence for aggregation |
|---|---|---|
| Timestamp | No — 0 timestamp-pattern matches in captured output | Ordering and restart separation must come from the capturing supervisor, not the record |
| Severity level | No — no level token, and `console.error`, `console.warn`, `console.info`, `console.debug` and `console.trace` are never called | All output is one implicit "info"; no filter or severity routing is possible |
| Component or module name | No — a fixed English sentence | Multi-component correlation would collide, because there is only one component |
| Request or correlation identifier | No — no `X-Request-Id` is emitted and the handler writes nothing per request | Individual requests and their outcomes are untraceable from the log |
| Structured encoding (JSON, key=value) | No — a template literal | A consumer must match the exact sentence or a substring of it |

| Pipeline stage | Standard role | State here |
|---|---|---|
| Producer | Application logger with levels and a schema | One template literal, `server.js` line 13 |
| Destination | File, syslog, journald, or a network endpoint | Inherited `stdout`/`stderr` pipes only; no file is written, no socket is opened |
| Shipper | Fluent Bit, Filebeat, Vector, Promtail | None — no agent in the tree and no client in an empty install graph |
| Store and query | Elasticsearch, Loki, CloudWatch Logs | None; nothing is retained by the process after exit |
| Rotation and retention | Size or time policy | Operator and supervisor territory; the application holds no log handle |

**Restart detection is the one aggregation use case that matters, and it needs external framing.** Two successive launches emit byte-identical lines, so a captured stream of two starts is `line, line` with nothing distinguishing them; the measured timestamp-pattern match count is 0. A supervisor that prepends capture-time timestamps turns the same stream into a usable restart timeline, and counting occurrences of the line yields a start counter. That is the whole achievable aggregation capability: a capture-time-stamped, grep-matchable, per-launch event stream with no request-level content.

**`stderr` is the failure channel and is empty in normal operation.** Across every load run — 6,000+ requests including TLS-less protocol probes, forced aborts and 100-way parallelism — `stderr` held 0 bytes. The only text it ever carries is the runtime's own multi-line stack on a failed bind (`node:events:497 … Error: listen EADDRINUSE: address already in use 127.0.0.1:3000`). A non-zero `stderr` byte count is therefore a precise and unambiguous start-up-failure signal, and it is the only one the process offers.

#### 6.5.2.3 Distributed Tracing

**No trace exists at any point in this system.** No tracing SDK is imported, no span is created, no trace or span identifier is generated, and no context is propagated. Because the handler never reads `req`, an inbound `traceparent` header is parsed into `req.headers` and discarded unread, so a distributed trace cannot be joined, continued or sampled at this service.

| Tracing element | Standard role | State here | Evidence |
|---|---|---|---|
| SDK and instrumentation | Create and export spans | Absent — no OpenTelemetry, no APM agent, no vendor SDK in an empty install graph | `npm ls --all` → `(empty)`; telemetry keyword scan |
| Context extraction | Read `traceparent`, `b3` or a correlation header | Absent — `req` is never dereferenced, so every header is ignored | `server.js` lines 6–10 |
| Context injection | Emit a trace identifier toward the next hop | Impossible — the process makes no outbound call | `server.js` line 1 used only as a server; one listening socket, no peer |
| Span export | Push to a collector over OTLP or a vendor endpoint | Impossible — no outbound socket is ever opened | Socket table and fd inventory |
| Trace-level latency attribution | Server time separated from client time | Unavailable — the only latency evidence is the caller's own measurement | p50 0.254 ms client-observed |

**There is no distribution to trace.** Distributed tracing exists to attribute latency and failure across hops; §6.1.2.2 establishes that the complete channel inventory is one inbound loopback socket, one lifecycle control channel on `stdout`/`stderr`, and no outbound edge of any kind. A trace of this service would be a single span whose parent is the caller's span, and the caller cannot even hand over a trace identifier because the service will not read it. The practical substitute is the caller's own timing of its request–response exchange, which is what the latency baselines in §6.5.2.1 are measured with.

**What adding tracing would require.** Reading `req.headers.traceparent`, generating a span identifier, emitting a response header such as `X-Request-Id` (absent today: the measured header set is `Content-Type`, `Date`, `Connection`, `Keep-Alive`, `Content-Length`), and opening an export connection — four source changes plus the first outbound socket in the system's history, and therefore an egress path that §6.4.4.1 records as deliberately absent.

#### 6.5.2.4 Alert Management

**No alert is defined, evaluated or delivered anywhere in the repository, and none could be delivered from inside the process.** There is no alert rule file, no threshold literal, no evaluator loop, no notification integration (PagerDuty, Opsgenie, Slack, Sentry and webhook vocabulary all return zero matches) and — decisively — no outbound capability: the sole import is used exclusively to create a server, and the process holds one listening socket with no peer.

| Alerting element | Standard role | State here | Evidence |
|---|---|---|---|
| Rule definition | Express the condition and its window | None — no rule, threshold or window anywhere in the tree | Keyword scan for threshold, alert, alarm and SLO returned one unrelated hit (`console.log`) |
| Evaluation | Periodically compare a signal to the rule | None inside the process; only an external probe observes anything | No sampler, no `setInterval`, no metrics to compare |
| Notification channel | Deliver to a human or an incident tool | Impossible from inside the process; operator-supplied at the host level | No outbound socket, no SDK, no webhook target |
| Deduplication and suppression | Collapse repeats, honour maintenance windows | None — the incident tooling the operator chooses owns this | Nothing in the repository declares it |
| Incident record | Track acknowledgement and resolution | None — no issue tracker, no incident template, no ledger | `git ls-files`; no such file tracked |

**The detection floor is the probe interval, and its cost is negligible.** A refused connection on loopback returns in 0.089 ms, and a successful probe completes in a median of 0.254 ms, so probe cadence — not network timeout — sets how quickly an outage is noticed. The corollary is the one real blind spot: a listener that still accepts connections but no longer returns the expected 14 bytes looks healthy to any check that asserts only reachability. Because the process reports nothing about its own liveness (§5.4.1), the byte-exact body assertion is the only discriminator available.

| Signal an alert layer needs | Availability today | What an external evaluator can use |
|---|---|---|
| Threshold-comparable numeric series | None | Its own probe latency and success counts, recorded per attempt |
| Discrete state transition | Partly — exit status only | Non-zero exit code, missing readiness line, non-empty `stderr` |
| Error classification | None | Distinguish "no listener" (`ECONNREFUSED`, exit 7) from "wrong reply" (status or body mismatch) |
| Instance identity | Partly — PID known to the supervisor | The readiness line cannot distinguish instances; the supervising PID can |

#### 6.5.2.5 Dashboard Design

**No dashboard exists and none can be sourced.** The tracked tree contains no Grafana JSON, no dashboard descriptor, no static HTML, no screenshot and no dashboard-as-code file; more fundamentally, there is no time-series store or query endpoint for a panel to read, because the process exposes no metric.

| Dashboard element | Standard requirement | State here |
|---|---|---|
| Data source | Time-series or log query endpoint | Absent — no metrics endpoint, no log store, no query API |
| Panel definition | Dashboard-as-code or UI artefact | Absent — no descriptor of any format in the tree |
| Time range and retention | Store-side retention policy | Absent — nothing is retained beyond the supervisor's capture |
| Alert panel links | Rules referenced by the dashboard | Absent — no rules exist to link (§6.5.2.4) |
| Ownership and access control | Viewer and editor roles | Absent — §6.4.3 establishes there are no roles or identities |

**The dashboard that the available signals do support** is a single-host probe console of three tiers, and its layout is specified concretely in §6.5.6. Its defining constraint follows from the process's silence: every panel must be derived from records the probe and the supervisor keep themselves, because the process cannot be asked for a counter retroactively. The tiers are a binary liveness state with time-since-last-success, a restart timeline built from counted, capture-time-stamped readiness lines, and a footprint trend sampled from `/proc/<pid>` at a fixed cadence.

**Two design rules for any panel built on this system.** Assert content, not reachability: a `200` from an arbitrary path is indistinguishable from the fixed contract, so the panel's success predicate must include the 14-byte body via `GET` (a `HEAD` probe carries no `Content-Length`). And never aggregate across instances: there is one process per host bound to one exclusive port, so sums and averages across "instances" would silently mix hosts that cannot be reached from one another (§6.1.3.1).


### 6.5.3 Observability Patterns

The observability patterns of this system are the set of measurements that can be taken from outside it. Every pattern below is answered twice: what the process would have to supply in a conventional design, and what an external observer can actually obtain from this one. The consolidated metric register is stated here once and referenced by the alert thresholds in §6.5.5.

#### 6.5.3.1 Health Checks

**No health endpoint exists.** `/health`, `/healthz`, `/readyz`, `/livez`, `/-/health` and `/status` each return `HTTP 200`, `Content-Type: text/plain` and the 14-byte body — byte-identical to `/` and to any arbitrary path. A health check therefore cannot distinguish a serving instance from a wedged one, and it cannot express a dependency check, because the process has no dependency.

| Check type | Standard contract | State here | Evidence |
|---|---|---|---|
| Liveness (process reachable) | A path answering `200` while the process is able to serve | Absent as a distinct path, but reachable by any path — the fixed reply is itself the liveness signal | Measured on every probed path |
| Readiness (able to serve traffic) | A path that fails until initialisation completes | Absent over HTTP; the real readiness signal is the readiness line written inside the `listen` callback | `server.js` lines 12–13; line observed 26–32 ms after spawn |
| Deep or dependency health | Probe downstream stores and services | Not applicable — there is no downstream endpoint, driver or client | `server.js` line 1; empty install graph |
| Startup probe semantics | Distinguish "starting" from "listening" | Only via `stdout`; over HTTP the two are indistinguishable, since the socket does not exist until the bind succeeds | `EADDRINUSE` measured with empty `stdout` and exit 1 |
| Graceful-unhealthy state | Drain or `503` while shutting down | Absent — no signal handler, no drain; `SIGTERM` ends the process with status 143 and no log line | Measured |

**The probe contract that stands in for a health endpoint.** A health check for this system is a `GET` whose success predicate covers all four response attributes; accepting fewer makes the check unable to detect the failures that actually occur.

| Assertion | Expected value | Why it is required |
|---|---|---|
| Status | `200` | The only status the handler sets (`server.js` line 7) |
| Media type | `Content-Type: text/plain` | Distinguishes the fixture's reply from any other `200` responder on the port |
| Body length | Exactly 14 bytes | The only assertion that catches a stray edit changing the payload; `HEAD` cannot be used, because `HEAD /` returns `200` with no `Content-Length` and no body |
| Body content | `Hello, World!` followed by a newline | The literal at `server.js` line 9, including its trailing newline |

**Timing parameters for the check.** A refused connection on loopback returns in 0.089 ms and a successful probe completes in a median of 0.254 ms (p99 0.419 ms), so a 1 s probe timeout is two orders of magnitude above the observed maximum and leaves no room for a slow-reply ambiguity. Probes that reuse a keep-alive socket must send again within about 5 s, because the runtime closes an idle socket at exactly 6.00 s; a probe interval longer than that simply opens a fresh connection each time, which is the simpler and safer configuration. An interval longer than the interactions between `headersTimeout` (60 s) and the probe's own timeout is out of scope for correctness — the fixture either answers in under a millisecond or refuses immediately.

#### 6.5.3.2 Performance Metrics

**No performance metric is collected by the process.** What follows is the complete set of performance quantities an external observer can derive, with the measured baselines those observations produced, and the inherited runtime limits that bound them. Every baseline was taken against a copy of `server.js` on Node v22.23.5 with the listener on `127.0.0.1:3000`.

| Metric ID | Definition | Unit | Observed baseline |
|---|---|---|---|
| `MON-01` | Share of probe attempts returning `200`, `text/plain` and exactly 14 body bytes | % | 100% across every probe run performed |
| `MON-02` | Client-observed time from request write to last response byte for `GET /` | ms | p50 0.254, p95 0.368, p99 0.419, max 0.631 (n = 1,000 sequential) |
| `MON-03` | Time from process spawn to the first byte of the readiness line | ms | 26, 27, 26, 27, 32 across five runs |
| `MON-04` | Count of readiness lines in the captured `stdout` stream | count | 1 per successful launch; 0 when the bind fails |
| `MON-05` | Requests completed per second at a stated client concurrency | req/s | ≈1,270 (5,000 requests, 100-way parallel `curl`, 3.93 s wall) |
| `MON-06` | Body length of `GET /` | bytes | 14 |
| `MON-07` | Client-observed latency of a refused connection on loopback | ms | 0.089 |
| `MON-08` | Inherited idle keep-alive lifetime before the runtime closes the socket | s | 6.00 |

**Why `MON-02` is a floor on client cost, not a server figure.** The process cannot report its own service time, so `MON-02` necessarily includes connection setup and the harness's read time. The interpretation rule that follows is that a latency alert must fire on a change relative to this baseline, not on an absolute threshold: on this hardware the same measurement ranges from 0.171 ms to 0.631 ms between individual requests, a factor of nearly four, with no change in server behaviour.

**The limits that bound these metrics are inherited, not configured** (§5.4.5, §6.1.3.4). They matter to monitoring because a probe that exceeds them observes a runtime status the application never produced.

| Inherited limit | Value | Monitoring consequence |
|---|---|---|
| `headersTimeout` | 60,000 ms | A slow-header probe is answered `408` at about 60.1 s; the application never sees it and logs nothing |
| `requestTimeout` | 300,000 ms | Upper bound for a complete request; far beyond any probe need |
| `keepAliveTimeout` | 5,000 ms (socket closed at 6.00 s) | Reusing a probe socket across a longer interval fails silently at the client |
| `http.maxHeaderSize` | 16,384 bytes | An oversized probe header block receives `431`; a probe must not pad headers |
| `maxConnections` / `maxRequestsPerSocket` | Unlimited | Throughput is bounded by one event loop and by the client, not by an application ceiling |

#### 6.5.3.3 Business Metrics

**No business metric can exist, because the system performs no business transaction.** There is no order, session, user, tenant, payload or state transition to count; the single operation is parameterless and returns a compile-time constant. Business instrumentation presupposes a process with variable outcomes, and here the outcome is a literal.

| Candidate business metric | Applicability | Reasoning |
|---|---|---|
| Transactions or operations per interval | Not applicable | One parameterless operation; counting it measures probe traffic, not business volume |
| Conversion, revenue, order value | Not applicable | No domain object, no monetary field, no data store |
| Active users, sessions, tenants | Not applicable | No identity, session or tenant exists (§6.4.2), and `req` is never read |
| Error rate by customer or operation | Not applicable | No dimension is captured and no application-level error path exists |
| Contract-assertion pass rate | **Applicable** — the only business-level quantity | It states whether the integration contract the fixture exists to prove still holds (§2.2.2, §3.6.4 step 5) |

**The one legitimate business signal is the integration assertion itself.** For a fixture whose purpose is to prove that a process starts and answers deterministically, the meaningful business event is "the harness's assertion on status, media type and body passed". That event is observable only on the caller's side, is binary, and carries no dimension — which is exactly why `MON-01` is the whole business-metric surface of this system.

#### 6.5.3.4 SLA Monitoring

**No SLA, SLO, SLI, error budget, threshold or monitoring rule is declared anywhere in the repository**, and nothing monitors one: there is no measurement path inside the process, no evaluation window, no recorder and no reporting surface. §5.4.5 records the same position from the performance angle; this sub-section records what can and cannot be metered.

| SLI class | Meterable from the process | Meterable from an external probe |
|---|---|---|
| Availability (share of time serving) | No — the process reports neither uptime nor request outcomes | Partly — at probe granularity, from the probe's own success history; restarts must be reconstructed from counted readiness lines |
| Latency | No — no timer, no histogram, no response-time header | Yes — client-observed `MON-02`, including client cost (§6.5.3.2) |
| Error rate | No — the only non-`200` statuses (`400`, `408`, `431`) come from the parser and are never counted | Yes for the caller's own requests; no for other callers, whose traffic is invisible |
| Throughput | No | Yes, as a load-generator measurement (`MON-05`) |
| Saturation | No | Yes, from `/proc/<pid>` RSS, fd and thread sampling |
| Correctness of contract | No | Yes, and only by the byte-exact assertion in §6.5.3.1 |

**The two reasons an availability percentage cannot be metered inside this system.** Request outcomes are never recorded, so the numerator and denominator of any ratio would have to be created by the probe; and restarts are indistinguishable in the log, since every launch emits a byte-identical 41-byte line with 0 timestamp-pattern matches. Uptime arithmetic is therefore only possible over a capture-time-stamped stream the supervisor keeps. The requirement set derived from these constraints is stated in §6.5.8.

#### 6.5.3.5 Capacity Tracking

**No capacity metric is tracked.** Capacity here is structural rather than measurable: one process, one event loop, one core, one exclusive loopback port, with `maxConnections` unlimited (§6.1.3.4). What can be tracked from outside is the process's footprint and its listener state.

| Capacity dimension | Signal available today | Measured baseline | Tracking note |
|---|---|---|---|
| Resident memory | `VmRSS` in `/proc/<pid>/status`, sampled by the host | 47,456–48,784 kB idle and constant across three 1 s samples; 58,096 kB after 500 requests; 62,320 kB after 5,000; 62,328 kB after 2 s idle | The only growth ever observed, +13.5 MB under 100-way load, is retained rather than released; the process exposes no heap or GC visibility |
| File descriptors | Count of entries in `/proc/<pid>/fd` | 22, of which exactly one is a socket (fd 21) | Stable under load; a rising count would indicate connections not being released |
| Thread count | Count of entries in `/proc/<pid>/task` | 7 | Constant; no worker pool is configured or used |
| Listener state | `LISTEN` entry for `0100007F:0BB8` in the host socket table | Present for the process lifetime | Absence with a live PID is the signature of a failed or never-completed bind |
| Port ownership | Attempt to bind `127.0.0.1:3000` | A second instance exits 1 with `EADDRINUSE` | Capacity planning must include port exclusivity, not only CPU (§6.1.3.4) |
| CPU and event-loop lag | None inside the process; only host-level sampling of the PID | Not measured by the system | One core used; `perf_hooks` and `process.cpuUsage` are never called |

**The capacity-tracking procedure that the measurements support.** Sample `MON-07`-class footprint values from `/proc/<pid>` at a fixed cadence while a known load is applied, and compare against the baselines above. A stable fd count with flat RSS at idle bounds normal behaviour; the recorded post-load retention of +13.5 MB is the only anomaly-shaped observation available, and it cannot be diagnosed further from inside the process because no heap, GC or event-loop metric exists to attribute it.


### 6.5.4 Monitoring Architecture Diagram

The monitoring architecture of this system is a ring of observers around a process that emits almost nothing. Every solid edge in the diagram is a signal that exists today and is read from outside the process; every dotted edge terminates on a component that would have to be built inside `server.js`, which `README.md` line 2 forbids.

```mermaid
flowchart TB
    subgraph Obs["Host-side observers - the entire monitoring architecture"]
        Probe["External HTTP probe<br/>GET / asserting 200, text/plain, 14 bytes"]
        Super["Supervising harness<br/>captures stdout and stderr, records exit code"]
        Sampler["Host footprint sampler<br/>proc RSS, fd, thread and socket table"]
        Operator["Operator or integration harness"]
    end

    subgraph Proc["node server.js - one OS process"]
        Sock[("Loopback socket<br/>127.0.0.1:3000")]
        Handler["Inline listener<br/>statusCode 200, text/plain, 14 bytes"]
        Ready["stdout - one 41-byte readiness line"]
        Err["stderr - empty unless the bind fails"]
        Code["Exit code - 1 EADDRINUSE, 143 SIGTERM, 130 SIGINT"]
        Meta["PID, RSS, open fds, thread count"]
    end

    subgraph Absent["Absent - no integration point exists"]
        Exporter["Metrics exporter and metrics handler"]
        Shipper["Structured logging, levels and shipper"]
        Tracer["Tracing SDK and context propagation"]
        Alerts["Alert rules, evaluator and notification channel"]
        Tsdb["Time-series store and dashboard backend"]
    end

    Probe -- "HTTP/1.1 GET over loopback" --> Sock
    Sock --> Handler
    Handler -- "200 with a 14-byte body" --> Sock
    Sock -- "response bytes measured by the caller" --> Probe
    Ready -- "readiness captured at launch" --> Super
    Err -- "bind-failure stack" --> Super
    Code -- "exit status" --> Super
    Sampler -. "reads proc outside the process" .-> Meta
    Probe --> Operator
    Super --> Operator
    Sampler --> Operator
    Handler -. "no exporter edge" .-> Exporter
    Ready -. "no shipper edge" .-> Shipper
    Handler -. "no span edge" .-> Tracer
    Super -. "no rule or routing edge" .-> Alerts
    Alerts -. "no series to store" .-> Tsdb
```

**Observer register.** Each observer is described with the signal it obtains and the measurement that establishes its value; between them they constitute the whole monitoring architecture.

| Observer | Signal it reads | Produced signal | Measured basis |
|---|---|---|---|
| External HTTP probe | The reply to `GET /` | Success or failure of the four-attribute contract (`MON-01`), and response time (`MON-02`) | p50 0.254 ms, p99 0.419 ms; 100% success across probe runs |
| Supervising harness | `stdout`, `stderr`, process exit status | Readiness latency (`MON-03`), restart count (`MON-04`), start-up failure and its cause | Readiness 26–32 ms after spawn; `stderr` 0 bytes normally, `EADDRINUSE` stack on failure |
| Host footprint sampler | `/proc/<pid>/status`, `/proc/<pid>/fd`, `/proc/<pid>/task`, socket table | RSS, fd count (22, one socket), thread count (7), listener presence | Sampled at 1 s cadence; stable at idle, +13.5 MB retained after 100-way load |
| Operator or integration harness | The three above, jointly | The pass or fail decision for the integration run | §3.6.4 steps 5–6 |

**Why no dotted edge can be closed without a source change.** Each absent component needs something the checkout does not have, and none of the four prerequisites can be supplied by configuration.

| Absent component | Prerequisite it needs | Why configuration cannot supply it |
|---|---|---|
| Metrics exporter | A route that answers differently from the fixed reply, plus a counter to expose | The handler has no branch and no counter; adding either is an edit to `server.js` lines 6–10 |
| Log shipper | A structured record with a timestamp and a level | The only statement is a fixed template literal at line 13; there is no logger, no schema and no destination configuration |
| Trace exporter | A span and an outbound connection to a collector | The process never opens an outbound socket, and no client library exists in an empty install graph |
| Alert engine and dashboard backend | A metric series, a rule set and a routable notification path | There is no metric to evaluate, no rule file to load and no egress to deliver through |

**What the diagram establishes.** Availability is binary and externally witnessed: the socket answers with the same 14 bytes, or the caller receives `ECONNREFUSED` in 0.089 ms. Every fact an operator can know about this service during a run is either a reply the probe read or a byte the supervisor captured; nothing is learned from the process about itself, which is why the observers and not the process are the architecture.


### 6.5.5 Alert Flow and Threshold Matrix

No alert rule, threshold, window or route exists in the repository: the vocabulary scan for threshold, alert, alarm, SLO and SLA matched only the readiness-line statement, and the process cannot notify anything because it opens no outbound socket. The alert flow that follows is therefore an external construction — the detectors, evaluator, router and incident record all live in the probe and the supervising harness. The diagram is the complete flow, and the matrices after it are the reference thresholds derived from the measured baselines in §6.5.3.2, stated so an operator can implement them outside the repository.

```mermaid
flowchart TD
    subgraph Detectors["Detectors - all outside the process"]
        D1["Probe - connection refused or no reply within 1 s"]
        D2["Probe - status, media type or body length mismatch"]
        D3["Harness - exit code returned by the process"]
        D4["Harness - readiness line missing after launch"]
        D5["Harness - stderr byte count above zero"]
        D6["Sampler - RSS or fd count above envelope"]
        D7["Sampler - no LISTEN entry for the loopback port"]
    end

    Eval{"External evaluator<br/>no evaluator exists inside the process"}
    Crit["Critical - fixture is not serving"]
    Warn["Warning - degraded, drifting or leaking"]
    Route["Route to the operator channel<br/>chosen outside the repository"]
    Ack["Acknowledge and open an incident record"]
    Runbook["Runbook R1 to R5<br/>section 6.5.7.3"]
    Verify{"Contract assertion passes again?"}
    Esc["Escalate to the next responder<br/>after the elapsed threshold"]
    Close["Close the incident and record duration"]

    D1 --> Eval
    D2 --> Eval
    D3 --> Eval
    D4 --> Eval
    D5 --> Eval
    D6 --> Eval
    D7 --> Eval
    Eval -- "liveness or contract broken" --> Crit
    Eval -- "footprint outside envelope" --> Warn
    Crit --> Route
    Warn --> Route
    Route --> Ack
    Ack --> Runbook
    Runbook --> Verify
    Verify -- "no, still failing" --> Esc
    Esc --> Runbook
    Verify -- "yes, reply restored" --> Close
```

**Alert condition matrix.** Severity is assigned by consequence, not by signal volume: anything that breaks the contract or removes the listener is critical, because the fixture's entire output is that contract.

| Alert ID | Condition | Trigger | Severity |
|---|---|---|---|
| `ALT-01` | Liveness lost — connection refused or no reply | 3 consecutive probe failures at a 10 s interval | Critical |
| `ALT-02` | Contract drift — status, media type or body length differs from the fixed reply | A single probe mismatch; the reply is a constant, so any deviation is a code change | Critical |
| `ALT-03` | Start-up failure — no readiness line captured | Line absent 5 s after spawn (observed maximum 32 ms) | Critical |
| `ALT-04` | Abnormal exit — process ended without a requested signal | Exit code other than `143` or `130` | Critical |
| `ALT-05` | Bind conflict — `EADDRINUSE` stack on `stderr` | Any non-zero `stderr` byte count at launch | Critical |
| `ALT-06` | Listener vanished while the process lives | No `LISTEN` entry for `127.0.0.1:3000` with a live PID | Critical |
| `ALT-07` | Memory outside envelope — RSS above the working set | Above 96 MB warning, above 192 MB critical | Warning / Critical |
| `ALT-08` | Descriptor growth — open fds above the steady state | Above 64 for 5 minutes; above 256 critical | Warning / Critical |
| `ALT-09` | Throughput collapse under an identical load harness | Below 25% of the ≈1,270 req/s baseline | Warning |
| `ALT-10` | Unexpected `stderr` output after a successful start | Any non-zero byte count while the readiness line persists | Warning |

**Threshold derivation matrix.** Each value is anchored to a measurement rather than chosen for convention, so an operator can justify or re-derive it on different hardware.

| Parameter | Value | Basis |
|---|---|---|
| Probe interval and timeout | 10 s interval, 1 s timeout | Success p99 0.419 ms and refusal in 0.089 ms leave no ambiguity inside 1 s |
| Consecutive failures before critical | 3 | Sustained 30 s, more than ten times the idle keep-alive lifetime of 6.00 s |
| Contract assertion | `200`, `text/plain`, exactly 14 bytes, `Hello, World!` plus newline | `server.js` lines 7–9; the only content that distinguishes this service from any `200` responder |
| Readiness deadline | 5 s from spawn | Observed 26–32 ms; ≈150× headroom for a slower host |
| RSS envelope | 96 MB warning, 192 MB critical | Idle 47,456–48,784 kB; 62,320 kB after 5,000 requests at 100-way parallelism |
| Descriptor envelope | 64 warning, 256 critical | Steady state 22 fds with exactly one socket (fd 21), stable under load |
| Throughput floor | 25% of ≈1,270 req/s | 5,000 requests at 100-way parallel completed in 3.93 s; client spawn cost included, so the figure is a floor |
| Expected exit codes | `143` on `SIGTERM`, `130` on `SIGINT` | Measured under default signal disposition; no shutdown handler exists |

**Suppression rules that follow from the design.** A deliberate restart produces a missing readiness window, an exit code and a new readiness line, so the evaluator must suppress `ALT-01`–`ALT-04` for the operator-initiated window rather than page on its own teardown. Port-conflict alerts (`ALT-05`, `ALT-06`) are not suppressed, because a second instance started while the first is live is exactly the case that terminates the process with exit 1. And `ALT-02` must never be suppressed by a maintenance window that also silences `ALT-01`: a wrong body with a correct status is the failure mode that reachability-only monitoring misses.


### 6.5.6 Dashboard Layouts

No dashboard artefact of any kind exists — no Grafana JSON, no dashboard-as-code, no static HTML, no metrics backend to query (§6.5.2.5). The layout below is therefore the design that the available signals support, and every panel in it is fed by records the probe, the supervisor and the host sampler keep themselves. It is a single-host console: one process, one port, one contract.

```mermaid
flowchart TB
    subgraph Row1["Row 1 - liveness banner, full width"]
        direction LR
        P1["Panel 1 - Contract state<br/>MON-01 pass or fail<br/>time since last success"]
    end

    subgraph Row2["Row 2 - launch and restarts"]
        direction LR
        P2["Panel 2 - Readiness latency<br/>MON-03 per launch<br/>5 s deadline"]
        P3["Panel 3 - Restart timeline<br/>MON-04 counted readiness lines<br/>capture-time stamped"]
        P4["Panel 4 - Exit status<br/>1 on EADDRINUSE<br/>143 on SIGTERM, 130 on SIGINT"]
    end

    subgraph Row3["Row 3 - footprint and load"]
        direction LR
        P5["Panel 5 - RSS trend<br/>idle 47 MB, post-load 62 MB<br/>96 MB warning line"]
        P6["Panel 6 - fds and threads<br/>steady state 22 and 7"]
        P7["Panel 7 - Throughput<br/>baseline about 1,270 req/s<br/>at 100-way concurrency"]
    end

    subgraph Row4["Row 4 - context and evidence"]
        direction LR
        P8["Panel 8 - Listener and port<br/>LISTEN on 127.0.0.1:3000<br/>single socket fd"]
        P9["Panel 9 - Probe log tail<br/>last 50 assertions<br/>status, bytes, latency"]
    end
```

**Panel specification.** Each panel is defined by the metric it reads, the predicate that makes it green, and the refresh basis forced by the absence of any in-process counter.

| Panel | Metric IDs | Green predicate | Refresh basis |
|---|---|---|---|
| 1 — Contract state | `MON-01`, `MON-02` | Last probe returned `200`, `text/plain` and exactly 14 bytes | Every probe interval (10 s reference); the banner shows elapsed time since the last success |
| 2 — Readiness latency | `MON-03` | Readiness line appeared within 5 s of spawn | Per launch; the observed range is 26–32 ms |
| 3 — Restart timeline | `MON-04` | Exactly one readiness line per launch, stamped by the supervisor | Per launch; lines are byte-identical, so only capture-time stamps separate them |
| 4 — Exit status | `MON-05`-class process status | No exit, or an expected `143`/`130` from a requested signal | On process exit |
| 5 — RSS trend | `MON-07`-class RSS | Below the 96 MB warning line | Host sampler cadence (1 s during load, 60 s otherwise) |
| 6 — Descriptors and threads | `MON-07`-class fd and thread counts | 22 fds, 7 threads, one of them a socket | Host sampler cadence |
| 7 — Throughput | `MON-05` | Above 25% of ≈1,270 req/s under an identical harness | Per load run, not continuously |
| 8 — Listener and port | Socket table entry | `LISTEN` on `0100007F:0BB8` with a live PID | Host sampler cadence |
| 9 — Probe log tail | `MON-01`, `MON-02`, `MON-06` | Informational — no predicate | Rolling last 50 probe attempts |

**Panels that cannot exist, and why.** The absence is structural rather than a tooling gap, so a reader should not expect these to appear once a dashboard product is chosen.

| Panel a monitoring product would expect | Why it cannot be built |
|---|---|
| Requests per second served, by path and status | The process counts nothing; probe traffic is the only observable, and it measures the probe |
| Error rate and error breakdown | `400`, `408` and `431` are produced by the runtime around the handler and leave no record (§5.4.3) |
| p95/p99 latency of server-side handling | No timer exists in the process; `MON-02` includes client and connection cost |
| Saturation: CPU, event-loop lag, GC pauses | `perf_hooks`, `process.cpuUsage` and heap sampling are never called |
| Traces or service map | No span, no context propagation and no outbound edge (§6.5.2.3) |
| Availability percentage | No request accounting and no distinguishable restarts inside the log; only the supervisor's stamped stream can compute it (§6.5.8) |

**Two interpretation rules for anyone reading these panels.** A green Panel 1 proves the contract, not the absence of internal faults — a wedged-but-listening process is caught only because the body assertion is byte-exact, which is why the predicate cannot be reduced to reachability. And a red Panel 5 with green Panels 1–4 is the only benign-looking failure mode the system can exhibit: memory growth with a correct reply, measured as +13.5 MB retained after a 5,000-request run, and diagnosable only from outside the process.


### 6.5.7 Incident Response

The repository contains no incident-response artefact: no severity model, no on-call rotation, no paging integration, no runbook, no post-mortem template and no issue ledger. Because the process cannot emit a notification, cannot detect its own failure after start-up (§5.4.1) and holds no request record (§6.4.3.5), incident response for this system is entirely an operator practice built on the four external signals in §6.5.2.4. The sub-sections below specify each practice against those signals, marking plainly what is stated in the repository and what an adopting operator must supply.

#### 6.5.7.1 Alert Routing

**No routing exists in the code, and none could exist in it.** Routing requires an outbound channel, and the process opens no outbound socket at any point: its only import creates a server, and its fd table shows a single socket, which is the listening socket. Routing therefore begins at the observers.

| Signal | Primary route | Secondary route | Detection basis |
|---|---|---|---|
| Probe failure or contract drift | The owner of the probe — for integration runs, the harness that asserted the contract | The operator of the host running the fixture | Probe interval; 3 consecutive failures (30 s at the 10 s reference interval) |
| Non-zero exit status, or missing readiness line | The supervisor or CI job that launched the process; it already holds the exit code and the captured streams | The operator who owns the launch command | Immediate on exit; readiness deadline 5 s |
| Non-zero `stderr` at launch | The person who launched the process, with the `EADDRINUSE` stack as the diagnosis | The owner of the process holding port 3000 | Immediate at launch |
| Footprint envelope breach (RSS, fds) | The operator responsible for the host's capacity | The owner of the sustained load run | Sampler cadence; sustained 5 minutes for the descriptor rule |

**The routing rule that the architecture forces.** Exactly one route can be guaranteed today: the supervising harness, because it holds the `stdout` capture, the `stderr` capture and the exit code at the same moment, with no network dependency. Every other route depends on tooling the operator brings and on that tooling's own configuration — none of which is declared in the repository.

#### 6.5.7.2 Escalation Procedures

**No escalation policy is declared.** There is no severity model, no time-to-acknowledge target, no responder roster and no escalation path in the tracked tree, and no field in the process output that could carry a severity. The ladder below is the reference procedure an adopting deployment can implement; it is derived from the measured detection and recovery timings, not from a documented commitment.

| Level | Trigger | Action | Time to act |
|---|---|---|---|
| L1 — automated | `ALT-01`, `ALT-03` or `ALT-06` fires | Supervisor relaunches the process and re-runs the contract assertion; record both outcomes | Within one probe interval |
| L2 — operator | Relaunch has not restored the contract, or `ALT-02`/`ALT-05` fired | Execute the matching runbook (§6.5.7.3); confirm the port owner and the source file are unchanged | Within 15 minutes |
| L3 — owner | The contract cannot be restored, or the code differs from commit `28e5918` | Restore the file from Git, escalate to the integration owner and pause the dependent integration run | Within 1 hour |
| L4 — review | Any critical alert whether or not it self-resolved | Post-mortem under §6.5.7.4; the fixture's dependency on the flow is re-evaluated | Within 5 working days |

**Two escalation facts worth stating explicitly.** Recovery itself is cheap and can be automated without risk: start-up to readiness takes 26–32 ms, the process holds no state to reconcile, and a relaunch needs no dependency installation because the install graph is empty (§6.1.4.2). Detection, not recovery, is the limiting factor, which is why `ALT-02` — the single-probe contract-drift rule — carries no consecutive-failure allowance.

#### 6.5.7.3 Runbooks

**No runbook is tracked in the repository.** The five procedures below are the complete runbook set the available signals support; each step is executable against a running or failed instance and each expected result is a measured value rather than an assumption.

**R1 — Process exited with code 1 and `EADDRINUSE` on `stderr`.**

| Step | Command | Expected result |
|---|---|---|
| 1 | Inspect the captured `stderr` | `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000` preceded by `node:events:497` and `throw er; // Unhandled 'error' event` |
| 2 | Find the holder of the port | A `LISTEN` entry on `0100007F:0BB8` in the host socket table with a PID other than the intended launcher |
| 3 | Stop the holder and relaunch | Readiness line `Server running at http://127.0.0.1:3000/`, observed 26–32 ms after spawn |
| 4 | Re-assert the contract | `200`, `text/plain`, 14 body bytes, `Hello, World!` plus newline |

**R2 — No readiness line appeared and the process is not running.**

| Step | Command | Expected result |
|---|---|---|
| 1 | Read the captured `stderr` | Either the `EADDRINUSE` stack (continue with R1) or a runtime-level error indicating the interpreter could not start |
| 2 | Verify the runtime and the file | `node --version` succeeds; `node --check server.js` exits 0 (§3.6.4 steps 1 and 3) |
| 3 | Relaunch and watch `stdout` | Readiness line within 5 s; no other output |
| 4 | Assert the contract | As R1 step 4 |

**R3 — The probe fails while the process is alive.**

| Step | Command | Expected result |
|---|---|---|
| 1 | Compare the failing assertion with the contract | Which attribute differs — status, media type, body length or body content — is the whole diagnosis |
| 2 | Check for an unplanned source change | `git status` and `git diff` against commit `28e5918` show no modification to `server.js` |
| 3 | Read the source literals | `hostname = '127.0.0.1'`, `port = 3000`, `res.end('Hello, World!\n')` at `server.js` lines 3, 4 and 9 |
| 4 | If the file differs, restore it and relaunch | Contract assertion passes; `README.md` line 2 is the guard that this step enforces |

**R4 — Reconstruct the outage window for reporting.**

| Step | Command | Expected result |
|---|---|---|
| 1 | Count readiness lines in the captured stream | One line per successful launch; the line carries no timestamp of its own |
| 2 | Use the capture-time stamps the supervisor prepends | The only available ordering — the application supplies 0 timestamp-pattern matches |
| 3 | Bound the outage to the probe's own failure history | First failed assertion to first success after relaunch, at probe granularity |

**R5 — Footprint outside the envelope.**

| Step | Command | Expected result |
|---|---|---|
| 1 | Sample `VmRSS`, fd count and thread count from `/proc/<pid>` | Idle 47,456–48,784 kB, 22 fds, 7 threads; post-load 62,320 kB retained |
| 2 | Re-run the same load and compare | A materially higher plateau than 62 MB after 5,000 requests at 100-way parallelism indicates a change in behaviour |
| 3 | If the plateau is confirmed, escalate | There is no in-process heap, GC or event-loop visibility to diagnose further; the source diff is the only remaining evidence |

#### 6.5.7.4 Post-Mortem Process

**No post-mortem process, template or archive exists in the repository.** What a post-mortem can establish is bounded by the four signals, and the boundary is sharp enough to state question by question.

| Post-mortem question | Answerable today | Why |
|---|---|---|
| Did the process fail to start, and why? | Yes | Exit code 1 plus the `EADDRINUSE` stack on `stderr` names the cause precisely |
| When did the outage begin and end? | Only at probe granularity | No in-process timestamps; the supervisor's capture stamps are the only clock |
| How many requests were lost? | No | No request accounting exists anywhere in the system |
| Which caller or path triggered the failure? | No | `req` is never read, so no path, header or caller identifier is recorded |
| Was the reply ever wrong before it stopped? | Only if the probe sampled it | Each probe is a sample; nothing inside the process records an outcome |
| Did the process crash or was it terminated? | Yes | `143`/`130` indicate a requested signal; `1` indicates a start-up failure |
| Was the source modified? | Yes | `git status` and `git diff` against commit `28e5918`, the only change channel in the system |

**The timeline rule that governs every post-mortem here.** The application contributes no timestamps, so a reconstruction must be built from the supervisor's capture stamps, the probe's own attempt log and the process's exit moment — three external records that must be retained together for the exercise to be possible at all. §5.4.2 records the same limitation from the logging angle.

#### 6.5.7.5 Improvement Tracking

**Nothing in the repository tracks an improvement.** There is no issue tracker configuration, no backlog file, no defect ledger, no changelog and no metric history; the only durable record is Git history, and for the fixture itself that is one commit. `npm test` is npm's placeholder that exits 1 by design (`package.json` line 7), so there is no gate that could verify an improvement either.

| Improvement signal | Tracking mechanism available today | Constraint |
|---|---|---|
| Detection frequency and alert-to-recovery duration | The probe's own attempt log and the supervisor's capture — both operator-side | Nothing is retained by the process; the records exist only if the harness persists them |
| Restart count over a period | Count of readiness lines in capture-time-stamped streams | Lines are byte-identical and untimestamped; the supervisor must stamp them |
| Footprint drift against the 47 MB idle / 62 MB post-load baseline | Host sampler series | No in-process metric exists to corroborate a change |
| Source drift and its correction | `git log` and `git diff` against commit `28e5918` | `README.md` line 2 forbids edits, so any change is itself an incident rather than an improvement |
| Process or tooling improvement to the fixture | Out of scope by policy | The fixture is described as immutable; improvements belong to a successor design, not to this checkout |

**The improvement that is actually available.** Because there is nothing to tune inside the system, the only improvable surface is the harness: sharper assertions (body bytes rather than reachability), faster probe cadence, and persisted probe and footprint history. Each raises the quality of the evidence the monitoring can produce without touching the file `README.md` line 2 protects.


### 6.5.8 Service Level Requirements

**No SLA, SLO, SLI, error budget, availability target, throughput target or latency budget is declared anywhere in the repository**, and no party is bound by one. §5.4.5 records the same position from the performance angle. What can be stated are the service-level requirements the design already satisfies and that any monitoring of it must therefore assert — derived from measurement, expressed so a probe can evaluate them without changing a line of the fixture.

| ID | Objective | Target | Measured basis |
|---|---|---|---|
| `SLO-01` | Contract availability — share of probe attempts returning the fixed reply | 100% of attempts, with at most 3 consecutive failures before the critical alert | Every probed path and method returned `200` with a 14-byte body across all runs |
| `SLO-02` | Response latency — client-observed `GET /` over loopback | p99 ≤ 1 ms | p99 0.419 ms, max 0.631 ms over 1,000 sequential requests |
| `SLO-03` | Start-up readiness — spawn to readiness line | ≤ 5 s | 26, 27, 26, 27, 32 ms across five runs |
| `SLO-04` | Detection — outage noticed by the observer | ≤ 30 s | 3 consecutive failures at a 10 s probe interval; a refusal costs 0.089 ms, so detection is cadence-bound |
| `SLO-05` | Recovery — contract restored after a relaunch is issued | ≤ 60 s | Relaunch to readiness is 26–32 ms; the budget is operator latency, not system latency |
| `SLO-06` | Contract fidelity — `GET /` returns `200`, `text/plain`, exactly 14 bytes | 100%, zero tolerance | The reply is a compile-time literal at `server.js` lines 7–9 |
| `SLO-07` | Footprint — resident set under sustained load | ≤ 96 MB, against a 62 MB observed maximum | 47,456–48,784 kB idle; 62,320 kB after 5,000 requests, retained at 62,328 kB after 2 s idle |

**How each objective is evidenced and what fires when it is missed.** The mapping is one-to-one with the metric register in §6.5.3.2 and the alert matrix in §6.5.5, which is what makes the requirement set testable without in-process instrumentation.

| SLO | Evidenced by | Alert | Enforced by |
|---|---|---|---|
| `SLO-01` | `MON-01` probe success ratio | `ALT-01`, `ALT-02`, `ALT-06` | External probe with the byte-exact assertion |
| `SLO-02` | `MON-02` client-observed latency | `ALT-01` on timeout; trend reviewed at `SLO-09`-class cadence | Probe timer; no server-side figure exists |
| `SLO-03` | `MON-03` readiness latency, `MON-04` readiness count | `ALT-03` | Supervising harness reading `stdout` |
| `SLO-04` | Probe attempt timestamps | `ALT-01` | Probe cadence and consecutive-failure rule |
| `SLO-05` | `MON-03` after a relaunch | `ALT-03` if readiness does not appear | Harness relaunch procedure (runbook R1/R2) |
| `SLO-06` | `MON-06` body length and the content assertion | `ALT-02` | Probe assertion on `GET`; never on `HEAD`, which returns no `Content-Length` |
| `SLO-07` | RSS sampling from `/proc/<pid>` | `ALT-07` | Host sampler |

**Why an availability percentage and an error budget cannot be stated as measured values.** Availability for this system can only be computed as a ratio of probe successes, because the process records no request outcomes; the denominator is therefore the probe's attempt count, not the traffic the service actually served. An error budget has no subject for the same reason, and its usual inputs — request volume, error classification, saturation signals — do not exist (§6.5.3.4). Any availability figure quoted for this system is a statement about the probe's history and must be labelled as one.

**Requirements that fall outside this system's scope.** Stating them prevents a reader from assuming they are met.

| Requirement class | Status | Reason |
|---|---|---|
| Per-caller or per-tenant availability | Not expressible | No identity, no tenant and no caller record exists (§6.4.2, §6.4.3) |
| Aggregate throughput across hosts and replicas | Not expressible | One instance per host on an exclusive loopback port; no shared front door whose capacity could be summed (§6.1.3.1) |
| Failover or redundancy objective (RTO/RPO) | Not declared, and no failover path exists | No second instance can co-bind, no health-checked rotation is possible, and there is no durable state to lose (§6.1.4.3, §5.4.6) |
| Business-level SLA (revenue, conversion, order completion) | Not applicable | No business transaction exists (§6.5.3.3) |
| Support-response or incident-response SLA | Not declared | No severity model, roster or escalation policy is tracked in the repository (§6.5.7.2) |

**The dependency that dominates all seven objectives.** Each is satisfiable only while the host is up and the port is free, because the fixture has no failover, no second instance and no reachable address off the host. A host-level outage is therefore a total outage, and no objective above can be met during one however well the probe is instrumented.


### 6.5.9 References

Every statement in this section rests on the six tracked files of the checkout at commit `28e5918`, on scans of that tree, or on probes run against a copy of `server.js` on Node v22.23.5 with npm 11.21.3. No external web source was consulted, because the repository declares no dependency, exporter, dashboard product or incident tool whose documentation would be needed.

**Repository files and folders**

- `` (repository root) — flat tree of exactly six files and no sub-folders, established by `git ls-files` and `find -type d`. Establishes that no metrics exporter, log pipeline configuration, dashboard descriptor, alert rule, runbook, post-mortem template or CI workflow exists anywhere in the repository, and that the entire observable surface is one 342-byte source file.
- `server.js` — the only executable artefact, 14 lines: `require('http')` as the sole import (line 1), the `hostname = '127.0.0.1'` and `port = 3000` literals (lines 3–4), the listener whose `req` argument is never read and which sets only `statusCode = 200`, `Content-Type: text/plain` and the 14-byte body `Hello, World!\n` (lines 6–10), and `server.listen` with the readiness callback at line 13. Establishes the absence of any metric, timer, counter, sampler, structured log statement, span, health route, signal handler and outbound connection, and fixes the four-attribute probe contract.
- `package.json` — 10 lines: name `hello_world`, version `1.0.0`, `main` naming an absent `index.js` (line 5), the placeholder `scripts.test` that prints `Error: no test specified` and exits 1 (line 7), and MIT licence. Establishes the absence of any monitoring, logging or tracing dependency and of any verification gate that could assert the contract.
- `package-lock.json` — `lockfileVersion` 3 with a single `packages` entry for the root under key `""` (lines 6–12). Establishes that the install graph resolves to zero packages, therefore that no metrics client, log shipper, tracer, exporter or alert integration can be present.
- `README.md` — 2 lines: `# hao-backprop-test` and `test project for backprop integration. Do not touch!` (line 2). Establishes the fixture purpose and the immutability constraint that makes the absent monitoring architecture deliberate and that blocks instrumentation by source change.
- `.blitzyignore.txt` and `test.blitzyignore.txt` — both zero bytes, so no repository path was excluded from the evidence above.

**Static scans against the checkout**

- Whole-tree `git grep -nIiE` over the 40-term telemetry vocabulary (metric, prometheus, statsd, opentelemetry, otel, instrumentation, telemetry, traceparent, tracing, span, alert, alarm, dashboard, grafana, kibana, pagerduty, opsgenie, sentry, datadog, newrelic, slo, sla, threshold, logger, log level, winston, pino, bunyan, morgan, syslog, journald, uptime, heartbeat, watchdog, monitor, health, healthz, readiness, liveness, probe) — returned exactly one hit, `server.js` line 13 `console.log`. A narrower scan for `metric|prometheus|health|probe|alert|dashboard|monitor` returned none. Establishes that no telemetry capability exists in any file, rather than merely that none was noticed.
- Runtime-hook scan for `process.on`, `process.env`, `process.argv`, `process.uptime`, `process.memoryUsage`, `process.hrtime`, `process.cpuUsage`, `process.exit`, `process.pid`, `setInterval`, `setTimeout`, `cluster`, `worker_threads`, `diagnostics_channel`, `perf_hooks`, `AsyncLocalStorage` and `console.error|warn|info|debug|trace` — no matches. Establishes the absence of a periodic reporter, a memory or CPU sampler, a diagnostics subscriber and any `stderr` writing in application code.
- `npm ls --all` printing `hello_world@1.0.0` then `└── (empty)`, and `npm audit --json` reporting `{info:0, low:0, moderate:0, high:0, critical:0, total:0}` with `prod: 1, dev: 0`. Establishes the empty, audited supply chain that rules out every monitoring client.
- `git log --oneline --all` and `git ls-files`. Establish the tracked inventory and that the fixture itself is held by a single commit (`28e5918`), so any behavioural change is visible as a diff.

**Runtime probes against the checkout** (copy of `server.js` run on Node v22.23.5, listener `127.0.0.1:3000`)

- `/`, `/metrics`, `/health`, `/healthz`, `/readyz`, `/livez`, `/status`, `/debug/vars`, `/metrics.json`, `/-/health` and `/admin` each returned `200` with a 14-byte body; `GET`, `HEAD`, `POST`, `PUT`, `DELETE`, `OPTIONS` and `TRACE` each returned `200` (`HEAD` with an empty body). Establishes that no health, metrics or status endpoint exists and that a probe cannot distinguish paths or methods.
- Full header inventory of `GET /metrics`: `HTTP/1.1 200 OK`, `Content-Type: text/plain`, `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14`. `HEAD /` returned the same set without `Content-Length` and without a body. Establishes the absent `X-Request-Id` and metrics media type, and why a length assertion must use `GET`.
- `stdout` accounting: exactly 41 bytes / 1 line (`Server running at http://127.0.0.1:3000/`) after 200, after 500, after 5,000 at 100-way parallelism and after 6,000+ requests in total; `stderr` 0 bytes throughout. Establishes that no per-request, per-error or periodic output exists at any load level.
- Latency and throughput: 1,000 sequential `curl` samples gave min 0.171 ms, p50 0.254 ms, p95 0.368 ms, p99 0.419 ms, max 0.631 ms; 5,000 requests at 100-way parallel returned all `200` in 3.93 s wall (≈1,270 req/s); 20 pipelined requests on one connection reported `num_connects=1` then `0`, confirming keep-alive reuse. Establishes the `MON-02` and `MON-05` baselines and their client-cost caveat.
- Start-up timing: five launches reached the readiness line in 32, 27, 26, 27 and 26 ms, each emitting the same 41-byte line with 0 timestamp-pattern matches. Establishes the `MON-03` baseline and why restarts are indistinguishable without supervisor timestamps.
- Idle keep-alive timing: a socket whose response body had been read was closed by the runtime at 6.00 s. Establishes the probe-interval constraint against the 5 s `Keep-Alive` hint.
- Footprint sampling: `VmRSS` 47,456–48,784 kB idle and constant across three 1 s samples, 58,096 kB after 500 requests, 62,320 kB after 5,000 and 62,328 kB after 2 s idle; 22 fd entries of which exactly one is a socket; 7 OS threads; unchanged under load. Establishes the `SLO-07` envelope, the capacity-tracking baselines and the retained-growth observation.
- Failure signalling: a second instance exited 1 with an empty `stdout` and the stack `node:events:497 … Error: listen EADDRINUSE: address already in use 127.0.0.1:3000` on `stderr`; a connection to `100.64.48.20:3000` was refused (curl exit 7) while `127.0.0.1:3999` refused in 0.089 ms; `SIGTERM` exited 143 and `SIGINT` 130, both with no shutdown record. Establishes the exit-code and `stderr` contract, the absence of graceful drain, and why a dead listener is detected immediately rather than by timeout.
- Diagram validation: the three Mermaid diagrams in §6.5.4, §6.5.5 and §6.5.6 were rendered with mermaid-cli 12.2.0 (`mmdc`) and compiled without parse errors.

**Cross-referenced specification sections**

§2.2.2 (the functional contract the probe asserts), §3.6.4 (the six-step integration sequence and its probe step), §5.4.1–§5.4.6 (cross-cutting observability, logging and tracing, error handling, access control, performance and the absent SLA declaration, disaster recovery), §6.1.2.2 and §6.1.3 (channel inventory, scaling limits and capacity-planning rules), §6.1.4 (resilience and the exit-code-only failure signal), §6.4.3.5 (absent audit trail), §6.4.4.1 (absent egress and transport protection) and §6.4.8 (`SEC-P-02` and `SEC-P-03`, the no-secret and no-request-data policies).

**Correction to §6.5.8.** The `SLO-02` row of the objective-to-evidence mapping names a review cadence as `SLO-09`-class. No `SLO-09` is defined in this section; the latency-trend review cadence is operator-defined, and the row should be read that way.


## 6.6 Testing Strategy

### 6.6.1 Applicability Determination

**Finding: Detailed Testing Strategy is not applicable for this system.**

The checkout at commit `28e5918` is six files in a flat root folder: one 14-line CommonJS script, two npm manifests, a two-line README and two empty ignore lists. It declares no dependency of any kind, contains no test file, and exposes a single HTTP listener whose reply does not vary with any input. The five capabilities a detailed strategy exists to organize — layered test suites, fixtures, doubles, environments and coverage gates over a codebase that changes — have nothing here to organize. What remains both possible and useful is small enough to state exactly: one unit-test file exercising a fixed wire contract with the runtime's own tools, and a set of precise absences for every other level.

**The decision facts.** Each is verifiable in the tracked tree or was measured against it on Node.js v22.23.5.

| Decision fact | What the repository shows | Why it removes the strategy's subject |
|---|---|---|
| No test infrastructure | A keyword scan of every tracked file for `jest`, `mocha`, `chai`, `vitest`, `jasmine`, `ava`, `tap`, `supertest`, `nyc`, `istanbul`, `c8`, `playwright`, `puppeteer`, `cypress`, `karma` and `node:test` returns no match; `package.json` lines 1–11 declare no `devDependencies` | No framework to configure, no runner to integrate, no reporter to wire and no suite to organize |
| The test hook fails by design | `package.json` line 7 sets `scripts.test` to `echo "Error: no test specified" && exit 1`; measured `npm test` exit status 1 | `npm test` cannot express a passing run, so it can gate nothing (§3.6.4) |
| The code under test is one callback | `server.js` (342 bytes, 14 lines): one inline request listener, one listen callback, no branch, no loop, no I/O, no retained state | Unit, integration, end-to-end, performance and cross-browser levels all need behaviour that varies with input; this behaviour does not |
| The unit cannot be imported | Measured `require('./server.js')` prints `exports keys: []` and binds `127.0.0.1:3000` as an import side effect | No seam exists for a stub, a per-test fixture or an injected address; any test must own the process itself |
| The fixture is declared off-limits | `README.md` line 2: `test project for backprop integration. Do not touch!` | Adding a framework would edit the artefact the checkout exists to keep fixed (§5.5, constraint C-1) |

**Why the omission is deliberate rather than unfinished.** The checkout is a backprop-integration fixture whose purpose is to start, bind a known loopback port and answer with a known payload. A conventional strategy assumes a codebase that will grow: suite structure pays off as tests accumulate, mocking pays off where collaborators exist, environment matrices pay off where behaviour differs per environment. None of those preconditions holds. A framework would also break the properties this repository does have — the empty install graph (§3.3), the absence of install-time lifecycle scripts, and the fact that `npm ci` fetches nothing (§3.6.2) — in exchange for organizing a single test file. §3.2.2 records the same reasoning for the production code.

**What remains applicable, and what this section therefore documents.**

| Prompt area | Where answered | Finding in one line |
|---|---|---|
| Unit testing | §6.6.2.1 | One test file against the wire contract, using the runtime's built-in runner and assertions; nothing to mock; full coverage of the file is reachable in a single request |
| Integration and E2E testing | §6.6.2.2, §6.6.2.3 | No peer service, no store and no UI: the process-plus-loopback-socket contract is the only integration surface, and starting the process is the only end-to-end journey |
| Test automation | §6.6.3 | No pipeline is tracked; the gates that can actually be automated are `node --test` on an explicit path plus the built-in coverage thresholds |
| Quality metrics and matrices | §6.6.4, §6.6.5 | One file to cover, no performance threshold to enforce, and an empty run that exits 0 and must not be read as green |
| Diagrams and example patterns | §6.6.6, §6.6.7 | Execution flow, environment architecture and data flow for the one test level that exists, followed by the idioms that make it pass repeatedly |

The retained unit-testing approach adds no package: it uses `node:test`, `node:assert/strict`, the global `fetch` client and the `node --test` runner that ship inside Node 22.23.5, verified present in the environment. Rules that could otherwise be inferred from convention — how test files are named, how the harness synchronises on start-up, why runs cannot be parallel — are stated as measured facts rather than defaults, because in this repository a mistaken convention produces a silently empty green run rather than a failure (§6.6.3).


### 6.6.2 Testing Approach

Of the three conventional levels, only the first has a subject in this repository, and it has exactly one subject: the fixed reply that `server.js` returns for every request. The sub-sections below give the unit-testing approach in full — tools, organization, doubles, coverage, naming and data — then record what Integration and End-to-End testing reduce to when there is no peer service, no store and no user interface.

#### 6.6.2.1 Unit Testing

**Testing frameworks and tools.** No package is installed and none is added: every element of the suite ships inside the Node.js runtime, which is what keeps the install graph empty (§3.3) while still giving a runner, assertions, hooks, coverage and reporting. All rows were verified present in the environment's Node.js v22.23.5.

| Tool | Where it comes from | Role in the suite |
|---|---|---|
| `node --test` | Bundled runner | Discovers test files, runs each in its own child process, aggregates results and exit status |
| `node:test` | Built-in module | `test`, `before`/`after`, `beforeEach`/`afterEach`, `describe`/`it`, `mock`, and the `skip`/`todo`/`only` modifiers |
| `node:assert/strict` | Built-in module | Byte-exact and strict-equality assertions on status, headers and body |
| global `fetch` | Built-in HTTP client | Issues the request and exposes `status`, `headers` and the body stream |
| `node:child_process.spawn` | Built-in module | Launches `node server.js` as the system under test, with `stdout` piped for the readiness line |
| `--test-reporter` | Runner flag | `spec`, `tap`, `dot` and `junit` all confirmed working; `--test-reporter-destination` writes the report to a file |
| `--experimental-test-coverage` | Runner flag | Line, branch and function coverage without `c8` or `nyc`; thresholds via `--test-coverage-lines`, `--test-coverage-functions`, `--test-coverage-branches` |

The runner's own floor is higher than the server's. `node:test` arrived in Node.js 18.0.0 and became stable in 20.0.0; the global `fetch` became available by default in 18.0.0 and stable in 21.0.0; the `spec`, `tap` and `dot` reporters arrived in 18.15.0 and `junit` in 20.8.0 (18.19.0 on the LTS line) [web]. `server.js` needs only the long-standing core `http` module, so a runtime old enough to run the system may be too old to run its tests — and `package.json` declares no `engines` field to settle the question (§3.2.3).

| Runtime floor | Feature required | Introduced / stabilised |
|---|---|---|
| Server (`node server.js`) | `http.createServer`, `server.listen`, `console.log` | Long-standing core APIs; no minimum declared in the repository |
| Suite: runner and assertions | `node:test` | Added 18.0.0; stable 20.0.0 [web] |
| Suite: HTTP client | global `fetch` | Default 18.0.0; stable 21.0.0 [web] |
| Suite: chosen reporters | `spec`/`tap`/`dot`; `junit` | 18.15.0; 20.8.0 (18.19.0 LTS) [web] |

**Test organization structure.** The checkout is a flat folder with no sub-folders, so the suite is one file beside the one source file: `test/server.test.js`. The name is not a convention preference — it is the only shape the runner discovers. Measured in a scratch directory on the same runtime, `a.test.js`, `b-test.js`, `c_test.js`, `test-d.js` and `test/e.js` were all collected, while a plain `e.js` was not.

| Location and name | Discovered by `node --test` | Consequence for this repository |
|---|---|---|
| `test/<subject>.test.js` | Yes | The form documented here: one file per source file, `test/server.test.js` |
| `<subject>.test.js` at root | Yes | Acceptable but mixes test and production artefacts in a six-file root |
| `<subject>-test.js`, `<subject>_test.js`, `test-<subject>.js` | Yes | Aliases the runner also collects; no reason to use a second form |
| `<subject>.js` (no marker) | No | A test written here is never run — and the run still exits 0 (§6.6.3) |

There is no second file to write: no helper module, no fixture directory, no shared harness and no configuration file. Because `node --test` executes each test file in a separate child process, the test file's process is free to spawn the server and own port 3000 for the duration of that file — the isolation the fixed port requires comes from the runner, not from test design.

**Mocking strategy.** The inventory of collaborators that would normally need a double is empty, and the reason is structural: the handler performs no I/O, reads no clock, reads no configuration and calls nothing.

| Potential collaborator | Present in `server.js` | Double needed |
|---|---|---|
| Outbound HTTP, database, queue or cache | No import other than `http` (line 1); empty install graph | None — nothing to stub |
| Clock, randomness, UUID | No `Date`, `Math.random` or ID generation | None — the `Date` response header is excluded from assertions instead |
| Filesystem, environment, argv | No read of either | None — no fixture loading or env injection |
| The module's own functions | No `module.exports`; measured `exports keys: []` | None is possible — there is no function to isolate |

Two consequences follow, and both are measured rather than assumed. First, the system under test cannot be faked in-process: `require('./server.js')` binds `127.0.0.1:3000` as an import side effect, so the harness must spawn a process and talk to it over the socket. Second, the address cannot be redirected for the test: `hostname` and `port` are `const` literals (`server.js` lines 3–4), so no injection seam exists and the test must adapt to the fixed address rather than the code adapting to the test. The runner's `mock` API is available (verified in the module's exports) for timer, date or method substitution, but no test in this repository has a use for it, and a future suite should reach for it before adding a mocking library. A bind failure inside the start-up hook must fail the run — measured behaviour is an unhandled `'error'` event and exit code 1 — never a silent skip, because a skipped suite over an occupied port reports success without testing anything.

**Code coverage requirements.** The file is fully coverable in one request, and the ceiling was measured. Loading `server.js`, issuing one `GET /` and exiting normally produced a V8 coverage record in which all three executable ranges — the module body, the request listener and the listen callback — had a non-zero hit count.

| Coverage metric for `server.js` | Reachable ceiling | How it was established |
|---|---|---|
| Functions | 3 of 3 | Range counts `1, 1, 1` under `NODE_V8_COVERAGE` with an in-process harness |
| Lines | 100% of 14 | Same run; the file has no unreachable statement |
| Branches | Not applicable | No conditional, loop or short-circuit pattern exists to branch on |

Two attribution caveats decide how coverage is collected, and both were verified. `--experimental-test-coverage` reports only code loaded into the runner's own process, so a suite that spawns the server produces a report naming the test file alone — the measured run showed `contract.test.js` at 100% line and 87.5% function and no `server.js` row at all. `NODE_V8_COVERAGE` does reach a spawned child, but the record is written only on a normal exit, and a child terminated with `SIGTERM` writes none (measured: zero `server.js` records), because `server.js` has no shutdown hook to flush through. A coverage number for the production file therefore requires either the in-process harness above or an equally graceful child exit; a suite that only asserts over sockets is best judged on its assertions, with coverage collected separately. The thresholds themselves are enforceable without any package: a `--test-coverage-functions=100` run against a suite at 87.5% exited 1 with `87.50% function coverage does not meet threshold of 100%`.

**Test naming conventions.** `server.js` exposes no identifiers — no exports, no named functions, only two inline arrow callbacks — so a test name cannot describe a unit or a method. Names state the contract clause instead, and each expected value traces to §2.2.2 and the matrix in §6.6.5.

| Element | Convention | Verified example |
|---|---|---|
| File | `test/<source-stem>.test.js` | `test/server.test.js` |
| Test name | Statement of the reply property asserted, in behavioural form | `returns 200 with text/plain and the exact 14-byte body` |
| Second test name | Statement of the input-independence property | `reply is independent of method and path` |
| Hooks | `before` starts and waits for readiness; `after` terminates the child | Ran green as a two-test suite |
| Assertions | One clause per assertion, with the literal expected value inline | `assert.equal(res.headers.get('content-length'), '14')` |

**Test data management.** There is no data to manage: no fixture file, no seed script, no database, no environment variable and no generated input. The complete input space is a method, a path and an optional body, and the complete expected output is five literals.

| Expected value | Literal asserted | Source of truth |
|---|---|---|
| Status | `200` | `server.js` line 7; measured |
| Body | `Hello, World!\n` — 14 bytes, trailing newline included | `server.js` line 9; measured `wc -c` = 14 |
| `Content-Type` | `text/plain`, no `charset` parameter | `server.js` line 8; measured header |
| `Content-Length` | `14` | Derived by the runtime from the body; measured |
| `Connection` / `Keep-Alive` | `keep-alive` / `timeout=5` | Runtime default, not set by the application (§6.1.2.3) |

Expected values are duplicated in the test deliberately, because that duplication is the only thing that detects a contract change; they must not be imported from `server.js`, which exports nothing in any case. The `Date` header must be excluded from assertions because it varies per response. Input variety is the one place where the test generates cases, and every case must produce the identical reply.

| Input variation | Case used | Expected reply |
|---|---|---|
| Method | `GET`, `POST`, `HEAD` | `200`, same headers, same 14-byte body on `GET`/`POST` |
| Path | `/`, `/health`, `/arbitrary/path?x=1` | Identical to `/` — no route exists (§6.1.2.1) |
| Body | `POST` with `x=1`, and with `Content-Length` declared but no body sent | Reply arrives without reading the body |

#### 6.6.2.2 Integration Testing

**Service integration test approach.** There is no service-integration suite because there is no second service: the only import is core `http`, the install graph resolves to zero packages, and the process makes no outbound call (§6.1.2.2). The single integration boundary is the one between the process and the host's TCP stack, crossed by the test client. That boundary is worth testing precisely, and it is the only thing this level covers.

| Integration surface | What the test observes | Failure it detects |
|---|---|---|
| Loopback socket | A `fetch` to `http://127.0.0.1:3000/` connects and returns | Process not started, wrong bind, port taken by another process |
| Process `stdout` | The single line `Server running at http://127.0.0.1:3000/` | Start-up failure that exits before binding |
| Process exit status | `143` after `SIGTERM`; `1` on a bind conflict | Absent or altered lifecycle behaviour |
| Socket release | A post-teardown connect is refused | A leaked listener that would fail the next run |

**API testing strategy.** The API is one endpoint and one reply, so the API suite is a set of assertions against the measured wire contract. Because every request receives the same response, the highest-value assertions are the exact bytes and the input independence, not a spread of paths.

| Assertion | Expected | Notes |
|---|---|---|
| Status line | `200 OK` | Independent of method and path |
| `Content-Type` | exactly `text/plain` | No `charset` parameter — a prefix or regex match would let a contract change pass |
| `Content-Length` | `14` | Equality with the body byte count, not with a re-derived length |
| Body | `Hello, World!\n` via `await res.text()` | The trailing newline is part of the contract and must survive trimming |

Protocol-level cases belong to the same integration surface but two of them cannot sit in a routine suite: a malformed request line yields `400` and an oversized header block yields `431` immediately (§6.1.4.1), whereas a stalled header block only produces `408` after the 60-second `headersTimeout`, which no fast suite should wait for. Those cases are documented as manual probes rather than automated tests, and the second-instance case (`EADDRINUSE`, exit 1) is cheap enough to automate as a negative test.

**Database integration testing.** Not applicable. No driver is imported, no filesystem path is opened, no cache or session store exists, and no durable state is written (§6.1.4.2). There is consequently no schema, no migration, no seed data and no transaction boundary for a test to set up or roll back — the entire system state is the bound socket.

**External service mocking.** Not applicable, for the mirror-image reason: nothing is called out, so nothing is stubbed. This has a practical benefit for any harness: the suite requires no network egress beyond loopback and no credential, token or fake server, so it runs unchanged in a sandboxed or offline CI runner once the Node.js runtime is present. No `nock`, MSW, WireMock or equivalent is needed or should be added — introducing one would mean introducing the dependency the repository is built to avoid (§3.2.2).

**Test environment management.** The environment requirement is one host with a Node.js runtime and a free loopback port, which is trivial to provide and easy to get subtly wrong. The constraints below follow from two source literals and from the absence of any configuration surface.

| Environment requirement | Reason | Symptom if violated |
|---|---|---|
| Exclusive ownership of `127.0.0.1:3000` | Address and port are `const` literals (`server.js` lines 3–4) | Unhandled `EADDRINUSE`, process exit 1, no readiness line |
| Test client on the same host or network namespace | Listener is bound to loopback | Connection refused from any other host or from outside a container |
| Start-up synchronised on the `stdout` readiness line | No health endpoint exists; every path returns the same `200` | A fixed `sleep` makes the suite flaky on a slow runner |
| One suite at a time | Single fixed port for the whole system | Two concurrent jobs collide on the port |
| Teardown by signal, then verify the port is free | No `SIGTERM` handler; the port is released only when the process exits | A leaked process fails every later run on that host |

Provisioning is a checkout, an optional `npm ci` that fetches nothing, and a runtime — no container, no database service, no broker, no secret (§3.6.4). Resource needs are one core and a negligible resident set: the handler allocates nothing proportional to input, and the only shared resource that must be reserved is the port (§6.1.3.4). Publishing a container's port would not help, because a container's `127.0.0.1` is its own loopback — the probe must run inside the same container or the address constant must change (§3.6.3).

#### 6.6.2.3 End-to-End Testing

**E2E test scenarios.** The system has exactly one end-to-end journey, and every valid scenario is a facet of it. Four scenarios cover the whole observable lifecycle, and all four were exercised against the checkout.

| ID | Scenario | Steps | Expected result |
|---|---|---|---|
| E2E-01 | Start-up | Spawn `node server.js`; read `stdout` | Readiness line printed; port bound |
| E2E-02 | Serve | `GET /`, then `POST /` with a body | `200`, `text/plain`, 14-byte body each time |
| E2E-03 | Shutdown | Send `SIGTERM`; probe the port | Process exit 143; connection refused afterwards |
| E2E-04 | Bind conflict | Start a second instance while the first holds the port | Exit 1, `EADDRINUSE` on `stderr`, no readiness line |

There is no multi-step business transaction to script — no login, no state transition, no persistence — so an end-to-end suite here is a lifecycle test, not a user-journey test. §4.3 records the same single flow from the workflow side.

**UI automation approach.** Not applicable. The system serves a `text/plain` body and ships no HTML, CSS, client JavaScript, template or asset folder (§3.2.1), so there is no DOM to query, no selector to maintain and no rendering to compare. No browser driver — Playwright, Puppeteer, Cypress or Selenium — is needed, and adding one would be the largest possible dependency addition for a system with no interface. Assertions are made on response bytes, which is stricter than a rendered-text comparison would be: it catches the missing trailing newline and the absent `charset` parameter that a browser-normalised comparison would hide.

**Test data setup and teardown.** Set-up is limited to process start, and tear-down to process termination; there is no state to seed or reset because the system writes nothing and retains nothing between requests. The two rules that matter are that tear-down must not assume a graceful shutdown (none exists — the measured result of `SIGTERM` is exit 143 with no shutdown output) and that tear-down must confirm the port was actually released, since a leaked listener fails the next run with `EADDRINUSE` rather than with a test failure that names the cause.

| Phase | Action | Completion signal |
|---|---|---|
| Set-up | `spawn(process.execPath, ['server.js'])` with `stdout` piped | Readiness line observed, or the hook fails after a bounded wait |
| Exercise | Issue requests with `fetch` | Response received |
| Tear-down | `child.kill('SIGTERM')` | Process exited; a follow-up connect is refused |
| Verification | Re-probe the port | Refused connection confirms a clean environment for the next run |

**Performance testing requirements.** No performance threshold exists to test against: the repository holds no benchmark, no load script and no stated SLA (§6.1.3.3, §5.4.5), and none can be derived from a system whose reply is a constant. What a suite can assert about time is narrow and worth stating, because it is the only timing contract the code creates: readiness follows a single module evaluation and one bind, so a bounded readiness wait is a legitimate assertion, while response latency is input-independent and therefore meaningless to compare across cases. Capacity characteristics are documented rather than tested — the inherited `headersTimeout` of 60 s, `keepAliveTimeout` of 5 s and 16 384-byte header cap (§6.1.3.4) — and a load-testing exercise would need an external driver writing to a host that owns port 3000.

| Timing property | Assertable in the suite | Basis |
|---|---|---|
| Time to readiness | Yes — a bounded wait, not a fixed sleep | One module evaluation and one bind; measured well under one second |
| Response latency | No meaningful assertion | Constant work per request; no threshold exists |
| Behaviour under concurrency | Only that replies stay identical | Six concurrent probes each received `200` in the recorded probes of §6.1.3.1 |
| Timeout-limit behaviour | Not in a fast suite | `408` requires the 60-second `headersTimeout` to elapse |

**Cross-browser testing strategy.** Not applicable: no browser is a client of this system. The portability dimension that does exist is the runtime itself, because `package.json` declares no `engines` field, so nothing pins the Node.js version a deployment or a suite may use (§3.2.3). The suite's runtime floor is higher than the server's (§6.6.2.1), so a compatibility matrix that matters here has two rows — the oldest runtime the server supports, and the oldest runtime the suite's own APIs support — rather than a list of browsers.


### 6.6.3 Test Automation

No automation is configured, and none can be inherited: the tracked tree holds no workflow directory, no `*.yml` or `*.yaml` file, no Jenkinsfile, no Makefile and no task runner (§3.6.4). What follows is therefore the automation contract a pipeline would have to satisfy, expressed in commands that were each run against this checkout, plus the failure modes a naive pipeline falls into here.

**CI/CD integration.** The suite is automatable without installing anything, so a pipeline step is one command rather than a framework setup. The table below is the complete set of steps; steps 1 and 5 are optional and step 3 is the one that catches a silent green run.

| # | Step | Command | Pass condition |
|---|---|---|---|
| 1 | Provision a runtime | Install Node.js satisfying the suite floor (§6.6.2.1) | `node --version` prints a supported release |
| 2 | Reproducible install | `npm ci` | `audited 1 package`; no package fetched, no `node_modules` needed |
| 3 | Assert the suite is non-empty | `node --test test/server.test.js` with the test count parsed from the report | At least the expected number of tests ran |
| 4 | Run with coverage gates | `node --test --experimental-test-coverage --test-coverage-lines=100 test/server.test.js` | Exit 0 and no `does not meet threshold` line |
| 5 | Report | `--test-reporter=junit --test-reporter-destination=report.xml` | Machine-readable results for the pipeline's test report |

`npm test` must not be a pipeline gate. It is npm's placeholder — `echo "Error: no test specified" && exit 1` (`package.json` line 7) — and it exits 1 unconditionally, measured, so a pipeline that runs it either fails on every commit or is configured to ignore its status, and both outcomes destroy the signal. Replacing that script is a one-line edit that removes the caveat, but it changes the fixture, which `README.md` line 2 prohibits.

**Automated test triggers.** No trigger exists, because no pipeline exists. The requirements a pipeline author would need to express are these: the suite must run on every change and before any release of the artefact, since the artefact is the source file and there is no build step to serve as a checkpoint (§3.6.2); runs must not overlap on one host, because the port is exclusive; and a run must not be triggered on two runners that share a network namespace, since the bind is loopback-only and a probe from a different host fails with connection refused.

| Trigger requirement | Value for this system | Reason |
|---|---|---|
| Change trigger | Every commit or pull request touching `server.js` or the manifests | The source file is the deployed artefact |
| Concurrency policy | Serialised per host; at most one job owning port 3000 | Fixed port, exclusive bind |
| Runner locality | Job must both spawn the process and probe it | Loopback-only bind |
| Egress requirement | None after the runtime is present | Zero packages to fetch; no external call |

**Parallel test execution.** Parallel execution is the one automation dimension this system forbids outright rather than leaves unconfigured. Both parallelism mechanisms the runner offers collide with the same fixed resource: two test files run as two child processes that each spawn a server, and two concurrent jobs on one host do the same. The measured outcome of the second bind is an unhandled `'error'` event and exit code 1, which surfaces as an infrastructure failure rather than as a test result.

| Parallelism mode | Feasible | Constraint |
|---|---|---|
| Concurrent test files within one run | No | Each file's harness spawns a server; the second binds port 3000 and exits 1 |
| Concurrent jobs on one host | No | Same collision; there is no second port to move to (§6.1.3.1) |
| Tests inside one file | Sequential by default | Justified: the reply carries no state, so ordering is irrelevant but contention is not |

Run the suite with `--test-concurrency=1`. Do not treat a failure under concurrency as a flake to be retried: it is the designed single-instance contract being violated, and retrying masks a genuine environment defect.

**Test reporting requirements.** The runner produces the report; nothing needs to be parsed or formatted by hand. All four reporters were confirmed working on the environment's runtime, and `--test-reporter-destination` sends the report to a file so the readiness line on the child's `stdout` never contaminates structured output.

| Report need | Mechanism | Note |
|---|---|---|
| Human-readable console output | `--test-reporter=spec` | Default on a TTY in current releases |
| Structured, tool-consumable results | `--test-reporter=junit` | Write to a file with `--test-reporter-destination` |
| Coverage numbers | `--experimental-test-coverage` | Attributes only code loaded in the runner process (§6.6.2.1) |
| Pass/fail signal for the pipeline | Process exit status | Exit 0 on success, 1 on a failed test or an unmet coverage threshold |

**Failed test handling.** Three failure classes must be told apart, because the exit status alone conflates them: an assertion failure (`Content-Length` no longer 14, body bytes changed), an environment failure (port occupied, wrong host), and a runner failure (no tests discovered). Only the first is a defect in the system; the second is a harness defect; the third is a configuration defect that nevertheless reports success.

| Failure class | Observable signature | Correct handling |
|---|---|---|
| Contract change | Assertion message naming the exact clause, exit 1 | Treat as a defect in `server.js`; the expected literal is the contract |
| Start-up / port | `EADDRINUSE` on the child's `stderr`, exit 1 before any test runs | Fail fast; do not retry blindly or switch ports |
| Readiness timeout | Bounded wait elapses with no readiness line | Fail with the child's `stderr` attached; a longer sleep hides the cause |
| Empty discovery | `# tests 0`, `# pass 0`, exit 0 | Fail the job on the parsed test count (§6.6.3, step 3) |

Empty discovery deserves emphasis because it is the one failure that looks like success: `node --test` in this repository's root, with no test file present, prints `# tests 0 / # pass 0 / # fail 0` and exits 0. Until the suite is added, a pipeline invoking `node --test` has a permanently green gate that checks nothing.

**Flaky test management.** No flaky test is recorded, and there is nothing in the suite that should vary between runs: the reply is a literal, no clock is asserted, no network is contacted beyond loopback, and no state survives a request. The realistic flake sources are all environmental, and each has a specific mitigation rather than a retry.

| Flake source | Symptom | Mitigation |
|---|---|---|
| Fixed `sleep` instead of readiness wait | Occasional first-request `ECONNREFUSED` on a slow runner | Wait for the readiness line with an upper bound; measured start-up is well under one second |
| Teardown racing the next run | Intermittent `EADDRINUSE` on launch | Kill the child, then wait for exit and probe the port before returning |
| Keep-alive socket reuse | Late test issues a request after the runtime closed the idle socket (about 5 s) | One request per assertion group, or a fresh client per test |
| Leftover process from a crashed run | Every subsequent run fails at bind | Fail the run with a diagnostic naming the owning process; do not auto-kill by pattern |

Automatic retries are inappropriate here. A retried bind conflict will always succeed on the second attempt only if the first process died, which means the retry hides a leak; and a retried assertion failure cannot pass, because the expected value is a constant. Quarantine is likewise unnecessary: one test file with two assertions has no isolation problem to manage.


### 6.6.4 Quality Metrics

Quality metrics here serve one purpose: proving that a 14-line fixed reply is still exactly what it was. Throughput, latency distribution and defect escape rate have no baseline in this repository — no benchmark, no SLA, no incident history — so the metrics below are limited to those that can be measured on the runtime and enforced without adding a dependency.

**Code coverage targets.** One file, three executable ranges, one request to reach them all. The targets are absolute rather than aspirational because the ceiling was measured.

| Scope | Metric | Target | Basis |
|---|---|---|---|
| `server.js` | Functions | 3 of 3 (100%) | Measured: all three V8 ranges hit with a single `GET /` |
| `server.js` | Lines | 100% of 14 | No unreachable statement exists in the file |
| `server.js` | Branches | Not applicable | No conditional or loop construct to branch on |
| Suite files | Lines | Not a target | Test code is counted only because the report includes it |

Coverage for `server.js` is collected through an in-process harness or a gracefully exiting child, not through the socket-driven suite, for the attribution and flush reasons recorded in §6.6.2.1. A team that only runs the socket suite should treat the coverage report as informational and rely on the contract assertions as the actual gate.

**Test success rate requirements.** The suite is deterministic, so the required success rate is 100% and any failure is a signal — there is no acceptable flake rate to budget for.

| Measure | Requirement | Rationale |
|---|---|---|
| Pass rate on a clean host | 100% of assertions | Fixed reply, no external dependency, no timing assertion |
| Number of tests actually executed | At least the declared count, enforced by the pipeline | A zero-test run exits 0 (measured), so the count is the real gate |
| Retries permitted | None | A retried bind conflict hides a leaked process; a retried assertion cannot pass |
| Skips permitted | None in the contract suite | A skipped contract test is indistinguishable from an absent one |

**Performance test thresholds.** There are none to enforce, and stating that precisely is more useful than inventing one. The repository contains no benchmark, load generator or profiling output, and no SLA is recorded anywhere (§5.4.5). What can be bounded is start-up, because the code makes it short and fixed: one module evaluation and one bind, measured well under a second, so a readiness timeout of a few seconds is generous and a failure at that bound is a real defect rather than a slow machine.

| Candidate threshold | Status | What to do instead |
|---|---|---|
| Response latency | No threshold; none defined in the repository | Assert reply equality, not duration |
| Throughput or concurrency limit | No threshold | Note the inherited runtime limits (§6.1.3.4) rather than test against them |
| Start-up readiness | Asssertable as a bounded wait | Fail the hook if the readiness line does not appear within the bound |
| Timeout-limit behaviour (`408` at 60 s) | Verified manually, not automated | Keep out of the fast suite; probe on demand (§6.1.4.1) |

**Quality gates.** Four gates are enforceable today using only the runtime, and each was exercised. The first is mandatory; the second and third are the coverage gates; the fourth prevents the empty-green condition.

| Gate | Command | Pass condition |
|---|---|---|
| Contract suite | `node --test test/server.test.js` | Exit 0 with the full test count reported |
| Line coverage | `--experimental-test-coverage --test-coverage-lines=100` | Exit 0; no threshold message |
| Function coverage | `--test-coverage-functions=100` | Exit 0; a run at 87.5% exited 1 with the threshold message |
| Non-empty discovery | Parse `# tests` from the report | At least the expected count; never gate on exit status alone |

`npm test` is excluded from the gate set: it exits 1 unconditionally (§6.6.3), so it can neither pass nor inform.

**Documentation requirements.** Because the contract lives in literals rather than in types, the suite's expected values are the specification and must be documented next to them.

| Artefact | Requirement | Located in |
|---|---|---|
| Contract values | Status, media type, length and exact body bytes recorded with their source lines | §6.6.2.1, §6.6.5 |
| Requirement traceability | Each automated assertion mapped to the requirement it verifies | §6.6.5 |
| Manual probes | Protocol cases excluded from the fast suite, with their expected status and how to trigger them | §6.1.4.1, §6.6.3 |
| Change rule | Any edit to `server.js` lines 7–9 updates the expected literals in the same change, or the suite fails by design | §6.6.2.1 |
| Environment preconditions | Exclusive port, same-host probe, serialised execution | §6.6.2.2, §6.6.6.2 |

Two documentation gaps should be stated rather than glossed: no runbook, checklist or test-plan document exists in the repository (there is nowhere to keep one — the tracked tree is six files), and no record of a historical test run exists either, so every metric in this section is derived from a probe of the current checkout rather than from trend data.


### 6.6.5 Test Strategy Matrix

The matrices below are the operational summary of this section: which test levels exist, which contract clauses are covered by which assertions, and how each requirement traces to a check. Every tool named is built into the Node.js runtime, and every status was verified against the checkout.

**Test strategy matrix.** The "Status" column distinguishes what exists in the tracked tree from what is documented here as the retained approach; no test file is currently present, so the automated rows are the approach this section specifies rather than code already committed.

| Test level | Scope in this system | Tooling | Status |
|---|---|---|---|
| Unit | The fixed reply: status, media type, length, exact bytes | `node:test`, `node:assert/strict`, `fetch`, `spawn` | Approach specified; no test file tracked |
| Integration | Process ↔ loopback socket, readiness line, exit status | `fetch`, `spawn`, `stdout` capture | Approach specified; no test file tracked |
| Contract (API) | Every method and path returns the identical reply | `fetch` with method/path variants | Approach specified |
| End-to-end | Start, serve, terminate, port released; bind conflict | `spawn`, `SIGTERM`, follow-up probe | Approach specified; all four steps measured manually |
| Coverage | `server.js` line, function and branch reach | `--experimental-test-coverage`, `NODE_V8_COVERAGE` | Measured: 100% line and function reachable |
| Performance | Start-up readiness bound only | Bounded readiness wait | No threshold defined anywhere in the repository |
| UI / cross-browser | None — no interface, no browser client | Not applicable | Not applicable |
| Security | Access is the loopback bind; protocol-limit replies | Manual probes only | Documented in §5.4.4, §6.1.4.1 |

**Contract-clause matrix.** Each row is one assertion that a suite must make, traced to the statement in `server.js` that creates the expectation and to the requirement it verifies. The expected values are exact strings and numbers, not patterns, because a regexp or prefix match would pass a contract change.

| Clause asserted | Assertion | Source in code | Requirement |
|---|---|---|---|
| Status is `200` | `res.status === 200` | `server.js` line 7 | §2.2.2 functional contract |
| Media type is `text/plain`, no charset | `headers.get('content-type') === 'text/plain'` | `server.js` line 8 | §2.2.2 response format |
| Body is exactly 14 bytes | `headers.get('content-length') === '14'` and body byte count equals 14 | `server.js` line 9 | §2.2.2 payload |
| Body bytes and trailing newline | `await res.text() === 'Hello, World!\n'` | `server.js` line 9 | §2.2.2 payload |
| Reply independent of method and path | Identical reply for `GET`/`POST` on `/`, `/health`, `/arbitrary/path?x=1` | `server.js` line 6 — `req` unused | §2.2.2 input independence |

**Environment and resource matrix.** These are the conditions a suite must establish before any assertion is meaningful; each is the direct consequence of a source literal or of the absence of a configuration surface.

| Condition | Value | Consequence if unmet |
|---|---|---|
| Runtime | Node.js with `node:test`, global `fetch` and the chosen reporter (§6.6.2.1) | Suite cannot load; runner errors before any test |
| Host | Same host or network namespace as the process | Connection refused; no request reaches the handler |
| Port | `127.0.0.1:3000` held exclusively | `EADDRINUSE`, child exits 1, no readiness line |
| Execution | Serialised, one suite at a time | Two servers contend for one port |
| Resources | One core, negligible memory, no disk, no database, no secret | Nothing to provision; provisioning more adds no coverage |

**Requirement traceability.** The functional requirements of §2.2 map to a small set of automated checks plus two manual probes, and the mapping is complete for the system's observable behaviour.

| Requirement area | Automated check | Manual probe | Level |
|---|---|---|---|
| Fixed reply served on every request | Contract suite: status, headers, body | — | Unit / contract |
| Input independence | Method and path variants | — | Contract |
| Process lifecycle | Start-up readiness, `SIGTERM` exit, port release | — | End-to-end |
| Single-instance constraint | Second launch exits 1 with `EADDRINUSE` | — | Integration |
| Runtime protocol limits | — | `400` on a malformed request line, `431` on oversized headers, `408` after 60 s | Integration (manual) |
| Loopback-only access | — | Connect from another host or address is refused | Security (manual) |

The traceability table is complete rather than partial because the observable surface is one reply and one lifecycle: there is no requirement in §2.2 that lacks a check above, and no check above that exists for a requirement not in §2.2. Any new requirement would necessarily add observable behaviour, which the immutable-source constraint rules out (§5.5, C-1).


### 6.6.6 Test Diagrams

The three diagrams show the one test level that exists in this system: a suite process that spawns the server and asserts on its reply. They are drawn from the measured behaviour of the checkout rather than from a generic testing template, which is why each contains the absences — no database, no stub server, no browser, no second port — that make the rest of a conventional strategy inapplicable.

#### 6.6.6.1 Test Execution Flow

The flow below is the lifecycle of a single run, including the two dead ends a run in this repository actually has: a test file the runner never discovers, and a start-up that cannot complete because the port is held.

```mermaid
flowchart TD
    Invoke["node --test test/server.test.js"] --> Discover{"Test file discovered?"}
    Discover -- "no" --> Empty["# tests 0, pass 0<br/>exit 0 - green but empty"]
    Discover -- "yes" --> Runner["Runner starts one child process for the file"]
    Runner --> Hook["before hook: spawn node server.js"]
    Hook --> Ready{"Readiness line within the bound?"}
    Ready -- "no" --> FailStart["Hook fails: stderr attached, exit 1"]
    Ready -- "yes" --> Run["Assertions issued over fetch"]
    Run --> Assert{"Reply equals the contract literals?"}
    Assert -- "no" --> FailTest["Assertion fails, naming the clause"]
    Assert -- "yes" --> Teardown["after hook: SIGTERM the child"]
    Teardown --> PortFree{"Port 3000 now refused?"}
    PortFree -- "no" --> FailLeak["Leaked listener - next run hits EADDRINUSE"]
    PortFree -- "yes" --> Report["Reporter: spec, tap, dot or junit"]
    FailStart --> Report
    FailTest --> Report
    FailLeak --> Report
    Report --> Gates["Gates: test count, coverage thresholds"]
    Gates -- "all met" --> Green(["Exit 0"])
    Gates -- "any unmet" --> Red(["Exit 1"])
```

The two edges worth reading twice are the ones into `Empty` and into `FailLeak`. The first is why any pipeline must assert a test count rather than trust the exit status. The second is why tear-down verifies the port: a leaked listener turns the next run's failure into an `EADDRINUSE` that names the wrong cause.

#### 6.6.6.2 Test Environment Architecture

The environment is two processes and one socket. Everything a conventional test environment would place around them — a database container, a stub server, a browser grid, a message broker, a second port for parallel workers — is absent, and the dotted edge stands for that absence.

```mermaid
flowchart TB
    subgraph Harness["Test harness - one process per test file"]
        Runner["node --test runner"]
        Suite["test/server.test.js<br/>before, tests, after"]
        Spawner["child_process.spawn"]
        Client["global fetch client"]
        Runner --> Suite
        Suite --> Spawner
        Suite --> Client
    end

    subgraph Sut["System under test - spawned child process"]
        Module["server.js module body<br/>require http, two constants"]
        Handler["Inline request listener<br/>200, text/plain, 14 bytes"]
        Stdio["stdout readiness line and stderr diagnostics"]
        Module --> Handler
        Module --> Stdio
    end

    subgraph Boundary["Host boundary"]
        Socket[("Loopback TCP socket<br/>127.0.0.1:3000 - exclusive")]
        Pipe[("stdout pipe")]
    end

    Spawner -- "spawn node server.js" --> Module
    Client -- "HTTP/1.1 request, any path" --> Socket
    Socket --> Handler
    Handler -- "200 text/plain, Hello World newline" --> Socket
    Socket -- "response bytes" --> Client
    Stdio --> Pipe
    Pipe -- "readiness observed, then proceed" --> Suite
    AbsentNodes["Absent from the environment:<br/>database, broker, stub server,<br/>browser driver, second port"]
    Client -. "no other outbound edge exists" .- AbsentNodes
```

The single socket is the whole integration surface, which is why the suite cannot be parallelised and why the probe must run on the same host: both constraints come from the same edge.

#### 6.6.6.3 Test Data Flow

Data flow in this suite is short and one-directional: generated inputs, a fixed production, and expected values that are literals written into the assertions. Nothing is read from a file, a database or the environment, and nothing produced by the system is persisted.

```mermaid
flowchart LR
    subgraph Inputs["Inputs generated in the suite"]
        Variants["Method and path variants<br/>GET, POST, HEAD on three paths"]
        Payload["Optional request body<br/>never read by the handler"]
    end

    subgraph Production["Data the system produces"]
        Consts["Source literals<br/>200, text/plain, Hello World newline"]
        Wire["Wire response<br/>status, headers, 14-byte body"]
        Consts --> Wire
    end

    subgraph Expected["Expected data, inline in assertions"]
        Lit["200<br/>text/plain without charset<br/>content-length 14<br/>exact 14 body bytes"]
    end

    Variants --> Wire
    Payload --> Wire
    Wire --> Compare{"Observed equals expected?"}
    Lit --> Compare
    Compare -- "yes" --> Pass["Test passes"]
    Compare -- "no" --> Fail["Test fails, naming the clause"]
    Excluded["Excluded from comparison:<br/>Date header, connection reuse timing"]
    Excluded -. "non-deterministic values" .- Compare
```

The exclusion node carries a real requirement: the `Date` header changes on every response and the keep-alive idle close occurs about 5 s after the last request, so both must stay outside the comparison. Asserting either one is the most likely way to make this suite fail intermittently.


### 6.6.7 Example Test Patterns

The patterns below are the working idioms for this system, written against the runtime's built-in APIs. The lifecycle and byte-exact patterns together form a two-test suite that was executed against this checkout and passed; the remaining patterns are the negative and coverage variants that a pipeline needs. Each snippet is a fragment — assertions and helpers are elided where they add no information.

| Pattern | Idiom | What it protects |
|---|---|---|
| Harness lifecycle | Spawn, wait for the readiness line, `SIGTERM` in `after` | Start-up race and port leakage |
| Byte-exact contract | Strict equality on status, media type, length and text | Silent contract drift in the reply |
| Input independence | Loop over method and path variants | Accidental routing or method handling |
| Bind-conflict negative | Second spawn, assert exit 1 | Detection of a lost single-instance contract |
| Coverage harness | In-process require plus one request, then a normal exit | Attributable coverage of `server.js` |
| Fast-suite exclusion | Manual probe for `408`, `431` and `400` | A suite that waits 60 s for one assertion |

**Harness lifecycle.** The bounded wait must observe the readiness line; a fixed `sleep` reintroduces the flake it is meant to remove.

```javascript
before(async () => { child = spawn(process.execPath, ['server.js'], { stdio: ['ignore', 'pipe', 'pipe'] });
  await waitForLine(child.stdout, 'Server running at http://127.0.0.1:3000/', 5000); });
after(() => { child.kill('SIGTERM'); });
```

**Byte-exact contract.** Compare literals, including the trailing newline, and compare the media type without a pattern.

```javascript
assert.equal(res.status, 200);
assert.equal(res.headers.get('content-length'), '14');
assert.equal(await res.text(), 'Hello, World!\n');
```

**Input independence.** Every variant must produce the same reply, because `req` is never read.

```javascript
for (const [method, path] of [['GET', '/'], ['POST', '/health'], ['HEAD', '/arbitrary/path?x=1']])
  assert.equal((await fetch(`http://127.0.0.1:3000${path}`, { method })).status, 200);
```

**Bind-conflict negative.** The second instance must fail on the first attempt — measured as an unhandled `'error'` event with exit code 1 and no readiness line.

```javascript
const second = spawn(process.execPath, ['server.js'], { stdio: ['ignore', 'pipe', 'pipe'] });
second.once('exit', (code) => assert.equal(code, 1));
```

**Coverage harness.** Coverage of `server.js` must be collected in a process that exits normally, so this harness is separate from the socket suite.

```javascript
require('./server.js');                                   // binds 127.0.0.1:3000 as an import side effect
fetch('http://127.0.0.1:3000/').then(r => r.text()).then(() => process.exit(0));
```

Run it as `NODE_V8_COVERAGE=coverage node test/coverage-harness.js`, then enforce the gates with the runner flags: `node --test --experimental-test-coverage --test-coverage-lines=100 --test-coverage-functions=100 test/server.test.js`.

**Manual probes for the excluded cases.** These belong in an operator procedure, not in the fast suite.

```bash
printf 'GARBAGE REQUEST\r\n\r\n' | nc 127.0.0.1 3000    # expect 400 Bad Request
head -c 20000 /dev/zero | tr '\0' 'a' > /tmp/big && true  # oversized header block -> 431
```

A malformed request line returns `400` immediately and an oversized header block returns `431`; a header block that never terminates returns `408` only after the inherited 60-second `headersTimeout`, which is why none of the three belongs in a suite that must stay fast. The remaining manual checks — refusal from another host, identical reply for `/health` — are recorded in §6.1.2 and §6.1.4.1.


### 6.6.8 References

Every statement in this section rests on the six tracked files of the checkout at commit `28e5918`, on probes run against that checkout on Node.js v22.23.5 with npm 11.21.3, or on the Node.js documentation cited below. No test file was added to the checkout: the harnesses used to verify the patterns were kept outside the repository and executed against its `server.js` by absolute path.

**Repository files and folders**

- `` (repository root) — a flat tree of exactly six files and no sub-folders, establishing that no test directory, no test configuration, no fixture, no pipeline definition and no container file exists anywhere in the repository.
- `server.js` — the only code file (342 bytes, 14 lines); `require('http')` on line 1, the `hostname` and `port` literals on lines 3–4, the three-statement request listener on lines 6–10 and `server.listen` with its readiness callback on lines 12–14. Establishes the entire testable surface: no exports, no named functions, no branch, no I/O, no state, and a reply independent of the request.
- `package.json` — package identity, the `main` field naming an absent `index.js` (line 5) and the placeholder `scripts.test` that exits 1 unconditionally (line 7); confirms no `devDependencies`, no test runner and no `engines` floor.
- `package-lock.json` — `lockfileVersion` 3 with a single `packages` entry for the root under key `""`, confirming the install graph resolves to zero packages, which is why every testing tool in this section is a runtime built-in.
- `README.md` — names the checkout `hao-backprop-test` and states `test project for backprop integration. Do not touch!` (line 2), the constraint that makes adding a framework a fixture change rather than a routine improvement.
- `.blitzyignore.txt` and `test.blitzyignore.txt` — both zero bytes, so no repository path was excluded from the evidence above.

**Runtime probes against the checkout**

- `GET /` returning `200 OK`, `Content-Type: text/plain` without a charset parameter, `Content-Length: 14`, `Connection: keep-alive`, `Keep-Alive: timeout=5` and body `Hello, World!\n` (14 bytes counted with `wc -c`) — establishes every literal asserted in §6.6.2.1 and §6.6.5.
- `POST /arbitrary/path?x=1` with a body returning the identical reply — establishes input independence.
- `require('./server.js')` printing `exports keys: []` while binding port 3000 — establishes that the module cannot be required as a pure unit and that the harness must spawn a process.
- A second `node server.js` exiting 1 with an unhandled `EADDRINUSE` error event — establishes the bind-conflict negative test and the serialisation requirement.
- `SIGTERM` producing exit status 143 with no shutdown output and a released port — establishes the tear-down pattern and the missing coverage flush.
- `npm test` exiting 1, and `node --test` in the repository root reporting `# tests 0` with exit 0 — establishes the two automation traps in §6.6.3.
- A two-test suite (spawn, readiness wait, `fetch`, `SIGTERM`) passing 2/2 — establishes that the lifecycle and contract patterns in §6.6.7 work unmodified.
- `--experimental-test-coverage` reporting only the test file, `--test-coverage-functions=100` failing at 87.5% with exit 1, `NODE_V8_COVERAGE` recording nothing for a `SIGTERM`-terminated child, and an in-process harness hitting all three `server.js` ranges — establishes the coverage attribution, gate behaviour and reachable ceiling in §6.6.2.1 and §6.6.4.
- Test-file discovery checks in a scratch directory: `*.test.js`, `*-test.js`, `*_test.js`, `test-*.js` and `test/<name>.js` collected, a plain `<name>.js` not collected — establishes the naming convention.
- Reporters `spec`, `tap`, `dot` and `junit` invoked successfully — establishes the reporting options available without a package.

**Web sources**

- [web] [Test runner — Node.js documentation](https://nodejs.org/api/test.html) — confirms the runnable runner, hook and reporter surface used throughout this section.
- [web] [Node.js 18.0.0 release notes](https://nodejs.org/en/blog/release/v18.0.0) — `node:test` introduced in 18.0.0; global `fetch` available by default from 18.0.0.
- [web] [Node.js 20 is now available](https://nodejs.org/en/blog/announcements/v20-release-announce) — the test runner became stable in 20.0.0, while reporters and code coverage remained non-stable at that point.
- [web] [Node.js test runner, v20.x documentation](https://nodejs.org/docs/latest-v20.x/api/test.html) and [Global objects, v21.x](https://nodejs.org/docs/latest-v21.x/api/globals.json) — `node:test` stable from 20.0.0; `fetch` no longer experimental from 21.0.0; `junit` reporter added in 20.8.0 (18.19.0 on the LTS line).

**Cross-referenced specification sections**

§2.2 (functional contract and requirements traced in §6.6.5), §3.2 (no framework or library, and the compatibility surface the runtime must supply), §3.3 (empty dependency graph, the reason every tool is a built-in), §3.6 (development tools, absent build system and the CI/CD requirements a pipeline must meet), §4.3 (the single business flow the end-to-end scenarios mirror), §5.4.4 and §5.4.5 (loopback access control and the absence of performance requirements), §5.5 (assumptions and constraint C-1, the immutable-source rule), and §6.1 (single deployable unit, inherited runtime limits and the recovery responsibilities that sit outside the process).


### 6.6.9 Security Testing Requirements

Security testing for this system verifies absent capabilities rather than configured controls: there is no authentication, no session, no input handling, no persistence and no dependency, so the test set is small, fully black-box and almost entirely automatable. The single security property the code enforces is the loopback bind at `server.js` line 3, which the kernel enforces rather than the application (§5.4.4). This sub-section records the cases that verify that posture; its evidence is the same checkout and runtime probes listed in §6.6.8.

**Threat surface inventory.** Each row is a surface a security suite tests, with the finding for this repository and the check that confirms it.

| Surface | Present here | Confirming check |
|---|---|---|
| Authentication and authorization | None — no credential is read, no role exists, every request is served | Request without any credential returns `200`; no `401`/`403` path exists |
| Input handling (injection, deserialization, template, XSS reflection) | None — `req` is never read; no `eval`, `JSON.parse`, template or DOM | Crafted path, query and body variants return the identical 14-byte body |
| Transport security | Plaintext HTTP on loopback only; no TLS, no certificate | Loopback returns `200`; the host's non-loopback address is refused |
| Secrets and credentials | None — whole-tree scan for secret-like strings returns nothing | Scan of the tracked tree |
| Dependency supply chain | Zero packages | `npm audit` reports `found 0 vulnerabilities` |
| Resource exhaustion at the protocol layer | Runtime limits only — `400`, `431`, `408` | Manual probes of §6.6.7 |

**Security test cases.** Three cases belong in the automated suite and two in the manual probe set, because one needs a second host or network namespace and one requires a 60-second wait.

| Case | Input | Expected outcome | Mode |
|---|---|---|---|
| SEC-01 Loopback confinement | `fetch` to the host's non-loopback IPv4 address on port 3000 | Connection refused; no reply bytes | Manual (measured: refused) |
| SEC-02 Payload independence | `GET /<script>alert(1)</script>`, `/?q=%00`, `POST` with an oversized body | Identical `200` and identical 14-byte body; no reflection, no echo | Automated |
| SEC-03 No credential gate | Request with no `Authorization` header, and with a malformed one | `200` — the boundary is the interface, not the caller | Automated |
| SEC-04 Oversized headers | Header block above 16 384 bytes | `431`, process unaffected | Manual (immediate, but requires a raw socket client) |
| SEC-05 Stalled headers | Headers that never terminate | `408` after the 60-second `headersTimeout` | Manual, on demand |

SEC-02 is the highest-value automated case after the contract assertions, because it converts the "input is never read" property into evidence: if any future change started inspecting the request, a reflected payload would show up as a body mismatch rather than as a silent behaviour change.

**Tooling position.** No SAST, DAST, secret scanner or dependency scanner is integrated, and none is warranted: the install graph is empty, the source is 14 lines, and there is no web surface a DAST scanner could crawl beyond a single fixed endpoint. Static verification is limited to `node --check` (§3.6.1) plus `npm audit`, which covers the only supply-chain question that exists — whether the zero-package graph has somehow acquired a package. If a scanner is added in a pipeline, it should run with no network access to a stub server, because nothing in the system calls out and any detected egress would itself be the finding.


# 7. User Interface Design

## 7.1 No User Interface Required

**No user interface required.**

The repository defines no user interface. The checked-out tree holds six files and no sub-directory at all: `server.js` (14 lines, 342 bytes), `package.json`, `package-lock.json`, `README.md`, and two empty ignore-list files (`.blitzyignore.txt`, `test.blitzyignore.txt`). No screen, view, stylesheet, client script, template, image or component exists anywhere in that tree, and no dependency of any kind is declared. The sole executable artefact, `server.js`, answers every request with a fixed plain-text body and never inspects the request it receives (`server.js` lines 6–10).

What the system presents to a client is therefore 14 bytes of unformatted text, not a rendered document. The complete observed response to `GET http://127.0.0.1:3000/` is:

```http
HTTP/1.1 200 OK
Content-Type: text/plain
Date: Tue, 15 Dec 2026 07:13:07 GMT
Connection: keep-alive
Keep-Alive: timeout=5
Content-Length: 14

Hello, World!
```

The entire presentation layer is three statements in the request handler, with no markup generation of any kind:

```javascript
res.statusCode = 200;
res.setHeader('Content-Type', 'text/plain');   // Media Type is text/plain, never text/html
res.end('Hello, World!\n');                    // 14 bytes, zero "<" characters
```

A browser pointed at the listener renders those 14 bytes as an unformatted text document. The presentation a human sees is produced entirely by their own client — the terminal, browser text view or curl pipeline. The system contributes no structure, styling, interactivity or client-side logic, so the boundary between the system and its presentation layer is the `Content-Type` header:

```mermaid
flowchart LR
    Client["HTTP client<br/>browser, curl, integration probe"]
    subgraph Proc["node server.js - single OS process, 127.0.0.1:3000"]
        Handler["Inline request handler<br/>req never inspected, no routing"]
        Reply["Fixed reply<br/>200 - text/plain - Hello, World!"]
    end
    Client -->|"any request, any path"| Handler
    Handler --> Reply
    Reply -->|"14 bytes, no markup"| Client
    Reply -.->|"no HTML, CSS or JS"| View["Client-side presentation<br/>unformatted text only, no DOM, styles or scripts"]
```

### 7.1.1 Absence Evidence

Each row below records a search performed over the complete tracked tree, or a measurement taken against a live instance of the checkout's `server.js` on Node v22.23.5.

| Area inspected | What was searched | Result |
|---|---|---|
| UI asset files | Every `.html`, `.htm`, `.css`, `.scss`, `.sass`, `.less`, `.jsx`, `.tsx`, `.vue`, `.svelte`, `.ejs`, `.hbs`, `.pug` file in the tree | None exist; the tree has no sub-folder to hold them |
| Manifests | `package.json` and `package-lock.json` for UI frameworks, component libraries, CSS toolchains and template engines (React, Vue, Angular, Svelte, Next, Nuxt, jQuery, Bootstrap, Tailwind, Express view engines) | `package.json` declares no `dependencies`, `devDependencies` or `engines`; `package-lock.json` (`lockfileVersion: 3`) holds only the root `""` entry, so the install graph is zero packages |
| Markup emission | All files for `text/html`, `<!DOCTYPE`, `<html`, `<body`, `<div`, `<script` | Only hit is `server.js` line 8, which sets `Content-Type` to `text/plain`. No `text/html` Media Type is ever written |
| Static serving and rendering | All files for `express.static`, `sendFile`, `res.render`, view engine, public/ or views/ or static/ or assets/ or components/ or templates/ directories | None present in any commit; the handler writes a literal string and never reads from disk |
| Request handling | `server.js` for any inspection of method, path, headers, query or body | `req` appears only as the unused handler parameter at line 6, so no route can select a different response — every path, including `/index.html`, yields the same body |
| Live response bytes | `GET /` and `GET /index.html` against the running listener | Both return `200`, `Content-Type: text/plain`, `Content-Length: 14`, body `Hello, World!\n`; `od -c` confirms 14 bytes and the body contains zero `<` characters |
| Reachability of any user population | The listener's bind address | `server.js` line 3 pins the literal `127.0.0.1`, so only same-host clients can connect; no remote or browser-based user population exists |


### 7.1.2 Required UI Deliverables Resolved

Each deliverable the UI design template calls for resolves to the same answer, because the system ships no client-side layer. The table below states the resolution and the evidence for it, so a reader can confirm the finding area by area rather than taking the opening note on trust.

| Required deliverable | Resolution for this system | Evidence |
|---|---|---|
| Core UI technologies | None. No rendering runtime, component framework, stylesheet language, bundler or template engine is used, because no client-side code is shipped | `package.json` declares no dependencies; `package-lock.json` resolves zero packages; no UI asset file exists in the tree |
| UI use cases | None. The system has no user-facing task to accomplish; its consumers are operators and test harnesses probing the listener | `README.md` line 2 identifies the repository as a backprop-integration test project; §1.3 records that all workflows are operator- or harness-driven |
| UI / backend interaction boundaries | One boundary exists and it is a plain HTTP exchange, not an application programming interface a UI calls: any request to any path receives `200`, `Content-Type: text/plain`, and the 14-byte body. There is no UI tier above it, so no boundary separates a front end from a back end | `server.js` lines 6–10; observed identical replies for `GET /` and `GET /index.html` |
| UI schemas | None. No form definition, field model, validation schema, client state shape or component contract exists. The response body is an immutable literal with no fields to bind | `server.js` line 9 (`res.end('Hello, World!\n')`); the handler reads no input, so there is nothing to schematise |
| Screens required | None. See §7.1.3 for the paths probed and the response each returned | `server.js` lines 6–10; live probes below |
| User interactions | None. The system exposes no control, input, navigation, form, link or client-side event handler; it does not read cookies, headers or bodies, so no user action can influence its output | `req` is the unused handler parameter at `server.js` line 6; no `Set-Cookie` or `Access-Control-*` header is emitted |
| Visual design considerations | Not applicable beyond one wire-level decision: the media type is fixed to `text/plain` with no charset parameter, so no typography, colour, spacing, layout, iconography, responsive breakpoint, theme, accessibility affordance or design system applies | `server.js` line 8; the 14 response bytes contain zero markup characters |

The one design decision that does belong to this section is the media type, recorded here so the contract is not lost: the response is declared `text/plain` without a `charset` parameter, so character interpretation is left to the client's default rather than stated by the system. Everything else the section would normally cover — screen inventory, navigation model, component hierarchy, interaction states, design tokens — has no subject in this repository.


### 7.1.3 Screens in the Repository

There are no UI screens in the repository to reference — no page, panel, dialog, form or navigation target exists as a file. The only artefact a client can request is the fixed reply in `server.js`, so the probe that comes closest to "opening a screen" is a request for an HTML document. Every such request is answered with the same plain-text body, because the handler never reads the path:

| Requested path | Status | Media type | Body size | Body |
|---|---|---|---|---|
| `/` | 200 | `text/plain` | 14 bytes | `Hello, World!` |
| `/index.html` | 200 | `text/plain` | 14 bytes | `Hello, World!` |
| Any other path, including nested and query-bearing paths | 200 | `text/plain` | 14 bytes | `Hello, World!` |

The practical consequence for anyone looking for a screen: a browser opened on `http://127.0.0.1:3000/` shows the words `Hello, World!` in its plain-text viewer, with no title, no document body, no stylesheet and no script. There is no addressable second screen, no way to navigate between screens, and no rendered state to capture, so this specification carries no wireframe, mock-up or screenshot — none exists to show, and none can be produced without the code change that the repository's own `README.md` line 2 (`Do not touch!`) prohibits.

Two properties of the current design define what any future interface work would face, stated here only to bound the finding rather than to propose a phase. First, `server.js` line 3 pins the listener to the literal `127.0.0.1`, so the service is unreachable from another host and no remote user could load a screen from it. Second, the install graph is empty, so adding a rendering layer, static-asset pipeline or client bundle would be the first dependency the project has ever carried.


## 7.2 References

- `server.js` - the sole executable artefact (14 lines, 342 bytes). Lines 3–4 pin `hostname = '127.0.0.1'` and `port = 3000`; lines 6–10 build the inline request handler in which `req` is unused, `res.statusCode` is set to 200, the Media Type is set to `text/plain`, and the body `Hello, World!\n` is written; lines 12–14 open the listener and log the readiness line. Establishes that no path is routed, no markup is generated and no static file is served.
- `package.json` - the npm manifest: `name` `hello_world`, `version` `1.0.0`, `description` "Hello world in Node.js", `main` `index.js` (a file that does not exist), `scripts.test` set to npm's placeholder that exits 1, `author` `hxu`, `license` MIT. No `dependencies`, `devDependencies` or `engines`, establishing that no UI framework, component library, CSS toolchain or template engine is available.
- `package-lock.json` - `lockfileVersion: 3`, `requires: true`, with a `packages` map holding only the root `""` entry, confirming the install graph is zero packages.
- `README.md` - two lines: `# hao-backprop-test` and `test project for backprop integration. Do not touch!`. Establishes the repository's purpose as an integration-test fixture and its change prohibition.
- `.blitzyignore.txt` - empty (0 bytes); excludes nothing, so every file above was in scope.
- `test.blitzyignore.txt` - empty (0 bytes); excludes nothing.
- `"" (repository root)` - flat, six files and zero sub-directories. Contained no `public/`, `views/`, `static/`, `assets/`, `components/`, `client/` or `templates/` folder at any depth, and no `.html`, `.htm`, `.css`, `.scss`, `.sass`, `.less`, `.jsx`, `.tsx`, `.vue`, `.svelte`, `.ejs`, `.hbs` or `.pug` asset.
- Cross-referenced specification sections (not files): §1.2 System Overview and §1.3 Scope, both of which independently record that the system has no end-user interaction and no consumer, administrative or authenticated user class — consistent with the finding in this section.

No web source was consulted; every statement above rests on the repository contents and on responses measured against a live instance of `server.js` on Node v22.23.5.


# 8. Infrastructure

## 8.1 Infrastructure Applicability Assessment

**Finding: Detailed Infrastructure Architecture is not applicable for this system.**

The checkout at commit `28e5918` is a standalone Node.js application — one OS process, one 342-byte source file, one loopback listener — with no deployment infrastructure of any kind. The tracked tree holds six files in the repository root and no sub-folders: `server.js`, `package.json`, `package-lock.json`, `README.md` and two zero-byte ignore lists. There is no provisioning definition, no machine image, no cluster descriptor, no pipeline, no configuration store, no state store, no secret, no monitoring agent and no outbound connection anywhere in it. `README.md` line 2 states the intent plainly: `test project for backprop integration. Do not touch!`. What therefore remains in scope, and is documented through the rest of this section, is the minimal build and distribution requirement: a Node.js runtime, zero packages, one source file to copy, and a process that must own `127.0.0.1:3000` on the same host as its probe.

**The five structural facts that decide the finding.** Each is verifiable in the tracked files or by running them, not inferred from missing documentation.

| Fact | What the repository shows | Why it settles the finding | Evidence |
|---|---|---|---|
| No provisioning artefact exists | No `Dockerfile`, `.dockerignore`, Compose file, Helm chart, Kubernetes manifest, Terraform or Pulumi module, Ansible playbook, `nginx` or `pm2` configuration, `systemd` unit, Makefile or CI workflow | Infrastructure as code has nothing to read; the deployment unit is a file copy, not a provisioned resource | `git ls-files` returns six root files; `find` over the working tree returns no other file |
| There is nothing to provision for | Sole import is the built-in `node:http`; the install graph resolves to zero packages; no database, cache, queue or object store is referenced | No service dependency has to be created, sized, secured or backed up alongside the process | `server.js` line 1; `package-lock.json` `packages` map holding only the `""` root |
| No environment-specific configuration surface | Host and port are module-level `const`s; `process.env`, `process.argv` and any config file are never read; no secret or credential appears in any file | Dev, staging and production cannot differ, so there is no per-environment infrastructure to manage | `server.js` lines 3–4; keyword scan for `docker|k8s|terraform|helm|ansible|process.env|deploy|nginx|pm2|systemd` matched only the npm placeholder test script |
| There is no durable state | No filesystem, database, session or cache access exists; every reply is a compile-time literal | No volume, backup target, snapshot schedule, replication pair or restore procedure is needed | `server.js` lines 6–10 contain no I/O; no store is referenced in any file |
| The artefact is immutable by policy | One commit holds the complete system; `README.md` line 2 forbids modification | Infrastructure cannot be added by configuration or a sidecar descriptor, because none exists and none may be introduced | `git log`, `README.md` line 2 |

**How the prompt's infrastructure areas resolve for this system.** Each is answered in the sub-sections below as a precise absence or as a measured minimum, so a reader can confirm that no capability is hidden elsewhere in the tree.

| Prompt area | Where answered | Finding in one line |
|---|---|---|
| Deployment environment, target assessment, environment management | §8.2, §8.3 | One local single-host environment with no provisioning, no IaC, no configuration channel, no promotion path and no backup obligation, because the system holds no state |
| Cloud services, containerization, orchestration | §8.4, §8.5, §8.6 | None used, and none usable as written: the loopback bind makes a container's published port unreachable and gives an orchestrator no health signal, no config injection and no metric to scale on |
| CI/CD pipeline | §8.8 | No pipeline, trigger, gate, artefact store or release process is defined; the pipeline that would exercise the system is a six-step sequence derived from the code (§3.6.4) |
| Infrastructure monitoring | §8.9 | No agent, exporter or metric exists; observation is host-level and external, taken from the readiness line, `stderr`, exit status and `/proc` sampling (§6.5) |
| Required diagrams | §8.10 | Four diagrams: the host-boundary architecture, the deployment workflow, the promotion flow that has no environments to promote through, and the loopback-only network path |

**What the section does document.** Three things are genuinely required to run this system, and each is stated with a measured basis rather than a convention: the host prerequisites and resource envelope (§8.2.2), the build-free distribution of a single source file with its `npm` invocation contract (§8.7), and the external monitoring that substitutes for any infrastructure telemetry (§8.9). Everything else — pipelines, images, clusters, autoscaling, backup infrastructure, compliance regimes — is recorded as absent, with the evidence that establishes the absence.


## 8.2 Target Environment Assessment

### 8.2.1 Environment Type and Geographic Distribution

**Environment type: single-host, on-premises-equivalent local compute.** No cloud provider is selected, no managed service is consumed, and no account, region, credential or IAM role is referenced anywhere in the tree. The process binds the literal `127.0.0.1` (`server.js` line 3), which turns the deployment target into "the machine the caller runs on" — the environment the code actually supports is a developer workstation, a QA virtual machine or a CI build agent, and the repository's own branch names (`QA-win-vm-15-dec`, `origin/QA-Linux-env-20-nov`) describe exactly that kind of disposable QA host.

| Environment dimension | Position in this system | Basis |
|---|---|---|
| Hosting model | Local single host; on-premises-equivalent; no cloud, hybrid, multi-cloud, serverless or edge deployment | `server.js` line 3; no provider SDK, credential or endpoint in any file |
| Replication and topology | One process per host, one core, one exclusive loopback port; no replica set, failover pair or shared front door | `server.js` lines 3–4; second instance fails with `EADDRINUSE` and exit 1 (§6.1.3.1) |
| Environment demarcation | Branch refs only, with identical content: `main`, `QA-win-vm-15-dec`, `origin/QA-Linux-env-20-nov` and `origin/QA-win-vm-15-dec` all resolve to commit `28e5918` | `git for-each-ref`; no environment name appears in code or configuration |
| Platform dependency | OS-agnostic within Node.js's supported platforms — the only import is a built-in module, and nothing is OS-specific | `server.js` line 1; no native addon and no platform branch |

**Geographic distribution: none, and none expressible.** There is no region, availability zone, CDN edge, cross-region replication or latency-based routing, and the loopback bind means a second site would serve no caller at the first — a probe on another machine cannot reach the listener at all (connection to the host's LAN address on port 3000 is refused). The system's geographic requirement is therefore exactly one host, in exactly one location, shared with its probe. That single fact drives every cost and availability conclusion in this section: a remote host buys no reachability, so it is never worth provisioning.

### 8.2.2 Resource Requirements and Sizing Guidelines

**Nothing is declared; everything below is measured.** `package.json` carries no `engines` field, so no Node.js version is constrained; there is no container, cgroup or runtime flag setting a CPU or memory limit; and the process buffers no request payload because `req` is never read. The resource envelope is consequently small, flat and input-independent.

| Resource | Measured requirement | Basis |
|---|---|---|
| CPU | One core, one event loop. `cluster`, `worker_threads` and `child_process` are never imported, so additional host cores go unused by this process | 7 OS threads in the process; no worker pool configured |
| Memory | Resident set 47,736 kB at idle and 58,456 kB after 200 sequential requests; the highest figure recorded against this checkout is 62,320 kB after 5,000 requests at 100-way parallelism (§6.5.3.5) | `/proc/<pid>/status` `VmRSS` on Node v22.23.5; `VmSize` 750,368 kB virtual |
| Disk | 913 bytes for the working tree (342 of them `server.js`), 599 bytes as a packed tarball; the Node.js runtime itself dominates the disk footprint | `du`, `npm pack --dry-run` |
| Network | One TCP port, `127.0.0.1:3000`, held exclusively for the process lifetime; no egress and no second listener | `server.js` lines 3–4, 12; socket table shows `LISTEN` on `0100007F:0BB8` |
| File descriptors | 22 open, of which exactly one is a socket; idle keep-alive sockets are closed by the runtime after about 6 s | `/proc/<pid>/fd` count; inherited `keepAliveTimeout` of 5,000 ms |
| Runtime prerequisite | Any Node.js release that provides the `node:http` server API; v22.23.5 is the verified one | `server.js` lines 1, 6; `node --check server.js` exits 0 |

**Sizing guidelines.** The process is single-threaded and allocation-free per request, so capacity is bounded by open sockets and port ownership rather than by CPU work. The tiers below are the only distinctions that matter; anything above the recommended tier cannot be consumed by this process.

| Tier | Allocation | Verdict |
|---|---|---|
| Minimum workable | 1 vCPU, 128 MB memory, the source file plus a Node.js runtime | Fits the 62 MB observed peak with roughly 2× headroom; the process performs no per-request allocation proportional to input |
| Recommended for a shared CI agent | 1 vCPU, 128–256 MB, exclusive ownership of `127.0.0.1:3000` for the duration of the run | Port exclusivity, not memory, is the real constraint: a co-located job binding port 3000 terminates this instance at launch with exit code 1 |
| Over-provisioned | More than 1 core, more than 256 MB, any autoscaling group | No measurable gain — one core is used, nothing is buffered, and no scaling signal exists to trigger on (§6.1.3.2) |

**Two sizing rules worth stating explicitly.** First, size for probe concurrency and port exclusivity, never for throughput: a stalled client occupies a socket for up to `headersTimeout` (60 s) regardless of how small the workload is. Second, budget the runtime rather than the application — the 913-byte checkout is three orders of magnitude smaller than the interpreter that runs it.

### 8.2.3 Cost Estimates

**The current run cost is zero.** The system provisions no resource of its own: it runs as one process on a host that already exists for another reason — a developer machine or a CI agent — and consumes one core's spare capacity, under 64 MB of resident memory and less than a kilobyte of disk. No database, queue, cache, log store, load balancer, DNS record or secret store is required, so there is no fixed platform fee to carry and nothing that bills while idle.

The table gives indicative costs for the hypothetical case where a dedicated host is provisioned anyway. No cloud provider is selected by this repository, so these figures are external list prices recorded for budgeting only, not commitments or platform facts.

| Scenario | Footprint required | Indicative monthly cost | Basis |
|---|---|---|---|
| Co-located with the probe on an existing developer or CI host | 1 vCPU share, ≤64 MB RSS, <1 kB disk, exclusive loopback port | $0 incremental | Measured footprint §8.2.2; no separate resource is created |
| Smallest dedicated x86 virtual machine | 1–2 vCPU, 512 MB, 10–20 GB disk | $4.00–$5.00 | DigitalOcean 1 vCPU / 512 MiB droplet at $4.00; AWS Lightsail 2 vCPU / 512 MB bundle at $5.00 [web] |
| Smallest dedicated Arm instance | 2 vCPU, 0.5 GiB, plus block storage and a public IPv4 | ≈$6.70–$7.50 | AWS EC2 `t4g.nano` at $0.0042/h ≈ $3.07 plus ≈$3.65 public IPv4 and EBS [web] |
| Larger shared-vCPU plan | 2 vCPU, 4 GB, 40 GB disk | ≈$4.14 (€3.79 net, 2025 list) | Hetzner Cloud CX22 [web] |

**Why the cheapest option is also the only functional one.** Because the listener is bound to loopback, a remote host serves only the callers on that host. Paying for a dedicated machine therefore buys reachability for nobody unless the probe is moved onto it as well — which makes co-location with the existing host, at zero marginal cost, both the cost-optimal and the correct placement. The remaining cost discipline follows from the same structure: there is no idle-capable component to shut down, no data transfer to meter beyond the loopback interface, and no in-process metering that could report spend (the process emits one 41-byte line and nothing else, §8.9). Infrastructure cost monitoring for this system is therefore a matter of counting hosts, not of instrumenting the workload.

### 8.2.4 Compliance and Regulatory Requirements

**No compliance regime is declared, and the workload gives most regimes nothing to govern.** The handler never reads the request — method, path, headers and body are all discarded — so no personal, financial, health or otherwise regulated data is received, stored, transformed or forwarded. With no persistence, no outbound connection and no log content, the system has no data-residency, retention, erasure or breach-notification obligation arising from its own behaviour.

| Regime or requirement | Applicability | Basis |
|---|---|---|
| Data protection (GDPR-class), PCI DSS, HIPAA | No application-level scope — no personal or regulated data is read or retained | `server.js` lines 6–10; no store, no log content, no outbound call |
| Transport security and authentication controls | Not implemented: plaintext HTTP, no TLS, no authentication, no authorization, no session | No `node:https`/`node:tls` import; `req` never inspected (§6.4) |
| Auditability and change control | No audit trail, no log retention, no signed artefact; change control is a written instruction only | `README.md` line 2 `Do not touch!`; single commit `28e5918`; one unstructured log line |
| Licensing and distribution | MIT licence — permissive, no distribution restriction beyond attribution | `package.json` line 10; `package-lock.json` root entry `license: MIT` |

**The one compliance-relevant control is the bind address.** `hostname = '127.0.0.1'` (`server.js` line 3) restricts the unauthenticated, unencrypted listener to the host's loopback interface, enforced by the kernel rather than by the application. That is what allows the absent TLS, authentication and audit trail to be acceptable: the exposure is limited to processes on the same machine. Any deployment that needs the fixture reachable from another host must change that literal — which `README.md` line 2 currently prohibits — and would simultaneously acquire the transport-security, authentication and audit obligations this system does not meet, a position recorded from the security angle in §6.4.


## 8.3 Environment Management

### 8.3.1 Infrastructure as Code and Configuration Management

**No infrastructure as code exists in any form.** Every tool class a deployment would normally use — declarative provisioning, machine-image definition, container build, cluster templating and configuration management — is absent from the tracked tree, which is why the deployment unit is a file copy and not a provisioned resource.

| Tool class | State | Evidence |
|---|---|---|
| Declarative provisioning (Terraform, Pulumi, CloudFormation, OpenTofu, Bicep) | Absent — no module, state file, variable file or provider configuration | `git ls-files` lists six root files, none of them infrastructure code |
| Image and container definition (Dockerfile, Compose, Buildpacks, Packer) | Absent — no build descriptor of any kind | Same inventory; `find` over the working tree returns nothing further |
| Cluster and release templating (Helm, Kustomize, raw Kubernetes manifests) | Absent | Same inventory |
| Configuration management (Ansible, Chef, Puppet, Salt, cloud-init) | Absent — no playbook, recipe, manifest or user-data script | Same inventory |
| Shell provisioning, task runner or Makefile | Absent — nothing to bootstrap or orchestrate a host | Same inventory; the only script hook is npm's placeholder `test` |

**Configuration management is a two-literal edit.** The whole configuration surface of the running system is `hostname = '127.0.0.1'` and `port = 3000` (`server.js` lines 3–4). There is no environment variable, CLI argument, dotenv file, config directory, feature flag, secret reference or template substitution anywhere in the tree, so configuration is fixed at authoring time and cannot vary between runs, hosts or environments.

| Configuration channel | State | Consequence for operations |
|---|---|---|
| Environment variables | Never read — no `process.env` reference in any file | A platform cannot inject a port, a host or a mode; there is no parameter to vary |
| CLI arguments | Never read — no `process.argv` reference | Launch options cannot override the address |
| Configuration file | None — no `*.json`, `*.yaml`, `*.ini` or `*.env` config is read at runtime (the npm manifests are read by npm, not by the application) | No per-host or per-environment file to ship |
| Secret or credential store | None needed and none referenced — the process authenticates to nothing | No secret distribution, rotation or injection step exists |
| Feature flags or runtime toggles | None — the handler has no conditional at all | Behaviour cannot be changed without editing source |

**What that means for environment management.** Per-environment differences are impossible without editing `server.js`, which `README.md` line 2 prohibits, and nothing is lost by that restriction because only one environment class exists (§8.2.1). If a deployment ever needs a different port or a routable address, the change is a source edit on lines 3–4, and it carries consequences beyond configuration: binding a routable address would expose an unauthenticated plaintext listener and acquire the transport-security, authentication and audit obligations this system does not meet (§8.2.4). The right management strategy for this repository is therefore to change nothing and treat the two literals as part of the artefact's identity.

### 8.3.2 Environment Promotion

**There is no promotion workflow, because there are no distinct environments to promote through.** No manifest names a stage, no configuration differs by stage, no artefact registry or release tag exists, and no pipeline promotes anything. The only mechanism that separates environments in this repository is the Git ref, and the QA refs that exist all point at the same commit.

| Stage | Mechanism available today | What actually differs from the previous stage |
|---|---|---|
| Development | A developer's working tree; `node server.js` run locally | Nothing but the host — the same six files, unmodified |
| Test / QA | Branch refs `QA-win-vm-15-dec` and `origin/QA-Linux-env-20-nov` on a QA host | Nothing — both refs resolve to commit `28e5918`, so the content is byte-identical to `main` |
| Staging | No stage is declared | Not applicable — no staging manifest, host or configuration exists |
| Production | No stage is declared; `README.md` line 2 describes the checkout as a test fixture that must not be modified | Not applicable — the system has no production deployment |

**Promotion, as the repository defines it, is a checkout plus a launch.** Because the artefact does not vary by stage, "promoting" means obtaining commit `28e5918` on the target host and starting the process; the operation is idempotent and has no rollback semantics beyond checking out a different commit.

| Promotion step | Action | Verification |
|---|---|---|
| 1 | Clone or copy the repository and check out the intended commit (`28e5918` for the documented state) | `git rev-parse HEAD`; six tracked files present |
| 2 | Confirm a Node.js runtime is available on the host | `node --version`; `node --check server.js` exits 0 |
| 3 | Ensure `127.0.0.1:3000` is free on that host | No existing `LISTEN` entry for `0100007F:0BB8` |
| 4 | Start the process and wait for the readiness line | `stdout` receives `Server running at http://127.0.0.1:3000/` |
| 5 | Assert the four-attribute contract from the same host | `200`, `Content-Type: text/plain`, exactly 14 body bytes, `Hello, World!` plus newline |

**Version identity is derived, not stamped.** The only identity the system carries is `name: hello_world`, `version: 1.0.0` (`package.json` lines 2–3) plus the commit SHA; there is no build number, no artefact hash recorded in the repository, and no release tag (`git tag` returns nothing). Two hosts running "version 1.0.0" can therefore only be proven identical by their commit SHAs, which is the metadata any promotion record must capture.

### 8.3.3 Backup and Disaster Recovery

**No backup exists, and none is required, because there is no durable state.** The process opens no file, holds no database connection, writes no log file and keeps no session; every response is a compile-time literal, so a recovery has nothing to reconcile. Recovery in this system is a relaunch performed outside it, not a restore performed inside it (§6.1.4.2).

| DR dimension | Position in this system | Basis |
|---|---|---|
| Data requiring backup | None — no store, volume, cache or file is written | `server.js` lines 6–10 perform no I/O; no store referenced in any file |
| Backup tooling, schedule or retention | None — nothing to schedule and nowhere to write | No snapshot, dump, cron or backup script in the tree |
| Recovery point objective (RPO) | Effectively zero application data at risk — there is no state a recovery could lose | Absence of persistence |
| Recovery time objective (RTO) | Time to provision a Node.js runtime on a host plus one bind and one module evaluation; the readiness line was observed 26–32 ms after spawn (§6.5.3.2) | `server.js` lines 12–13; no dependency installation or warm-up in between |
| Standby, replica or failover pair | None possible as written — the port and loopback address are source literals, so a second instance cannot co-bind | `EADDRINUSE` on a second launch, exit code 1 |
| Documented DR plan or runbook | None tracked — no procedure document, script or automation exists in the repository | `git ls-files` |

**The recovery procedure the code supports.** It is short enough to state completely, and every step is verifiable:

| Step | Action | Expected result |
|---|---|---|
| 1 | Obtain any host with a Node.js runtime, or use a surviving copy of the host | `node --version` succeeds |
| 2 | Restore the source from Git — clone and check out `28e5918` | Six tracked files, 913 bytes of working tree; zero packages to install |
| 3 | Start the process (`node server.js`, or `npm start`, which npm resolves to the same command) | Readiness line on `stdout` |
| 4 | Assert the contract from the same host | `200`, `text/plain`, exactly 14 bytes |
| 5 | If the bind fails, read `stderr` for the `EADDRINUSE` stack and free port 3000 | Exit code 1 with the runtime's stack trace is the diagnosis, not a mystery |

**Two distinctions that keep this honest.** Git history is the artefact record — a 329,633-byte `.git` directory for a 913-byte working tree — and it is the only thing worth preserving, since the running process itself holds nothing. The `npm pack` tarball (599 bytes, five files) is *not* a substitute: it excludes `package-lock.json` and, because `package.json` `main` names a non-existent `index.js`, it cannot even be consumed as a library (§8.7.2).


## 8.4 Cloud Services

**The system does not use cloud services, and this section is therefore not applicable.** No cloud provider is selected, no account, subscription, region, credential or IAM role is referenced in any tracked file, and the process never opens an outbound connection that could reach a provider endpoint. The install graph resolves to zero packages (`package-lock.json` `packages` holds only the `""` root), so no provider SDK, CLI or agent can be present, and the sole import is the built-in `node:http` module (`server.js` line 1) used exclusively to create a server. Everything the process needs — a CPU, memory, a filesystem to read one source file from, and a loopback TCP socket — is supplied by the host it runs on.

| Cloud service class | State | Evidence |
|---|---|---|
| Compute (VMs, containers, serverless, PaaS) | None — the process runs directly on a host's Node.js runtime | `server.js` lines 1–14; no provisioning, deployment descriptor or platform configuration in the tree |
| Managed data services (database, cache, object storage, queue) | None — no driver, endpoint, bucket or connection string anywhere | No store referenced in any file; the handler holds no state |
| Managed operations (logging, metrics, tracing, secret manager, CDN, load balancer, DNS) | None — no agent, exporter, SDK, DNS record or LB configuration | One 41-byte `stdout` line is the entire telemetry surface (§6.5.2); no outbound socket is ever opened |
| Identity and access management | None — the process authenticates to nothing and authorizes nothing | `req` is never read; no credential or token exists in the tree |

**Provider selection and high availability.** There is nothing to select, and the choice would not matter: because the listener binds `127.0.0.1` (`server.js` line 3), a cloud-hosted instance would be reachable only from processes on that same instance, so a provider's regions, zones, load balancing and managed services would add cost without adding reachability. High-availability design is likewise absent and not needed — one process, no replicated state, no failover path, and a recovery time that is a single bind and module evaluation (§8.3.3). The cost, security and compliance positions that would otherwise belong in this section are recorded in §8.2.3 and §8.2.4, where they are grounded in the measured footprint rather than in a provider's price list or control catalogue. A cloud deployment would only become meaningful after a source change to the bind address, which `README.md` line 2 prohibits, and it would immediately import the transport-security, authentication and audit obligations the system does not meet.


## 8.5 Containerization

**The system does not use containers, and this section is therefore not applicable.** The tracked tree contains no `Dockerfile`, `.dockerignore`, Compose file, Buildpacks descriptor or any other image definition — six files, none of them a container artefact — and there is no container tooling in the runtime dependency graph because the graph is empty. The deployment unit is the source file itself: 342 bytes executed by a host-provided Node.js runtime (§3.6.3).

| Containerization concern | State | Consequence |
|---|---|---|
| Container platform selection | None — no image is built, so no runtime, registry or base-image policy is chosen | Deployment is a file copy onto a host that already has Node.js |
| Base image strategy | Not applicable — no base image exists | No patching cadence, no distroless or slim variant decision, no OS surface to maintain |
| Image versioning and tagging | Not applicable — the artefact's only identity is `version: 1.0.0` plus commit `28e5918` | Version pinning is a Git ref, not a registry tag or digest |
| Build optimization and layer caching | Not applicable — nothing is compiled, bundled or installed | A build step would have nothing to cache; `npm ci` resolves zero packages |
| Image and dependency security scanning | Not applicable — no image to scan; supply chain is empty | `npm audit` reports 0 vulnerabilities across the single root entry; the only runtime is Node.js itself |

**Why containerising it as written would not work.** The single most important infrastructure fact here is that publishing a container's port 3000 would not make the listener reachable: the socket is bound to the container's own loopback interface, so only a process inside that container or its network namespace could connect. A containerised deployment would therefore have to run the probe inside the same container, share the host network namespace, or change the `hostname` constant (`server.js` line 3) — and the last of those is a source edit that `README.md` line 2 prohibits.

**The minimum a future image would need**, stated as requirements rather than as an artefact that exists: a Node.js base image matching the verified runtime family (v22.23.5 observed), the six tracked files copied into the image, `npm ci` run only to confirm the empty graph, a `CMD` of `node server.js`, no `EXPOSE`-based reachability assumption, and a supervision-free foreground process that exits 1 on a bind conflict. None of this is implemented, and introducing it would be a design change rather than an infrastructure configuration.


## 8.6 Orchestration

**The system does not require orchestration, and this section is therefore not applicable.** No orchestration descriptor exists — no Kubernetes manifest, Helm chart, Kustomize overlay, Nomad job, ECS task definition or Swarm file — and the single-unit topology gives a scheduler nothing to schedule: one process, one core, one fixed loopback port, with no dependency to sequence and no state to mount. More decisively, the mechanisms an orchestrator relies on are structurally unavailable, so even a hand-written manifest would not produce a working deployment.

| Orchestration mechanism | What it requires | State here | Why it is structurally blocked |
|---|---|---|---|
| Replica management | Multiple instances able to bind distinct or shared addresses | One instance per host | The port and loopback address are source literals (`server.js` lines 3–4); a second instance fails with `EADDRINUSE` and exit 1 |
| Service discovery and ingress | A routable bind plus readiness signalling | No routable address, no readiness endpoint | Binding `127.0.0.1` makes a pod IP or service virtual address unreachable, and no path answers differently from any other |
| Readiness and liveness probes | An endpoint that fails until the process can serve | Every path returns `200` with the same 14 bytes | A probe cannot discriminate a healthy instance from a starting one, so it would pass trivially and fail nothing |
| Autoscaling configuration | A metric to compare against a threshold | No metric, counter or per-request log line | The process emits one 41-byte readiness line and nothing else (§6.5.2.1) |
| Configuration and secret injection | A configuration channel to template | No `process.env`, `argv` or config read | Nothing can be injected, so replicas could not differ even if they could bind |
| Rolling updates and graceful termination | A `SIGTERM` handler that stops accepting and drains | No signal handler; termination is abrupt | `SIGTERM` ends the process under default disposition with status 143 and closes in-flight connections (§8.8.2) |
| Resource allocation policies | Declared requests and limits | No container, cgroup or runtime flag sets CPU or memory | The only enforceable limits are host-level, set outside the repository |

**Cluster architecture, deployment strategy and auto-scaling are consequently all absent.** There is no cluster, no node pool, no namespace, no scheduling constraint and no scaling rule, and the sizing guidance in §8.2.2 explains why none is wanted: the process uses one core, allocates nothing per request, and has no signal an autoscaler could consume. For this system, the supervisor that replaces an orchestrator is an external harness that launches the process, waits for the readiness line, and relaunches it after a non-zero exit (§8.7.3).


## 8.7 Build and Distribution Requirements

### 8.7.1 Runtime Prerequisites and Dependency Management

**The only prerequisite is a Node.js runtime.** There is nothing to install beside it: the install graph resolves to zero packages, no native addon is required, no OS package is referenced and no external service must be reachable. `npm` participates only as a lifecycle runner and lock-format owner, never as a source of code.

| Prerequisite | Requirement | Verified value |
|---|---|---|
| Node.js | Any release providing the `node:http` server API; no `engines` field constrains the version | v22.23.5 (`node --check server.js` exits 0; server runs) |
| npm | Needed only for `npm start` and `npm ci`; both handle `lockfileVersion: 3` | 11.21.3 in the observed environment; Node.js 22.23.5 bundles npm 10.9.9 |
| Operating system | Any platform Node.js supports — the sole import is a built-in module and no code is platform-specific | Verified on Linux; the process binds loopback TCP, which every Node platform provides |
| Build-time network access | None beyond npm's own metadata call — `npm ci` fetches no package | `npm ci` reports `audited 1 package` and creates no `node_modules` directory |
| Disk and memory | The working tree (913 bytes) plus the runtime; under 64 MB of resident memory at any observed load | Measured in §8.2.2 |
| Port | `127.0.0.1:3000` free and bindable for the process lifetime | Second bind fails with `EADDRINUSE`, exit code 1 |

**Dependency management reduces to one unpinned dependency: the interpreter.** The manifests pin nothing, because there is nothing to pin. `package.json` declares no `dependencies`, `devDependencies`, `peerDependencies` or `optionalDependencies`, and `package-lock.json` records `lockfileVersion: 3` with a single `packages` entry for the root under key `""` — no resolved package, no integrity hash, no transitive tree. The consequences run in both directions:

| Consequence | Effect | Basis |
|---|---|---|
| No supply-chain drift possible | No transitive package can introduce a vulnerability or a version conflict; `npm audit` reports 0 issues across the single root entry | Empty `packages` map |
| No install step to reproduce | `npm ci` verifies manifest and lock agreement and exits; no `node_modules` appears, so there is no cache to warm and no vendored tree to protect | Observed `npm ci` run |
| No declared runtime range | The Node.js version is the one genuine unpinned dependency: behaviour is inherited from whichever release the host provides (timeouts, header limits, HTTP semantics) | `package.json` has no `engines` field (§5.1.2, C-1) |
| No lockfile in the distributable | `npm pack` excludes `package-lock.json`, so a tarball-based rollout carries no record of the graph — harmless here only because the graph is empty | `npm pack --dry-run` file list |

### 8.7.2 Build Step, Artefact and Distribution

**There is no build.** Nothing is compiled, transpiled, bundled, minified or tree-shaken, so the tracked source is byte-for-byte the code that runs: `server.js` at 342 bytes. The only static verification available is the runtime's own syntax check.

| Stage | Command | Result |
|---|---|---|
| Syntax verification | `node --check server.js` | Exit 0 — the only gate the repository supports |
| Dependency provisioning | `npm ci` | `audited 1 package`; nothing fetched, no `node_modules` created |
| Compile / bundle / package | None | No output directory, no artefact, no build cache exists |
| Test | `npm test` | Prints `Error: no test specified` and exits 1 by design — unusable as a gate (`package.json` line 7) |
| Run | `node server.js`, or `npm start` | Readiness line printed after the bind |

**Three distribution channels exist, and they are not equivalent.** The choice matters because two of them lose information.

| Channel | Content and size | Caveat |
|---|---|---|
| Git checkout (recommended) | Six tracked files, 913 bytes of working tree; the repository itself is 329,633 bytes of history | The only channel that carries `package-lock.json` and the commit identity that proves which version is running |
| `npm pack` tarball | `hello_world-1.0.0.tgz`, 599 bytes packed, 666 bytes unpacked, five files | Excludes `package-lock.json`, and the package is not consumable as a library: `package.json` `main` names an absent `index.js`, so `require('./')` fails with `MODULE_NOT_FOUND` |
| Direct file copy | `server.js` alone, 342 bytes | Sufficient to run, but leaves no manifest, no lock file and no version identity on the target host |

**Distribution is a copy, and the launch name is part of the contract.** The file must retain the name `server.js`, because `npm start` works only through npm's default command `node server.js` — the manifest defines no `start` script at all. Nothing is published to a registry, no package version is fetched at deploy time, and no checksum or signature accompanies the artefact; byte-identity with commit `28e5918` is the only provenance available.

### 8.7.3 Process Invocation and Supervision Contract

**The process, not a platform, is what a deployment manages.** Everything a supervisor needs to know is fixed by `server.js` and was verified by launching it: one foreground process, one readiness line, two failure exit codes and a port that must be free.

| Lifecycle event | Contract | Basis |
|---|---|---|
| Launch | `node server.js`, or `npm start` which resolves to the same command; no arguments, no environment variables, no working directory dependency beyond the file's location | `server.js` lines 1–14; observed `npm start` output |
| Readiness | The single line `Server running at http://127.0.0.1:3000/` on `stdout`, written inside the `listen` callback so it proves the bind succeeded; observed 26–32 ms after spawn | `server.js` lines 12–13 |
| Success indication | There is none beyond readiness — the process runs in the foreground indefinitely and emits no further output at any load level | Exactly one 41-byte `stdout` line after 200, 500 and 5,000 requests |
| Failure | Bind conflict raises an unhandled `'error'` event: runtime stack on `stderr`, exit code 1, no readiness line, no retry, no fallback port | `EADDRINUSE` observed; `stderr` 0 bytes in normal operation |
| Termination | `SIGTERM` or `SIGINT` ends the process immediately under default disposition — status 143 or 130, no drain, no shutdown log, port released only on exit | Measured `SIGTERM` → 143 |
| Restart | Relaunch the same command; nothing to reconcile, nothing to reinstall | Empty install graph; no state (§8.3.3) |

**Two supervision constraints follow.** The supervisor must read `stdout` to distinguish "starting" from "listening", since no HTTP path can make that distinction (§8.6). And it must own `127.0.0.1:3000` exclusively for the run's duration: a co-located job binding the same port is indistinguishable from a genuine failure, and both end the process with exit code 1.


## 8.8 CI/CD Pipeline

### 8.8.1 Build Pipeline

**No build pipeline exists.** The tracked tree contains no workflow directory, no `*.yml` or `*.yaml` file, no Jenkinsfile, no GitLab CI file, no Azure Pipelines definition, no Makefile and no build script — the only script hook in the repository is npm's placeholder `test`, which exits 1 by design (`package.json` line 7). Nothing therefore runs automatically on a commit, a tag or a pull request, and the QA branch refs (`QA-win-vm-15-dec`, `origin/QA-Linux-env-20-nov`) all sit on the same commit `28e5918`, so they cannot be being fed by a pipeline that produces artefacts.

| Pipeline element | State | Evidence |
|---|---|---|
| Source control triggers | None — no push, pull-request, tag or schedule trigger is defined anywhere | No pipeline or workflow file in the tree; `git tag` returns nothing |
| Build environment | Undefined by the repository; implied requirements are a Node.js runtime, the source file and a free loopback port 3000 | `server.js` lines 1–4; §8.7.1 |
| Dependency management | `npm ci` only, to confirm an empty graph; no cache would help because nothing is installed or compiled | `package-lock.json` single root entry; observed `npm ci` |
| Artefact generation and storage | None — no build output, no registry, no upload step, no checksum | No output directory or CI configuration exists |
| Quality gates | Only two are available: `node --check server.js` and the runtime contract probe | `node --check` exits 0; `npm test` exits 1 unconditionally |

**The gate set any pipeline must use.** Because the repository supplies no suite, these are the gates a pipeline has to construct itself; the step-by-step sequence and its rationale are recorded in §3.6.4 and are not restated here.

| Gate | Command or assertion | Pass condition |
|---|---|---|
| Syntax | `node --check server.js` | Exit 0 |
| Manifest and lock agreement | `npm ci` | `audited 1 package`, zero packages fetched |
| Launch | `node server.js` in the background, capturing `stdout` and `stderr` | Readiness line appears within 5 s of spawn |
| Contract | `curl` `GET /` from the same host and compare bytes | `200`, `Content-Type: text/plain`, exactly 14 bytes, `Hello, World!` plus newline |

**Four constraints bind the pipeline's design.** `npm test` must not be treated as a gate, since it can never pass and a non-zero exit is its normal behaviour. The job needs no secrets and no cloud credentials, because the system authenticates to nothing. It needs no network egress after runtime provisioning, because `npm ci` fetches no package. And it must own `127.0.0.1:3000` exclusively for its duration, because a concurrent job on the same agent binding that port is indistinguishable from a real start-up failure.

### 8.8.2 Deployment Pipeline

**No deployment pipeline exists, and the deployment strategy that remains available is recreate-in-place.** With a fixed loopback port, a single permitted instance per host, no graceful shutdown hook and no HTTP path that distinguishes a starting instance from a serving one, none of the progressive strategies is implementable without a source change.

| Strategy | Feasible as written | Why or why not |
|---|---|---|
| Recreate (stop, then start) | Yes — and it is the only option | One port, one instance; termination is abrupt (status 143), so in-flight requests are dropped |
| Rolling | No | Rolling needs a second instance able to serve while the first is replaced; the second cannot bind port 3000 on the same host |
| Blue-green | No | Requires two live environments behind a switchable front door; there is no routable address, no load balancer and no way to bind either colour simultaneously on one host |
| Canary | No | Requires traffic splitting and a differentiating success signal; every path returns the same reply, so a canary could not be observed as better or worse |

| Deployment concern | Position in this system | Basis |
|---|---|---|
| Promotion workflow | None — a checkout of the same commit on another host is the whole promotion (§8.3.2) | All refs at `28e5918`; no environment-specific configuration |
| Rollback | Check out the previous commit and relaunch; no artefact registry, no image rollback, no versioned tarball store | Artefact is the source; `git log` is the version list |
| Rollback duration | Seconds: the previous artefact is fetched and one bind is performed; readiness was observed 26–32 ms after spawn | §6.5.3.2; no dependency installation to replay |
| Post-deployment validation | The four-attribute probe from the same host, preceded by the readiness line; `GET` is mandatory because `HEAD` returns no `Content-Length` and no body | `server.js` lines 7–9; measured header behaviour |
| Release management | Commit SHA `28e5918` plus `version: 1.0.0`; no tags, no changelog, no release notes, no signed artefact | `git tag` empty; `package.json` lines 2–3 |

**Two operational consequences worth stating plainly.** A restart is not zero-downtime: because no `SIGTERM` handler exists, the process stops accepting and dies without draining, so any request in flight at that moment sees a connection reset — acceptable for an integration fixture whose only caller is its own probe, and unacceptable for anything else. And "rollback" does not restore a previous binary state but a previous source state, so the only rollback that can be verified is a `git checkout` followed by a re-probe; a host that has drifted outside Git has no rollback path at all.


## 8.9 Infrastructure Monitoring

**No infrastructure monitoring capability exists inside the system.** There is no agent, exporter, sidecar, log shipper, audit hook or metric endpoint in the tracked tree, no monitoring dependency in an empty install graph, and no outbound socket through which a measurement could ever leave the process. Infrastructure observation for this system is therefore entirely host-level and entirely external, built from four signals the process already produces: the listening socket, one 41-byte readiness line on `stdout`, a normally-empty `stderr` with its exit status, and the operating system's own per-process counters. The metric definitions, alert thresholds, dashboard layout and incident procedures are specified in §6.5 and are not restated here; what follows is the infrastructure view of each monitoring domain the section prompt names.

| Monitoring domain | Mechanism available | Owner of the mechanism |
|---|---|---|
| Resource monitoring | Sample `/proc/<pid>/status`, `/proc/<pid>/fd` and `/proc/<pid>/task`; confirm the `LISTEN` entry for `0100007F:0BB8` in the host socket table | Host sampler or supervising harness — nothing in-process |
| Performance metrics | Client-observed request latency and throughput from the probe; readiness latency from `stdout` timestamps | Probe and harness — the process reports no timer, counter or histogram |
| Cost monitoring | Count hosts and cores allocated, not spend: there is no metering point, no billing integration and no idle-capable component to shut down | Operator or finance function outside the repository |
| Security monitoring | None — no request log, no authentication event, no audit record and no IDS or firewall configuration exists; the only security-relevant signals are an unexpected exit and non-empty `stderr` | Operator; the loopback bind is the compensating control (§8.2.4) |
| Compliance auditing | None in the system — Git history against commit `28e5918` is the entire change record | Operator or auditor using `git log` and `git diff` |

**Resource and performance baselines that make monitoring possible.** The values below were measured against this checkout on Node v22.23.5 and are the reference envelope against which any deviation is judged; a threshold can be derived from each one without instrumenting the code.

| Signal | Measured baseline | Detection value |
|---|---|---|
| Resident memory | 47,736 kB idle; 58,456 kB after 200 requests; 62,320 kB observed after 5,000 requests at 100-way parallelism (§6.5.3.5) | Warning above 96 MB, critical above 192 MB |
| File descriptors and threads | 22 descriptors, of which exactly one is a socket; 7 OS threads, stable under load | Warning above 64 descriptors sustained five minutes |
| Start-up | Readiness line 26–32 ms after spawn, no output before it | Critical if no readiness line 5 s after launch |
| Reply contract | `200`, `text/plain`, exactly 14 bytes for every method and path | Critical on a single mismatch — the reply is a constant |
| Request latency | Client-observed p50 0.254 ms, p99 0.419 ms, max 0.631 ms over 1,000 sequential probes | Warning above 25% of the measured throughput baseline |
| Lifetime | Process runs indefinitely in the foreground; exit `1` means a bind failure, `143`/`130` a requested signal | Critical on any other exit code |

**Maintenance procedures.** The maintenance surface is unusually small and its shape is fixed by the absence of dependencies: the only component that can age is the interpreter, and the only component that can drift is the source file.

| Maintenance task | Procedure | Cadence or trigger |
|---|---|---|
| Runtime patching | Update the host's Node.js installation; no application change, no dependency rebuild, no reinstall step | On a security advisory affecting the deployed Node.js release |
| Restart | Relaunch `node server.js`; confirm the readiness line and re-assert the contract | After any configuration or host change |
| Port-conflict resolution | Read the `EADDRINUSE` stack on `stderr`, identify the holder of `127.0.0.1:3000`, stop it, relaunch | Whenever exit code 1 appears at launch |
| Source integrity check | `git status` and `git diff` against commit `28e5918`; restore from Git if the file differs | Before and after every run of the integration harness, since `README.md` line 2 forbids edits |
| Dependency review | Nothing to review — confirm the install graph is still empty with `npm ls --all` reporting `(empty)` | After any manifest change |

**The blind spot that no infrastructure monitoring can close.** A listener that still accepts connections but has stopped returning the expected 14 bytes looks healthy to any check that asserts reachability alone. Because the process reports nothing about its own state, the byte-exact body assertion on `GET` is the only discriminator available, which is why the probe — not the host agent — is the primary monitoring instrument for this system (§6.5.3.1).


## 8.10 Infrastructure Diagrams

### 8.10.1 Infrastructure Architecture Diagram

The architecture has one layer of real infrastructure — the host — and everything a deployed system would normally place above or beside it is absent. Every solid edge below exists today; every dotted edge terminates on a component the repository does not contain.

```mermaid
flowchart TB
    subgraph Observers["Observers - all outside the process"]
        Probe["Integration probe<br/>GET 127.0.0.1:3000"]
        Supervisor["Supervising harness<br/>launch, capture stdout, record exit"]
        Sampler["Host sampler<br/>proc status, fd, task, socket table"]
    end

    subgraph HostB["Host boundary - one machine"]
        subgraph KernelB["Operating system"]
            TcpB["Loopback TCP stack<br/>port 3000 held exclusively"]
            ProcfsB["proc filesystem<br/>RSS, descriptors, threads"]
        end
        subgraph RuntimeB["Node.js runtime - v22.23.5 verified"]
            LoaderB["CommonJS module loader"]
            HttpB["node:http server<br/>parse, frame, timeout"]
        end
        subgraph AppB["node server.js - single process"]
            ConstsB["Constants<br/>127.0.0.1 and 3000"]
            HandlerB["Inline handler<br/>200, text/plain, 14 bytes"]
            ReadyB["stdout<br/>one 41-byte readiness line"]
        end
    end

    subgraph AbsentB["Absent - no artefact, credential or descriptor exists"]
        CloudB["Cloud provider, IAM and secret manager"]
        ContainerB["Container image and registry"]
        OrchestratorB["Orchestrator and autoscaler"]
        PipelineB["CI/CD pipeline and artefact store"]
        StoreB["Database, cache and object storage"]
        AgentB["Monitoring agent and exporter"]
    end

    Probe -- "HTTP/1.1 request" --> TcpB
    TcpB --> HttpB
    HttpB --> HandlerB
    HandlerB -- "14-byte response" --> TcpB
    TcpB -- "reply to the same host only" --> Probe
    Supervisor -- "node server.js, or npm start" --> LoaderB
    LoaderB --> ConstsB
    ConstsB --> HttpB
    ReadyB -- "readiness text" --> Supervisor
    Sampler -. "reads outside the process" .-> ProcfsB
    HttpB -. "no exporter endpoint" .-> AgentB
    HandlerB -. "no outbound socket" .-> CloudB
    HandlerB -. "no state written" .-> StoreB
    Supervisor -. "no pipeline definition" .-> PipelineB
    TcpB -. "no published port" .-> ContainerB
    TcpB -. "no second instance can bind" .-> OrchestratorB
```

**What the diagram establishes.** The host is the entire infrastructure layer: the process depends on a TCP stack and a filesystem to read one file from, and on nothing else. There is no provisioning boundary to cross, no managed service to reach, no credential to obtain and no egress path at all, which is why the dotted blocks on the right are drawn as a group rather than as individual absences — every one of them would require the same prerequisite, an outbound connection or a deployment descriptor the repository does not have.

### 8.10.2 Deployment Workflow Diagram

Deployment is a checkout, a syntax check, a port check, a launch and a probe — five steps with no build between them. The diagram also shows the two failure branches the system actually produces.

```mermaid
flowchart TD
    StartW(["Operator or harness decides to deploy"]) --> CheckoutW["git checkout of the target commit<br/>six files, 913-byte working tree"]
    CheckoutW --> RuntimeW{"Node.js runtime on the host?"}
    RuntimeW -- "no" --> ProvisionW["Install a Node.js release<br/>no application packages to add"]
    ProvisionW --> RuntimeW
    RuntimeW -- "yes" --> SyntaxW["node --check server.js"]
    SyntaxW --> PortW{"127.0.0.1:3000 free?"}
    PortW -- "no" --> ConflictW["Stop the process holding the port<br/>otherwise the launch exits 1"]
    ConflictW --> PortW
    PortW -- "yes" --> LaunchW["node server.js, or npm start"]
    LaunchW --> ReadyW{"Readiness line within 5 s?"}
    ReadyW -- "no" --> FailedW(["Exit 1 - read the stderr stack"])
    ReadyW -- "yes" --> ProbeW["GET / from the same host"]
    ProbeW --> AssertW{"200, text/plain, exactly 14 bytes?"}
    AssertW -- "no" --> RestoreW["Restore server.js from Git<br/>README line 2 forbids edits"]
    RestoreW --> LaunchW
    AssertW -- "yes" --> LiveW(["Running - serving the fixed reply"])
    LiveW --> StopW["SIGTERM - exit 143, no drain"]
    StopW --> CheckoutW
```

**What the diagram establishes.** There is no artefact to promote, no registry to pull from and no environment-specific step: the same five actions are performed identically on every host, and both recovery branches — a port conflict and a source drift — are resolved by acting outside the process, because nothing inside it can retry a bind or repair its own output.

### 8.10.3 Environment Promotion Flow

The repository separates environments by branch name only, and every environment ref resolves to the same commit, so promotion moves identity rather than content.

```mermaid
flowchart LR
    subgraph Vcs["Version control - the only environment mechanism"]
        DevW["Developer working tree"]
        MainW["Branch main<br/>commit 28e5918"]
        QaWinW["Branch QA-win-vm-15-dec<br/>commit 28e5918"]
        QaNixW["Remote ref QA-Linux-env-20-nov<br/>commit 28e5918"]
    end

    subgraph Envs["Deployment stages"]
        DevEnv["Development<br/>local host, 1 vCPU"]
        QaEnv["Test / QA<br/>Windows VM and Linux host"]
        StageEnv["Staging<br/>not declared"]
        ProdEnv["Production<br/>not declared"]
    end

    DevW --> MainW
    MainW --> DevEnv
    MainW --> QaWinW
    MainW --> QaNixW
    QaWinW --> QaEnv
    QaNixW --> QaEnv
    QaEnv -. "identical bytes, nothing to configure" .-> StageEnv
    StageEnv -. "no stage exists to promote from" .-> ProdEnv
```

**What the diagram establishes.** Two QA environments exist in name — a Windows virtual machine and a Linux host — and both pin the same commit, so there is no promotion pipeline to build and no configuration drift to reconcile. Staging and production are drawn only to show that they are undeclared: the fixture has no stage above QA, and `README.md` line 2 frames the checkout as a test artefact rather than a releasable one.

### 8.10.4 Network Architecture

The network architecture is one loopback interface and one port. Everything a networked service would normally have in front of it — a routable address, a proxy, TLS termination, a DNS name — is absent, and there is no path out of the process in any direction.

```mermaid
flowchart TB
    subgraph OffHostW["Off the host"]
        LanW["LAN or internet client<br/>connection refused"]
        DnsW["DNS resolver<br/>never queried"]
    end

    subgraph LoopW["Loopback interface 127.0.0.1 - the entire reachable path"]
        PortW2["TCP port 3000<br/>exclusive for the process lifetime"]
        ClientW["Local probe or harness<br/>same host, same network namespace"]
    end

    subgraph SurfaceW["Process network surface"]
        SockW["http.Server listener<br/>plaintext HTTP/1.1 only"]
        TlsW["No TLS termination<br/>no certificate or key"]
        ProxyW["No reverse proxy or load balancer"]
        EgressW["No outbound connection<br/>no client, DNS look-up or broker"]
    end

    ClientW -- "HTTP/1.1 request" --> PortW2
    PortW2 --> SockW
    SockW -- "200, text/plain, 14 bytes" --> PortW2
    PortW2 --> ClientW
    LanW -. "no route to a loopback bound socket" .-> PortW2
    SockW -. "no transport security" .-> TlsW
    SockW -. "no front door" .-> ProxyW
    SockW -. "no egress edge" .-> EgressW
    DnsW -. "no name resolution" .-> EgressW
```

**What the diagram establishes.** Reachability is the loopback interface and nothing else: the kernel refuses an off-host connection to port 3000, so the security posture that substitutes for TLS and authentication is a routing property. It also fixes the topology of any monitoring or CI design — the probe must share the host or the container network namespace with the process, because there is no address through which it could arrive from elsewhere.


## 8.11 References

Every statement in this section rests on the six tracked files of the checkout at commit `28e5918`, on scans of that tree, on commands run against it on Node.js v22.23.5 with npm 11.21.3, or on the external list prices cited for the hypothetical hosting scenarios.

**Repository files and folders**

- `` (repository root) — flat tree of exactly six files and no sub-folders, established by `git ls-files` and `find`. Establishes that no provisioning definition, `Dockerfile`, Compose file, Helm chart, Kubernetes manifest, Terraform or Ansible module, `nginx`/`pm2`/`systemd` configuration, pipeline file or Makefile exists anywhere in the repository, and that the whole deployable surface is 913 bytes.
- `server.js` — the only executable artefact, 14 lines: `require('http')` as the sole import (line 1), the `hostname = '127.0.0.1'` and `port = 3000` literals (lines 3–4) that fix the deployment address and make it non-injectable, the branch-free handler that sets only `statusCode = 200`, `Content-Type: text/plain` and the 14-byte body (lines 6–10), and `server.listen` with its readiness callback (lines 12–14). Establishes the loopback-only network surface, the absence of TLS, authentication, signal handling, error handling and per-request logging, and the entire supervision contract.
- `package.json` — 10 lines: name `hello_world`, version `1.0.0`, `main` naming an absent `index.js` (line 5), the placeholder `scripts.test` that exits 1 by design (line 7), `author: hxu`, `license: MIT` (line 10). Establishes the absence of dependencies, `engines`, `start` script and any seed for environment-specific configuration.
- `package-lock.json` — `lockfileVersion` 3 with `requires: true` and a single `packages` entry for the root under key `""`. Establishes that the install graph resolves to zero packages, so no cloud SDK, container tooling, monitoring agent or secret client can be present.
- `README.md` — 2 lines: `# hao-backprop-test` and `test project for backprop integration. Do not touch!` (line 2). Establishes the fixture's purpose and the immutability constraint that makes the absent infrastructure deliberate and blocks the source changes a cloud or container deployment would need.
- `.blitzyignore.txt` and `test.blitzyignore.txt` — both zero bytes, so no repository path was excluded from the evidence above.

**Commands and measurements against the checkout**

- `node --check server.js` — exit 0; the only static gate the repository supports.
- `npm ci` — `audited 1 package`, no packages fetched and no `node_modules` directory created, confirming the empty dependency graph.
- `npm pack --dry-run --json` — `hello_world-1.0.0.tgz`, 599 bytes packed, 666 bytes unpacked, five files; `package-lock.json` is excluded from the tarball.
- `node -e "require('./')"` — `MODULE_NOT_FOUND` for the absent `index.js`, confirming the package is not consumable as a library.
- `npm start` — resolves to `node server.js` through npm's default, printing the readiness line; no `start` script is defined.
- Live process measurement — `VmSize` 750,368 kB, `VmRSS` 47,736 kB at idle rising to 58,456 kB after 200 sequential requests, 7 OS threads, 22 file descriptors, `LISTEN` on `0100007F:0BB8`; `GET /` returned `200` with 14 bytes; `stdout` held exactly one 41-byte line and `stderr` 0 bytes; `SIGTERM` terminated with exit status 143 and no shutdown output.
- `du -sb` and `git for-each-ref` — 913-byte working tree, 329,633-byte `.git`; refs `main`, `QA-win-vm-15-dec` and remotes `QA-Linux-env-20-nov`, `QA-win-vm-15-dec`, `main` all at commit `28e5918`, with no tags and one documentation-only remote branch at `96eff76`. Establishes that branch names are the only environment demarcation and that environment content is identical.
- Whole-tree keyword scan for `docker|kubernetes|k8s|terraform|helm|ansible|github actions|workflow|process.env|CI|deploy|nginx|pm2|systemd` — one match, the npm placeholder test script in `package.json`. Establishes the absence of any infrastructure, configuration or pipeline artefact across every file, not merely its absence by name.
- Mermaid validation — the four diagrams in §8.10.1–§8.10.4 rendered with mermaid-cli 12.2.0 (`mmdc`) without parse errors.

**External sources** (indicative hosting prices only; the repository selects no provider)

- [web] AWS Lightsail pricing and instance bundles — smallest Linux bundle at $5.00/month for 2 vCPU, 512 MB, 20 GB SSD and 1 TB transfer.
- [web] AWS EC2 on-demand list prices — `t3.nano` at $0.0052/hour (≈$3.80/month) and `t4g.nano` at $0.0042/hour (≈$3.07/month), 2 vCPU and 0.5 GiB each; AWS public IPv4 charge of $0.005/hour (≈$3.65/month) since 1 February 2024.
- [web] DigitalOcean Droplets pricing — smallest Basic Droplet at $4.00/month for 1 shared vCPU, 512 MiB RAM and 10 GiB SSD.
- [web] Hetzner Cloud CX22 plan — €3.79/month net (≈$4.14) for 2 shared vCPU, 4 GB RAM in the 2025 price list.

**Cross-referenced specification sections**

§3.6.3 (deployment unit, supervision and shutdown contract), §3.6.4 (the six-step integration sequence the CI gates reuse), §5.1 (architecture style, component inventory and the loopback-only boundary), §5.4.6 (disaster-recovery procedure), §6.1.3 (scaling limits and capacity planning), §6.1.4 (resilience, absent redundancy and recovery), §6.4 (security architecture and the absent transport security, authentication and audit trail), and §6.5 (metric definitions, alert thresholds, dashboard and incident procedure).


# 9. Appendices

## 9.1 Additional Technical Information

This appendix holds the reference material that supports §1–§8 but belongs to none of them: the frozen baseline record of the checkout, the register of Git refs and the one divergent variant, the byte-exact capture of the single wire exchange the system performs, the invocation and exit-status matrix, the runtime defaults the code leaves in force, the measured process footprint, the negative inventory on which every "absent" verdict rests, the index of identifiers used across the document, the register of discrepancies between sections, and the commands that reproduce every measurement quoted.

### 9.1.1 Baseline Record: Files, Sizes and Digests

The repository is six tracked files, all mode `100644`, all in the root, totalling 913 bytes and 39 newlines. Both ignore lists are zero bytes, so no path in this record is withheld from tooling.

| File | Bytes | Newlines | Content role |
|---|---|---|---|
| `server.js` | 342 | 14 | Sole executable source: the listener and its inline handler |
| `package.json` | 251 | 10 | Manifest: identity, placeholder `test` script, `main` naming an absent `index.js` |
| `package-lock.json` | 247 | 13 | Lockfile: `lockfileVersion` 3 over an empty install graph |
| `README.md` | 73 | 2 | Project label and the `Do not touch!` constraint (line 2) |
| `.blitzyignore.txt` | 0 | 0 | Empty ignore list: excludes nothing |
| `test.blitzyignore.txt` | 0 | 0 | Empty ignore list: excludes nothing |
| **Total** | **913** | **39** | — |

`package.json` displays 11 lines but counts 10 newlines because its closing `}` is not newline-terminated; `server.js` counts 14 newline-terminated lines, 11 of them non-blank. §9.1.9 records both conventions because the document cites both.

| File | Git blob at `28e5918` | SHA-256 |
|---|---|---|
| `server.js` | `320a75a7` | `332fc2d04eb5b8f3cb230855457af80d0dfc246f958d6e49615610d656acc2e0` |
| `package.json` | `5a6d9ed8` | `799709b94f9f9bacef7aef7ec364e1a82a9cd1becdcbfdfffe4dd6856b7875f0` |
| `package-lock.json` | `3c712216` | `46f7913cb1848efd80561b7957eb6dcb9a182c190a31d3c81108fb2ca1454612` |
| `README.md` | `e0ab551f` | `01d06517896c3daac71340634381b86bb51840352dcf63b3dcd3a49780567b43` |
| `.blitzyignore.txt` | `e69de29b` | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| `test.blitzyignore.txt` | `e69de29b` | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |

Both ignore lists share the blob and digest of the empty file. Any consumer comparing a later checkout against this specification should diff these values first; a changed digest is a changed artefact, and `README.md` line 2 forbids that.

### 9.1.2 Commit and Branch Register

**Commit of record.** `28e5918cf42b5ab8648c743ed19baf42bc851331`, message `Add files via upload`, authored by `Sandeep01Kumar <sandeep@blitzy.com>` on Fri Nov 20 12:29:32 2026 +0530. It is the only commit on the checked-out branch. The remote is `https://github.com/Sandeep01Kumar/001-existing-projects-qa-test.git`.

| Ref | Type | Commit | Note |
|---|---|---|---|
| `QA-win-vm-15-dec` | Local branch, checked out | `28e5918` | The checkout this specification documents |
| `main` | Local branch, tracks `origin/main` | `28e5918` | Same tree as the checkout |
| `origin/main` | Remote-tracking | `28e5918` | Identical content |
| `origin/QA-win-vm-15-dec` | Remote-tracking | `28e5918` | Identical content |
| `origin/QA-Linux-env-20-nov` | Remote-tracking | `28e5918` | The Linux QA ref named in §1.2.3 and §8.10.3 |
| `origin/blitzy-dd3b5910-97dd-4a50-9643-0333d609f49b` | Remote-tracking | Divergent | Carries an Express variant and a documentation folder; analysed in §3.3.4 |

The divergent ref is the only place an Express application exists. Its `server.js` imports `express`, declares `"express": "^5.0.0"` in `package.json`, and serves `GET /` and `GET /good-evening`; its `package-lock.json` still records the empty graph, so `npm ci` would fail there. Its commit titles — `51b2bd0 Declare express ^5.0.0 as the sole dependency in package.json`, `52641bc Serve GET /good-evening from an Express app`, `47b95b1 Return the listener to the specified app.listen signature`, `90c07bd Fail loudly when the server cannot bind its port` — describe work that never reached the documented commit. Every statement in this specification is about `28e5918`; the divergent ref is recorded so a reader who finds it in `git log --all` can place it.

### 9.1.3 Byte-Exact Wire Capture

The complete response to `GET http://127.0.0.1:3000/`, captured on Node.js v22.23.5. The `Date` value is host-clock output and differs per request.

```http
HTTP/1.1 200 OK
Content-Type: text/plain
Date: Tue, 15 Dec 2026 07:19:25 GMT
Connection: keep-alive
Keep-Alive: timeout=5
Content-Length: 14
```

Body, `od -An -c`, 14 octets: `H e l l o ,   W o r l d ! \n` — the final octet is a line feed (`LF`, `0x0A`) that belongs to the contract.

| Header or status line | Emitted by | Value observed |
|---|---|---|
| `HTTP/1.1 200 OK` | `server.js` line 7 (`statusCode`) | `200` |
| `Content-Type` | `server.js` line 8 (`setHeader`) | `text/plain` (no charset parameter) |
| `Content-Length` | Node.js `http` framing | `14` |
| `Date` | Node.js `http` | Host clock at response time |
| `Connection` | Node.js `http` | `keep-alive` (HTTP/1.1 default) |
| `Keep-Alive` | Node.js `http` | `timeout=5` |

No other header appears: there is no `Server` banner, `Set-Cookie`, `Cache-Control`, `ETag`, `Last-Modified`, `Allow`, `WWW-Authenticate`, `Vary` or security header. A harness should assert the two application-controlled values (status and `Content-Type`), the body length and the body bytes, and treat `Date`, `Connection` and `Keep-Alive` as runtime output that may vary with the Node.js version (§3.2.3). The identity is total: `DELETE /anything?x=1` returned `200`, `text/plain`, and the same 14-byte body during verification.

### 9.1.4 Invocation and Exit-Status Reference

| Command | Observed behaviour | Exit status |
|---|---|---|
| `node server.js` | Binds `127.0.0.1:3000`, prints the readiness line, serves until signalled | Runs until terminated |
| `npm start` | Banner `> hello_world@1.0.0 start` then `> node server.js`; readiness line; serves until terminated | As the child process |
| `npm test` | Prints `Error: no test specified` (the placeholder at `package.json` line 7) | `1` |
| `npm install` | `up to date in 152ms`; creates no `node_modules` directory (204 ms wall) | `0` |
| `npm ci` | `up to date, audited 1 package in 152ms`, `found 0 vulnerabilities`; no `node_modules` | `0` |
| `node -e "require('.')"` | `Error: Cannot find module '…/index.js'` — `main` names a file that does not exist | `1` |
| Second `node server.js` on the same host | `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000` as an unhandled `'error'` event; no readiness line | `1` |
| `node --check server.js` | Parses without error; no preprocessing needed | `0` |
| `SIGTERM` | Default Node.js termination, no shutdown hook; port released with the process | `143` from a shell (128+15) |
| `SIGINT` | Same default path | `130` from a shell |

Readiness is achieved quickly: across five launches the line appeared 24, 27, 28, 27 and 33 ms after spawn, which is one module evaluation and one bind, with no dependency loading to wait for.

### 9.1.5 Runtime Defaults the Code Leaves in Force

`server.js` overrides none of the `http` server's tunables, so the following Node.js v22.23.5 defaults are part of the observable contract. Each was read from `http.maxHeaderSize` and from an unconfigured `http.createServer()` instance.

| Setting | Value | Consequence for the fixture |
|---|---|---|
| `http.maxHeaderSize` | 16,384 bytes | A larger header block is rejected by the parser with `431`, before the handler runs |
| `server.keepAliveTimeout` | 5,000 ms | An idle keep-alive socket is closed at about 6.0 s; a probe interval longer than that opens a fresh connection |
| `server.headersTimeout` | 60,000 ms | A stalled header block is cut off by the runtime, not by application code |
| `server.requestTimeout` | 300,000 ms | Bounds an entire request, including a body the handler never reads |
| `server.timeout` | `0` (disabled) | No application-level idle timeout on the socket itself |
| `server.maxRequestsPerSocket` | `0` (unlimited) | One connection may carry an unbounded number of requests |
| `server.maxHeadersCount` | `null` (unlimited) | Header-count limiting is delegated entirely to `maxHeaderSize` |

These values are inherited, not owned: a different Node.js release may change them, and `package.json` declares no `engines` range to pin the release (§3.2.3).

### 9.1.6 Process Footprint Reference

Sampled from `/proc/<pid>` on this checkout, one process, listener `127.0.0.1:3000`.

| Measurement | Idle | After 300 sequential `GET /` |
|---|---|---|
| Resident set (`VmRSS`) | 47,652 kB | 58,760 kB |
| Virtual size (`VmSize`) | 750,368 kB | not sampled |
| Open file descriptors | 22 | 22 (unchanged) |
| OS threads | 7 | not sampled |

Termination by `SIGTERM` returned status 143 and released the port immediately. The resident set is the only quantity that moves under load; no memory budget is defined by the project, and the process exposes no heap, garbage-collector or event-loop metric to attribute the movement (§6.5.3.5).

### 9.1.7 Negative Inventory

Every "absent" and "not applicable" verdict in this document reduces to the counts below, taken with a case-insensitive scan over all six tracked files.

| Construct searched | Occurrences | What its absence establishes |
|---|---|---|
| `require(` | 1 (`http`) | Standard library only; no third-party module loads (ADR-002) |
| `console.` | 1 (`server.js` line 13) | Diagnostics are one start-up line; nothing per request |
| `req.` | 0 | The request object is never dereferenced: no routing, parsing or input-derived control flow (ADR-004) |
| `process.env` | 0 | No configuration channel; the environment cannot relocate or alter the server (ADR-003) |
| `module.exports` | 0 | Not consumable as a library, consistent with the absent `main` target |
| `try`, `catch`, `process.on`, `server.on` | 0 each | No error handling and no signal hook: failure is fail-fast (ADR-007) |
| `setTimeout`, `setInterval` | 0 each | No timers, no background or scheduled work |
| `https`, `tls` | 0 each | Cleartext HTTP only; no transport security |
| `fs.`, `child_process` | 0 each | No filesystem access and no subprocess execution |
| `JSON.parse`, `eval(` | 0 each | No deserialisation or dynamic-evaluation sink |
| `Cache-Control`, `ETag` | 0 each | No cache directive and no validator (ADR-005) |
| `Set-Cookie`, `Authorization`, `Access-Control` | 0 each | No session, credential or CORS handling |
| `express` | 0 | No application framework in the documented commit (§3.3.4, §9.1.2) |
| `eslint`, `jest`, `mocha`, `vitest` | 0 each | No lint or test tooling is configured or installed |

### 9.1.8 Identifier Index

The document identifies its objects by prefixed series. This index states every family in use, so a reader can resolve an identifier without searching the sections.

| Prefix | Values in use | What it identifies |
|---|---|---|
| `F-001`…`F-003` | Three features | Feature catalog: listener lifecycle, fixed-response contract, packaging and launch contract (§2.1) |
| `F-00X-RQ-00Y` | 13 requirements — `F-001-RQ-001`…`004`, `F-002-RQ-001`…`005`, `F-003-RQ-001`…`004` | Testable requirements and their traceability matrix (§2.2, §4.1) |
| `W-1`…`W-4` | Four workflows | Launch, start-up and bind, request and response, termination (§4.1) |
| `P-1`…`P-7` | Seven principles | Architectural principles the code enforces (§5.1.1) |
| `C-1`…`C-6` | Six components | Runtime, entry module, inline listener, listener socket, host I/O channels, manifest and lock (§5.1.2) |
| `T-1`…`T-5` | Five transformations | Parse, discard, encode, frame, log (§5.1.3) |
| `ADR-001`…`ADR-008` | Eight decisions | Architecture decision records, all "Accepted (as built)" (§5.3.6) |
| `SEC-P-01`…`SEC-P-06` | Six policies | Security policy register (§6.4.8) |
| `SEC-01`…`SEC-05` | Five cases | Security test cases (§6.6.9) |
| `MON-01`…`MON-08` | Eight metrics | Externally observable metric register (§6.5.3.2) |
| `ALT-01`…`ALT-10` | Ten conditions | Alert conditions and severities (§6.5.5) |
| `SLO-01`…`SLO-07` | Seven objectives | Service-level requirements the design already satisfies (§6.5.8) |
| `E2E-01`…`E2E-04` | Four scenarios | Start-up, serve, shutdown, bind conflict (§6.6.2.3) |
| `§x.y.z` | Section numbers | Cross-references between sections of this document |

### 9.1.9 Discrepancy Register

Where two parts of this document record the same fact differently, both are listed here with the resolution a reader should rely on. Each resolution was re-measured against the checkout.

| Item | Records in tension | Resolution |
|---|---|---|
| Length of `server.js` | "15 lines" in §1.2.2, §2.4, §4.1, §5.1.1; "14 lines" in §6.4, §6.5, §6.6 | Measured 342 bytes, 14 newline-terminated lines, 11 non-blank. Fourteen is the count to cite; the difference is a display convention and no requirement depends on it |
| Branch inventory | §1.2.3 lists four refs at `28e5918`; `git branch -a` also shows `origin/QA-win-vm-15-dec` and the divergent `origin/blitzy-dd3b5910-…` | All refs named in §1.2.3 do resolve to `28e5918`. The two additional refs do not need to be consulted for this system; the divergent one is analysed in §3.3.4 and §9.1.2 |
| Readiness latency | §6.5.3.2 and `MON-03` record 26, 27, 26, 27, 32 ms; this checkout measured 24, 27, 28, 27, 33 ms | Both are five-run samples of the same spawn-to-readiness interval on Node.js v22.23.5. Read the band as roughly 24–33 ms and rely on the 5 s bound in `SLO-03`, which has two orders of magnitude of headroom |
| `npm ci` timing | §3.3.1 and §3.6.2 quote 194 ms; this run reported 152 ms | Wall-clock text varies with the host and npm build. The invariant is `audited 1 package`, zero packages fetched and no `node_modules` directory |
| Resident memory | §6.5.3.5 records 47,456–48,784 kB idle and 62,320 kB after 5,000 requests; §9.1.6 measured 47,652 kB idle and 58,760 kB after 300 | Both are single-run samples of the same process under different loads. No memory budget is defined by the project; compare against the 96 MB warning line of `ALT-07` rather than against either sample |
| `SLO-09` reference | The `SLO-02` row of §6.5.8 cites a "`SLO-09`-class" review cadence; no `SLO-09` exists | §6.5.9 records the correction. Read the latency-trend review cadence as operator-defined |
| Termination status | §3.6.2 and §6.5.3.1 record exit status 143 for `SIGTERM`; a Node `child_process` `'exit'` event reports `code: null` with `signal: 'SIGTERM'` | 143 is the shell's 128+15 convention. A harness should assert the signal, or run through a shell if it asserts 143 |
| Project name | `README.md` H1 says `hao-backprop-test`; `package.json` says `hello_world` | Both are accurate at different levels — the repository label versus the npm package name. No code reads either value |
| Lockfile interoperability | The lock is `lockfileVersion` 3, readable by npm 7 and later and written by default from npm 9; older npm lines cannot read it | The runtime never reads the lock file, so the constraint binds provisioning tooling only (§3.2.2) |

### 9.1.10 Reproduction Commands

Every measurement in this appendix can be re-derived on a host with a Node.js runtime. The commands assume the working directory is the repository root and leave it unchanged.

```bash
git rev-parse HEAD                      # 28e5918cf42b5ab8648c743ed19baf42bc851331
git ls-tree -r -l HEAD                  # six blobs, 913 bytes in total
sha256sum server.js package.json package-lock.json README.md .blitzyignore.txt test.blitzyignore.txt

node server.js > /tmp/fixture.out 2>&1 & PID=$!
until grep -q 'Server running at http://127.0.0.1:3000/' /tmp/fixture.out; do sleep 0.05; done

curl -s -D /tmp/fixture.hdr -o /tmp/fixture.body http://127.0.0.1:3000/
grep -E '200 OK|Content-Type|Content-Length' /tmp/fixture.hdr   # 200 / text/plain / 14
od -An -c /tmp/fixture.body                                     # Hello, World! followed by LF

curl -s -o /dev/null -w '%{http_code}\n' -X DELETE 'http://127.0.0.1:3000/anything?x=1'   # 200

kill -TERM "$PID"; wait "$PID"; echo "exit=$?"   # 143 through a shell
git status --porcelain                           # prints nothing: tree unchanged
```

The loop the commands implement is the acceptance procedure for the fixture: gate on the readiness line, assert only the application-controlled values plus the body's byte length, and finish by proving the checkout is untouched.

```mermaid
flowchart TD
    StartA["Start: node server.js as a foreground process"] --> ReadyQ{"Readiness line on stdout within 5 s?"}
    ReadyQ -->|"no"| FailA["Read stderr: EADDRINUSE or a load error, exit 1"]
    ReadyQ -->|"yes, 24-33 ms typical"| ProbeA["Send the probe matrix: methods, paths, bodies"]
    ProbeA --> AssertQ{"200, text/plain, exactly 14 bytes?"}
    AssertQ -->|"no"| DriftA["Stop: the checkout is not the baseline at commit 28e5918"]
    AssertQ -->|"yes"| BytesA["Confirm the octets with od: Hello, World! then LF"]
    BytesA --> StampA["Compare sha256sum output with the digests in 9.1.1"]
    StampA --> StopA["SIGTERM the process"]
    StopA --> PortA{"Port 3000 refused afterwards?"}
    PortA -->|"no"| LeakA["A listener survived: kill it before the next run"]
    PortA -->|"yes"| CleanA["git status --porcelain prints nothing: the tree is unchanged"]
    CleanA --> DoneA["Verified against commit 28e5918"]
```

## 9.2 Glossary

The vocabulary below is the one this document uses. Each definition states the meaning the term carries here — often narrower than its general usage — and points to the section where the evidence sits.

| Term | Meaning in this document | Established in |
|---|---|---|
| Absence census | The repository-wide text search whose zero count is the evidence for a "not present" claim; the consolidated result is the negative inventory | §9.1.7, §3.3.4 |
| Applicability determination | The explicit finding that a conventional architecture area (security, monitoring, testing, infrastructure) does not apply, stated with the evidence that settles it rather than by silence | §6.4.1, §6.5.1, §6.6.1, §8.1 |
| Backprop integration | The external tooling named in `README.md` line 2 as the reason the fixture exists. Nothing in the repository references, imports or calls it | §1.2.1, §3.4 |
| Baseline record | The frozen file, size and digest table a consumer compares a later checkout against | §9.1.1 |
| Byte-exact body | The 14-octet payload `Hello, World!` followed by a line feed, compared octet by octet rather than as trimmed text | §9.1.3, `F-002` |
| CommonJS | The module semantics `server.js` uses: `require` for loading, no `import`/`export`, no `"type"` field in the manifest | §3.1.3 |
| Constant response (fixed response) | The single status, header set and body returned for every path, method, header set and payload | `F-002`, §5.1.3 |
| Contract drift | Any change to the status, media type, body length or body bytes of the fixed reply; treated as a defect, never as expected variation | §6.6.3, `ALT-02` |
| Empty green run | A test or pipeline invocation that exits 0 without having discovered any test; the failure mode that makes an exit-status-only gate meaningless here | §6.6.3, §6.6.4 |
| Enforcement point | The place in the request path where a decision is actually taken. Here the only one is the kernel's admission of loopback peers; the handler decides nothing | §6.4.3.4 |
| Entry point | What a consumer actually executes — `node server.js`. The manifest's `main` (`index.js`) is not an entry point because the file does not exist | §3.6.2, §2.4.3 |
| Event loop | The runtime loop that accepts socket events and dispatches each request to the handler; the only concurrency mechanism the system has | §3.2.1, §5.1.1 |
| Exclusive port | The property that `127.0.0.1:3000` can be held by one process only, so a second instance fails with `EADDRINUSE` and parallel runs are impossible | §2.4.1, §8.8.2 |
| Fail-fast | Surfacing a start-up fault immediately as an unhandled `'error'` event and a non-zero exit, with no retry, back-off or supervisor inside the process | `ADR-007`, §4.3.2 |
| Fixture | A deliberately minimal program held stable so other tooling can be tested against a fixed baseline; `README.md` line 2 forbids editing it | §1.2.1, §5.5 |
| Handler (inline request listener) | The arrow function at `server.js` lines 6–10 that sets the status, sets `Content-Type` and ends the response; its `req` argument is never read | §5.1.2, `C-3` |
| Hard-coded binding | The choice to write the address and port as module-level `const` literals, so no environment variable, CLI flag or config file can relocate the listener | `ADR-003`, §5.3.3 |
| Immutability constraint | The instruction `Do not touch!` on `README.md` line 2, which makes any functional change to `server.js` a change of premise rather than an improvement | §1.3.2, §5.5 |
| In-process harness | A verification script that loads `server.js` inside its own process, letting coverage attribute the production file, used instead of the socket-driven suite where attribution is required | §6.6.2.1, §6.6.7 |
| Keep-alive | Retention of one TCP connection across successive requests, bounded by the runtime's 5 s idle timeout and closed at about 6.0 s | §5.1.3, §9.1.5 |
| Lockfile | `package-lock.json`: the recorded install graph, here `lockfileVersion` 3 with only the root entry | §3.3.1 |
| Loopback interface | The `127.0.0.1` address. Binding it confines the listener to the host that runs the process, and is the system's only access control | `ADR-003`, §6.4.1 |
| Manifest | `package.json`: identity, version, description, licence, `main`, and the single placeholder `test` script | §1.1, §3.1 |
| Negative inventory | The table of constructs searched with their occurrence counts, on which every "absent" verdict rests | §9.1.7 |
| Placeholder script | npm's default `test` script, `echo "Error: no test specified" && exit 1`, which can never gate a build | §3.6.2, `F-003-RQ-004` |
| Probe contract | The four assertions a health check must make here — `200`, `text/plain`, exactly 14 bytes, `Hello, World!` plus newline — because reachability alone cannot distinguish the fixture from any other `200` responder | §6.5.3.1, §9.1.3 |
| Parser-level rejection | A reply produced by the runtime rather than the application: `400` for a malformed request line, `408` for a stalled header block, `431` for an oversized one. The handler never runs | §5.1.3, §6.3.3.5 |
| Readiness line | The single stdout line `Server running at http://127.0.0.1:3000/`, printed from the `listen` callback only after a successful bind | `F-001`, §9.1.4 |
| Request parser | Node's HTTP parser, which frames messages, derives `Content-Length` and answers malformed input before the handler is reached | §5.1.3, `C-1` |
| Source equals deployment | The property that the committed file is what the runtime evaluates: no build step, artefact, image or registry intervenes | §3.6.2, `ADR-001` |
| Stateless | Holding nothing across requests or restarts: no write, no cache, no session, no history | `ADR-005`, §5.3.4 |
| Trust zone | A partition used to describe exposure. Here there is one enforced boundary — the host kernel admitting loopback peers — and everything behind it is a single undivided zone | §6.4.7 |
| Variant (divergent ref) | A Git ref whose content differs from the documented commit. Exactly one exists, the Express variant analysed in §3.3.4 | §9.1.2, §3.3.4 |
| Wire contract | The observable interface a client may rely on: the status line, the five header lines and the 14-byte body | §9.1.3, §6.3.2 |

## 9.3 Acronyms

Every abbreviation this document uses is expanded below and placed where it arises. Four entries are names rather than expansions — `npm`, `V8`, `HITRUST` and `MIT` — and are marked as such, so no reader infers an expansion that does not exist. A fourth table decodes the runtime error tokens the document quotes by name, which are abbreviations of behaviour rather than of words.

**Runtime, protocol and tooling**

| Acronym | Expansion | Where it arises |
|---|---|---|
| API | Application Programming Interface | The single fixed HTTP response surface (§2.1.2, §6.3) |
| ASCII | American Standard Code for Information Interchange | The fixed response body and readiness line (§3.1.3) |
| CI/CD | Continuous Integration / Continuous Delivery | No pipeline descriptor exists (§3.6.4, §8.8) |
| CLI | Command-Line Interface | The npm CLI; flags rejected as a configuration channel (§5.3.3) |
| CPU | Central Processing Unit | One core per process; no worker or cluster (§6.5.3.5, §8.10.3) |
| DNS | Domain Name System | Never queried; no host name exists (§8.10.4) |
| fd | File descriptor | 22 open descriptors at idle, one of them a socket (§9.1.6, §6.5.3.5) |
| GC | Garbage Collection | No heap or collector visibility; no `perf_hooks` call (§6.5.6) |
| HTML | HyperText Markup Language | No markup asset exists (§6.6.2.3) |
| HTTP | HyperText Transfer Protocol | The only protocol spoken, HTTP/1.1 over TCP (§5.3.3) |
| HTTPS | HTTP over TLS | Not used: neither `https` nor `tls` is imported (§6.4.4.4) |
| IP | Internet Protocol | TCP/IPv4 on the loopback interface (§5.1.3) |
| JSON | JavaScript Object Notation | Manifest, lock file and probe payloads (§2.1.2) |
| LF | Line Feed, octet `0x0A` | The final octet of the 14-byte body (§9.1.3) |
| LTS | Long Term Support | Node.js 22 is Maintenance LTS (§3.1.3, §3.6.1) |
| npm | The Node.js package manager — a recursive bacronym, not an expansion | Provisioning and launch tool (§3.6.1) |
| OS | Operating System | One host, one process, one socket (§1.3.1, §1.3.2) |
| RSS | Resident Set Size | 47,652 kB idle, 58,760 kB after 300 requests (§9.1.6) |
| SDK | Software Development Kit | Named as an absent outbound integration (§6.4.3.4, §5.1.4) |
| TCP | Transmission Control Protocol | The listening socket behind `listen` (§3.1.1, §5.3.3) |
| TLS | Transport Layer Security | Not used: plaintext HTTP on loopback (§6.4.4.1) |
| URL | Uniform Resource Locator | The interpolated readiness line (§1.2.2) |
| UUID | Universally Unique Identifier | Named among absent generated identifiers (§6.6.2.1) |
| V8 | The JavaScript engine embedded in Node.js — a name, not an expansion | Engine 12.4.254.21-node.57 (§3.1.1) |
| VM | Virtual Machine | The Windows QA guest named in the branch ref (§8.10.3, §9.1.2) |
| YAML | YAML Ain't Markup Language | No `*.yml` or `*.yaml` file is tracked (§6.6.3, §8.8.1) |

**Security and compliance**

| Acronym | Expansion | Where it arises |
|---|---|---|
| AEAD | Authenticated Encryption with Associated Data | The cipher class that would apply if TLS were added (§6.4.4.1) |
| ASVS | Application Security Verification Standard (OWASP) | Verification requirements assessed as mostly inapplicable (§6.4.9) |
| CCPA | California Consumer Privacy Act | Not applicable: no personal information is processed (§6.4.9) |
| CIS | Center for Internet Security | Runtime hardening benchmarks, operator scope only (§6.4.9) |
| CORS | Cross-Origin Resource Sharing | No `Access-Control-*` header is ever emitted (§6.4.4.4) |
| CPRA | California Privacy Rights Act | Not applicable, alongside CCPA (§6.4.9) |
| CSP | Content Security Policy | Security headers absent from the reply (§5.3.5, §6.4.4.1) |
| CSRF | Cross-Site Request Forgery | No cookie, session or state-changing operation exists (§6.4.2.3) |
| CVE | Common Vulnerabilities and Exposures | No dependency exists to carry one (§5.3.2, §5.3.5) |
| DAST | Dynamic Application Security Testing | Not integrated; no web surface to crawl (§6.6.9) |
| GDPR | General Data Protection Regulation | Not applicable: no personal data is collected or stored (§6.4.9) |
| HIPAA | Health Insurance Portability and Accountability Act | Not applicable: no health data is received (§6.4.9) |
| HITRUST | Health Information Trust Alliance — a standard name, not an expansion | Not applicable, alongside HIPAA (§6.4.9) |
| HMAC | Hash-based Message Authentication Code | No signing key or comparison exists (§6.4.2.3) |
| HSTS | HTTP Strict Transport Security | `strict-transport-security` absent from the header set (§6.4.4.2) |
| ISO 27001 | International Organization for Standardization standard 27001 | Out of scope: no control environment is declared (§6.4.9) |
| JWT | JSON Web Token | No token is parsed, verified or stored (§6.4.2.4) |
| LDAP | Lightweight Directory Access Protocol | No user directory exists (§6.4.2.1) |
| MFA | Multi-Factor Authentication | Not applicable: no first factor exists (§6.4.2.2) |
| MIT | Massachusetts Institute of Technology — the licence name | Declared in manifest and lock file (§1.1, §3.3.3) |
| mTLS | mutual Transport Layer Security | Rejected: no TLS layer exists to request a client certificate (§6.4.4.4) |
| OAuth | Open Authorization | Appears only in the credential-vocabulary scan that found nothing (§6.4.10) |
| OIDC | OpenID Connect | No identity provider or discovery URL exists (§6.4.2.1) |
| OWASP | Open Worldwide Application Security Project | Top 10 coverage position and ASVS assessment (§6.4.8, §6.4.9) |
| PCI DSS | Payment Card Industry Data Security Standard | Not applicable: no cardholder data or entry surface (§6.4.9) |
| PEM | Privacy-Enhanced Mail — the key/certificate container encoding | No key, certificate or PEM block exists (§6.4.4.1) |
| PII | Personally Identifiable Information | None is captured, logged or stored (§6.4.4.3) |
| RBAC | Role-Based Access Control | No roles, assignments or role store exist (§6.4.3.1) |
| SAST | Static Application Security Testing | Not integrated; `node --check` is the only static check (§6.6.9) |
| SAML | Security Assertion Markup Language | No assertion consumer or identity provider exists (§6.4.2.1) |
| SOC 2 | System and Organization Controls 2 | Out of scope: no service-organisation control environment (§6.4.9) |
| SQL | Structured Query Language | No database exists; no query is constructed (§6.4.8, §5.3.4) |
| TOTP | Time-based One-Time Password | No second-factor secret or enrolment record exists (§6.4.2.2) |
| WebAuthn | Web Authentication | No public-key credential or challenge endpoint exists (§6.4.2.2) |
| XSS | Cross-Site Scripting | No HTML is served and no input is reflected (§6.6.9) |

**Architecture, delivery and service levels**

| Acronym | Expansion | Where it arises |
|---|---|---|
| ADR | Architecture Decision Record | Decision register `ADR-001`…`ADR-008` (§5.3.6) |
| APM | Application Performance Monitoring | Named as an absent capability (§6.5.2.3) |
| CQRS | Command Query Responsibility Segregation | Listed among deliberately absent patterns (§5.1.1) |
| E2E | End-to-End | Scenarios `E2E-01`…`E2E-04`; no UI or browser suite exists (§6.6.2.3) |
| IaC | Infrastructure as Code | No Terraform, CloudFormation or Helm artefact exists (§5.3.1) |
| KPI | Key Performance Indicator | No KPI is defined by the project (§1.2.3) |
| MVC | Model-View-Controller | Listed among deliberately absent patterns (§5.1.1) |
| ORM | Object-Relational Mapper | No persistence layer or driver exists (§1.3.2, §5.3.4) |
| OTLP | OpenTelemetry Protocol | No collector, exporter or span exists (§6.5.2.3) |
| QA | Quality Assurance | The `QA-win-vm-15-dec` and `QA-Linux-env-20-nov` refs (§9.1.2) |
| RPO | Recovery Point Objective | Not declared: no durable state exists to lose (§6.5.8) |
| RTO | Recovery Time Objective | Not declared: no failover path exists (§6.5.8) |
| SLA | Service Level Agreement | None is declared (§6.5.3.4, §5.4.5) |
| SLI | Service Level Indicator | Nothing is metered inside the process (§6.5.3.4) |
| SLO | Service Level Objective | `SLO-01`…`SLO-07` are stated requirements, not commitments (§6.5.8) |

**Runtime error and status tokens quoted by name**

These are the runtime's own identifiers, quoted verbatim because a harness matches them exactly.

| Token | What it denotes | Where it arises |
|---|---|---|
| `EADDRINUSE` | Bind failed: `address already in use 127.0.0.1:3000` | Second instance, exit 1 (§9.1.4) |
| `ECONNREFUSED` | Connect failed: no listener, or a peer outside the loopback interface | Dead port or off-host probe (§6.4.3.4) |
| `MODULE_NOT_FOUND` | Resolution failed: `main` names an absent `index.js` | `require('.')`, exit 1 (§9.1.4) |
| `400` / `408` / `431` | Parser-level rejections: malformed request line, stalled header block, oversized header block | Before the handler runs (§5.1.3) |

## 9.4 References

Every statement in this appendix rests on the six tracked files of the checkout at commit `28e5918`, on Git metadata read through `git` commands, or on probes run against that checkout on Node.js v22.23.5 with npm 11.21.3. No web source was consulted for this section: the runtime defaults, exit statuses, footprint and wire capture were measured locally, and the lock-format and release-schedule facts quoted here were established with their sources in §3.3.2 and §3.6.1.

**Repository files**

- `server.js` — the sole executable source, 342 bytes and 14 lines: `require('http')` as the only import (line 1), the `hostname = '127.0.0.1'` and `port = 3000` literals (lines 3–4), the three-statement listener whose `req` argument is never read (lines 6–10), and `server.listen` with the readiness callback (lines 12–14). Establishes the wire contract captured in §9.1.3, the exit behaviour in §9.1.4, the inherited limits in §9.1.5 and every zero count in §9.1.7.
- `package.json` — 251 bytes, 10 newlines: name `hello_world`, version `1.0.0`, description, `main` naming an absent `index.js` (line 5), the placeholder `scripts.test` that exits 1 (line 7), author `hxu` and MIT licence. Establishes the `require('.')` failure and the `npm test` row of §9.1.4, and the absence of any dependency, script or `engines` floor.
- `package-lock.json` — 247 bytes, 13 newlines: `lockfileVersion` 3, `requires: true`, and a `packages` map whose only entry is the root under key `""`. Establishes the empty install graph behind the `npm ci` and `npm install` rows and the lockfile row of §9.1.9.
- `README.md` — 73 bytes, 2 newlines: `# hao-backprop-test` and `test project for backprop integration. Do not touch!` (line 2). Establishes the fixture purpose, the immutability constraint and the project-name row of §9.1.9.
- `.blitzyignore.txt` — zero bytes, empty-file blob `e69de29b`; excludes nothing, so no repository path was withheld from this appendix.
- `test.blitzyignore.txt` — zero bytes, identical empty-file blob and digest; also excludes nothing.

**Repository structure and version control**

- Repository root (``) — a flat tree of exactly six files and no sub-folders, established by `git ls-files` and `find`. Establishes that no test, pipeline, container, documentation or configuration artefact exists anywhere in the repository.
- `.git` metadata, read only through `git` commands — `git rev-parse HEAD` (`28e5918cf42b5ab8648c743ed19baf42bc851331`), `git log -1` (author, date, message), `git branch -vv` and `git remote -v` (the six refs and the origin URL of §9.1.2), `git ls-tree -r -l HEAD` and `git ls-files -s` (blob hashes and `100644` modes of §9.1.1), `git show <ref>:server.js` and `<ref>:package.json` for the divergent Express variant, and `git status --porcelain` reporting a clean tree after every probe.
- Branch `QA-win-vm-15-dec` at `28e5918` — the checked-out artefact all measurements were taken against.
- Remote ref `origin/blitzy-dd3b5910-97dd-4a50-9643-0333d609f49b` — the Express variant whose `server.js` and `package.json` were read for §9.1.2; establishes that the documented commit is the authority and that the variant is unreachable from it.

**Commands and measurements**

- `wc -lc` and `sha256sum` over the six tracked files — the byte counts, newline counts and digests of §9.1.1 (913 bytes and 39 newlines in total).
- A case-insensitive occurrence scan over all six files for `require(`, `console.`, `req.`, `process.env`, `module.exports`, `try`, `catch`, `process.on`, `server.on`, `setTimeout`, `setInterval`, `https`, `tls`, `fs.`, `child_process`, `JSON.parse`, `eval(`, `Cache-Control`, `ETag`, `Set-Cookie`, `Authorization`, `Access-Control`, `express`, `eslint` and the common test runners — the counts of §9.1.7.
- `node server.js`, `npm start`, `npm test`, `npm install`, `npm ci`, `node -e "require('.')"`, a second concurrent `node server.js`, `node --check server.js`, `SIGTERM` and `SIGINT` — the invocation and exit-status matrix of §9.1.4, with shell wait statuses captured for both signals.
- `curl -s -D` and `od -An -c` against `GET /` and `DELETE /anything?x=1` — the status line, header set and 14 body octets of §9.1.3.
- `node -e` reading `http.maxHeaderSize` and an unconfigured `http.createServer()` instance — the seven inherited values of §9.1.5.
- `/proc/<pid>/status`, `/proc/<pid>/fd` and `/proc/<pid>/task` sampled idle and after 300 sequential requests — the footprint of §9.1.6; the port owner was resolved by matching the listening socket inode from `/proc/net/tcp` against `/proc/<pid>/fd`.
- Five spawn-to-readiness samples (24, 27, 28, 27, 33 ms) — the readiness figure quoted in §9.1.4 and reconciled with `MON-03` in §9.1.9.

**Cross-referenced specification sections**

§1.1–§1.3 (summary, overview and scope, including the branch statement reconciled in §9.1.9), §2.1 and §2.4 (feature catalogue and the `index.js` / placeholder-test defects), §3.1–§3.3 and §3.6 (language, runtime, dependency graph, tooling and CI/CD requirements), §4.1 (workflow and requirement identifiers), §5.1 and §5.3 (components, principles, transformations and the decision register), §5.4 and §5.5 (cross-cutting position and constraint `C-1`), §6.3 (wire-level contract), §6.4 (security absence, control matrix and compliance regimes), §6.5 (metric, alert and SLO registers), §6.6 (testing approach, gates and security cases), and §8.8 and §8.10 (pipeline constraints, deployment workflow and environment promotion).

**Correction carried forward from §9.3.** The HSTS row of the acronym table cites §6.4.4.2; the supporting statement — that `strict-transport-security` is absent from the measured header set — sits in §6.4.4.1, and the same header inventory is repeated in §6.4.4.4. Read the HSTS citation as §6.4.4.1.


