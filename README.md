[🇬🇧 English](README.md) | [🇹🇷 Türkçe](README.tr.md)

---

# 📱 Mobile AI Test Automation — Master Guide & Architecture
> **Maestro + Appium 2.x + AI Agent Mobile Test Automation Framework**

[![Stack: Maestro | Appium 2.x | Python | PowerShell](https://img.shields.io/badge/Stack-Maestro%20%7C%20Appium%202.x%20%7C%20Python%20%7C%20PowerShell-2563EB?style=flat-square)](#)
[![Standard: ISTQB CTFL](https://img.shields.io/badge/Standard-ISTQB%C2%AE%20CTFL-0F766E?style=flat-square)](#)
[![Type: Documentation & Architecture Guide](https://img.shields.io/badge/Type-Documentation%20%26%20Architecture%20Guide-059669?style=flat-square)](#)
[![Codebase: Private / On Request](https://img.shields.io/badge/Codebase-Private%20%2F%20On%20Request-0F172A?style=flat-square)](#)

A master template and architectural framework for Android and iOS mobile applications powered by **Maestro + Appium + AI Agents**. The core engine resides in the `framework/` submodule, while the workspace is engineered to scaffold isolated test automation repositories for new mobile products and enforce deterministic execution, selector reliability, and false-pass prevention.

Includes a ready-to-run **Demo Application (SauceLabs My Demo App)** flow specification for setup verification.

> **Scope & IP Notice:** This public repository serves as the documentation and architecture guide for the workspace. Full source scripts and the proprietary enterprise core (`framework/`) are maintained in private repositories and can be demonstrated in a live walkthrough upon request.

---

## 1. Operating Principles & Scope

* **Automation Driven by Analysis, APK/IPA & Test Data:** Reads Jira/Xray analysis issues, acceptance criteria, APK/IPA packages, and `docs/data.md` test data to execute tests on real devices/emulators and generate reusable Maestro `.yaml` flows.
* **Pre-Automation Triage:** Filters Jira/Xray CSV exports to separate automatable scenarios from manual-only or environment-dependent cases (`/qa-manual-review`, `tc-convert.py`).
* **Live Selector Discovery:** While navigating live screens, the `collect` trigger extracts `id`, `text`, and relational selectors and records them in `docs/ui-testing-catalog.md`.
* **Explore vs. Stable Regression (Verify):** `flows/explore/` permits self-healing during flow discovery; under `flows/verify/`, broken regression steps are never masked—they fail explicitly and capture screenshot evidence.
* **Design Comparison:** Compares Figma specifications linked in analysis documents against live application screenshots.
* **Accessibility (WCAG / a11y) Auditing:** Executes Deque Axe rules + accessibility tree checks in a single Appium session (`/a11y-full-appium`) alongside live TalkBack verification (`/a11y-talkback-appium`).
* **Evidence-Backed Reporting:** Generates screenshot-backed Markdown summaries, **Allure HTML** reports (`/allure-report`), and **Xray Cloud JSON** payloads (`/generate-xray-result`).

### Engine Division (Maestro vs. Appium)

* **Maestro:** Executes daily UI and functional regression suites *(Appium does not need to be running for standard UI flows)*.
* **Appium 2:** Used for accessibility audits (WCAG / Axe / accessibility tree / live TalkBack) and `page_source` inspection.

### Selector (Locator) Standard

* **Priority Order:** `id:` → `text:` (accessibility label) → relational (`below:`, `rightOf:`) → `point:` as a last resort.
* **Usage Rule:** For tap actions (`tapOn`), target the `clickable=true` container's `id:` *(immune to copy/locale changes)*; for assertions (`assertVisible`), pair **`id:` + `text:`** *(right element + right value)*. Enforced from step one via `.claude/skills/locator-standards/SKILL.md`.

### Run Verification (False-Pass Prevention)

* **Static Audit (`test:audit ▶` or `scripts/audit-flow.py`):** Intentionally opt-in rather than running after every regression cycle (to keep daily execution fast). Triggered manually on newly authored or updated flows via `test:audit ▶`, `.\scripts\run-test.ps1 -Audit`, or `python scripts/audit-flow.py <target>` to catch missing assertions, consecutive duplicate checks, fragile selectors, and black/blank screenshots.
* **AI Visual Audit (`/verify-run`):** `.claude/skills/verify-run/SKILL.md` performs a read-only comparison of captured screenshots, YAML assertions, and test-case expected outcomes, issuing a strict verdict: `CONFIRMED PASS`, `FALSE PASS RISK`, `FAIL`, or `UNVERIFIED`.

### Out-of-Scope & Non-Automatable Scenarios

* **Hardware, Security & External Systems (`Manual-Only`):** NFC, real biometrics (fingerprint / Face ID), Bluetooth, live camera/KYC *(without a mock camera)*, `FLAG_SECURE` screens *(produce black screenshots)*, CAPTCHA/anti-bot checks, live SIM SMS OTP *(without test OTP/API)*, external 3D Secure / government portal approvals, and audio/vibration quality checks.
* **Mock / Data-Dependent (`Likely Blocked`):** Backend error states requiring mocks or proxies (500, timeout, custom empty states), transient spinner/loading indicators, and prerequisite states not creatable via UI *(blocked accounts, custom limits, etc.)*.
* **Out-of-Scope Test Types:** Canvas/WebGL/3D game rendering, elements lacking both `id` and accessibility labels, performance/load/battery/security (pentest) testing, and direct API/database assertions.
* **Environment & Tool Constraints:**
  * **iOS Test Execution:** Cannot run directly on Windows (even with a physical iPhone attached) due to Apple's Xcode requirement; requires macOS, a CI Mac runner, or a cloud device (e.g., Maestro Cloud / BrowserStack). *(iOS project structure and `.yaml` flows can still be authored on Windows.)*
  * **Device Screen:** Tests cannot execute on locked or sleeping devices; the screen must remain unlocked.
  * **Design Comparison:** Automated comparison currently supports Figma out of the box; Zeplin screens require an external API/MCP bridge *(or manual screenshot download and comparison)*.

> Running `/qa-manual-review <csv>` before execution automatically classifies these scenarios as `Manual-Only` or `Likely Blocked`.

---

## 2. Architecture Flow, Directory Layout & Core Rules

```mermaid
flowchart TB
    subgraph Factory["1. Multi-Project Repo Factory"]
        TPL["📦 Master Automation Template"] --> GEN["🏗️ Cross-Platform Generator (create-project.py)"]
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
        L1 -- "0 Findings" --> L2["🧠 AI / LLM: Layer 2 Read-Only Visual Audit (/verify-run)"]
        L1 -- "Static / Black-Frame Fail" --> REJ["🚫 FAILED_AUDIT"]
        L2 -- "CONFIRMED PASS" --> RPT["📊 Allure HTML & Xray Cloud JSON Deliverables"]
        L2 -- "FALSE PASS RISK / FAIL" --> REJ
    end

    classDef aiNode fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0f172a
    class LLM_AUTH,L2 aiNode
```

*Note: Highlighted nodes (`AI / LLM: Flow Authoring` and `AI / LLM: Layer 2 Read-Only Visual Audit`) represent the **AI / LLM-powered stages**, while the remaining nodes enforce deterministic repository isolation, device runner hardening, static/pixel checks, and structured reporting.*

```text
mobile-test-automation/
├── framework/                        # Read-only Git submodule (core prompt & a11y engine)
│   ├── prompts/                      # 13 core task templates executed by the AI agent
│   ├── scripts/                      # Reporting, a11y tree, and screen annotation scripts
│   └── PROVIDER.md                   # AI provider bootstrap rules
├── demo/                             # Ready-to-run demo app (SauceLabs My Demo App)
│   ├── package/mda-2.3.0-27.apk      # Target APK (downloaded from SauceLabs Releases)
│   ├── flows/verify/                 # Verified sample flow (sample-catalog.yaml)
│   └── docs/                         # Demo selector catalog (ui-testing-catalog.md)
├── <your-app-name>/                  # Target application workspace (e.g., shopapp/)
│   ├── package/                      # Application APK / IPA builds
│   ├── docs/                         # ui-testing-catalog.md, ui-testid-helper.md, data.md, figma.md
│   ├── flows/                        # verify/ (stable regression) and explore/ (discovery) flows
│   ├── test-cases/                   # Test case specs pulled from Xray
│   └── test-results/                 # Reports, screenshots, Allure, and Xray outputs
├── .claude/
│   ├── skills/                       # demo/SKILL.md, locator-standards/SKILL.md, verify-run/SKILL.md
│   └── commands/                     # /ui-test-maestro, /orch-maestro, /new-project, /verify-run, etc.
├── scripts/
│   ├── create-project.py             # Scaffolds an isolated project repo from the master template
│   ├── new-project.ps1               # Interactive Windows wizard for new projects
│   ├── start-emulator.ps1            # Launches Android emulator with deterministic GPU/display settings
│   ├── run-test.ps1                  # Detects target device/APK and executes Maestro flows
│   ├── audit-flow.py                 # Validates YAML rules and screenshot integrity
│   └── check-setup.sh                # Verifies local environment prerequisites
├── tc-convert.py                     # Converts Jira/Xray CSV exports to step-level flat CSV
├── CLAUDE.md                         # AI agent rules, locator standards, and new-project policy
├── SETUP.md                          # Windows and macOS workstation setup guide
└── WORKFLOW.md                       # Team branching, test execution, and PR workflow
```

> **Critical Rule:** `framework/` is a shared submodule. Direct edits or commits inside `framework/` are prohibited; updates are pulled via `git submodule update --remote --merge`.

---

## 3. Quick Start (QA Setup)

### 3.1. Clone the Repository & Create the Python Environment

```bash
git clone --recursive <repo-url>
# If the submodule directory is empty:
git submodule update --init --recursive
```

* **Windows (PowerShell):**
  ```powershell
  python -m venv venv
  .\venv\Scripts\Activate.ps1
  pip install -r requirements.txt
  ```
* **macOS / Linux:**
  ```bash
  python3 -m venv venv
  source venv/bin/activate
  pip install -r requirements.txt
  ```

### 3.2. Generate AI Command Stubs & Verify the Environment

```bash
bash framework/generate-provider-prompts.sh CLAUDE .claude/commands/
scripts/check-setup.sh
```

* An exit status of `0` indicates the environment is ready. Follow any remediation prompts or refer to `SETUP.md`.

---

## 4. Demo Project & Test Execution Steps

**SauceLabs My Demo App** (`com.saucelabs.mydemoapp.android`) is pre-configured for setup verification:

* **APK Package:** Download `mda-2.3.0-27.apk` from [SauceLabs Releases](https://github.com/saucelabs/my-demo-app-android/releases) into `demo/package/mda-2.3.0-27.apk`
* **Verified Sample Flow:** `demo/flows/verify/sample-catalog.yaml`
* **Selector Catalog:** `demo/docs/ui-testing-catalog.md`
* **App Context (Skill):** `.claude/skills/demo/SKILL.md`

### 4.1. Device Connection

* **Physical Android Phone:**
  1. With the cable unplugged, tap *Settings > About Phone > Build Number* 7 times to enable **Developer Options**.
  2. Enable **USB Debugging** and **Stay awake** so the screen stays active during runs.
  3. Unlock the phone, plug in the USB cable, select **PTP (Photo Transfer)** (or MTP) from the notification bar, and accept the RSA prompt *(on Windows, install the vendor USB/ADB driver if the device is not listed)*.
* **Emulator (Windows):** Launch the pre-configured emulator from VS Code **NPM SCRIPTS → `emu:start` ▶** (or `Ctrl+Shift+B`).
* **Verify Connection (from repository root):**
  ```bash
  adb devices        # Expected output: "<serial>  device"
  maestro --version
  ```

### 4.2. Install the Demo Application

> Run all commands from the **project root** (`mobile-test-automation`); do not `cd` into `demo/`.

```bash
adb install -r demo/package/mda-2.3.0-27.apk
```

### 4.3. Execution Commands

* **One-Click Execution (Windows):** VS Code **NPM SCRIPTS → `demo:run` ▶** (or `.\scripts\run-test.ps1` from terminal).
* **Direct CLI Execution:**
  ```bash
  maestro test demo/flows/verify/sample-catalog.yaml
  ```
* **Via AI Assistant:**
  ```text
  /demo
  /ui-test-maestro sample-catalog
  ```
* **Live Selector Collection:** Run `/demo` followed by `/collect-locators-maestro`, navigate through screens, and trigger `collect` to update the catalog.

### 4.4. Verified Steps in `sample-catalog.yaml`

| Step | Action Performed | Assertion Verified | Screenshot |
| :--- | :--- | :--- | :--- |
| **Launch** | Launches app with clean state (`clearState: true`) | `"Products"` heading is visible | `step1_products_catalog` |
| **Product Selection** | Taps the first product image (`productIV`, `index: 0`) | Product detail screen opens | — |
| **Detail & Scroll** | Verifies `"Sauce Labs Backpack"` title and scrolls down | `cartBt` (`Add to cart`) is visible | `step2_product_detail` |
| **Add to Cart** | Taps the `cartBt` button | Header cart counter `cartTV` updates to **`1`** | `step3_added_to_cart` |
| **Cart Verification** | Taps the cart icon (`cartRL`) | `My Cart` (`productTV`), `Sauce Labs Backpack` (`titleTV`), and quantity **`1`** (`noTV`) are visible | `step4_cart_verified` |

> Post-run screenshots and debug hierarchy dumps are stored under `~/.maestro/tests/<latest-run>/`.

### 4.5. Verified Execution Screenshot

End-to-end `sample-catalog.yaml` execution on Android API 35 (`QA_API_35`) showing the Maestro flow (`id:` + `text:` selectors), passing terminal assertions, and the verified `My Cart` state with item count `1`.

![Verified catalog execution on Android API 35 emulator](assets/emulator-run.png)

### 4.6. Automated HTML Test Report

Timestamped step-by-step HTML report generated under `<app>/test-results/reports/` after each run via `scripts/run-test.ps1` (overall verdict, flow counters, total duration, and per-step timings).

![Automated HTML test execution report](assets/html-report.png)

---

## 5. Creating a New Project Repository (Isolated Repo Model)

When onboarding a new mobile product, instead of stacking folders inside the master template, an independent `<key>-ai-automation` repository is scaffolded. Existing `demo/` and current app folders are excluded by default (unless `--include-demo` is passed), while `framework/` and `.claude/skills/locator-standards/` rules are preserved.

* **3 Required Inputs:**
  1. `key` (`$APP_KEY`): lowercase letters, digits, `-` or `_` (e.g., `shopapp`)
  2. `name` (`$APP_NAME`): display name (e.g., `ShopApp Mobile`)
  3. `app-id` (`$APP_ID`): Android package name or iOS bundle ID (e.g., `com.example.shopapp`)
* **Optional Inputs:** `platform` (`android`/`ios`/`both`, default `android`), `ios-bundle-id`, `wcag` (`A`/`AA`/`AAA`, default `AA`), `apk`/`ipa` path, `remote` (Git URL), `xray-client-id`/`secret`, `axe-project-id`.

### Scaffolding Methods

* **Via AI Assistant:** `/new-project`
* **Via Windows Wizard:** `.\scripts\new-project.ps1`
* **Via CLI:**
  ```bash
  python scripts/create-project.py --key shopapp --name "ShopApp Mobile" --app-id com.example.shopapp --platform android --wcag AA
  ```

### Onboarding Steps for QA Engineers

1. Clone the generated repository: `git clone --recursive <new-repo-url>`
2. Run the environment bootstrap script:
   * Windows: `.\scripts\setup-env.ps1`
   * macOS / Linux: `bash scripts/setup-env.sh`
3. Populate `TODO(<key>)` placeholders in `.claude/skills/<key>/SKILL.md` and `<key>/docs/data.md`.
4. Activate `/<key>` in your AI assistant and run the initial smoke test (`maestro test <key>/flows/verify/smoke-launch.yaml`).

### Alternative: Adding an Application Inside an Existing Repo

If multiple apps share one repository:

1. Create directories: `mkdir -p <app-name>/flows/verify <app-name>/docs <app-name>/test-results/screenshots`
2. Define `$APP_KEY` and `$APP_ID` inside `.claude/skills/<app-name>/SKILL.md`.
3. Activate `/<app-name>` and run `/ui-test-maestro <test-case-key>`.

---

## 6. Automation Command Reference

| Command | Purpose |
| :--- | :--- |
| `/new-project` | Scaffolds an isolated `<key>-ai-automation` repository and bootstrap scripts from the master template. |
| `/verify-run [target]` | Performs a read-only audit on YAML flows and latest run screenshots to flag false-pass risks. |
| `/<app-name>` | **Mandatory First Step:** Loads the target app context (`$APP_KEY`, `$APP_ID`), e.g., `/demo`. |
| `/ui-test-maestro <KEY>` | Executes and reports a single test scenario (Xray key or YAML name) step by step on device. |
| `/orch-maestro [--analysis <DOC>]` | Orchestrates full suite execution across subagents and produces a consolidated report. |
| `/collect-locators-maestro` | Captures live UI selectors via the `collect` trigger and updates the app's selector catalog. |
| `/qa-manual-review <csv>` | Filters non-automatable scenarios (`Manual-Only` / `Likely Blocked`) from CSV exports before execution. |
| `/a11y-full-appium` | Runs Deque Axe + Accessibility Tree (WCAG) checks in a single Appium session with a unified report. |
| `/a11y-talkback-appium` | Verifies focus traversal and spoken announcements using live TalkBack screen reader navigation. |
| `/allure-report` | Generates visual Allure HTML reports from JUnit XML outputs. |
| `/generate-xray-result` | Packages execution outcomes and screenshots into Jira Xray Cloud import JSON. |

---

## 7. Required Core Tools & Companion Docs

| Tool | Purpose | Windows Install | macOS Install |
| :--- | :--- | :--- | :--- |
| **Java JDK (17+ / 21 LTS)** | Maestro CLI & MCP, Appium MCP | `winget install Microsoft.OpenJDK.21` | `brew install openjdk@21` |
| **Python (3.9+)** | Framework scripts & reporting | `winget install Python.Python.3.12` | `brew install python` |
| **Node.js (18+ / 24 LTS)** | MCP servers & Appium | `winget install OpenJS.NodeJS.LTS` | `brew install node` |
| **ADB Platform-Tools** | Android device communication | `winget install Google.PlatformTools` | `brew install android-platform-tools` |
| **Maestro CLI** | UI flow execution | *Official ZIP / PATH* | `curl -fsSL get.maestro.mobile.dev \| bash` |
| **Appium 2 + MCP** | Accessibility (a11y) audits | `npm install -g appium@2 appium-mcp` | `npm install -g appium@2 appium-mcp` |
| **Allure CLI & jq** | HTML & JSON reporting | `winget install jqlang.jq` | `brew install allure jq` |

* Detailed machine setup: `SETUP.md`
* Branching, execution, and PR process: `WORKFLOW.md`
* AI agent rules and selector standards: `CLAUDE.md`

---

## 8. Common Issues & Troubleshooting

* **`adb devices` shows empty:** Toggle USB Debugging off and back on while unplugged, reconnect with the screen unlocked, and switch USB mode to **PTP**; on Windows, install the manufacturer's USB/ADB driver if still undetected.
* **Screen stays black or locked during tests:** Unlock the phone and enable *Developer Options > Stay awake*.
* **`Flow path does not exist` error:** Do not `cd` into `demo/`; run `maestro test demo/flows/...` from the project root.
* **`JAVA_HOME` error:** Verify the JDK path is configured via `$env:JAVA_HOME` (Windows) or `echo $JAVA_HOME` (macOS).
* **`IOException` / file locked by another process:** Close open Maestro Studio or background Java `maestro` processes and delete `%USERPROFILE%\.maestro\sessions` (or use `.\scripts\run-test.ps1` / `demo:run ▶`).
* **Locator not found on screen:** Check `<app>/docs/ui-testing-catalog.md`. For Flutter apps lacking `id:`, rely on `text:` accessibility labels or relational selectors (`below:`, `rightOf:`).
* **Unintended changes inside `framework/`:** Reset the submodule with `git restore framework/`.

---

## Current Status & Scaling Roadmap

| Area | Today | Next step |
| :--- | :--- | :--- |
| **Team usage** | Built and proven on a single workstation. One-command onboarding and the isolated repo generator are designed for team use but have not run on a shared team yet. | Pilot with 2–3 QA engineers and collect setup-time feedback. |
| **CI** | The static flow audit and a generator smoke test run on every push and pull request. Device runs are not in CI. | Nightly emulator run on a CI runner, HTML reports archived as artifacts. |
| **Coverage** | 3 verify flows on a public demo app: 2 positive and 1 negative. | More negative and boundary cases; iOS requires a macOS runner. |
| **Runner portability** | Windows PowerShell runner. | Python-based runner shared by Windows, macOS and Linux. |
| **Test case generation** | Manual authoring followed by the two-layer audit. | Trigger an LLM test-case generation workflow from a local portal and send selected cases to automation. |

---

## 👤 Author & Live Walkthrough

**Murat Puralıgil** — Staff Software QA Engineer | ISTQB® CTFL | Test & Business Analysis | AI Agents & Automation

- **Email:** [muratpuraligil@gmail.com](mailto:muratpuraligil@gmail.com)
- **LinkedIn:** [linkedin.com/in/murat-puralıgil-720aa132](https://www.linkedin.com/in/murat-pural%C4%B1gil-720aa132)
- **GitHub:** [github.com/muratpuraligil](https://github.com/muratpuraligil)

> **Intellectual Property Notice:** © 2026 Murat Puralıgil. All Rights Reserved. This repository provides architectural documentation and anonymized engineering guidelines for portfolio and technical interview review. Proprietary scripts, runner configurations, and core engines are available for live walkthrough upon request.
