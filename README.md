[🇬🇧 English](README.md) | [🇹🇷 Türkçe](README.tr.md)

---

# 📱 Mobile AI Test Automation — Architecture Case Study
> **Enterprise QA Guardrails, Two-Layer False-Pass Gate & Multi-Project Repo Factory**

[![Role: Staff / Senior QA Architect](https://img.shields.io/badge/Role-Staff%20%2F%20Senior%20QA%20Architect-0F172A?style=flat-square)](#)
[![Focus: AI Test Reliability & Guardrails](https://img.shields.io/badge/Focus-AI%20Test%20Reliability%20%26%20Guardrails-0F766E?style=flat-square)](#)
[![Stack: Maestro | Appium 2.x | Python | PowerShell](https://img.shields.io/badge/Stack-Maestro%20%7C%20Appium%202.x%20%7C%20Python%20%7C%20PowerShell-2563EB?style=flat-square)](#)
[![Standard: ISTQB CTFL](https://img.shields.io/badge/Standard-ISTQB%C2%AE%20CTFL-0F766E?style=flat-square)](#)
[![Repo Type: Public Architecture Case Study](https://img.shields.io/badge/Repo%20Type-Public%20Architecture%20Case%20Study-059669?style=flat-square)](#)

> **Scope & IP Notice:** This public repository is a documentation-only architecture case study. All proprietary source code, the shared enterprise prompt/accessibility core (`framework/`), and client-specific test artifacts are intentionally excluded to respect corporate intellectual property and client confidentiality.

---

## 1. Problem Statement

AI agents can scaffold Maestro and Appium mobile UI flows in seconds, yet naive AI-generated test suites routinely break in production QA pipelines due to three recurring failure modes:

1. **False Passes (Green-Looking Broken Tests):** An LLM-authored flow launches an app, taps through screens without meaningful assertions, captures a black/blank frame during splash transitions, or re-asserts duplicate elements—returning exit code `0` in CI while verifying nothing.
2. **Brittle & Non-Clickable Selectors:** Interactive recorders and LLMs frequently emit `text:` + `index:` selectors on non-clickable labels or fixed percentage coordinates (`point: "X%,Y%"`). On real devices, tapping a `clickable=false` title fails silently, and above-the-fold assumptions break across screen heights.
3. **Zero Project & Secret Isolation:** Teams adding multiple mobile products into a single automation folder risk cross-app credential leakage, conflicting App IDs, and broken local setups across Windows and macOS workstations.

This case study documents the engineering guardrails, two-layer audit pipeline, multi-project repository factory, and Windows/Android execution hardening designed to solve those three problems end to end.

---

## 2. Architecture

```mermaid
flowchart TB
    subgraph Factory["1. Multi-Project Repo Factory"]
        TPL["📦 Master Automation Template"] --> GEN["🏗️ Cross-Platform Repo Generator (create-project.py)"]
        GEN --> ISO["🔒 Isolated Project Repo (TODO Placeholders + Bootstrap Scripts)"]
    end

    subgraph Exec["2. Authoring & Execution Pipeline"]
        ISO --> CAT["🗂️ Runtime Selector Catalog (id: + text: on clickable=true)"]
        CAT --> LLM_AUTH["🤖 AI / LLM: Flow Authoring (Explore vs. Verify Contract)"]
        LLM_AUTH --> RUN["📱 Device Runner (API 35 GPU Host + Smart ADB Filter + Lock Cleaner)"]
        RUN --> ART["📸 Screenshots + JUnit XML + UI Hierarchy"]
    end

    subgraph Gate["3. Two-Layer False-Pass Prevention Gate"]
        ART --> L1["🛡️ Layer 1: Deterministic Static & Pillow Pixel Audit (audit-flow.py)"]
        L1 -- "0 Findings" --> L2["🧠 AI / LLM: Layer 2 Read-Only Visual & Mutation Audit (/verify-run)"]
        L1 -- "Static / Black-Frame Fail" --> REJ["🚫 FAILED_AUDIT"]
        L2 -- "CONFIRMED PASS" --> RPT["📊 Allure HTML & Xray Cloud JSON Deliverables"]
        L2 -- "FALSE PASS RISK / FAIL" --> REJ
    end

    classDef aiNode fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0f172a
    class LLM_AUTH,L2 aiNode
```

*Note: Highlighted nodes (`AI / LLM: Flow Authoring` and `AI / LLM: Layer 2 Read-Only Visual & Mutation Audit`) represent the **AI / LLM-powered stages**, while the remaining nodes enforce deterministic repo isolation, device execution hardening, static/pixel rules, and structured test reporting.*

---

## 3. Key Engineering Decisions

| Decision Area | Chosen Approach | Rejected Alternative | Engineering Rationale |
| :--- | :--- | :--- | :--- |
| **Explore vs. Verify Contract** | Strict separation between `flows/explore/` (self-healing allowed) and `flows/verify/` (self-healing forbidden) | Letting agents self-heal selectors during regression execution | Regression failures are product or contract signals; mutating selectors mid-run hides real regressions behind a false green build. |
| **Two-Layer False-Pass Gate** | Layer 1 deterministic static + Pillow pixel check paired with Layer 2 read-only visual agent audit and optional `--mutate` proof | Relying on `maestro test` exit status alone | Static heuristics catch structural gaps (`0` assertions, `point:` abuse, black frames) instantly; visual review confirms real UI alignment. |
| **Locator Priority Standard** | Runtime-verified `id:` + `text:` on `clickable=true` containers with `scrollUntilVisible` | Accepting default `text:`/`index:` tool suggestions | Resource IDs paired with expected copy anchor tests against layout/locale shifts and avoid non-clickable text nodes. |
| **Multi-Project Repo Factory** | Cross-platform generator scaffolding isolated `<key>-ai-automation` repos with `TODO(<key>)` placeholders | Shared monorepo holding multiple products together | Enforces strict IP/credential boundaries per app and gives every team member an identical bootstrap workflow. |
| **Manual Opt-In Audit** | Explicit post-authoring audit trigger (`-Audit` / `/verify-run`) on new or modified flows | Running full audit heuristics on every routine regression run | Avoids adding overhead to stable regression loops while gating every AI-written test before approval. |
| **Windows / Android Hardening** | API 35 `QA_API_35` + `-gpu host` + `window.scale = -1`, smart USB/emulator selector, Maestro session-lock cleaner | Default API 37 software rendering and naive `adb` device selection | Eliminates 100% CPU freezes, HiDPI black clipping, accidental TV/network ADB targeting, and Windows Java file-lock crashes. |

---

## 4. Deep Dive: Two-Layer False-Pass Prevention

To prevent an AI test author from grading its own work, verification is split into a deterministic script and an independent read-only reviewer.

### Layer 1 — Static & Pixel Integrity Audit (`audit-flow.py`)

Runs with zero external YAML dependencies (`utf-8-sig` safe) and checks every `verify` flow against structural and visual evidence rules:

* Ensures `clearState: true` or deterministic app start state.
* Flags flows with zero assertions (`assertVisible` / `extendedWaitUntil`).
* Detects duplicate consecutive `assertVisible` checks and fixed coordinate taps (`point: "X%,Y%"`).
* Cross-references the app selector catalog using column-aware parsing to catch taps on `clickable=false` nodes without false positives from comment columns.
* Inspects captured PNGs with Pillow to reject black/blank frames captured during loading states.

#### Sample Passing Audit Output

```text
$ python scripts/audit-flow.py demo/flows/verify/sample-catalog.yaml --no-screenshots

[VERIFIED] demo/flows/verify/sample-catalog.yaml
  All static rules and evidence checks passed.
```

#### Sample Failing Audit Output (Catching a False Pass)

```text
$ python scripts/audit-flow.py shopapp/flows/verify/checkout-smoke.yaml

[FAILED_AUDIT] shopapp/flows/verify/checkout-smoke.yaml
  - Missing assertion: flow exits 0 with no assertVisible or extendedWaitUntil check.
  - Fragile selector: tapOn uses fixed coordinate point: "52%,84%".
  - Black/blank frame detected: shopapp/test-results/screenshots/step1_cart.png (stddev=0.00).
```

### Layer 2 — Independent Read-Only Visual & Mutation Audit (`/verify-run`)

The `/verify-run` reviewer never edits flow files. It compares captured screenshots against YAML assertions and manual test-case expected results, and supports an optional `--mutate` mode that runs a temporary copy with an intentionally invalid expectation (`"__INVALID__"`) to prove the assertion genuinely fails when UI state diverges.

```text
=== /verify-run Audit Verdict ===
Target : shopapp/flows/verify/catalog-to-cart.yaml
Layer 1: [VERIFIED] 0 static or black-frame findings
Layer 2: Screenshots step1..step4 visually match asserted IDs, copy, and badge count ("1")
Mutate : Temporary copy failed as expected when expected count was mutated to "__INVALID__"
Result : CONFIRMED PASS
```

Possible verdicts are strictly constrained to: `CONFIRMED PASS`, `FALSE PASS RISK`, `FAIL`, and `UNVERIFIED`.

---

## 5. Deep Dive: Locator Reliability & Real-World Findings

Testing real flows against both physical Android hardware and Android emulators uncovered common failure patterns that shaped the locator standard:

* **Non-Clickable Text vs. Clickable Container:** On product cards, `titleTV` carried `clickable=false` while the sibling `productIV` image container carried `clickable=true`. Tapping text passed the click event silently without navigating; checking `clickable=true` in the runtime catalog resolved the silent failure.
* **Above-the-Fold Button Visibility:** On tall product imagery, `Add to cart` (`cartBt`) rendered below the viewport fold, causing immediate `assertVisible` checks to fail. Enforcing `scrollUntilVisible` before action steps made the flow screen-size invariant.
* **Maestro Studio Defaults vs. Hardened Selectors:** Visual studio pickers often suggest bare `text:` + `index:` (for example, `index: 1` on accessibility strings). Standardizing on `id:` combined with `text:` makes flows self-documenting and resilient to sibling reordering.
* **Deterministic State & End-to-End Verification:** Replacing duplicate assertions with `clearState: true`, explicit cart badge verification (`cartTV` == `"1"`), and full cart screen validation (`My Cart`, product title, item count `1`) removed false confidence from the checkout smoke path.

---

## 6. Deep Dive: Windows / Android Execution Hardening

Running Maestro and Android emulators reliably on Windows 11 QA workstations required solving several platform-specific failure modes:

* **Emulator Render Stability & HiDPI Clipping:** API 37 images triggered host RAM exhaustion warnings (`16076 MiB < 16384 MiB`), software SwiftShader rendering locked CPU at 100%, and forced HiDPI scaling overrides clipped 20% of the screen into black bars. Pinning the workspace baseline to **API 35 (`QA_API_35`)** with `-gpu host`, `showDeviceFrame = no`, and `window.scale = -1` restored fast, unclipped rendering.
* **Smart Target Selection (`IP:PORT` Exclusion):** In hybrid home/office networks, wireless ADB devices (such as Android TV boxes on `192.168.x.x:5555`) appear in `adb devices`. The runner prioritizes local emulators (`emulator-*`) and USB physical devices while ignoring `IP:PORT` network targets unless explicitly requested.
* **Maestro Session File-Lock Recovery:** Concurrent `maestro mcp` Java background processes occasionally hold a Windows file lock on `~/.maestro/sessions`, triggering `java.io.IOException` during CLI runs. A pre-flight session-lock cleanup step clears stale Maestro locks cleanly before launching tests.
* **PowerShell 5.1 & Windows Git Cleanup:** All `.ps1` scripts use UTF-8 with BOM (`utf-8-sig`) to prevent Windows PowerShell 5.1 CP1254 parser corruption on Unicode characters, and the repo generator includes read-only `.git/objects` permission handling (`stat.S_IWRITE`) compatible across Python 3.9–3.12+.

---

## 7. Multi-Project Repository Factory

Rather than accumulating client directories inside a single template repository, a dedicated generator scaffolds an isolated `<key>-ai-automation` repository from each project request:

* **Strict Boundary:** Excludes reference demos and unrelated product folders by default.
* **Environment Bootstrap Included:** Generates cross-platform setup scripts (`setup-env.ps1` with UTF-8 BOM, `setup-env.sh` with LF), a pre-flight `check-setup.sh` validator, a tailored `smoke-launch.yaml`, and VS Code task shortcuts.
* **Credential Hygiene:** Marks unpopulated integration fields (Jira Xray, Deque Axe, test accounts) with `TODO(<key>)` placeholders so secrets are never committed to the template.

---

## 8. Visual Evidence & Live Walkthrough

Sanitized emulator execution captures, runtime view-hierarchy checks, and audit reports are maintained under `assets/` as visual evidence is published. Because the core execution runtime and prompt/accessibility engine (`framework/`) remain proprietary, a full live walkthrough—covering emulator execution, `audit-flow.py`, `/verify-run`, and multi-project scaffolding—can be demonstrated during technical interviews upon request.

---

## 👤 Author & Live Walkthrough

**Murat Puralıgil** — Staff Software QA Engineer | ISTQB® CTFL | Test & Business Analysis | AI Agents & Automation

- **Email:** [muratpuraligil@gmail.com](mailto:muratpuraligil@gmail.com)
- **LinkedIn:** [linkedin.com/in/murat-puralıgil-720aa132](https://www.linkedin.com/in/murat-pural%C4%B1gil-720aa132)
- **GitHub:** [github.com/muratpuraligil](https://github.com/muratpuraligil)

> **Intellectual Property Notice:** © 2026 Murat Puralıgil. All Rights Reserved. This repository contains architectural documentation and anonymized technical examples for portfolio and technical interview review only. Underlying automation runners, prompt templates, and accessibility engines are proprietary and available for live walkthrough upon request.
