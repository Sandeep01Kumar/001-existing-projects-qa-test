# 1. Executive Summary

## 1.1 Project Overview

The repository is a single-file Node.js HTTP service — `server.js`, on loopback `127.0.0.1:3000` — moved onto Express and given one additional routed reply. `GET /` still answers `Hello, World!`; `GET /good-evening` answers `Good evening`. A catch-all handler previously replied to every path and method with the same body; the service now routes genuinely, with `express` as its only runtime dependency. Scope was deliberately narrow: one route, one framework, two files, no tests, no lockfile, no hardening. The result is a twelve-line service whose replies are byte-exact contracts, exercised against the running process.

## 1.2 Completion Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Completion — 61% Complete
    "Completed Work (17h)" : 17
    "Remaining Work (11h)" : 11
```

| Metric | Value |
|---|---|
| Total Hours | 28 |
| Completed Hours (Baseline: Human with agentic-assist) | 17 |
| Remaining Hours | 11 |
| Completion | 61% |

Completion measures the plan's scope only: 17 completed hours of 28 total (17 / 28 = 60.7%, reported as 61%). The 11 remaining hours are deferred work and the path to production.

## 1.3 Key Accomplishments

- Express adopted: binding, application object, both routes and the listener live in `server.js`; the `http` module and its `createServer` wrapper are gone.
- `GET /good-evening` returns `200`, `text/plain` without a charset parameter, and exactly 13 bytes including the trailing newline.
- `GET /` preserved at 14 bytes, with `X-Powered-By: Express` the only header the framework adds.
- Genuine routing replaced the catch-all, so unknown paths and wrong methods now receive Express's own `404`.
- Loopback address, port, readiness line and listen callback carried over byte-identically.
- Both replies reproduced across restarts and an adversarial battery (injection, traversal, malformed framing, header injection, CORS) with no reflection, no crash and no contract drift.

## 1.4 Critical Unresolved Issues

Six items remain open. All 29 requirements the plan specified are met; none of the six is a requirement left undelivered, and each names the work it needs.

| Issue | Impact | Owner | ETA |
|---|---|---|---|
| No committed lockfile, so `npm ci` fails and installs re-resolve 65 packages | No reproducible install; upstream drift is undetectable | Backend engineer | 1 day |
| No automated tests; `npm test` exits 1 on the untouched placeholder | The byte-exact replies have no regression guard | Backend engineer | 1–2 days |
| A second instance on an occupied port prints the readiness line, exits 0 and never listens | Supervisors and health checks can report a false success | Backend engineer | 0.5 day |
| No security headers, no error handler, no request size or rate limit; `X-Powered-By` disclosed | Stack traces and unthrottled replies if the surface grows beyond loopback | Security engineer | 0.5 day |
| The dependency tree has never been advisory-scanned | Advisory status of `express` 5.3.0 and its 64 transitive packages is unknown | Security engineer | 0.5 day |
| `"main": "index.js"` names a file that does not exist; no `engines` field | Package entry point and the Node 18+ requirement are wrong or unenforced | Backend engineer | 0.25 day |

## 1.5 Access Issues

No access issues identified. The service needs no credential, secret, third-party API, database or broker: every configuration value is a constant in `server.js`, and the only host resource it claims is loopback TCP port 3000.

## 1.6 Recommended Next Steps

1. **[High]** Commit a lockfile and restore `npm ci` as the provisioning step (2h).
2. **[High]** Add contract tests that assert both replies byte for byte (3h).
3. **[High]** Make a failed bind visible: non-zero exit and a stderr message (2h).
4. **[Medium]** Add baseline response headers, a terminal error handler and request-size limits (1.5h).
5. **[Medium]** Scan the resolved dependency tree, correct the manifest's entry point and declare `engines` (2.5h).

# 2. Project Hours Breakdown

## 2.1 Completed Work Detail

| Component | Hours | Description |
|---|---|---|
| Express framework migration of the HTTP service | 4 | Bind `express`, construct the application object, declare both routes on it and start the listener through it; remove the `http` require and the `createServer` wrapper; carry the two constants, the readiness line and the listen callback over unchanged (`server.js:1-2,7-10`) |
| `GET /good-evening` route with byte-exact reply | 2 | One-line declaration returning `200`, `text/plain` without a charset parameter and the exact 13-byte body `Good evening\n` (`server.js:8`) |
| Preserved `GET /` reply carried over | 1.5 | The pre-existing status, media type and 14-byte body restated in the application-route form, so the reply is indistinguishable apart from the added framework header (`server.js:7`) |
| Manifest dependency declaration | 1 | One `dependencies` object holding `express` at the install-written caret range after `"license": "MIT"`, with the seven pre-existing fields untouched and no lockfile written (`package.json:11-13`) |
| Response-contract verification across the HTTP surface | 5 | Both routes exercised live against the running process: status, header set, `Content-Length`, byte-exact bodies; method spectrum, query-string invariance, `HEAD`, `OPTIONS`, unknown-path and malformed-request defaults; loopback bind, environment insensitivity, determinism across restarts and concurrent bursts |
| Constraint and scope verification | 3.5 | The eleven constraints and both scope boundaries checked against the diff, the tracked tree and the git blobs, including byte-identity of every preserved line and the absence of every out-of-scope artefact |
| **Total** | **17** | |

## 2.2 Remaining Work Detail

| Category | Hours | Priority |
|---|---|---|
| Reproducible install: commit a lockfile and restore `npm ci` | 2 | High |
| Dependency advisory scan and pinning review | 2 | High |
| Automated regression tests for both reply contracts | 3 | High |
| Bind-failure observability: surface listen errors | 2 | High |
| Baseline response hardening: security headers, error handler, request-size and rate limits | 1.5 | Medium |
| Manifest hygiene: correct the entry point, declare `engines`, add a start script | 0.5 | Medium |
| **Total** | **11** | |

**Basis of the estimate.** Every completed hour corresponds to a delivered requirement and its verification; every remaining hour corresponds to a named open item or to provisioning the declared dependency, which is the only path-to-production obligation the plan left outstanding. Completed 17h + remaining 11h = 28h total, and 17 / 28 = 60.7%, reported as 61% throughout this guide. Confidence is high for the completed work (the code is twelve lines and every claim was exercised), and high for the remaining estimates: five of the six items are small, well-bounded changes, and only the advisory scan carries a dependency on an upstream data source.

# 3. Test Results

The repository carries no test suite, so this section records the checks executed against the delivered code: the static compile gate, live HTTP assertions against the running service, lifecycle and provisioning checks, and the dependency audit. Nineteen checks were executed in total — eighteen passed and one failed exactly as the repository's recorded state predicts.

| Area / Category | Framework | Tests | Passed | Failed | Coverage | What This Proves |
|---|---|---|---|---|---|---|
| Repository test suite | `npm test` (npm-init placeholder, no runner installed) | 0 | 0 | 0 | None — no coverage tool is declared or installed | No automated test exists; the script prints `Error: no test specified` and exits 1, so nothing in the repository asserts behaviour |
| Static compile gate | `node --check server.js` on Node v22.24.0 | 1 | 1 | 0 | n/a | `server.js` parses cleanly under the runtime the project runs on |
| Reply contract, both routes | `curl` 8.21 + exact byte inspection | 6 | 6 | 0 | n/a | `GET /` returns `200`, `text/plain` without a charset, `Content-Length: 14` and the exact 14-byte body; `GET /good-evening` returns `200`, the same media type, `Content-Length: 13` and the exact 13-byte body; both carry `X-Powered-By: Express` and neither carries an `ETag` |
| Default behaviour for unnamed inputs | `curl` + a raw `TcpClient` socket | 5 | 5 | 0 | n/a | An unknown path answers Express's default `404` HTML page, `POST /` answers `404`, `HEAD /` answers `200` with no body, `OPTIONS /good-evening` answers `200` with `Allow: GET, HEAD`, and a malformed request line is rejected with `400 Bad Request` and `Connection: close` while the process stays up |
| Routing variants | `curl` | 3 | 3 | 0 | n/a | A query string, an upper-cased path and a trailing slash all answer `200` with the 13-byte body, and no variant leaks the other route's body |
| Lifecycle and provisioning | PowerShell 5.1 + npm 10.9.9 | 4 | 3 | 1 | n/a | `npm install --no-package-lock --no-save` provisions 65 packages leaving the lockfile byte-identical; the service boots with exactly one log line and empty stderr, owns the loopback socket and releases it on exit; `npm ci` fails with `EUSAGE` because the tracked lockfile declares no dependencies |
| Dependency audit | `npm audit --audit-level=low` | 0 packages audited | n/a | n/a | None | The command exits 0 with "found 0 vulnerabilities", but it audits the tracked lockfile, which lists no dependencies — so none of the 65 installed packages is covered by the result |

### Not Covered

- **Nothing in the repository exercises either reply.** There is no test file, runner, assertion or coverage measurement of any kind, so coverage is 0% by construction and no threshold applies. A human adding tests should assert status, media type, `Content-Length`, the exact body bytes, the presence of `X-Powered-By` and the absence of `ETag` on both routes, then the `404`/`400` defaults.
- **The byte-exact contract is unguarded.** A later refactor from `setHeader`/`end` to `res.send`/`res.type` would silently add `; charset=utf-8` and an `ETag`, breaking both replies with nothing to catch it.
- **The failed-bind path is unasserted.** It was exercised and characterised by hand, but no automated check pins the behaviour in either direction.
- **Manifest and lockfile agreement is untested.** `npm ci` fails today and no check would detect a future drift in either file.
- **Dependency advisory status is uncovered.** No scan has ever examined `express` 5.3.0 or its 64 transitive packages.
- **Performance and load are unmeasured.** Every request in this assessment was a single bounded request; no sustained load, latency distribution or resource-exhaustion test was run, and nothing above a single 20-request burst has been exercised.

# 4. Runtime Validation & UI Verification

Every flow below was driven against the process this repository ships, started from a fresh install, and judged by response content rather than by port ownership.

- ✅ **Process startup** — `node server.js` binds loopback `127.0.0.1:3000` and writes exactly one line, `Server running at http://127.0.0.1:3000/`; stderr stays empty on every start.
- ✅ **`GET /`** — `200`, `text/plain` without a charset, `Content-Length: 14` and the exact 14-byte body; `X-Powered-By: Express` present, no `ETag`; identical across restarts and from a clean install.
- ✅ **`GET /good-evening`** — `200`, same media type, `Content-Length: 13`, exact 13-byte body; query strings, upper-cased paths and a trailing slash return the same reply.
- ✅ **Method and metadata handling** — `HEAD` answers `200` with no body, `OPTIONS` answers `200` with `Allow: GET, HEAD`, and `POST`/`PUT`/`PATCH`/`DELETE` answer `404` without ever returning a contract body.
- ✅ **Unknown and malformed input** — arbitrary paths receive Express's default `404` page, a malformed request line receives `400 Bad Request` with `Connection: close`, and the process survives both.
- ✅ **Reachability** — only `127.0.0.1:3000` listens; `::1` and the host's other addresses are refused; `PORT` and `HOST` exported in the environment change nothing, confirming no configuration value is read.
- ✅ **Adversarial probing** — injection payloads, path traversal, encoded and null-byte inputs, oversized headers and request lines, header injection, request-smuggling shapes and cross-origin preflights produced no reflection, no file content, no internal disclosure and no crash; rendering the payload URLs in a browser executed nothing and left every page free of script elements.
- ✅ **Post-probe integrity** — after the full battery both replies were still byte-exact with unchanged headers, the log still held its single startup line, and the port was released on shutdown.
- ⚠ **Start under an occupied port** — a second `node server.js` prints the readiness line, writes 0 bytes to stderr, exits with status 0 and never owns the socket; a supervisor or health check that trusts the log line would report a successful start that did not happen.
- ⚠ **Provisioning** — `npm install --no-package-lock --no-save` installs 65 packages and leaves the lockfile byte-identical; `npm ci` cannot run at all, so any pipeline whose first step is `npm ci` stops before the service starts.

**Never exercised at runtime.** No deployment under a supervisor, container orchestrator or CI runner; no port other than 3000; no exposure beyond loopback; no TLS; no sustained load, latency measurement or resource-exhaustion test; no identity, session or authorization flow, because none exists in the design; and no screen or user interface — the service returns plain text, so the only renderable surface is that text itself. There is likewise no database, cache, queue or third-party API integration to exercise: the two bodies are string literals and the process holds no connection.

# 5. Compliance & Quality Review

## 5.1 Compliance Matrix

| Deliverable | Quality / Compliance Benchmark | Status | Progress |
|---|---|---|---|
| Express framework adoption | Single declared framework; no residual built-in server object | ✅ Pass | 100% |
| `GET /good-evening` reply | Byte-exact status, media type and body; no charset, no validator | ✅ Pass | 100% |
| Preserved `GET /` reply | Existing route behaves as before, with only the framework header added | ✅ Pass | 100% |
| Two-file delivery and smallest diff | Scope confined to `server.js` and `package.json`; no unrelated edit | ✅ Pass | 100% |
| Manifest field discipline | Only the dependency entry added; every other field and its order preserved | ✅ Pass | 100% |
| Line-compact style | One chained expression per route, in the file's own quote/semicolon/indent conventions | ✅ Pass | 100% |
| Loopback binding and lifecycle | Address, port, readiness line and listen callback carried over byte-identically | ✅ Pass | 100% |
| Documentation and ignore discipline | No documentation, ignore or CI file created or modified | ✅ Pass | 100% |
| Dependency reproducibility | Lockfile committed, install reproducible, resolved tree recorded | ❌ Fail | 40% — installs work from the manifest, but `npm ci` cannot run and nothing pins the tree |
| Automated regression coverage | Tests assert the delivered contract | ❌ Fail | 0% — no test file, runner, assertion or coverage measurement exists |
| Operational diagnostics | A failed start is distinguishable from a successful one | ❌ Fail | 0% — a bind failure prints the readiness line and exits 0 |
| Baseline security posture | Response headers, terminal error handler, request limits, known advisory status | ❌ Fail | 0% — none present, and the 65 installed packages have never been scanned |

## 5.2 AAP & Rule Divergences and Gaps

No divergence from the plan's own requirements was found: all 29 requirements it specifies are met as written, including the exact text of the twelve-line service and the manifest's single added object. No user-specified rules were supplied for this project, so no rule divergence can exist. The six rows below are the places where the delivered repository departs from standard production practice — five of them because the plan required the departure, one because the plan forbade repairing a pre-existing defect. Each is recorded so the owner can decide whether to keep it.

| What the Plan or Rule Required | What Was Delivered Instead | Why It Diverged | Impact | Remediation |
|---|---|---|---|---|
| No lockfile created or committed; the tracked `package-lock.json` left exactly as it is | `package.json:11-13` declares `express` while `package-lock.json` still records no dependencies, so `npm ci` fails `EUSAGE` naming `express@5.3.0` plus 64 transitive packages | Sanctioned: the constraint forbids repairing or regenerating the lockfile, and the plan records that the mismatch stays | No reproducible install; the resolved tree is re-resolved from a floating caret range on every install with no record of what was installed | Commit a regenerated lockfile and switch provisioning to `npm ci` (2h) |
| No test suite, test files, test runner or manifest field beyond the dependency entry | No test file, runner, configuration or coverage tool exists; `scripts.test` is the untouched placeholder and `npm test` exits 1 | Sanctioned: tests and any additional manifest field are explicitly out of scope | Both replies are byte-exact contracts with nothing in the repository asserting them, so a refactor can break them silently | Add a runner and contract tests for both routes plus the `404`/`400` defaults (3h) |
| The listen callback and its closing bracket stay byte-identical; no error handler, no added hardening | `app.listen` registers that zero-argument callback as the socket's error listener, so a bind failure logs the readiness line, writes nothing to stderr and exits 0 without listening (`server.js:10-12`) | Accepted with a caveat: the plan fixes the callback text byte for byte and forbids an error handler, so no permitted edit could change the behaviour | An operator, supervisor or health check can be told a start succeeded when nothing is listening | Register an error listener and exit non-zero (2h); probe `GET /good-evening` rather than the log line until then |
| No 404 handler, no error handler, no environment-variable configuration, no added hardening; `X-Powered-By` not suppressed | Both replies carry `X-Powered-By` and no `X-Content-Type-Options`, framing protection, HSTS or cache directive; no terminal error handler exists; no request-size or rate limit exists; both routes are unauthenticated on loopback | Sanctioned: the constraints forbid middleware, headers, configuration and authentication, and the plan records the framework header as part of the contract | Low while the service is loopback-only and cannot throw; stack-trace disclosure and unthrottled replies become live the moment a throwing or per-user route is added | Add headers, a terminal error handler with `NODE_ENV=production`, and request-size limits (1.5h) |
| No dependency-version research or verification | The `express` tree is unpinned and no advisory scan has ever examined the 65 installed packages | Sanctioned: version research and an advisory scanner are forms of the verification the plan forbids | Advisory status of the dependency tree is unknown, and upstream drift cannot be detected | Scan the resolved tree once a lockfile exists (2h) |
| No manifest field added, changed or reordered; no unrelated repair | `"main": "index.js"` still names a file the repository does not contain, no `engines` field exists, and there is no start script | Sanctioned: the defect pre-dates the change and repairing it is the unrelated edit the constraints forbid | `npm start` and package resolution fail; the `node >= 18` requirement of the framework is unenforced | Point `main` at `server.js`, declare `engines`, add a start script (0.5h) |

**Lockfile and dependency pinning (blocks release).** `package.json:11-13` declares `express` while the tracked `package-lock.json` records no dependencies at all, so `npm ci` exits 1 with `EUSAGE` and lists `express@5.3.0` plus 64 transitive packages as missing. Provisioning therefore depends on `npm install --no-package-lock --no-save`, which resolves a floating caret range against the public registry on every install and leaves no record of what was installed; nothing in the repository would notice an upstream change. The decision the owner faces is whether an unpinned, re-resolved dependency tree is acceptable for a service that answers two constant strings. If it is not, committing a regenerated lockfile and switching provisioning to `npm ci` is the whole fix, and neither reply changes.

**Automated regression coverage (blocks release).** `package.json:6-8` still holds the npm-init placeholder and the repository contains no test file, runner, configuration or coverage tool, so `npm test` exits 1 and no assertion exists anywhere. Both replies are byte-exact contracts: 14 and 13 bytes, `text/plain` without a charset parameter, no `ETag`, `X-Powered-By` present. A refactor from `setHeader`/`end` to `res.send`/`res.type` would add `; charset=utf-8` and a validator without changing a single intended behaviour, and nothing would catch it. The owner must decide whether two constant replies justify a suite; if they do, the assertions are cheap and belong beside the route declarations they protect.

**Start-failure behaviour (blocks release).** Express 5 registers the callback passed to `app.listen` as the socket's error listener, so a failed bind invokes that callback with the error as its first argument. The delivered callback at `server.js:10-12` takes no argument and logs the readiness line unconditionally, so a second instance started while port 3000 is held prints `Server running at http://127.0.0.1:3000/`, writes nothing to stderr and exits 0 without ever owning a socket. A supervisor, container probe or smoke test that treats that line as proof of a successful start is wrong. Registering an error listener and exiting non-zero is the fix; until it lands, judge a start by requesting `GET /good-evening`.

**Baseline security posture (needs a decision only if the surface grows).** Both replies carry `X-Powered-By` and none of `X-Content-Type-Options`, framing protection, HSTS or a cache directive; there is no terminal error handler, so an unhandled throw would be answered with a stack trace containing install paths while `NODE_ENV` is unset; there is no request-size or rate limit, so a long path is echoed into the default `404` body up to Node's own header limit; and neither route authenticates, which is the stated design for a loopback-only service. Today every one of these is confined to local callers and neither handler can throw, so the residual risk is low. It stops being low the moment a stateful, per-user or throwing route is added, and that change should carry the hardening with it.

# 6. Risk Assessment

| Risk | Category | Severity | Probability | Mitigation | Status |
|---|---|---|---|---|---|
| A start on an already-occupied port reports success: the readiness line is logged, stderr stays empty and the process exits 0 without listening | Operational | High | Medium | Register an error listener and exit non-zero; gate deployments on a `GET /good-evening` probe rather than the log line | Open — 2h |
| No automated guard on the byte-exact replies; a change from `setHeader`/`end` to `res.send`/`res.type` would silently add a charset parameter and an `ETag` | Technical | Medium | High | Add contract tests asserting status, media type, length, exact bytes, `X-Powered-By` and the absence of `ETag` | Open — 3h |
| The dependency tree is unpinned and has never been advisory-scanned, so an upstream drift or advisory would go unnoticed | Security / Integration | Medium | Medium | Commit a lockfile, then scan the resolved tree and record the result | Open — 4h |
| Installs are not reproducible: `npm ci` fails and every install re-resolves 65 packages from a caret range | Operational | Medium | High | Commit a regenerated lockfile and make `npm ci` the provisioning step | Open — included above |
| No terminal error handler and `NODE_ENV` unset, so a future throwing route would answer with a stack trace containing install paths | Security | Medium | Low | Add a terminal error handler returning a fixed message, and run with `NODE_ENV=production` | Open — included in hardening (1.5h) |
| Default `404` pages echo the requested path (HTML-escaped) and routing is case-insensitive and non-strict, so `/GOOD-EVENING` and `/good-evening/` also answer `200` | Technical | Low | High | Acceptable while no cache, CDN or authorization decision keys on the path; if one is added, enable strict and case-sensitive routing | Accepted |
| `X-Powered-By: Express` discloses the framework on every reply | Security | Low | High | Out of scope for a loopback-only service; `app.disable('x-powered-by')` if the service is ever exposed | Accepted |
| The bind address and port are hardcoded constants, so two deployments on one host cannot coexist and the port cannot be moved without a code change | Operational | Low | Medium | Declare the values as configuration if a second deployment is ever needed | Accepted |

# 7. Visual Project Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Hours Breakdown
    "Completed Work (17h)" : 17
    "Remaining Work (11h)" : 11
```

**Remaining work by category** (11h total, matching Section 2.2 and the remaining hours in Section 1.2):

| Category | Hours | Share of remaining | Priority |
|---|---|---|---|
| Automated regression tests for both reply contracts | 3 | 27% | High |
| Reproducible install: commit a lockfile and restore `npm ci` | 2 | 18% | High |
| Dependency advisory scan and pinning review | 2 | 18% | High |
| Bind-failure observability | 2 | 18% | High |
| Baseline response hardening | 1.5 | 14% | Medium |
| Manifest hygiene: entry point, `engines`, start script | 0.5 | 5% | Medium |
| **Total** | **11** | **100%** | |

Nine of the eleven remaining hours are High priority and cluster around one theme: making the service's behaviour observable and repeatable outside the machine it was built on. The two Medium items are hygiene that only matters once the service is packaged or hardened further.

# 8. Summary & Recommendations

The service was moved onto Express and given one new route, and both parts of that are complete and verified. `server.js` binds the framework, constructs the application object, declares `GET /` and `GET /good-evening`, and starts the listener through the app; the built-in `http` module and its `createServer` wrapper are gone, while the two binding constants, the readiness line and the listen callback survive byte for byte. `package.json` gained one `dependencies` object and nothing else. The two replies are exactly what was specified — `200`, `text/plain` without a charset parameter, 14 and 13 bytes with their trailing newlines, `X-Powered-By: Express` present and no `ETag` — and they were reproduced from a clean install, across restarts, and after an adversarial battery that reflected nothing and never destabilised the process. Scope discipline held throughout: two files, nine insertions, eight deletions, and no module, test, documentation, ignore or CI file created.

The plan's 29 specified requirements are all met. That is not the same as production-ready, and the difference is where the 11 remaining hours sit. `package.json` declares `express` while the tracked `package-lock.json` records no dependencies, so `npm ci` cannot run and every install re-resolves 65 packages from a floating caret range; nothing in the repository asserts the two byte-exact replies, so a well-intentioned refactor can break them silently; and because Express routes a bind failure into the listen callback the plan froze, a second instance on an occupied port logs the readiness line, writes nothing to stderr and exits 0 without ever listening. Those three are the release blockers. Behind them sit the hardening and advisory work that only matters if the service stops being a loopback-only pair of constants.

The critical path is short and mostly mechanical. Commit a regenerated lockfile and switch provisioning to `npm ci`; add contract tests for both replies and the `404`/`400` defaults; make a failed bind exit non-zero. With those three done — roughly seven hours — the service can be deployed and supervised without an operator needing to know its internals. The remaining four hours — the dependency advisory scan, response hardening and manifest hygiene — can follow.

| Success metric | Status |
|---|---|
| Specified requirements met | 29 of 29 |
| Routes answering byte-exactly as specified | 2 of 2 |
| Files changed relative to the two intended | 2 of 2, nothing created or deleted |
| Automated tests guarding the contract | 0 |
| Install steps that work from a clean checkout | 1 of 2 (`npm install` works, `npm ci` fails) |
| Completion, measured on completed against total hours | 61% (17h of 28h) |
| Production readiness for its stated loopback-only design | Conditional — functional contract ready; reproducibility, regression coverage and start-failure diagnostics outstanding |

The honest assessment is that this is a small, correct, well-exercised change sitting on a repository that was never built for production. Read as "one route plus the framework that serves it", it is finished and it works. Read as "a service someone must deploy, monitor and change safely", it needs the seven hours of critical-path work above before that claim can be made. Neither reading is a criticism of the change: the scope was deliberately narrow, and the narrow scope was honoured exactly.

# 9. Development Guide

**System prerequisites.** Node.js 18 or newer (this project runs on v22.24.0 and the framework declares `node >= 18`), npm 10.x (verified on 10.9.9), a `curl` client (verified on 8.21.0) for the checks below, and TCP port 3000 free on loopback. Nothing else is required: there is no database, cache, queue, container, external API, credential, secret or environment variable anywhere in the codebase. Every configuration value is a constant in `server.js`.

**1. Install the dependency.** From the repository root:

```bash
npm install --no-package-lock --no-save --no-audit --no-fund
```

Expected: exit code 0, printing `added 65 packages` in a fresh checkout or `up to date` when already installed. The `--no-package-lock` flag is essential: the repository's tracked `package-lock.json` declares no dependencies, so `npm ci` fails with `EUSAGE — Missing: express@5.3.0 from lock file`, and a plain `npm install` would rewrite a lockfile the project deliberately leaves untouched. Confirm the lockfile is unchanged with `git status --porcelain --untracked-files=no` — it must print nothing.

**2. Run the compile gate.**

```bash
node --check server.js
```

Expected: exit code 0 with no output. This is the repository's only static gate; there is no build step, compiler, bundler, linter or type checker.

**3. Start the service.**

```bash
node server.js
```

Expected output, and nothing else:

```text
Server running at http://127.0.0.1:3000/
```

The process blocks, so run it in its own window or as a background job. It binds only `127.0.0.1`; confirm with:

```bash
# Windows PowerShell
Get-NetTCPConnection -LocalPort 3000 -State Listen

# POSIX
ss -ltn 'sport = :3000'
```

Exactly one listening socket on `127.0.0.1:3000` should appear. No firewall rule is needed for a loopback bind.

**4. Verify both replies.**

```bash
curl -sS -i http://127.0.0.1:3000/
curl -sS -i http://127.0.0.1:3000/good-evening
```

The first answers:

```http
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: text/plain
Date: Tue, 15 Dec 2026 10:04:23 GMT
Connection: keep-alive
Keep-Alive: timeout=5
Content-Length: 14

Hello, World!
```

The second answers the same shape with `Content-Length: 13` and the body `Good evening`. `Date`, `Connection` and `Keep-Alive` vary; nothing else should. To check the bytes rather than the rendering:

```bash
curl -sS -o body.bin http://127.0.0.1:3000/good-evening
# Windows PowerShell
[BitConverter]::ToString([IO.File]::ReadAllBytes('body.bin'))
# POSIX
od -An -tx1 body.bin
```

Expect `47 6F 6F 64 20 65 76 65 6E 69 6E 67 0A` (13 bytes). The same call against `/` yields `48 65 6C 6C 6F 2C 20 57 6F 72 6C 64 21 0A` (14 bytes).

**5. Verify the default behaviour for everything else.**

```bash
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3000/nope          # 404, Express HTML page
curl -sS -X POST -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3000/      # 404
curl -sS -I http://127.0.0.1:3000/                                            # 200, no body, no Content-Length
curl -sS -X OPTIONS -i http://127.0.0.1:3000/good-evening                      # 200, Allow: GET, HEAD
curl -sS -o /dev/null -w '%{http_code}\n' 'http://127.0.0.1:3000/good-evening?x=1'  # 200, 13 bytes
```

A malformed request line sent over a raw socket returns `HTTP/1.1 400 Bad Request` with `Connection: close`, and the process stays up. These are the framework's own defaults; the application registers no handler for any of them.

**6. Stop the service and release the port.**

```bash
# stop the process you started (by its pid, never by image name)
Stop-Process -Id <pid>        # Windows PowerShell
kill <pid>                    # POSIX
Get-NetTCPConnection -LocalPort 3000 -State Listen   # must print nothing
```

Port 3000 is a fixed host-level constant in this project, so two instances cannot run side by side and a leftover listener will silently prevent a restart from serving anything.

**7. Tests and dependency audit.** Both commands are worth running to see the baseline rather than to see green:

```bash
npm test                        # exit 1: 'Error: no test specified' — no tests exist
npm audit --audit-level=low     # exit 0: 'found 0 vulnerabilities' — but it audits the lockfile, which declares no dependencies
```

**Troubleshooting.**

| Symptom | Cause | Resolution |
|---|---|---|
| `Cannot find module 'express'` | `node_modules` is absent — it is never committed | Run the install command in step 1. Do not use `npm ci`. |
| Readiness line prints but nothing answers on 3000 | Another process already holds the port; this instance exited without listening | Find the owner with `Get-NetTCPConnection -LocalPort 3000 -State Listen`, then probe `GET /good-evening`: only this service answers it with 13 bytes and `X-Powered-By: Express` |
| `npm ci` exits 1 with `EUSAGE` | The tracked lockfile declares no dependencies while the manifest declares `express` | Expected. Use `npm install --no-package-lock --no-save`, or commit a regenerated lockfile. |
| `npm test` exits 1 | The `test` script is the untouched npm-init placeholder | Expected. There are no tests; adding a suite is outstanding work. |
| `npm start` fails | `"main"` points at `index.js`, which does not exist, and there is no start script | Run `node server.js` directly. |
| Node aborts immediately with a `ncrypto`/`CSPRNG` assertion | The process was launched with a completely empty environment block | Keep at least `PATH` and `SystemRoot` in the environment; the application itself reads no environment variable. |
| `EADDRINUSE` in another language runtime, or no listener after a restart | Port 3000 still held by a previous run | Stop the process you started, confirm with `Get-NetTCPConnection`, then restart |

# 10. Appendices

## A. Command Reference

| Purpose | Command | Expected result |
|---|---|---|
| Install the dependency | `npm install --no-package-lock --no-save --no-audit --no-fund` | Exit 0; `added 65 packages` or `up to date`; lockfile unchanged |
| Compile gate | `node --check server.js` | Exit 0, no output |
| Start the service | `node server.js` | One line: `Server running at http://127.0.0.1:3000/`; blocks |
| Check the listener | `Get-NetTCPConnection -LocalPort 3000 -State Listen` | One socket on `127.0.0.1:3000` |
| Check both replies | `curl -sS -i http://127.0.0.1:3000/good-evening` | `200`, `text/plain`, `Content-Length: 13`, body `Good evening` |
| Check the preserved reply | `curl -sS -i http://127.0.0.1:3000/` | `200`, `text/plain`, `Content-Length: 14`, body `Hello, World!` |
| Check an unknown path | `curl -sS -o /dev/null -w '%{http_code}' http://127.0.0.1:3000/nope` | `404` |
| Byte-level body check | `curl -sS -o body.bin http://127.0.0.1:3000/good-evening` then `[BitConverter]::ToString([IO.File]::ReadAllBytes('body.bin'))` | `47 6F 6F 64 20 65 76 65 6E 69 6E 67 0A` |
| Stop the service | `Stop-Process -Id <pid>` | Port released; the listener check prints nothing |
| Run the tests | `npm test` | Exit 1 — `Error: no test specified`; no tests exist |
| Audit dependencies | `npm audit --audit-level=low` | Exit 0, `found 0 vulnerabilities`, covering none of the installed packages |
| Inspect the change | `git diff 28e5918..HEAD --stat` | Two files: `package.json` +4/−1, `server.js` +5/−7 |

## B. Port Reference

| Port | Protocol | Bind address | Used by | Notes |
|---|---|---|---|---|
| 3000 | HTTP/1.1 (plain) | `127.0.0.1` (port constant in `server.js:5`, host constant in `server.js:4`) | `node server.js` | The only port the project uses. Loopback only, so no firewall rule is required and remote hosts cannot reach it. `PORT` and `HOST` in the environment have no effect. |

## C. Key File Locations

| Path | Role |
|---|---|
| `server.js` | The entire application: framework binding (`:1`), application object (`:2`), the two constants (`:4-5`), the two route declarations (`:7-8`) and the listener with the readiness line (`:10-12`) |
| `package.json` | Manifest; `dependencies.express` at `:11-13` is the only change. `main` still points at a nonexistent `index.js`, and `scripts.test` is the untouched placeholder at `:6-8` |
| `package-lock.json` | Tracked lockfile, unmodified: it records no dependencies, which is why `npm ci` cannot run |
| `README.md` | Project note; explicitly not to be modified |
| Commit `b0a66df` | Adds `express` as the sole dependency in `package.json` (4 insertions, 1 deletion) |
| Commit `e037825` | Performs the framework migration and adds `GET /good-evening` in `server.js` (5 insertions, 7 deletions) |
| Commit `28e5918` | The pre-change baseline the two commits build on |

## D. Technology Versions

| Component | Version | Notes |
|---|---|---|
| Node.js | v22.24.0 | Satisfies the framework's `node >= 18`; the manifest declares no `engines` field, so the requirement is unenforced |
| npm | 10.9.9 | Registry `https://registry.npmjs.org/` |
| express | 5.3.0 resolved, `^5.3.0` declared | Sole runtime dependency; 65 packages installed in total including transitive |
| curl | 8.21.0 | Used for the reply checks; any HTTP client works |
| Windows PowerShell | 5.1 | Shell used for the lifecycle checks; POSIX equivalents are given where they differ |
| Build, lint, type-check, test tooling | None | No bundler, compiler, linter, formatter, type checker, test runner or coverage tool is declared or installed |

## E. Environment Variable Reference

The application reads no environment variable: `process.env` appears nowhere in `server.js`, and setting `PORT=4000` or `HOST=0.0.0.0` changes neither the bound address nor the port. No `.env` file, secret or credential is used, and the npm registry is the public default with no `.npmrc` override. The only environment requirement is operational: on Windows, Node needs a non-empty environment block (at minimum `PATH` and `SystemRoot`) to start at all.

## G. Glossary

| Term | Meaning in this project |
|---|---|
| Route | A path-and-method pair the application answers; exactly two exist, `GET /` and `GET /good-evening` |
| Byte-exact contract | A reply whose body is fixed to the byte, trailing newline included: 14 bytes for `/`, 13 for `/good-evening` |
| Readiness line | The single startup log line, `Server running at http://127.0.0.1:3000/` |
| Loopback | The `127.0.0.1` interface; the service is reachable only from the host, not from the network |
| Framework default | Behaviour Express supplies with no application code: the `404` page for unknown paths, `400` for malformed requests, `OPTIONS` with `Allow: GET, HEAD`, `X-Powered-By: Express` |
| `Content-Length` | The reply length derived from the single chunk each handler sends; 14 and 13 bytes on the two routes |
| Charset parameter | A media-type suffix such as `; charset=utf-8`; deliberately absent, so the type is exactly `text/plain` |
| `ETag` | A response validator Express adds only through `res.send`/`res.json`; absent here because the handlers use `setHeader` and `end` |
| Caret range | The `^5.3.0` version range npm wrote, which accepts any compatible 5.x release |
| Lockfile | `package-lock.json`, which records the exact resolved tree for reproducible installs; here it records none, so installs are not reproducible |
| Bind failure | The error raised when the listen call cannot claim the address and port, typically because another process already holds it |
