# Cyber Instinct Academy (CIA)

An interactive, multi-channel cybersecurity training platform designed to help users recognize and respond to modern social engineering attacks—including phishing, smishing, vishing (with cloned voices), deepfake video conferencing, and Business Email Compromise (BEC).


## Core Architecture & Training Loop

The platform operates as a closed-loop training system built around eight decoupled modules (`F1`–`F8`) driven entirely by declarative JSON scenario data:

| Module | Name | Loop Step | Responsibility |
| :--- | :--- | :--- | :--- |
| **F1** | Multi-Channel Scenario Player | **See** | Renders mock email clients, SMS interfaces, simulated voice calls, and deepfake video clips from JSON scenario schemas. |
| **F2** | Safe-Click Sandbox | **Interact** | Intercepts all link, attachment, and URL preview interactions locally—resolving mock metadata with zero real network requests. |
| **F3** | Decision and Response Panel | **Decide** | Captures user actions (*Report Phish*, *Ignore/Delete*, *Comply*, or *Out-of-Band Verification*), stops the scenario timer, records outcomes, and launches the debrief. |
| **F4** | Evidence Inspector | **Investigate** | Provides technical triage tools including raw email header parsing (`SPF`, `DKIM`, `DMARC`, `Return-Path`), domain/IP inspection, and deepfake artifact overlays. |
| **F5** | Competency Tracker | **Measure** | Tracks per-category pass/fail accuracy and maintains a real-time competency score (`0–100`) across Phishing, Smishing, Vishing, Deepfake, and BEC. |
| **F6** | Adaptive Difficulty Scheduler | **Adapt** | Adjusts scenario difficulty tiers dynamically based on user streaks (demoting 1 tier with contextual hints after 2 consecutive misses; promoting 1 tier after 3 consecutive passes). |
| **F7** | Debrief Coach | **Reflect** | Delivers post-scenario feedback detailing overall score, identified vs. missed Indicators of Compromise (IoCs), and actionable defensive takeaways. |
| **F8** | Progress Dashboard | **Review** | Visualizes performance across attack vectors (radar/breakdown charts) as a read-only view over `F5` competency data. |


## Key Design Principles

* **Data-Driven Scenarios:** Adding new training scenarios requires only valid JSON definitions (`channel: email | sms | call | video` plus local assets)—never UI changes.
* **Strict Network Isolation:** All link clicks, attachments, and domain lookups route exclusively through the **Safe-Click Sandbox (`F2`)** against local mock records. No live external network requests are executed during scenarios.
* **Single-Owner State Transitions:** Only the **Decision and Response Panel (`F3`)** can terminate an active scenario, commit results to the **Competency Tracker (`F5`)**, and trigger the **Debrief Coach (`F7`)**.
* **Pure Adaptive Logic & View Boundaries:** Difficulty scheduling rules (`F6`) are implemented as deterministic pure functions over `F5` history, and the **Progress Dashboard (`F8`)** reads `F5` metrics without computing scores independently.


## Attack Channels & Threat Vectors

* **Email (Phishing & BEC):** Realistic inbox view with sender/recipient metadata, attachment previews, raw header inspection drawer, and `SPF`/`DKIM`/`DMARC` validation tables.
* **SMS (Smishing):** Mobile messaging interface with incoming notifications, safe URL previews, and *Report / Reply / Delete* actions.
* **Voice Call (Vishing & Voice Cloning):** Simulated incoming call UI with answer/decline controls, active call timer, synthetic/cloned executive voice playback, organizational context, and verification dialog choices.
* **Video Conference (Deepfake Spoofing):** Simulated executive video calls where users can flag audio-sync, lighting, and facial stiffness artifacts via an interactive overlay.


## Project Setup
`markoliver8/senior_project_REPO` is a **Lovable** web project (`vite.config.ts`, `vitest.config.ts`, `eslint.config.js`, `components.json`) with both a `bun.lock` / `bunfig.toml` and `package.json`.

### Run Locally

1. **Clone and enter the repo:**
```bash
git clone https://github.com/markoliver8/senior_project_REPO.git
cd senior_project_REPO

```


2. **Install dependencies and start the dev server:**
* **With npm / Node.js** (matches the repo's `README.md` instructions):
```bash
npm install
npm run dev

```


* **With Bun** (matches `bun.lock` and `bunfig.toml` in the repo root):
```bash
bun install
bun run dev

```


*Verification:* Vite starts a local dev server and prints the local URL (typically `http://localhost:5173` or the next open port).

### Check Exact Scripts & Repo Conventions

Inspect `package.json` and `AGENTS.md` to confirm test, build, and lint commands as well as any project-specific agent rules:

```bash
cat package.json
cat AGENTS.md

```

Because `vitest.config.ts` and `eslint.config.js` are present, you will typically find commands like `npm run build`, `npx vitest run` (or `npm test`), and `npm run lint` defined under `"scripts"` in `package.json`. You can also continue editing directly in the Lovable project link shown in the repo's `README.md` and sync changes via `main`.
