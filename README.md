<div align="center">

<img title="" src="./assets/mascot.png" alt="agy-whip-codex mascot" width="168" />

# agy-whip-codex（Codex 监工）

**让发散的 Gemini 帮你给严谨的 Codex 写任务书、抽鞭子验收。**  
一个写给 **Antigravity（反重力） + OpenAI Codex** 双修玩家的轻量级原生插件小玩具。

</div>

> [!NOTE]
> **100% AI 生成声明**：本仓库所有代码、UI 样式、测试脚本与文档均 **100% 由 AI 生成（不含任何手工编写代码）**——从第一行代理代码到多轮交叉 Code Review、自查修 Bug、再到功能迭代，全部由 Antigravity（Gemini）指挥 Codex（GPT）在真实对话中协作完成。本项目定位为**个人开源玩具**，按 MIT 协议原样提供，欢迎自取魔改。

---

## 为什么要做这个小玩具？

平时同时用 Gemini 和 GPT/Codex 写代码时，有一个非常明显的体感反差：

- **GPT / Codex**：工程落地非常严谨、审代码挑刺极狠，但有时**防御心过重、偏保守**，面对模糊需求容易收着干；
- **Gemini（Antigravity 主控）**：视野开阔、**思维更发散**，擅长快速梳理全局上下文、把模糊想法拆解成结构清晰的开发任务书。

于是干脆做了这个反重力原生插件，让两者优势互补：

1. Gemini 理解需求、探索方案，把工作目标、改动边界、交付物和验收标准写成任务书，再通过 MCP 派给本地官方 Codex。Codex 实现、自测并回传证据，由 Gemini 独立验收和向用户总结。有问题就沿同一线程自动返工，最多两轮。
2. **按需触发**：插件通过 `codex-overseer` Skill 识别任务意图。一般问答、仅出方案和小改动由主 Agent 直接处理。插件管理页提供总开关。
3. **主从过程全透明**：侧边栏不仅能看 Codex 的实时日志、最终回复和 `git diff`，还能切到 **「派活指令」Tab** 查看任务指令。每个任务保留最近 20 条指令，每条最多保存 32,000 个字符。

---

## 界面预览

<div align="center">
  <img src="./assets/sidebar-preview.png" alt="Codex 监工侧边栏界面预览" width="760" />
</div>

---

## 顺手附带的免费赠品（彩蛋功能）

本来只想做个“Gemini 帮 Codex 写提示词”的顺手小工具，结果写着写着顺手把这些协作能力也塞进去了，当作买一送多的赠品：

- **极简浅色侧边监控台（MCP App）**：温润浅色 + 去线留白设计，支持在侧边栏实时切换账号下动态拉取的 Codex 模型、思考强度（`low` / `medium` / `high` / `xhigh` / `max` / `ultra`）、响应速度档位（`标准` / `Fast` / `Ultra Fast`）与最高权限沙箱锁（`只读审查` / `工作区可写` / `完全权限`），支持运行中一键急停。
- **事件触发式完成唤醒**：内置 `scripts/wait-job.mjs`，通过 `fs.watch` 监听本地完成信号，并每 5 秒补查一次信号文件。长任务可在 MCP 调用返回后继续后台运行。
- **上下文隔离 + 按需查轨迹**：Codex 内部几十次工具调用默认不会倒灌进主对话上下文；需要排查黑箱过程时，主 Agent 可按需调用 `codex_trace` 分页抽查命令、退出码与补丁记录。
- **并行多开 + Git Worktree 隔离**：支持同时派发多个不同角色的 Codex 并行干活，写代码任务可开启 `worktree: true` 自动分配独立 detached git worktree 避免互相踩踏，验收合并后再清理。
- **按会话划分的「协作黑板」Tab**：每个 Antigravity 对话拥有单独的黑板文件，子代理的 `board-mcp.mjs` 工具按启动时传入的 `session_id` 和角色名读写。黑板支持置顶契约、多 Agent 异步留言以及在侧边栏直接留言。
- **单向监工「龙语」小开关（L0–L3 彩蛋）**：侧边栏最底部藏了一个不显眼的 `L0 / L1 / L2 / L3` 胶囊开关（默认 `L0` 关闭，零额外 Token），也支持直接在聊天里口头让主 Agent 切档（如「把龙语调到 L2 / 关回 L0」）并同步落盘与点亮侧边栏。开启后仅作用于 **主控 Agent 发给 Codex 的派活指令、抽鞭子返工与协作黑板留言**——想围观“用比 GPT 还纯血的防御性法务龙语给 Codex 派活”时点开侧边栏即可，主聊天窗始终保持正常人话，且绝不污染代码、注释与硬技术规格。语料灵感改编自开源项目 [gpt-dragon-speak](https://github.com/2909603024qwj-spec/gpt-dragon-speak)（MIT License）。

---

## 前置要求

1. **Google Antigravity**（支持本地自定义插件与 MCP Apps 侧边栏）；
2. **Node.js ≥ 20**（需在 `PATH` 中可用）；
3. **新版 OpenAI Codex CLI 或 Codex Desktop**（需支持官方原生 `codex app-server --stdio` 协议，例如 Codex CLI ≥ `0.171` 或已安装的 Windows Codex Desktop，并已完成本机账号登录）。
   - 可通过环境变量 `CODEX_BINARY_PATH` 指定 Codex 可执行文件。Windows 下插件会尝试探测 Codex Desktop 内置的 `codex.exe`，再回退到 Codex CLI。macOS 和 Linux 默认从 `PATH` 查找 `codex`。
4. **Git**（克隆仓库、获取 Git Diff 和使用 worktree 时需要）。

---

## 快速安装

### 方式一：直接下载 Release 开箱即用包（推荐，免 `npm` 构建）

前往 [GitHub Releases](https://github.com/kingrichsound/agy-whip-codex/releases/latest) 下载对应压缩包（已预编译 `dist/monitor.html` 并附带纯 JS 运行时依赖，Windows / macOS / Linux 全平台通用），直接解压到 `~/.gemini/config/plugins/` 下即可（解压后应为 `~/.gemini/config/plugins/agy-whip-codex/plugin.json`）：

- **Windows**：下载 `agy-whip-codex-v*.zip`，解压到 `%USERPROFILE%\.gemini\config\plugins\`；
- **macOS / Linux**：下载 `agy-whip-codex-v*.tar.gz`，执行：
  ```bash
  mkdir -p "$HOME/.gemini/config/plugins"
  tar -xzf agy-whip-codex-v*.tar.gz -C "$HOME/.gemini/config/plugins"
  ```

### 方式二：Git 源码克隆（3 步手动构建）

把仓库克隆到 `~/.gemini/config/plugins/` 下，文件夹名随你取，比如 `agy-whip-codex`、`codex-overseer` 或 `codex-whip`。下面用 `agy-whip-codex` 举例，想改名就换掉第一行路径末尾的文件夹名。Antigravity 会按安装目录名自动分配 MCP 命名空间，主 Agent 按 `open_codex_monitor`、`codex_dispatch`、`codex_whip` 等工具名就能找到它们。

#### Windows (PowerShell)

```powershell
$pluginDir = Join-Path $HOME '.gemini\config\plugins\agy-whip-codex'
git clone https://github.com/kingrichsound/agy-whip-codex.git "$pluginDir"
Set-Location -LiteralPath $pluginDir
npm.cmd ci --no-audit --no-fund
npm.cmd run build:ui
```

#### macOS / Linux

```bash
plugin_dir="$HOME/.gemini/config/plugins/agy-whip-codex"
git clone https://github.com/kingrichsound/agy-whip-codex.git "$plugin_dir"
cd "$plugin_dir"
npm ci --no-audit --no-fund
npm run build:ui
```

### 方式三：直接让 Gemini（Antigravity）帮你装（最省心）

懒得手动下载解压或敲命令？直接在 Antigravity 对话框里贴上仓库地址让它代劳即可：

> 「帮我安装一下这个 Antigravity 插件：https://github.com/kingrichsound/agy-whip-codex （优先下载最新 Release 开箱即用包解压到 `~/.gemini/config/plugins/agy-whip-codex`，如果拉不到 Release 就 git clone 后 `npm ci && npm run build:ui`）」

安装完成后无需重启，Antigravity 会自动发现该插件：

- 在 **Customizations / 插件管理页** 找到 **Codex 监工** 即可一键开启或关闭；
- 在右侧辅助栏点击 **`+` → Codex 监工**（或左侧导航栏的 **Codex 监工**）即可打开侧边监控与设置面板。

---

## 怎么用？

启用插件后，可以自然语言提出独立代码复核，或交给主 Agent 一项能拆出明确实现范围和验收标准的开发任务。即使请求里省略 Codex，Antigravity 也可以根据意图加载 Skill 并调用 MCP。仍可直接点名 Codex 或输入 `/codex-overseer`。

用 Hydrogen 查文件、调用链和日志。复杂方案与跨模块分析用 Neon High 或 Carbon High，Neon XHigh 留给证据冲突或返工代价高的决策。Codex 收到明确的交付和验收条件后负责实现，主 Agent 只回收结论、定位和验证证据。

主 Agent 发给原生子代理和 Codex 的任务书、追问、返工指令和黑板留言都用英文，子代理也用英文回报。主 Agent 用你的语言向你汇报。界面文案和文档等交付物按任务要求使用对应语言。

- **按意图自动委派**：
  > 「你先确定接口和验收标准，再交给另一个 agent 实现，最后你看 diff 和跑测试」
- **让 Gemini 拆需求并派给 Codex 写代码**：
  > 「让 codex 实现 xxx 功能，完成后你帮我审查 git diff 并跑测试验收」
- **双模型交叉只读 Review**：
  > 「让 codex 只读 review 一下刚才改的这几个文件，找找潜在 bug 和边界问题」
- **临时切换档位**：
  > 「这次用 `xhigh` 强度 + Ultra Fast 档位让 codex 排查一下这个并发问题」
- **并行多开 + 黑板协同（赠品玩法）**：
  > 「并行派两个 codex 分别负责后端接口和前端页面，先在黑板置顶接口契约，开 worktree 各自开发」
- **口头热切监工龙语档位（L0–L3 彩蛋）**：
  > 「把龙语调到 L2，让 codex 只读 review 一下刚才的改动」 / 「把龙语关回 L0」

在侧边栏面板中，你还可以：

- 调整默认子代理模型、思考强度、响应速度（`标准` / `Fast` / `Ultra Fast`）与沙箱上限（保存后下一单立即生效，连上引擎后自动拉取你当前 Codex 账号真实可用的模型目录）；
- 点开任意任务切换查看 **实时事件 / 派活指令 / Codex 回复 / Git Diff**；
- 在任务底部直接输入批注，点 **「发回对话抽鞭子」** 让主 Agent 接着原线程要求 Codex 返工；
- 在侧边栏最底部一键切换 **「龙语 L0 / L1 / L2 / L3」** 迷你胶囊（默认 `L0` 关闭），随时围观或关闭单向龙语整活。

---

## 项目结构

```text
./
├── plugin.json                   # Antigravity 插件清单与快捷提示词
├── mcp_config.json               # 注册本地 MCP Proxy Server
├── package.json                  # Node.js 依赖与构建命令
├── package-lock.json             # 锁定 npm 依赖版本
├── assets/
│   ├── logo.svg                  # 插件图标
│   ├── mascot.png                # README 吉祥物
│   └── sidebar-preview.png       # 侧边栏界面预览图
├── src/
│   ├── server.mjs                # MCP Proxy（对接官方 codex app-server、异步信号、worktree、会话隔离）
│   ├── board-store.mjs           # 多进程并发安全的会话级黑板存储
│   ├── dragon-speak.mjs          # 单向监工龙语（L0–L3）按档裁剪与会话级增量去重
│   └── ui/
│       ├── index.html            # 浅色去线留白侧边栏模板
│       └── app.ts                # MCP App 前端交互与实时监控逻辑
├── scripts/
│   ├── build-ui.mjs              # esbuild 单文件打包 + ESM 语法校验
│   ├── board-mcp.mjs             # 注入给每个 Codex 线程的会话锁定版黑板 MCP
│   └── wait-job.mjs              # 基于 fs.watch 的单/多任务事件触发等待器
└── skills/
    └── codex-overseer/
        ├── SKILL.md              # 按需加载的监工抽鞭子 SOP
        └── references/
            └── dragon-speak-corpus.md  # 按需读取的龙语语感校准语料（MIT 署名）
```

---

## 隐私与已知边界

- **本地数据存储**：任务历史（含指令和回复）、默认设置、信号文件、黑板记录与临时 worktree 保存在 Antigravity 分配的 `${PLUGIN_DATA}` 本地目录。模型请求和账号鉴权由本机的 Codex 处理，插件通过 stdio 把任务指令交给 Codex，并复用其登录状态。
- **已知小边界**：Antigravity 在用户手动点击 `+` 重开侧边栏或切换对话重载面板时不会自动透传当前会话 ID。为严格防止不同对话的任务与黑板混用，插件不会盲猜最近会话，而是提供一个轻量的**会话选择器**供手动点选；在对话内首次派活时则会自动绑定当前会话。

---

## 致谢与 License

- 本插件内置的单向监工「龙语」档位规则与语感校准语料（`skills/codex-overseer/references/dragon-speak-corpus.md`）引用并改编自开源 Skill 项目 **[gpt-dragon-speak](https://github.com/2909603024qwj-spec/gpt-dragon-speak)**（Copyright (c) 2026 silisle，MIT License）。
- 本项目采用 [MIT License](./LICENSE) 开源。
