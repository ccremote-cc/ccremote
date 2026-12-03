# <img src="./assets/ccremote-icon.png" alt="CCRemote" width="36" align="absmiddle" /> CCRemote

**English** | [简体中文](./README.md) · [Official Website](https://ccremote.cc/en/) · [Self-Hosting](https://ccremote.cc/en/self-host/) · [Feature Manual](./MANUAL.md) · [AI Index (llms.txt)](https://ccremote.cc/llms.txt) · [Releases](https://github.com/ccremote-cc/ccremote/releases) · [Report an Issue](https://github.com/ccremote-cc/ccremote/issues/new/choose)

### **Configure Once on Your Machine. Run Remote Agents & Orchestrate Multi-Machine Workflows.**

**CCRemote** is a local-first multi-agent development workbench powered by your own official CLI accounts and subscriptions. Keep your source code on your own machine while invoking native **`Claude Code`**, **`Codex`**, and **`Antigravity (agy acp)`** processes across local workstations and 24/7 headless dev nodes — automatically dispatching, returning, and chaining multi-machine subtasks, with live mobile sync on iPhone and Android.

<p align="center">
  <img src="./assets/core-workflow-demo.webp" width="100%" alt="CCRemote 7-Act Workflow Walkthrough: Configure Once Work Everywhere, Select Remote Agent, Built-in MCP Local Read & Answer, Parallel Remote Child Agents (Hydrogen), Auto-Wake Parent for Codex Round 2, Mobile in Your Pocket" />
</p>
<p align="center">
  <a href="./assets/ccremote-workflow.mp4"><strong>🎬 Watch / Download Narrated 1080p Full-HD Promo Video with Voiceover & Subtitles (.mp4)</strong></a>
</p>

> **7-Act Walkthrough Above (click the `.mp4` link above for full 1080p female voiceover, ambient tech BGM & subtitles)**: ① **CCRemote · Cross-Device Agent Workbench** (configure your environment once and use it instantly on every computer and phone — 1 host lights up Desktop, Laptop & Mobile, pushing seamlessly into the workbench) → ② **Simply pick your configured remote agent** in *New Conversation*, type your prompt, and send → ③ Your prompt routes automatically to the remote agent, **reading local files via built-in MCP and returning a clear answer** → ④ Invoke **parallel remote child agents (`Antigravity · Hydrogen` on Linux Server)** to execute subtasks concurrently → ⑤ **Once both finish sequentially, the parent automatically wakes up** and schedules Round 2 (`Codex`) hands-free → ⑥ Step away from your desk and **keep chatting directly in the mobile app** — every step, right in your pocket.

> 📖 Full entry points, workflows, and limits are in the **[Feature Manual](./MANUAL.md)** ([简体中文](./MANUAL.zh-CN.md)); you can also paste the manual link into any AI assistant and ask "How do I … in CCRemote?".

---

## Two Core Capabilities

### 1. Remote Conversations: Invoke Any Remote Machine's Native Agent
- **Files Stay Here, Compute Runs Remotely**: Open **New Conversation** on any local project folder, open **`Machine running the agent`**, and pick another computer, Mac mini, or headless Linux server under your account — selecting its native `Claude Code` or `Antigravity` CLI, model, reasoning effort, and access tier directly.
- **Zero Inbound Ports · Strict Folder Authority**: No public IP, router port forwarding, or shared LAN required. Which folder is exposed and whether shell commands are permitted is decided strictly on the folder's own machine.
- **Continue from Mobile Anytime**: Once running, open CCRemote on iPhone or Android anywhere to follow progress, review diffs, or continue the exact same remote session.

### 2. Multi-Machine, Multi-Agent Auto-Orchestration
- **Mix Native Agents in One Project**: Combine official native **`Claude Code`**, **`Codex`**, and **`Antigravity (agy acp)`** side-by-side in the same repository.
- **Auto-Dispatch · Auto-Return · Hands-Free Chaining**: Using built-in MCP delegation, a parent session breaks down large goals and dispatches parallel subtasks across your local workstation and remote headless nodes. When subtasks finish, results **automatically wake the parent session**, which evaluates cross-module edge cases and **automatically dispatches the next round** until completion — zero manual copy-pasting.
- **Live Subtask Tree & Side-by-Side Inspection**: Track live child counts (`2/2`) right in the sidebar, expand inline summaries in the timeline, or click **`Open ↗`** to inspect or steer any child session side-by-side.

---

## Five Key Everyday Workflows

### 1. Mid-Session Model Switching · History Edit & Branching
Click the top-bar **Model / Access** cards anytime to switch models, reasoning effort, or 3-tier permissions for subsequent turns and send straight from the composer. Or click **Edit** (in-place overwrite) or **Branch** (spawn an independent `#2` branch while keeping `#1` intact — even while an Agent is actively running) on any earlier prompt, switching models right inside the branch editor to compare solutions side-by-side.

<p align="center">
  <img src="./assets/feature-1-model-branch.webp" width="92%" alt="Mid-session model switch and history edit/branch with model override" />
</p>

### 2. Unified Multi-Machine Workspace *(Live on Desktop & Mobile)*
Enabled by default on Desktop and available on iPhone / Android from any entry host: view and use projects, general chats, and recent conversations across all your Windows workstations, WSL distros, Mac minis, and Linux headless servers inside one unified sidebar and global search. An offline joined machine never blocks your active ones, and on mobile you can return to the Devices page to switch to another online entry computer at any time.

<p align="center">
  <img src="./assets/feature-2-multi-machine.webp" width="92%" alt="Unified Multi-Machine Workspace" />
</p>

### 3. Speak-as-You-Type Local Streaming Voice Input
Every `Claude Code`, `Codex`, and `Antigravity` composer includes built-in streaming voice input across desktop, web, Android, and iOS. Audio is transcribed **locally on your connected computer** (never uploaded to third-party speech clouds): gray tentative words appear at your cursor within **~0.5s** as you speak, settle into committed text after a **~0.6s** pause, and support one-tap direct send while speaking.

<p align="center">
  <img src="./assets/feature-3-voice-input.webp" width="92%" alt="Local live streaming voice input across all agents" />
</p>

### 4. Live Mid-Turn Steering & Multi-Message Queue
No need to wait idly or abort a running turn: follow-up messages enter the **Message Queue** above the composer (auto-dispatching in order when the current reply finishes, with one-click reorder, edit, or delete), or click **`Steer`** (`插话`) on any queued message to inject immediate course corrections into the active turn on the fly.

<p align="center">
  <img src="./assets/feature-4-steer-queue.webp" width="92%" alt="Live mid-turn steering and multi-message queue" />
</p>

### 5. Built-In Git Graph/Diff, Project File Reader & Live Web Preview
Go far beyond a cramped mobile SSH terminal: inspect **Git Graph** commit history and branch filters, review syntax-highlighted **Git Diffs** (with per-turn file change stats and one-click revert), browse project trees with Markdown/Mermaid rendering, preview local dev web servers, and trigger project **Quick Commands**.

<p align="center">
  <img src="./assets/feature-5-git-files.webp" width="92%" alt="Git Graph, syntax-highlighted Git Diff, file browser, and live web preview" />
</p>

---

## More Built-In Features & Roadmap

### More Built-In Capabilities
- **Context Meter, `/compact` & Session Handoff**: Live context usage and compaction counter in the composer footer, with one-click compaction and structured session handoff.
- **Multi-Account Switching, Quota View & Auto Load-Balancing**: Quickly switch multiple subscriptions per provider, check usage quotas, and auto-balance accounts across delegated subtasks.
- **Cross-Account Shared Folders**: Share specific project folders with collaborator accounts under granular read-only or command-enabled permissions with full audit logs.
- **Scheduled Automated Tasks**: Wake designated project Agents on a schedule for recurring checks, builds, or reports.
- **File Transfer Assistant & General Chat**: Fast bidirectional file/image/snippet transfer between desktop and phone, plus directory-free general conversations.
- **Full Bilingual UI (`English` / `简体中文`)**: Follows system locale or manual selection across Desktop, Web, Android, and iOS.
- **Your Own Accounts · 100% Local Ownership**: Runs official native CLIs directly with your own subscriptions — **zero third-party API reverse proxies, zero shared account pools**.

### In Progress · Roadmap
- `[Now Live]` **Desktop & Mobile Unified Multi-Machine Workspace**: Enabled by default on Desktop and available on Mobile to manage all your computers, WSL environments, and servers in one sidebar.
- `[Now Live]` **Public One-Line Headless Node Installer**: Live at `dl.ccremote.cc/node/install.sh` for Linux `x86_64` and macOS Apple Silicon with automatic SHA-256 verification and in-place upgrades.

---

## Architecture & Three Ways to Connect

<p align="center">
  <img src="./assets/architecture.svg" width="100%" alt="CCRemote System Architecture: Cross-Machine Remote Execution, Multi-Agent Delegation & Encrypted Connectivity Routes" />
</p>

1. **Free Encrypted LAN Direct Connect (`:18875`, Zero Server Cost)**: Open **Settings → Devices & Connectivity** on desktop and scan the one-time QR code with the CCRemote mobile app on the same Wi-Fi / LAN.
2. **Free Tailscale Direct Connect (Cross-Network, Zero Server Cost)**: Sign in to the same Tailscale tailnet on host and phone, run `tailscale serve --bg http://127.0.0.1:18874` (`18876` on headless nodes), and pair once via your `ts.net` URL.
3. **Free Managed Relay Preview & Enterprise Docker Self-Hosting**: Register free inside Desktop, Android App, or owner Web/iOS sessions to use the official managed relay with zero network config; or deploy the gateway and account service inside your corporate intranet (private Docker bundle—not published on public Docker Hub; email `support@ccremote.cc`). Copy-ready Caddy / Nginx reverse-proxy snippets and headless setup steps are in the **[Self-Hosting & Direct Connect Guide](https://ccremote.cc/en/self-host/)**.

---

## All-Platform Downloads

All official client packages and `.sha256` checksums are published on [GitHub Releases](https://github.com/ccremote-cc/ccremote/releases/latest) (direct downloads are also hosted on [ccremote.cc/en/#downloads](https://ccremote.cc/en/#downloads); AI assistants can fetch [llms.txt](https://ccremote.cc/llms.txt) and the [raw English Feature Manual](https://raw.githubusercontent.com/ccremote-cc/ccremote/main/MANUAL.md)). CCRemote does not provide model credits — bring your own Claude Code, Codex, or Antigravity account:

| Platform | GitHub Releases Download | Notes |
| --- | --- | --- |
| **Windows** (`x64`) | [Download `.exe` on Releases](https://github.com/ccremote-cc/ccremote/releases/latest) | Windows 10 / 11 (native & WSL); if Windows SmartScreen prompts on first run, click **More info → Run anyway**; supports in-app auto-updates |
| **macOS** (`Apple Silicon`) | [Download `.dmg` on Releases](https://github.com/ccremote-cc/ccremote/releases/latest) | M1+ (`macOS 12+`); locally signed (not yet notarized) — allow in **System Settings → Privacy & Security** or run `xattr -cr /Applications/CCRemote.app` in Terminal |
| **Linux** (`x64`) | [Download `.deb` / `AppImage` on Releases](https://github.com/ccremote-cc/ccremote/releases/latest) | `.deb` recommended on Ubuntu / Debian (`sudo apt install ./<file>.deb`, includes AppArmor profile); `AppImage` requires `chmod +x` (and `libfuse2` if FUSE is missing) |
| **Android** | [Download `.apk` on Releases](https://github.com/ccremote-cc/ccremote/releases/latest) | Android 8.0+; allow installing unknown apps on first install; supports in-app auto-updates |
| **iOS** | [Download Unsigned `.ipa` on Releases](https://github.com/ccremote-cc/ccremote/releases/latest) | Not on the App Store; self-sign via SideStore / AltStore / Sideloadly, or open your computer's address directly in iPhone Safari / PWA without installing |

**Linux / macOS Headless Dev Nodes (`ccremote-node`)**: Supports Linux `x86_64` (service user `ccremote`) and macOS Apple Silicon (hidden service user `_ccremote`), running unattended via `systemd` / `launchd` (default port `18876`). Set up from scratch in 5 steps with the one-line installer (auto-verifies `.sha256` and upgrades in place with auto-rollback when re-run):

```bash
# 1. Install or upgrade in place (preview with -s -- --dry-run; offline tarball via --archive)
curl -fsSL https://dl.ccremote.cc/node/install.sh | sudo sh

# 2. Check health (Linux user: ccremote; macOS user: _ccremote)
cd / && sudo -u ccremote ccremote-node status
cd / && sudo -u ccremote ccremote-node doctor

# 3. Connect: sign in for managed remote, or expose via Tailscale
cd / && sudo -u ccremote ccremote-node account login
# (For Tailscale direct: tailscale serve --bg http://127.0.0.1:18876)

# 4. Install Claude Code (Codex / Antigravity can also be installed & signed in via web UI)
cd / && sudo -u ccremote ccremote-node claude install

# 5. Pair a client or allow same-account computers to invoke this node's agents
cd / && sudo -u ccremote ccremote-node pair
cd / && sudo -u ccremote ccremote-node peer-agent on
```

> Inspect [install.sh](https://dl.ccremote.cc/node/install.sh) or see full CLI reference and first-time setup notes in **[Feature Manual Section 20](./MANUAL.md#20-headless-node-ccremote-node)**.

---

## Quick Deployment Matrix: What to Install on Each Device

CCRemote separates **Hosts** (hold your code and run official CLIs: Desktop app or headless `ccremote-node`) from **Control clients** (Desktop window, Android/iOS app, or Browser/PWA):

| Scenario | Primary Computer (Code) | Remote / Always-On Machine | Phone / Browser | Account Needed? |
| --- | --- | --- | --- | --- |
| **1 computer + phone** (LAN or Tailscale) | Install **Desktop** | Not needed | Install **Android / iOS** or Browser & scan QR | No (free direct connect) |
| **Remote from anywhere** (zero config) | Install **Desktop** & sign in | Not needed | App or Browser scan QR (auto LAN/remote switch) | Yes (free open signup) |
| **Cross-machine agents & Multi-Machine Workspace** | Install **Desktop** & sign in | Install **Desktop** or `ccremote-node` (same account or join link) | Optional; connects to all machines via any entry host | Yes |
| **24/7 headless server / Enterprise intranet** | Optional (any Desktop / Mobile / Web) | One-line `ccremote-node` installer (Enterprise Docker delivered by email) | `ccremote-node pair` QR or add to workspace | Optional by mode |

**5-Minute First-Time Setup (Desktop + Phone)**:
1. Install **CCRemote Desktop** on the computer holding your repos (architecture bounds: Windows / Linux `x64` only; macOS Apple Silicon M1+ only).
2. Click **Add Project** in the sidebar (or **Add WSL Project** on Windows with WSL).
3. Click **New Conversation** → click an AI tool card to install, then sign in with your own subscription under **Settings → AI Credentials & Usage → AI Accounts** (or in terminal):
   - **Claude Code**: One-click install into a CCRemote-managed folder (races npmmirror & npm registries; supports WSL and low-disk auto drive fallback).
   - **Codex**: One-click install/update in global npm directory (usable in terminal too; supports dual-registry racing, WSL, and download drive fallback).
   - **Antigravity (`agy`)**: One-click install from **Google's official source only** (no domestic mirror); updates itself in background; **not supported in WSL**.
4. Connect your phone: scan the sidebar QR code on LAN (port `18875`), register free under **Settings → CCRemote account** for zero-config remote, or follow the [Self-Hosting & Direct Guide](https://ccremote.cc/en/self-host/) for Tailscale / custom HTTPS.

---

## Usage, Privacy & Security Boundaries

- **Official Relay Boundary (Not End-to-End Encrypted)**: The official relay is available as a free zero-config preview and only forwards connections to your own registered computers (it cannot access other websites). Traffic uses HTTPS from client to gateway and an encrypted tunnel from gateway to your computer — it is **not end-to-end encrypted**. For highly sensitive projects, prefer LAN or Tailscale direct connect.
- **Free Relay Limits & Disclaimer**: The free official relay applies per-account daily/monthly traffic quotas and rate limits (text chat retains a baseline rate when over quota; use direct connect for large files) with no SLA guarantee. The operator reserves the right to adjust limits, pause open registration, or change access policies, and accepts no liability for interruptions, data loss, or indirect damages.
- **Password & Local Control Responsibility**: Registration does not collect email addresses or phone numbers — **forgotten passwords cannot be self-recovered**, so keep your password safe. Conversations, code, and AI credentials stay on your own devices; pairing a phone or granting Full Access allows remote command execution and file edits on your computer.
- **Own AI Tool Accounts**: CCRemote does not resell model credits or API proxies; it runs the official Claude Code, Codex, and Antigravity CLIs signed in with your own accounts under their respective terms.

---

## FAQ

<details>
<summary><strong>1. How is CCRemote different from SSH / Tailscale terminals or web IDEs?</strong></summary>

Plain SSH terminals work for shell commands, but managing long-running AI agent sessions across phones and multiple machines quickly becomes painful (lost terminal state, awkward diffs, no mid-turn steering or cross-machine delegation). CCRemote adds a structured conversation timeline, per-turn Git diff review & revert, live mid-turn steering & queues, on-device streaming voice input, and cross-machine multi-agent delegation on top of official native `Claude Code`, `Codex`, and `Antigravity` CLIs—and pairs cleanly with LAN or Tailscale direct connect.
</details>

<details>
<summary><strong>2. Does CCRemote sell model credits or proxy my API requests?</strong></summary>

**No.** CCRemote runs the official native CLIs directly on your own machines using your own Claude Code / Codex / Antigravity subscriptions—zero API reverse proxies and zero shared pools.
</details>

<details>
<summary><strong>3. Are my code, conversations, or API keys stored on CCRemote servers?</strong></summary>

**Never stored on our servers.** Source code, conversation history, and CLI credentials stay on your own devices. LAN and Tailscale direct connections are end-to-end encrypted directly between your devices. The free managed relay forwards traffic over HTTPS + an encrypted tunnel (not end-to-end encrypted, without storing conversation content); use LAN or Tailscale direct connect for highly sensitive projects.
</details>

<details>
<summary><strong>4. Windows SmartScreen or macOS Gatekeeper warns on first launch—why?</strong></summary>

- **Windows**: The installer does not yet carry an EV code-signing certificate; click **More info → Run anyway** on first run.
- **macOS**: Builds are locally signed (not yet notarized); open **System Settings → Privacy & Security → Open Anyway**, or run `xattr -cr /Applications/CCRemote.app` in Terminal.
</details>

<details>
<summary><strong>5. Should I use LAN/Tailscale direct connect or the official managed relay?</strong></summary>

- **Fastest zero-config setup**: Sign up in-app to try the free official managed relay right out of the box—no public IP or port forwarding needed.
- **End-to-end encrypted & zero server dependency**: Use LAN direct connect on local Wi-Fi or free personal Tailscale across networks—always free with no relay traffic limits.
</details>

---

## Feedback & Inquiries

> **Repository Note**: This public repository is the official release channel ([Releases](https://github.com/ccremote-cc/ccremote/releases)) and issue tracker ([GitHub Issues](https://github.com/ccremote-cc/ccremote/issues/new/choose)) for CCRemote — including bug reports, feature requests, and deployment feedback. For enterprise private deployment, direct support, or security vulnerability reports (see [SECURITY.md](./SECURITY.md)), email **support@ccremote.cc**.
>
> **Open-Source Roadmap**: Current releases remain actively maintained for daily use. In upcoming stages, we plan to gradually open-source selected core components to improve auditability and self-hosting flexibility — exact scope and updates will be shared here as they land. Feel free to **Star** the repo to follow along.
>
> *Tip*: Use **Settings → Diagnostics & Feedback → Copy Feedback & Diagnostics** in CCRemote to paste sanitized diagnostics into your issue (never includes usernames, pairing codes, credentials, public URLs, or conversation contents).

### WeChat Group (Chinese)

<p align="center">
  <img src="./assets/wechat-group.jpg" width="240" alt="CCRemote WeChat group QR code" />
</p>

> Chinese-speaking users can scan the QR code to join the CCRemote WeChat group. The code is refreshed every 7 days; if it has expired, please check back later or leave a note in [Issues](https://github.com/ccremote-cc/ccremote/issues/new/choose). Never share passwords, tokens, or pairing QR codes in the group.

Copyright © 2026 CCRemote. All rights reserved. See [TRADEMARKS.md](./TRADEMARKS.md) — "CCRemote" name, logo, app icon, and brand visual assets are not licensed for third-party reuse, redistribution, or trademark registration.
