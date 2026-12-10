<div align="center">

<img src="assets/banner.svg" alt="NextCore Browser: multi-profile browser, per-profile fingerprint, automation, AI agent orchestration" width="100%">

# NextCore Browser

**An isolated multi-profile browser with a team of AI agents that pick up work, spread it across machines, switch accounts when quota runs out and accept work only on evidence.**

[![Latest release](https://img.shields.io/github/v/release/kennetvn/nextcore-browser-releases?label=latest&color=0293DA&style=flat-square)](https://github.com/kennetvn/nextcore-browser-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/kennetvn/nextcore-browser-releases/total?label=downloads&color=16181D&style=flat-square)](https://github.com/kennetvn/nextcore-browser-releases/releases)
![Platforms](https://img.shields.io/badge/platforms-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-0293DA?style=flat-square)
![License](https://img.shields.io/badge/license-commercial%20%C2%B7%20closed%20source-16181D?style=flat-square)

[**Download**](#download) · [What's new](#whats-new-in-03213) · [Browser](#1-isolated-browser) · [Agents](#3-nextcore-terminal) · [Command](#4-nextcore-command) · [Kernel](#5-nextcore-kernel) · [Comparison](#comparison) · [FAQ](#faq) · [Tiếng Việt](README.md)

</div>

---

> **This repo holds installers, release notes and product docs only.** NextCore Browser is commercial, closed-source software. Every build on [Releases](https://github.com/kennetvn/nextcore-browser-releases/releases) is byte-identical to the app's update channel; verify with `SHA512SUMS` (same sha512 as `latest.yml`, `latest-mac.yml`, `latest-linux.yml`).

## What it is

A desktop app for Windows, macOS and Linux, in three layers:

| Layer | What it does |
|---|---|
| **Browser** | One profile per account: its own Chromium data, its own stable fingerprint, its own proxy or VPN. Hundreds of accounts on one machine without bleeding into each other. |
| **Agent team** | Claude Code, Codex, Gemini CLI and Antigravity run in app tabs across many machines, seen on one screen. **NextCore Command** assigns and accepts work, **NextCore Kernel** makes the decisions, and quota across accounts is used as one shared pool. |
| **Developer tools** | MCP and a Local API so agents and scripts can drive everything in the app; NextCore E2E tests your site on signed-in profiles; NEXTCORE DESIGN draws the UI before code is written. |

<div align="center">
<img src="assets/screens/nb-danh-sach.webp" alt="Profile manager: profiles grouped, each row with proxy, 2FA code and status" width="860">
<br><sub>Profile manager. Screenshot of the real app, sample data.</sub>
</div>

## What's new in 0.3.213

- **Differential updates, installed on quit:** the app downloads new builds in the background, only the changed parts (about 13 MB instead of 155 MB), and installs silently when you quit; running terminal tabs are not interrupted.
- **IDE mode in NEXTCORE TERMINAL:** Chat runs on the tab's own CLI session, «/» and «@» pickers like the CLI, a «Session changes» tab with diffs and per-line comments, answer Claude's question cards right in the chat.
- **Pair a machine with a QR code**, approve with a 6-digit code, revoke machines you no longer use. **Inbox** in the app to answer agents' questions.
- **Claude 5-hour / 7-day limits** shown on each machine row; `claude setup-token` accounts work everywhere Claude is launched, including the Claude Code extension in VS Code / Cursor.
- NCB now focuses on profiles, agents, GROUPCRAWL, CUSTOMERPOST, Automations and NEXTCORE DESIGN; **CRM, PMS and SHEET were removed from the app**.

Full list: [CHANGELOG.md](CHANGELOG.md) (Vietnamese) · [Releases](https://github.com/kennetvn/nextcore-browser-releases/releases).

## 1. Isolated browser

Every profile is separated on three levels at once:

| Level | Separated by |
|---|---|
| **Data** | Its own Chromium data directory: cookies, sign-ins, Local Storage, IndexedDB, extensions |
| **Network** | Its own proxy (HTTP, HTTPS, SOCKS5) or VPN node, with liveness checks and latency; 4G proxies built from an Android phone or USB modem |
| **Identity** | Its own fingerprint seed: screen, GPU, CPU cores, RAM, Canvas, WebGL, audio and fonts derive from it, so every launch matches the last; time zone and language follow the IP |

- **7 note cells** per profile (account, password, 2FA, email, email password, cookie, note); the 2FA cell shows a live 6-digit code on the row.
- **Proxy store and VPN store:** share across profiles, count traffic; a VPN node that cannot reach the internet blocks the profile from opening, so your real IP never leaks.
- **Bulk actions, window grid layout, AES-256-GCM `.ncbak` backups, restorable trash.**

<div align="center">
<img src="assets/screens/nb-chon-nhieu.webp" alt="Selecting many profiles for bulk actions" width="760">
</div>

Details (Vietnamese): [NextCore Chromium, fingerprint and profile isolation](docs/trinh-duyet-van-tay.md).

## 2. Automation and data

| Module | What it does |
|---|---|
| **AUTOMATIONS** | Scenarios in 5 blocks Source → Action → Target → Schedule → Notify, built with a 6-step no-code wizard. Post, comment and warm up profiles on a schedule; report to Telegram, Discord or a webhook. Explore lets you dry-run a template before configuring it. |
| **GROUPCRAWL** | A local group store with metrics: members, posting rhythm, each profile's role; quality scoring, filter by region and industry. |
| **CUSTOMERPOST** | Collect posts from people looking for a service, per campaign, crawled with your own profiles, filtered by time, area and category. |
| **GROUPINVEST · EXTENSIONS** | Manage the group network you run; the extension set is assigned and updated by the app. |
| **AGENT · MEDIA · TOOLS** | Chain API keys from many providers as fallbacks; generate images and video; bulk video download, transcript extraction, file conversion, all on your machine. |
| **Email OTP · NEXTCORE SSH** | Auto-detect mail servers, read spam too, grab OTP codes in one click. Multi-session SSH, SFTP and port tunnels in place of Xshell. |

> You are responsible for complying with the terms of the sites you use. NextCore Browser is a management tool and does not change any platform's rules.

## 3. NEXTCORE TERMINAL

NCB **installs no agent**: it uses the Claude Code, Codex, Gemini CLI and Antigravity you already have, on the plans you already pay for, and handles the orchestration around them.

<div align="center">
<img src="assets/screens/nb-terminal.webp" alt="NEXTCORE TERMINAL: machine, repo, worktree and tab tree on the left; agent session on the right" width="860">
<br><sub>Machine › Repo › Worktree on the left, the agent session on the right. Sample data.</sub>
</div>

- **One screen for every tab on every machine.** Type into a tab on another machine as if it were local. The «Needs you» box collects every tab waiting on you; `Ctrl+Alt+J` jumps there.
- **IDE mode:** Chat and Terminal are the same CLI session. «/» lists the engine's real commands and the project's skills, «@» suggests files, `/model` picks model and reasoning effort. The «Session changes» tab shows a combined diff with per-line comments.
- **Assign a GitHub issue with one key** (`Alt+I`). Each tab shows its engine, model, account and remaining 5-hour and 7-day limits.
- **Quota is one pool.** Near a limit the tab switches account and Claude continues the same session, without closing work in progress; the whole fleet uses accounts that reset soonest first so no quota goes to waste.
- **Voice input** runs entirely on the machine (whisper.cpp); no audio goes to the cloud.

<div align="center">
<img src="assets/screens/nb-terminal-tai-khoan.webp" alt="Accounts and quota: 5-hour and 7-day limits per Claude account, threshold forecast, auto-switch toggle" width="860">
</div>

> NCB only balances between **your own** accounts and plans: it adds no quota, uses no one else's account and changes no provider limit.

## 4. NextCore Command

Each NextCore account has **one** NextCore Command, on the main machine. Every tick it reads the whole picture: the task book, every tab on every machine, quota per account, file locks; then it assigns, tracks and accepts work by itself.

```mermaid
flowchart LR
  SRC["GitHub issues · Task book<br/>Work discovery · Live Chat"] --> CMD
  subgraph MAIN["Main machine"]
    CMD["NextCore Command<br/>score · pick model<br/>pick machine, tab, account · file locks"]
  end
  CMD <-->|relay, no open ports| WA["Windows workstation<br/>Claude · Codex · AGY"]
  CMD <-->|relay, no open ports| WB["macOS workstation<br/>Claude · AGY"]
  CMD <--> API["API key<br/>Agent SDK · Batch"]
  WA & WB & API --> DONE["Reported → Verified → Accepted<br/>→ Awaiting release → Delivered"]
  DONE -. "outcome at 24 h and 7 days" .-> CMD
  CMD -. "situation" .-> K["NextCore Kernel"]
  K -. "decision + reason code" .-> CMD
```

| Mechanism | Specifically |
|---|---|
| **Scoring and queueing** | Each task is scored on 4 axes: revenue, user experience, less work for humans, faster agents (max 24). Tasks near their 48-hour deadline jump the queue. Customer repos are scored from the customer's own issue labels. |
| **Roles across tabs** | Handle 50 %, explore 30 %, support 20 %; when the book runs dry exploration grows to find work (up to 3 proposals per round), when it is full effort shifts to handling. |
| **Many engines, many machines** | You set the engine priority; an engine close to its quota drops back automatically. macOS-only work goes to Macs, machine-pinned work stays pinned. Workstations are kept awake while tabs are working. |
| **File locks, shared workbench** | Locks are checked before assigning so two agents do not edit the same place. Tabs on the same issue talk through one structured thread: question, answer with evidence, handoff, blocked, decision. |
| **6-step forward-only handoff** | Working → Reported → Verified → Accepted → Awaiting release → Delivered. Only «Verified» counts as done: commit on the main branch, CI, measurements. Work that needs a release containing its commit waits until that build exists. |
| **Dead and stuck tabs** | Real progress is measured per tab to catch dead tabs, tabs done but silent, and tabs waiting on a human; a failing machine is paused for a limited time and its work reassigned. |
| **Overseer, assistant, Live Chat** | An assistant on an API key answers in a fixed shape: conclusion, at least 3 scored options, evidence, risks. You talk to Command through the Live Chat bubble. |

**Command does not:** write code in place of worker tabs, enter OTPs, pay, change prices or make business decisions for you. With no events it sits idle and spends no tokens.

<div align="center">
<img src="assets/screens/nb-command-luong.webp" alt="NextCore Command: one task from request to delivery" width="760">
</div>

## 5. NextCore Kernel

The Kernel is the operating knowledge running inside NCB, the decision maker that Command, E2E and every agent consult. Agents receive **a decision, a reason code and actions**, never the rules.

- **About 30 situation kinds:** model choice, missing tool, handoff, blocked task, pinned machine offline, red CI, hung tab, app crash, large task needing slices, repeated task, tab ratios, scoring, edit scope…
- **Risk-based model choice:** 7 axes give 4 tiers: H0 Haiku, H1 Sonnet, H2 Opus, H3 Opus at maximum effort. Hard rules never downgrade work touching money or releases; small models never edit production code.
- **Signed policy refreshed every 5 minutes**, so orchestration improves without a new install; offline, decisions continue locally for up to 24 hours.
- **Learns from real outcomes:** every decision is tagged with its result at 24 hours and 7 days (accepted, reassigned, reopened, false done), even when a human acted differently. Only codes and numbers are sent, never source code or free text.

**NextCore E2E** tests your site on real signed-in profiles: many viewports, light and dark, touch, slow network; horizontal overflow, clipped text, small targets, contrast, console errors, Lighthouse, SEO. It never reports green when nothing was tested. Details (Vietnamese): [NextCore Kernel and E2E](docs/kernel-e2e.md).

## 6. Runs 24/7 unattended

| | |
|---|---|
| **Guardian** | A detached process reopens the app after an abnormal exit, backing off 3 · 10 · 30 seconds, capped so it never loops. |
| **Black box** | Writes the incident to disk the moment it happens, secrets filtered; the next launch sends a diagnostic bundle. |
| **Main-thread watch** | Measured every second; past the threshold the app captures a CPU profile right where it is stuck. |
| **Self-cleaning** | Temp files and agent leftovers are cleaned every 6 hours, never touching your conversations or data. |
| **Updates** | Release and Dev channels; differential background download; update manifests signed with ed25519. |

## 7. NEXTCORE DESIGN

A UI design library inside NCB. Many agents draw in parallel through the `ncd_*` MCP tools, you comment on the drawing, then code is written to match it. Every screen covers 5 states × 4 device sizes; import from Penpot, Figma, Sketch, PDF, HTML, SVG; end-to-end encrypted sync across machines; export PNG, SVG or a view link for people without the app.

<div align="center">
<img src="assets/screens/nb-ncd-nhap.webp" alt="NEXTCORE DESIGN: an imported page with 1440 and 390 boards" width="860">
</div>

## For developers

```bash
# Start a profile and get a wsEndpoint for Playwright
curl -X POST -H "Authorization: Bearer $NCB_TOKEN" \
  http://127.0.0.1:19880/api/v1/profiles/p_7f3a/start
```

- **Local API and CDP:** Playwright and Puppeteer connect straight to a profile. Listens on `127.0.0.1` only, one token per machine.
- **Built-in MCP:** more than 170 app tools plus about 80 `browser_*` tools named like the Playwright MCP. One-click connect for Claude Code, Cursor, VS Code, Antigravity; the MCP Library installs other MCP servers, even on machines without Node.
- **One MCP session, one profile**, so two agents never step on each other.

Details (Vietnamese): [Local API, CDP and MCP](docs/developer.md).

## Comparison

| | Playwright MCP | One Chrome, many profiles | Multi-agent frameworks (CrewAI, AutoGen, LangGraph) | NextCore Browser |
|---|---|---|---|---|
| Per-account sign-in, proxy and fingerprint | No | Shared proxy, shared hardware | No browser | **Yes** |
| Real agent CLIs (Claude Code, Codex, Gemini, AGY) across machines | No | No | Build it yourself, usually API calls in one process | **Built in, via relay** |
| Quota balancing across accounts, auto-switch at the limit | No | No | No | **Yes** |
| Risk-based model choice, file locks between agents | No | No | Write it yourself | **Built in** |
| Acceptance tied to git, CI, measurements | No | No | Write it yourself | **6 steps built in** |
| Self-healing: reopen app, black box, dead-tab watch | No | No | No | **Yes** |
| Testing on signed-in profiles | Set up test accounts | By hand | No | **NextCore E2E** |

Multi-agent frameworks shine when you want to program your own system. NCB is built to run as is: the hard parts (quota, many machines, locks, acceptance, self-healing) are done and run daily inside the NextCore team itself.

## Security and privacy

- **Your data stays on your machine.** Profiles, cookies and 2FA keys live locally; the multi-machine relay carries tasks, status and quota, never passwords, 2FA, OTPs or cookies.
- **Secrets sit in the OS vault** (DPAPI on Windows, Keychain on macOS). Backups and design sync are AES-256-GCM encrypted.
- **Agents work without holding secrets:** results returned to agents mask passwords, 2FA and cookies; agents type a password into a page by cell name. Reading a raw value takes a separate call, one cell at a time, logged.
- **Untrusted-instruction guard:** read-only sessions run on an allowlist; destructive actions accept orders only from trusted sources (the account owner, the owner's issues, the task book), text read from the web, logs or comments is refused; a snapshot is taken first so it can be undone.
- **Respects customer conventions:** on a customer repo NCB learns the existing conventions, proposes, waits for approval, then applies.
- **Local API and MCP listen on `127.0.0.1` only.** Report vulnerabilities per [SECURITY.md](SECURITY.md).

## Download

**Latest: 0.3.213** (08/12/2026), the same build on all three platforms. Get it from [Releases](https://github.com/kennetvn/nextcore-browser-releases/releases/latest) or [nextcoreops.com](https://nextcoreops.com/vi/nextcore-browser/).

| Platform | File | Size |
|---|---|---|
| **Windows** 10 and 11, 64-bit | `NextCoreBrowser-Setup-0.3.213.exe` (installer, auto-updates) | 150 MB |
| **Windows** Portable | `NextCoreBrowser-Portable-0.3.213.exe` (no install) | 150 MB |
| **macOS** Apple Silicon | `NextCoreBrowser-0.3.213-mac-arm64.dmg` | 167 MB |
| **macOS** Intel | `NextCoreBrowser-0.3.213-mac-x64.dmg` | 176 MB |
| **Linux** x86_64 | `NextCoreBrowser-0.3.213-linux-x86_64.AppImage` | 186 MB |
| **Linux** Ubuntu, Debian | `NextCoreBrowser-0.3.213-linux-amd64.deb` | 143 MB |

Windows farm machines can install with one PowerShell line:

```powershell
curl.exe -L -o "$env:TEMP\ncb-setup.exe" https://api.nextcoreops.com/downloads/nextcore-browser/moi-nhat/windows; & "$env:TEMP\ncb-setup.exe"
```

1. **Download the installer.** Windows may show «Windows protected your PC»: click *More info*, then *Run anyway*.
2. **Sign in to NextCore.** The app shows a code; click *Allow* on [nextcoreops.com](https://nextcoreops.com).
3. **First run:** the app checks what the machine lacks (Claude Code, GitHub, MCP) and guides you step by step; later machines pair with a QR code.

Integrity: download `SHA512SUMS` with the build and run `sha512sum -c SHA512SUMS`. The app updates itself in the background, downloading only the changes.

## FAQ

<details>
<summary><b>Does NextCore Browser ship an AI agent?</b></summary>

No. NCB uses the Claude Code, Codex, Gemini CLI and Antigravity you installed, on the plans you bought. NCB does the orchestration: display, assignment, acceptance, quota balancing.
</details>

<details>
<summary><b>Does profile data go to a server?</b></summary>

No. Profiles, cookies and 2FA keys stay on your machine. NextCore servers handle sign-in, licensing and Kernel decisions; the relay carries no passwords, 2FA, OTPs or cookies.
</details>

<details>
<summary><b>What happens offline?</b></summary>

Kernel decisions continue from a local copy for up to 24 hours. The app needs to reach `nextcoreops.com` at least once every 3 days to keep you signed in.
</details>

<details>
<summary><b>Can agents spend my money?</b></summary>

No. Running on an API key can only be enabled in the app's settings (agents via MCP cannot enable it), with a monthly cap you set. Command never pays, enters OTPs, changes prices or makes business decisions for you.
</details>

<details>
<summary><b>How is this different from CrewAI, AutoGen or LangGraph?</b></summary>

Those are libraries for developers to build agent systems. NCB is a ready-to-run operations app for a team of real CLI agents on real machines: multi-account quota, many machines, file locks, acceptance tied to git and CI, and self-healing are already built. See [Comparison](#comparison).
</details>

<details>
<summary><b>Can I use NextCore Kernel on its own for another project?</b></summary>

You may use Command and E2E for your own work on your own repos. The Kernel may only be applied, not extracted or distilled. See [LICENSE.md](LICENSE.md).
</details>

<details>
<summary><b>Pricing?</b></summary>

There is a trial before you choose a plan. Details at [nextcoreops.com](https://nextcoreops.com/vi/nextcore-browser/).
</details>

## Roadmap

- **NCB Mobile** for iPhone and Android: machines and quota, chat with Command, approve agents' permission prompts remotely ([details](docs/en/mobile.md)). Not publicly released yet.
- Multi-person teams: permissions by profile group, audit log of who opened which profile.

## Support

- **Bugs and feedback:** [open an issue](https://github.com/kennetvn/nextcore-browser-releases/issues/new/choose) with the app version and OS. Never paste passwords, tokens or 2FA keys.
- **Accounts and plans:** [nextcoreops.com](https://nextcoreops.com). **Security vulnerabilities:** [SECURITY.md](SECURITY.md), not public issues.
- **Full guide:** [docs.nextcoreops.com](https://docs.nextcoreops.com/nextcore-browser/).

## License

Commercial, **closed-source** software, used under NextCore's [Terms of Use](https://nextcoreops.com/vi/terms/). No reverse engineering, no extraction, no using the app's output to build a competing product. Details: [LICENSE.md](LICENSE.md).

---

<div align="center">
<sub>© 2026 NextCore · <a href="https://nextcoreops.com/vi/nextcore-browser/">nextcoreops.com/vi/nextcore-browser</a></sub>
</div>
