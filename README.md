<h1 align="center">Privacy Inspector</h1>
<p align="center"><strong>Observe the web. Understand the signals. Take control.</strong></p>
<p align="center">Browser Privacy &amp; Security · Firefox WebExtension · Academic Research</p>
<p align="center"><code>v0.2.0</code> &nbsp; <code>Manifest V3</code> &nbsp; <code>Firefox 128+</code> &nbsp; <code>JavaScript</code></p>

---

## 01 / Overview

Privacy Inspector is a Firefox-first browser extension that makes web tracking and privacy-related behavior observable at the tab level. It combines network observation, cookie and storage inspection, browser API instrumentation, basic domain filtering, and explainable privacy scoring in a single interface.

Built as an academic cybersecurity project at Insper, the extension is designed for experimentation and analysis rather than as a replacement for production-grade content blockers or a certification of website safety.

| Capability | What the extension observes or does |
| --- | --- |
| Network visibility | Third-party requests, hosts, request types and blocking outcomes |
| Cookies | First- and third-party inventory, lifetime categories and HTTP `Set-Cookie` metadata, without collecting cookie values in reports |
| Browser storage | Metadata from accessible localStorage, sessionStorage and IndexedDB contexts |
| Tracking indicators | Possible canvas readout, bounce tracking, shared identifiers and third-party polling |
| API instrumentation | Changes to selected global API references and third-party WebSocket activity |
| Filtering | Basic ad, tracker and custom-domain blocking with persistent toggles |
| Reporting | Per-tab privacy score, penalty breakdown and structured JSON export |

## 02 / Architecture

The extension uses vanilla JavaScript and Firefox WebExtension APIs, without a frontend framework. Observation and blocking are separate: disabling a filter does not disable classification, and overlapping enabled filters use the priority `custom > ads > trackers`.

```mermaid
flowchart TD
    A[Web requests and response headers] --> D[Background: per-tab state]
    B[Page context: MAIN world] --> C[Content script: ISOLATED world]
    C --> D
    E[Cookie API] --> D
    F[Filter engine and domain lists] --> D
    D --> G[Report and privacy score]
    G --> H[Popup and JSON export]
    H -->|Settings and custom domains| D
    D -->|Apply blocking decisions| A
```

| Component | Responsibility |
| --- | --- |
| `extension/manifest.json` | Manifest V3, permissions, script contexts and extension metadata |
| `extension/background.js` | Per-tab state, request listeners, cookie analysis and score orchestration |
| `extension/filter-engine.js` | Domain rules, classification, blocking priorities and preferences |
| `extension/tracking-detector.js` | Redirects, query parameters and possible identifier sharing |
| `extension/content.js` | Storage metadata and isolated-world event bridge |
| `extension/page-script.js` | Canvas instrumentation and selected API-reference observations |
| `extension/utils.js` | Host classification and report utilities |
| `extension/popup/` | User interface, filter controls and report export |
| `tests/` | Logical regressions, browser fixtures, collection and evidence validation |

## 03 / Quick start

**Requirements:** Firefox 128 or newer, Git (or a downloaded repository ZIP), and Node.js for the test scripts.

```bash
git clone https://github.com/G-Nicacio/plugin-firefox-cybersec.git
cd plugin-firefox-cybersec
```

1. Open `about:debugging#/runtime/this-firefox` in Firefox.
2. Select **Load Temporary Add-on** and open `extension/manifest.json`.
3. Grant the necessary site permissions if prompted, then reload the page to inspect.
4. Open Privacy Inspector from the toolbar, refresh the report and explore the observed signals.
5. Enable or disable ad, tracker and custom-domain filters; reload the page to compare observations.
6. Export the JSON report if needed. Review its URLs and parameters before sharing it.

Temporary add-ons must be loaded again after a browser restart. Filter settings persist in local extension storage; reports are transient, although session storage can preserve them during background suspension.

## 04 / Research & validation

The repository documents controlled browser experiments, logical regressions and a real-site comparison conducted on **September 28, 2026**.

| Evidence | Recorded result |
| --- | --- |
| Automated logical tests | 18 passing tests in the stored test log |
| Real-site navigations | 9 runs: 3 sites × 3 configurations |
| External Blacklight scans | 3 recorded scans |
| Evidence completeness checks | 12 passing structural checks in the recorded report |

The experimental configurations were Privacy Inspector with blocking disabled, Privacy Inspector with ad/tracker blocking enabled, and uBlock Origin with Privacy Inspector observing. The study also used Firefox Network Monitor HAR exports and Blacklight results for comparison.

### Example: observed HAR entries

| Site | Blocking off | PI blocking on | uBlock Origin |
| --- | ---: | ---: | ---: |
| MediaFire | 87 | 86 | 76 |
| Forbes | 1,055 | 281 | 155 |
| CNN | 210 | 201 | 141 |

These are observations from specific visits, not controlled estimates of average blocking efficacy. HAR entries are not equivalent to tracker counts or direct extension blocking counts. Site behavior, timing, browser protections, scope and instrumentation can affect the results. Privacy Inspector remained present in the uBlock configuration, and no uninstrumented control was performed.

Read the [experimental protocol](docs/real-sites-protocol.md), [results and reconciliation](docs/real-sites-results.md), and [DuckDuckGo test results](docs/ddg-results.md) for context. The recorded completeness checks do not establish that all extension features work or that all personal information has been removed from the evidence.

### Run the checks locally

```bash
node tests/run.cjs
node tests/evidence-tests.cjs
node tests/validate-evidence.cjs
```

For a controlled browser fixture:

```bash
node tests/fixture-server.cjs
```

Open `http://localhost:8765` in Firefox with the extension loaded, allow approximately 15 seconds of observation, and refresh the report. Stop the local server with `Ctrl+C`.

For the Windows browser collector, run `tests/start-firefox.ps1` in PowerShell and then `node tests/firefox-validation.cjs` from the repository root. It uses a temporary local Firefox profile and Marionette. The collector records observations; it is not a substitute for assertion-based tests.

## 05 / Privacy model & limitations

Privacy Inspector requests broad host access and the `storage`, `tabs`, `cookies`, `webRequest` and `webRequestBlocking` permissions to implement its observation and filtering model. Page instrumentation runs in the MAIN world while the isolated content script bridges observations to extension APIs.

The project documents no server-side report transmission. It avoids collecting cookie and storage values in its reports, but URLs, query parameters and other metadata may still contain identifiers. Review JSON exports, HAR files and screenshots for sensitive information before distributing them.

The privacy score is calculated as 100 minus documented heuristic penalties. It is not a probability of malicious behavior and has not been statistically calibrated. A high score does not guarantee privacy or safety.

- Canvas access, API-reference changes, WebSockets and polling can be legitimate. Page-context events may be forged or suppressed.
- Domain classification uses a limited suffix heuristic, not a full Public Suffix List. Filter lists are small and domain-based, not complete EasyList/EasyPrivacy implementations.
- Cookie inventories are contextual; `Set-Cookie` observations are HTTP attempts, not proof of browser acceptance. JavaScript cookie writes are not covered by those counters.
- Inaccessible frames, privileged pages, requests without a tab ID and capped histories reduce coverage. Retained samples can be incomplete.
- Storage isolation, canvas noise and query-parameter removal are not implemented. The extension is not a replacement for uBlock Origin.
- Final editorial screenshots of the anchored popup remain pending in the recorded checklist.

Full scoring details: [privacy score methodology](docs/metodologia-score.md).

## 06 / Documentation

| Resource | Description |
| --- | --- |
| [Scoring methodology](docs/metodologia-score.md) | Weights, counting rules and interpretation |
| [DDG test plan](docs/ddg-test-plan.md) | Controlled browser validation |
| [DDG results](docs/ddg-results.md) | Observations and known gaps |
| [Real-site protocol](docs/real-sites-protocol.md) | Experimental environment and collection design |
| [Real-site results](docs/real-sites-results.md) | Network counts, scores and reconciliation |
| [Evidence tooling](docs/evidence-tools.md) | HAR and Blacklight processing |
| [Validation checklist](docs/checklist-rubrica.md) | Scope, limitations and pending items |
| [Screenshot plan](docs/screenshot-plan.md) | Manual documentation tasks |

---

<p align="center"><strong>Privacy engineering is not just about blocking requests. It is about understanding what is being observed, why it matters, and where the evidence ends.</strong></p>
<p align="center">Academic project · Insper · <a href="https://github.com/G-Nicacio">GitHub profile</a></p>
