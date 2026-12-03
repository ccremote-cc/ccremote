# <img src="./assets/ccremote-icon.png" alt="CCRemote" width="36" align="absmiddle" /> CCRemote

**简体中文** | [English](./README.en.md) · [官方网站](https://ccremote.cc) · [自建与直连](https://ccremote.cc/self-host/) · [功能手册](./MANUAL.zh-CN.md) · [AI 文档索引 (llms.txt)](https://ccremote.cc/llms.txt) · [版本发布](https://github.com/ccremote-cc/ccremote/releases) · [问题反馈](https://github.com/ccremote-cc/ccremote/issues/new/choose)

### **一处配置，处处可用 —— 跨机调用远端 Agent，多机多 Agent 自动协同。**

**CCRemote** 是一款本地优先、直接调用你自有官方账号与原生 CLI 的多 Agent 研发工作台：项目源码始终留在你的电脑上，直接调用本机或远端常驻开发机上的官方原生 **`Claude Code`**、**`Codex`**、**`Antigravity (agy acp)`**，让一段主对话自动跨机器、跨模型拆解调度大任务，并在桌面与手机（iPhone / Android）之间实时同步接力。

<p align="center">
  <img src="./assets/core-workflow-demo.zh-CN.webp" width="100%" alt="CCRemote 七幕全流程演示：一处配好处处可用、新建对话放大选远程工作机、内置 MCP 自动读写本机并给出问题答案、并行调用远程子智能体 (Hydrogen)、相继完成后自动唤醒父智能体调度 Codex、手机实时掌控揣入兜中" />
</p>
<p align="center">
  <a href="./assets/ccremote-workflow.zh-CN.mp4"><strong>🎬 播放 / 下载带中文配音与字幕的 1080p 高清完整版视频（MP4）</strong></a>
</p>

> **上方七幕完整流程演示（点击上方链接可播放清冷知性女声配音 + 科技氛围配乐与同步字幕的 1080p 原片）**：① **CCRemote · 跨端智能体工作台**（一处配好环境，每台电脑和手机随时直接可用，中枢依次点亮三端并一镜推近切入软件）→ ② **新建对话，直接选择已配好的远程智能体**跨设备操作本机 → ③ 消息自动发往远程智能体，**通过内置 MCP 工具自动读写本机并给出问题答案** → ④ 遇到复杂任务，指定 **Linux 服务器上的 `Antigravity (Hydrogen)` 远程子智能体**分工并行处理 → ⑤ **两项并行相继完成后，父智能体自动接手调度第二轮 `Codex` 回归测试**，全程无需盯守 → ⑥ 离开电脑，**也能在手机 App 查看完整问答并直接对话操作**——一切过程，尽在掌控。

---

## 两大核心能力

### 1. 远程对话：跨机直接调用远端机器上的 Agent
- **代码留本机，算力与环境跨机即调**：在当前电脑的项目上点击「新建对话」，直接在 **`执行的 agent 所在机器`** 下拉选择同账号的另一台电脑、Mac mini 或 Linux 常驻服务器，选用那台机器上的原生 `Claude Code` 或 `Antigravity`、模型、推理强度与访问权限即可开跑。
- **免开入站端口 · 权限完全受控**：文件夹所在电脑无需公网 IP 或开放任何入站端口，两台机器也不必处于同一局域网；能读写哪个文件夹、能否执行命令，完全由文件夹所在电脑决定。
- **离开桌面手机无缝随行**：对话建立后，出门在外打开 iPhone / Android 客户端即可实时查看并继续同一条远程对话。

### 2. 多机多 Agent 自动调度编排
- **三大原生 Agent 同台混编**：在同一项目内自由组合官方原生 **`Claude Code`**、**`Codex`** 与 **`Antigravity (agy acp)`**，让最擅长的模型干最合适的活。
- **自动拆解派发 · 自动回传接力**：通过内置 MCP 委派通道，主对话可将大任务拆分为多个子任务，跨本机与多台远端无界面节点并行推进；子任务完成后**自动将结果回传唤醒主对话**，主 Agent 自动判断后续依赖并**继续分配下一轮任务**，全程无需人工盯守复制粘贴。
- **侧栏父子树与并排透视**：侧栏实时汇总父对话的子任务进度（如 `2/2`），对话流内展示紧凑委派行，点击 **`打开 ↗`** 即可在旁侧并排展开子对话查看完整执行细节或随时人工介入。

---

## 五大高频重要功能

### 1. 对话中随时切换模型 · 历史编辑与分支对比
先在顶栏点击「**模型 / 访问权限**」双卡片，中途自由切换后续轮次的模型、推理强度与三档权限并在输入框直接发送；也可以回到任意一轮历史提问点击 **「编辑」**（原地重跑接管）或 **「分支」**（保留原对话另开 `#2` 分支，即使 Agent 正在运行也能随时拉分支），并在分支编辑框内直接换用新模型重跑对比不同技术方案。

<p align="center">
  <img src="./assets/feature-1-model-branch.zh-CN.webp" width="92%" alt="对话中切换模型与历史编辑分支切换模型演示" />
</p>

### 2. 多机合并工作区 *（桌面端默认开启 · 手机端同步支持）*
电脑版默认常开「**多机工作区**」，iPhone / Android 手机端从设备页选择任一入口电脑进入后同样可用：同一个侧栏与「近期对话 / 全局搜索」直接汇总你名下所有 Windows 主力机、WSL 环境、Mac mini 与 Linux 常驻服务器上的项目和对话。单台已加入电脑离线绝不阻塞其他电脑正常新建与发送，手机端可随时返回设备页切换其他在线入口电脑。

<p align="center">
  <img src="./assets/feature-2-multi-machine.zh-CN.webp" width="92%" alt="多机合并工作区演示" />
</p>

### 3. 边说边出字 · 本地实时语音输入
所有 `Claude Code`、`Codex`、`Antigravity` 对话输入框均内置麦克风按钮（桌面端、Web 与 Android / iOS 手机端一致可用）。音频只在当前连接的电脑上**本地离线识别，不上传任何第三方语音云**；开口约 **0.5 秒**即在光标处实时浮现灰色临时文字、停顿约 **0.6 秒**自动定稿写入，支持说着话直接点发送自动收尾发出。

<p align="center">
  <img src="./assets/feature-3-voice-input.zh-CN.webp" width="92%" alt="本地边说边出字实时语音输入演示" />
</p>

### 4. 运行中实时「插话引导」与多消息「排队」
Agent 正在执行长任务时无需苦等或强制中断重来：继续发送的多条后续指令会自动进入输入框上方的**等待队列**（当前回合完成后按序自动连发，随时可上下调序、重新编辑或撤回删除）；若发现执行方向需要微调，一键点击队列消息上的 **「插话」** 即可实时注入当前回合纠偏方向。

<p align="center">
  <img src="./assets/feature-4-steer-queue.zh-CN.webp" width="92%" alt="运行中实时插话引导与多消息排队演示" />
</p>

### 5. Git 代码审查、项目文件预览与更多内置工具
告别在手机 SSH 窄屏里盲看终端：工作区直接内置 **Git Graph** 分支提交历史图、语法高亮 **Git Diff** 行级代码审查（支持单轮文件变更统计与一键撤销）、**项目文件目录树与代码/架构图阅读器**、**本机开发服务实时网页预览**以及项目级**快捷指令**。

<p align="center">
  <img src="./assets/feature-5-git-files.zh-CN.webp" width="92%" alt="Git Graph Diff 代码审查与项目文件网页预览演示" />
</p>

---

## 更多内置功能与演进路线

### 更多实用能力一览
- **上下文监控与一键压缩交接**：输入框底栏实时展示上下文占用比例与压缩次数，支持一键 `/compact` 压缩及跨对话上下文交接。
- **多账号切换、额度查看与自动均衡分配**：支持同 Provider 多订阅账号快速切换、底栏直看账号用量，并在委派子任务时按负载自动分配可用账号。
- **跨账号共享文件夹**：支持将指定项目文件夹按细粒度权限（仅读写文件 / 允许执行命令）安全共享给协作者账号，每次操作清晰留痕。
- **定时自动任务**：按设定时间周期自动唤醒指定项目下的 Agent 执行日常巡检、构建验证或报告汇总。
- **文件传输助手与通用对话**：跨电脑与手机双向快传文件、截图与文本片段，或随时发起不绑定目录的纯对话。
- **完整中英双语界面**：桌面端、网页端与 Android / iOS 客户端支持简体中文与 English 自动跟随系统或手动切换。
- **自有账号 · 100% 本地留存**：全程直跑本机官方原生 CLI 与你自己的账号订阅，**零第三方 API 反代、零共享号池**，源码与凭据绝不离开你的设备边界。

> 📖 全部功能的入口、用法与限制见 **[功能手册](./MANUAL.zh-CN.md)**；也可以把手册链接发给任意 AI 助手，直接问「CCRemote 怎么……」。

### 开发中 · Roadmap
- `[已正式上线]` **桌面端与手机端多机合并工作区**：电脑版默认常开，手机端同步支持，在一个侧栏统一管理所有电脑、WSL 与服务器的项目和通用对话。
- `[已正式上线]` **无界面开发机公网一行安装脚本**：已通过 `dl.ccremote.cc/node/install.sh` 正式发布，支持 Linux `x86_64` 与 macOS Apple Silicon 一行命令安装、SHA-256 自动校验与原地升级。

---

## 系统架构与连接方式

<p align="center">
  <img src="./assets/architecture.zh-CN.svg" width="100%" alt="CCRemote 系统架构：跨机远程执行、多机多 Agent 调度与加密连接路线" />
</p>

1. **局域网加密直连（同 Wi-Fi / 办公内网 · 零服务器费用）**：电脑端打开「**设置 → 设备与连接**」展示一次性配对二维码（默认端口 `18875`），手机 App 扫码完成双向加密认证，同网打开即连。
2. **Tailscale 免费直连（外出跨网络 · 零服务器费用）**：两端登录同一免费 Tailscale 账号，主机开启 `tailscale serve --bg http://127.0.0.1:18874`（无界面节点默认 `18876`），手机填入 `ts.net` 地址配对即可跨网端到端直连。
3. **官方中继免费体验与企业 Docker 私有化部署**：个人用户可在电脑版、Android App 或已连上主机的网页/iOS 内直接免费注册体验官方中继，免配置、免公网 IP 直接可用；企业团队可在自有内网私有化部署连接网关与账号服务（非公开镜像，需发邮件至 `support@ccremote.cc` 评估并获取交付包）。自有 HTTPS 反代最小 Caddy / Nginx 配置与完整部署说明见 **[自建与直连指南](https://ccremote.cc/self-host/)**。

---

## 全平台下载

各平台安装包与 `.sha256` 校验文件均发布于 [GitHub Releases](https://github.com/ccremote-cc/ccremote/releases/latest)（国内用户直连下载可访问官网 [ccremote.cc/#downloads](https://ccremote.cc/#downloads)，AI 助手可直接读取 [llms.txt](https://ccremote.cc/llms.txt) 与 [功能手册原文](https://raw.githubusercontent.com/ccremote-cc/ccremote/main/MANUAL.zh-CN.md)）。软件不包含模型额度，使用你自己的 Claude Code / Codex / Antigravity 账号：

| 平台 | GitHub Releases 下载 | 说明 |
| --- | --- | --- |
| **Windows 电脑版**（`x64`） | [前往 Releases 下载 `.exe`](https://github.com/ccremote-cc/ccremote/releases/latest) | 支持 Windows 10 / 11（含 WSL）；首次运行如遇 SmartScreen 提示，点「更多信息 → 仍要运行」即可，装好后支持应用内自动更新 |
| **macOS 电脑版**（`Apple Silicon`） | [前往 Releases 下载 `.dmg`](https://github.com/ccremote-cc/ccremote/releases/latest) | 支持 M1 及以上（`macOS 12+`）；暂为本地签名未公证包，首次打开如遇拦截，请在「系统设置 → 隐私与安全性」点「仍要打开」，或在「终端」执行 `xattr -cr /Applications/CCRemote.app` |
| **Linux 电脑版**（`x64`） | [前往 Releases 下载 `.deb` / `AppImage`](https://github.com/ccremote-cc/ccremote/releases/latest) | Ubuntu / Debian 优先推荐 `.deb`（`sudo apt install ./包名.deb`，含 AppArmor 沙箱配置）；`AppImage` 需先 `chmod +x`（缺 FUSE 时安装 `libfuse2`） |
| **Android 手机端** | [前往 Releases 下载 `.apk`](https://github.com/ccremote-cc/ccremote/releases/latest) | 支持 Android 8.0+；首次安装需允许「未知来源应用」，装好后支持应用内自动更新 |
| **iOS 手机端** | [前往 Releases 下载未签名 `.ipa`](https://github.com/ccremote-cc/ccremote/releases/latest) | 未上架 App Store，需 SideStore / AltStore / Sideloadly 自签名安装；也可直接用 iPhone Safari（或添加到主屏幕 PWA）免安装打开电脑地址使用 |

**Linux / macOS 无界面开发机（`ccremote-node`）**：支持 Linux `x86_64`（服务用户 `ccremote`）与 macOS Apple Silicon（隐藏服务用户 `_ccremote`），以 `systemd` / `launchd` 系统服务常驻运行（默认端口 `18876`）。按以下 5 步一行脚本从零完成部署（自动校验 `.sha256`，重复执行可原地升级，失败自动回滚）：

```bash
# 1. 一行安装或原地升级（可先加 -s -- --dry-run 演练，离线包用 --archive）
curl -fsSL https://dl.ccremote.cc/node/install.sh | sudo sh

# 2. 检查状态（Linux 服务用户为 ccremote，macOS 为 _ccremote）
cd / && sudo -u ccremote ccremote-node status
cd / && sudo -u ccremote ccremote-node doctor

# 3. 接入网络：登录官方账号开通远程，或开启 Tailscale 直连
cd / && sudo -u ccremote ccremote-node account login
# （Tailscale 直连：tailscale serve --bg http://127.0.0.1:18876）

# 4. 安装 Claude Code（Codex / Antigravity 也可配对后在节点网页界面一键安装并登录）
cd / && sudo -u ccremote ccremote-node claude install

# 5. 生成配对二维码，或允许同账号主机远程调用本节点 Agent
cd / && sudo -u ccremote ccremote-node pair
cd / && sudo -u ccremote ccremote-node peer-agent on
```

> 可查阅 [install.sh 脚本源码](https://dl.ccremote.cc/node/install.sh)；完整 CLI 命令与首次配置细节见 **[功能手册第 20 节](./MANUAL.zh-CN.md#20-无界面节点-ccremote-node)**。

---

## 快速部署：按场景看每台设备装什么

CCRemote 区分两类角色：**主机**（保存代码并运行官方 CLI：电脑版或无界面节点 `ccremote-node`）与**控制端**（电脑版自身窗口、Android / iOS App 或浏览器）。不同使用方式的安装清单如下：

| 使用场景 | 主力电脑（放代码） | 远端电脑 / 服务器 | 手机 / 浏览器 | 需要账号吗 |
| --- | --- | --- | --- | --- |
| **单台电脑 + 手机**（同 Wi-Fi 或 Tailscale） | 装对应系统 **电脑版** | 不需要 | 装 **Android / iOS** 或浏览器扫码 | 不需要（免费直连） |
| **出门随时连回电脑**（免配网络） | 装 **电脑版** 并登录 CCRemote 账号 | 不需要 | 装手机 App 或浏览器扫码（局域网与远程自动切换） | 需要（免费开放注册） |
| **跨机远程对话 & 多机工作区** | 装 **电脑版** 并登录账号 | 装 **电脑版** 或 `ccremote-node`（同账号或加入链接） | 可选；连任一入口电脑即可管理全部机器 | 需要 |
| **24/7 无界面服务器 / 企业内网** | 可选（桌面 / 手机 / 浏览器皆可操控） | 装 `ccremote-node`（一行脚本安装；企业后端邮件获取 Docker 包） | `ccremote-node pair` 扫码或加入多机侧栏 | 按连接方式可选 |

**5 分钟从零跑通（主力电脑 + 手机）**：
1. 在存放代码的电脑上安装 **CCRemote 电脑版**（注意架构：Windows / Linux 仅支持 `x64`，macOS 仅支持 Apple Silicon M 系列）。
2. 侧栏点击「**添加项目**」（Windows 装了 WSL 时也可点「**添加 WSL 项目**」）。
3. 点击「**新建对话**」→ 点击对应 AI 工具卡片一键安装，再到「**设置 → AI 凭据与用量 → AI 账号**」或在终端登录你自己的官方订阅：
   - **Claude Code**：内置国内（npmmirror）/ 海外双通道自动竞速，装在 CCRemote 托管目录，支持 WSL 与 C 盘不足自动换盘。
   - **Codex**：内置双通道自动竞速，装在全局 npm 目录（终端同样可用），支持 WSL 与下载自动换盘。
   - **Antigravity (`agy`)**：未安装时可点卡片一键安装，**仅走 Google 官方源（无国内镜像）**，由 `agy` 自行后台更新，**不支持 WSL**。
4. 手机扫码连接：同网直接点侧栏二维码图标（端口 `18875`）；跨网可在「设置 → CCRemote 账号」免费注册，或按 [自建与直连指南](https://ccremote.cc/self-host/) 配置 Tailscale / 自有 HTTPS 反代。

---

## 使用说明、隐私与安全边界

- **官方中继边界（非端到端加密）**：官方中继目前提供免费体验、免配置直接可用，仅把连接转发到你自己登记的电脑，不能访问其他网站；浏览器/手机到网关走 HTTPS，网关解密后再经加密隧道转发到你的电脑，**不是端到端加密**。对高敏感项目建议优先使用局域网或 Tailscale 直连。
- **免费中继限流与免责**：官方免费中继按账号共享日/月流量配额并有限速（超额后文字对话仍保留基础速率，传大文件建议走直连），不提供 SLA 承诺；运营方保留按负载调整限流、暂停开放注册或调整准入方式的权利，不对网络中断、数据丢失或间接损失承担赔偿责任。
- **密码保管与本机操作权限**：注册不收集邮箱或手机号，**忘记密码无法自助找回**，请妥善保存密码；对话记录、代码与 AI 工具凭据均留存在你自己的设备上，授权手机配对或「完全访问」权限意味着远端可触发本机命令与文件改动，请妥善保管已授权设备。
- **自备官方 AI 工具账号**：CCRemote 不提供模型额度或代充服务，直接运行你本机已登录的官方 Claude Code、Codex 与 Antigravity 进程，请自行遵守对应上游服务条款。

---

## 常见问题（FAQ）

<details>
<summary><strong>1. CCRemote 和直接用 SSH / Tailscale 终端或网页 IDE 有什么区别？</strong></summary>

SSH 终端适合敲命令，但在手机或跨多台电脑并行管理多个 AI Agent 长对话时，很容易遇到断线丢失状态、看代码 Diff 吃力、无法中途插话或跨机自动委派等问题。CCRemote 围绕官方原生 `Claude Code`、`Codex` 与 `Antigravity` 做了结构化时间线、Git Diff 审查与一键回退、运行中插话引导/排队、本地实时语音输入以及跨机多 Agent 自动委派；同时支持与局域网或 Tailscale 直连搭配使用。
</details>

<details>
<summary><strong>2. CCRemote 卖模型额度或收 API 差价吗？</strong></summary>

**不卖额度、不做反代、不收差价。** CCRemote 直接调用你本机已安装的官方原生 CLI，使用你自己的 Claude Code / Codex / Antigravity 账号订阅。
</details>

<details>
<summary><strong>3. 我的代码、对话记录和 API 密钥会上传到 CCRemote 服务器吗？</strong></summary>

**不会保存在服务器。** 项目代码、对话记录和 AI 工具凭据全部留在你自己的设备上。使用局域网或 Tailscale 直连时，通信全程在你的设备间端到端加密直达；使用官方免费中继体验时，流量经官方网关转发（HTTPS + 加密隧道，非端到端加密，不落盘保存对话内容）。高敏感项目建议优先使用局域网或 Tailscale 直连。
</details>

<details>
<summary><strong>4. Windows 提示 SmartScreen 或 macOS 提示“无法验证开发者 / 已损坏”怎么处理？</strong></summary>

- **Windows**：当前尚未购买商业 EV 代码签名证书，首次运行若弹出 SmartScreen，点击「更多信息 → 仍要运行」即可。
- **macOS**：当前为本地签名未公证包，拖入「应用程序」后可在「系统设置 → 隐私与安全性」点「仍要打开」，或在「终端」执行 `xattr -cr /Applications/CCRemote.app` 后打开。
</details>

<details>
<summary><strong>5. 局域网/Tailscale 直连和官方中继该怎么选？</strong></summary>

- **想上手即用、零配置**：直接在客户端注册并免费体验官方中继，免公网 IP 直接可用。
- **零服务器依赖、端到端加密、大文件传输**：推荐使用局域网直连（同 Wi-Fi 扫码即连）或免费个人 Tailscale 直连，永久免费且不经过任何第三方中转。
</details>

---

## 问题反馈与交流

> **仓库说明**：本仓库为 **CCRemote 官方公开门面仓**，集中发布版本更新说明（[Releases](https://github.com/ccremote-cc/ccremote/releases)）并跟进 Bug 反馈、功能建议与节点部署交流（[GitHub Issues](https://github.com/ccremote-cc/ccremote/issues/new/choose)）。企业内网私有化部署、商务合作与安全漏洞报告（详见 [SECURITY.md](./SECURITY.md)）请直接发邮件至 **support@ccremote.cc**。
>
> **开源与演进说明**：当前版本持续稳定维护，可放心用于日常工作。下一阶段我们计划逐步开源部分核心组件，进一步提升安全可审计性与自托管能力；具体开源范围与进展会随版本同步公布，欢迎 **Star** 关注。
>
> **诊断小贴士**：排查异常时可在客户端打开「**设置 → 诊断与反馈**」点击「**复制反馈与诊断信息**」粘贴到 Issue（不含账号名、配对码、凭据、公网远程地址与任何对话内容）。

### 微信交流群

扫码加入 CCRemote 微信交流群，交流使用经验、反馈问题、了解新版本动态。

<p align="center">
  <img src="./assets/wechat-group.jpg" width="240" alt="CCRemote 微信交流群二维码" />
</p>

> 群二维码每 7 天更新一次；如果扫码提示已过期，请稍后再来查看，或在 [Issues](https://github.com/ccremote-cc/ccremote/issues/new/choose) 中留言提醒。请勿在群内发送密码、令牌、配对二维码等敏感信息；需要长期跟踪的问题请提交 Issue。

Copyright © 2026 CCRemote. All rights reserved. 「CCRemote」名称、Logo、软件图标及品牌视觉素材保留全部权利，详见 [品牌与商标声明](./TRADEMARKS.md)。
