<div align="center">

<img src="./docs/assets/banner-2026.jpg" width="1000" alt="dsh-rea：274 个逆向工具藏在一个开关后面" />

# dsh-rea

**274 个逆向工具，藏在一个开关后面。**

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的插件包，把 REA（Reverse
Engineer Anything）的 MCP 服务器挂载成 `rea` 工具命名空间。调查某个应用时打开，查完立刻关掉。

[![npm](https://img.shields.io/npm/v/@panda-boby%2Fdsh-rea?color=cb3837&label=npm&style=flat-square)](https://www.npmjs.com/package/@panda-boby/dsh-rea)
[![license: MIT](https://img.shields.io/badge/license-MIT-f4c430?style=flat-square)](./LICENSE)
[![node](https://img.shields.io/badge/node-%5E22.23.4%20%7C%7C%20%5E24.22.1%20%7C%7C%20%3E%3D26.12.1-339933?style=flat-square)](https://nodejs.org)
[![validate](https://github.com/PandaBoby/dsh-rea/actions/workflows/validate.yml/badge.svg?style=flat-square)](https://github.com/PandaBoby/dsh-rea/actions/workflows/validate.yml)
[![engine](https://img.shields.io/badge/engine-rea--agents%40latest-5c4ee5?style=flat-square)](https://www.npmjs.com/package/rea-agents)

<sub>**简体中文** · [English](./README.md)</sub>

<code>dsh plugin --profile desktop add @panda-boby/dsh-rea</code>

<br />

<img src="./docs/assets/how-it-connects-2026.jpg" width="1000" alt="插件页开关、rea-mcp 桥接行与 rea 工具命名空间之间的链路" />

<sub>插件页上挂着 dsh-rea 卡片，卡片组装出 rea-mcp 桥接行，桥接行才是把 rea 命名空间带进会话的那一环。</sub>

</div>

## 它做什么

打开开关，会话里就多出 `mcp__rea__*` 这类工具，可以检查原生二进制、固件、Electron 与 JavaScript
应用、网站以及托管运行时。你想弄清某个功能怎么实现的，让 agent 钻进已发布的产物里去看，解释它
的机制，并给出每条结论背后的证据。

关掉开关，命名空间随之消失，它每次请求占用的工具 schema 也一并消失。

## 它不是什么

- **不是引擎。** 不含分析代码、模型代码和任何工具实现。所有工具都在运行时来自
  [`rea-agents`](https://www.npmjs.com/package/rea-agents) 这个 npm 包。
- **不是分叉。** 连接本体就是一行 `@deepseek-ai/dsh-mcp-client`，指向
  `npx -y rea-agents@latest mcp`。这个包加的是包装：做成 bundle，插件页才能把它显示成一个能点
  的开关。

> [!IMPORTANT]
> 开关打开期间，274 个 REA 工具 schema 会跟着**每一次**请求发送——在 `rea-agents@7.0.0` 上约
> 94K tokens 上下文。这正是开关存在的理由：调查结束就关掉。

## 快速开始

### 1. 安装

从 npm registry 安装：

```sh
dsh plugin --profile desktop add @panda-boby/dsh-rea
```

或直接从 GitHub 安装：

```sh
dsh plugin --profile desktop add github:PandaBoby/dsh-rea
```

`--profile` 指定要改的 profile（`desktop`、`web` 等）。安装会同时选中该 bundle，`rea` 工具立刻
可用。正在改这个包本身？从本地目录安装：

```sh
dsh plugin --profile desktop add /absolute/path/to/dsh-rea
```

> [!NOTE]
> npm 上**不带 scope** 的 `dsh-rea` 属于另一位发布者（`dushudou/dsh-rea`）。本仓库只以
> `@panda-boby/dsh-rea` 发布。

### 2. 确认引擎能起来

```sh
npx -y rea-agents@latest --version   # 版本受支持时会打印 7.0.0 或更高
```

REA 服务不在安装时下载：桥接执行 `npx -y rea-agents@latest mcp`，所以开关打开后的首次工具同步
才会拉取最新版本并缓存。这条命令失败时，先看[运行要求](#运行要求)。

你也不需要自己追 REA 的发版：桥接请求的是 `@latest`，所以 REA 发版之后的下一次打开开关就会换上
新引擎。详见[跟随最新引擎](#跟随最新引擎)。

### 3. 让它干活

**插件页 → 已安装插件 → dsh-rea → 开**，然后照常提问：

```text
弄清 <某个应用> 里的搜索功能是怎么实现的，给出证据，再在我的项目里做一个类似的功能。
```

工具以 `mcp__rea__*` 注册。调查结束把开关关回去。

## 成本

`rea` 命名空间贵在它的 schema 会随每次请求发送：

| 状态 | 发送的工具数 | 工具定义占用 |
| --- | --- | --- |
| dsh-rea 关闭 | 仅内置工具 | 约 2K–8K tokens |
| dsh-rea 开启 | 内置 + 274 | **约 94K tokens** |

从引擎的 `tools/list` 响应实测，并按 harness 的计价方式（`ceil(字符数 / 4)`）折算：`rea-agents@7.0.0`
的 274 个工具序列化后约 37.8 万字符，约 94K tokens。该数字随 REA 版本变化——6.10.1 约 80K，
6.9.0 约 82K，6.5.0 的 207 个工具约 199K。

**不要按 `tools/list` 的原始字节数估**：harness 只转发 `name`、`description` 和 `parameters`，
如果某个版本还给每个工具附带 `outputSchema`，原始响应会虚高，但模型一侧并不为此付费。6.9.0 的
响应是 4.44 MB，其中 4.09 MB 是 `outputSchema`，实际传输的字符只有 31 万。6.10 起服务端默认就
不带 `outputSchema`：只有显式设置 `REA_MCP_OUTPUT_SCHEMA_PROFILE=compact` 才会出现，而桥接并不
设置它。本 README 早先版本按原始响应计价，把 6.9.0 写成了约 200K tokens——那个数字其实属于 6.5.0。

想自己核对：输入框上方的上下文仪表盘会把用量拆成系统提示词、工具定义、对话消息三行，比开关
前后的**工具定义**那一行即可；也可以读 `~/.dsh/sessions/` 下最新一条 `request/header`，数
`mcp__rea__*` 的条目。

## 跟随最新引擎

本包不固定任何版本。[`cordis.patch.yml`](./cordis.patch.yml) 启动的是 `npx -y rea-agents@latest
mcp`，所以引擎版本取的是**桥接启动那一刻** npm 上 `latest` 指向的版本——既不是安装本包的时刻，
也不是本包发布的时刻。

也就是说，更新在**下一次重新同步工具的开关动作**上生效：把 dsh-rea 关掉再打开，或在开关开着时
重启 harness。已经在跑的子进程会一直持有它启动时那个引擎，直到该行被撤下——所以对已打开的会话
来说，拨一次开关才是真正换版本的动作。开着 HMR 时（桌面版与 Web 默认）不需要重启。

npx 缓存按规格（spec）分别存放，`@latest` 每次都会重新向 registry 查询，所以换新版本不需要清
缓存。别信这份 README 里印的版本号，直接问 npm 当前的 `latest` 指向哪个版本：

```sh
npx -y rea-agents@latest --version
```

需要工具列表稳定不变时，在 `args` 里固定版本，见[配置](#配置)。

## 跨 REA 7.0 升级

`rea-agents` 7.0.0 是破坏性大版本，改的是引擎自己的磁盘格式。新开的会话不受影响，什么都不用做；
会坏的是 **6.x 写下的 REA 数据**：

- Evidence 记录现在要求 `evidence_format: 2`。6.x 存的 observations、bundles、snapshots 会被拒
  收，需要时请用 6.10 重建（重新导出不会更新它们的 identity）。
- `subject.digest`、`subject.format`、`subject.architecture` 合并成单一的 `subject.identity`
  （文件身份用 `sha256`）；snapshots 改用 `target: {kind, identity}`。
- 6.7 时代的 artifact summary 要先重建，`compare_artifacts` 才会接受。

因为本包跟的是 `@latest`，这次升级可能在你什么都没改的情况下发生——这正是那个开关的代价。如果你
会把分析数据留到下次会话，先在 `args` 里固定 `rea-agents@6.10.1`，迁移完再放开。如果每次分析都
是关掉开关就丢弃，那就没有需要迁移的东西。

## 为什么做成 bundle

把同样的几行写进 `~/.dsh/cordis.patch.yml` 也能用，但那一行对「插件」页是不可见的——该页列出
的是 **bundle**（带 `dsh.bundle.patch` 的包），而不是散落的配置行。把它包成 bundle，才变成一个
可以点开、查完再点回去的开关。

## 运行要求

- 带「插件」页的 DeepSeek Harness（桌面版与 Web profile 都有）。
- **Node `^22.23.4 || ^24.22.1 || >=26.12.1`。** `rea-agents` 6.8.0 起在更低的版本上直接拒绝
  启动：服务打印要求后退出，桥接拿到的是零个工具，而不是一个报错。
- 首次打开开关时需要网络，让 `npx` 拉取最新版本。之后复用 npm 缓存。

## 配置

默认值在 [`cordis.patch.yml`](./cordis.patch.yml)。需要固定 REA 版本、为慢速反编译调高调用超时，
或让启动失败显式报错时，在你的 profile patch 里覆盖 `rea-mcp` 行：

```yaml
- id: rea-mcp
  config:
    serverName: rea
    transport: stdio
    command: npx
    args: ["-y", "rea-agents@7.0.0", "mcp"]
    toolCallTimeoutMs: 600000
    failOnStartupError: false
```

patch 是**整体替换**该行的 `config`，不是合并，所以要保留的键必须全部重写。

| 键 | 默认值 | 含义 |
| --- | --- | --- |
| `serverName` | `rea` | 工具名前缀（`mcp__rea__<tool>`），最长 32 字符 |
| `command` / `args` | `npx` + `-y rea-agents@latest mcp` | 要启动的 stdio 服务器 |
| `toolCallTimeoutMs` | `60000` | 单次调用预算，长时间分析可调高 |
| `failOnStartupError` | `false` | 设为 `true` 时，启动失败会显式报错而不是静默无工具 |
| `reconnect` | 内置策略 | 子进程掉线时的重试与退避 |

## 排错

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 完全没有 `rea` 命名空间 | profile 没有选中该 bundle | 打开开关；若只是把它当依赖加进来，还要写进 `dsh.profile.bundles` |
| 命名空间在，但零个工具 | 引擎没能启动——多数是 Node 版本不够，或首次同步时 `npx` 连不上仓库 | 在同一环境里跑 `npx -y rea-agents@latest --version`；把 `failOnStartupError` 设为 `true` 让下次失败显式报错 |
| 工具在，但调用超时 | 默认每次调用 60 秒 | 调高 `toolCallTimeoutMs` |
| 需要固定引擎版本 | `@latest` 会随每次发版漂移 | 在 `args` 里固定 `rea-agents@x.y.z` |
| 工具数或开销与本 README 不符 | 你跑的是另一个引擎版本——`@latest` 会漂移 | 跑 `npx -y rea-agents@latest --version`，再拨一次开关让该行重新加载 |
| REA 拒绝你早先存下的数据，报 `evidence_format` | 引擎已升到 7.0，只认 `evidence_format: 2` | 用 6.10 重建这些记录，或固定 `rea-agents@6.10.1`；见[跨 REA 7.0 升级](#跨-rea-70-升级) |

如果 `dsh-rea` 是作为普通依赖加进 profile 的（而不是用 `dsh plugin add`），它永远不会被组装：
真正决定它是否生效的是该 profile 的 `dsh.profile.bundles` 列表。

## 常见问题

<details>
<summary><strong>需要单独安装 REA 吗？</strong></summary>

不需要。本包只声明连接；开关打开后的首次同步由 `npx` 拉取最新的 `rea-agents`。REA 自带的流程
指引是另一个 skill，本包刻意不复制。

</details>

<details>
<summary><strong>它会把我要分析的应用上传吗？</strong></summary>

本包不含任何代码，只声明一行 MCP 配置。分析由 REA 在本机完成；到达模型的只有工具结果，适用你
所用模型提供商的数据政策。

</details>

<details>
<summary><strong>关掉开关时，正在跑的调用会怎样？</strong></summary>

该行被撤下、子进程被回收、调用被取消，之后每次请求少约 94K tokens。开着 HMR 时（桌面版与
Web profile 的默认状态）无需重启；没有 HMR 则下次启动生效。

</details>

<details>
<summary><strong>工具数为什么从 207 变成了 274？</strong></summary>

schema 数量跟着引擎走，不跟这个包走。`rea-agents@7.0.0` 提供 274 个工具，6.10.1 是 263 个，
6.9.0 是 255 个，6.5.0 是 207 个；[`bundle patch`](./cordis.patch.yml) 跟的是 `@latest`，所以
REA 发版它就会变，工具定义的开销也跟着变。需要稳定就固定版本，或按[跟随最新引擎](#跟随最新引擎)
主动跟进。大版本还可能改动 REA 自己的数据格式，见[跨 REA 7.0 升级](#跨-rea-70-升级)。

</details>

<details>
<summary><strong>怎么卸载？</strong></summary>

插件页 → dsh-rea → **移除**。移除会注销该行并允许删除包；`npx` 缓存在 profile 之外，会一直保留
到 npm 或 `npx` 自行清理。

</details>

## 开发

```sh
npm ci
npm run validate
```

`npm run validate` 检查的全是不容易被注意到的腐坏：manifest 必填字段及其指向的路径、
`cordis.patch.yml` 是否是一行使用 `npx … mcp` 的 `rea-mcp` insert、`en`/`zh` 两张语言卡片是否
暴露同样的键、图标是不是真的 SVG，以及 [`CHANGELOG.md`](./CHANGELOG.md) 最新条目是否等于
`package.json` 的版本。CI 在 Node 22 与 24 上跑同一套检查。

这里没有可测的源码：引擎在 `rea-agents` 里，本仓库只声明怎么连到它。

## 延伸阅读

- [REA 仓库](https://github.com/morluto/rea)：工具能做什么、怎么驱动。
- [npm 上的 `rea-agents`](https://www.npmjs.com/package/rea-agents)：版本与发布记录。
- [`CHANGELOG.md`](./CHANGELOG.md)：这个 bundle 改了什么、什么时候改的。

## 参与贡献

欢迎提 issue 和 pull request：[PandaBoby/dsh-rea](https://github.com/PandaBoby/dsh-rea/issues)。
提交前先跑 `npm ci && npm run validate`，CI 用的也是这条命令（Node 22 与 24）。分析行为本身的问题
请报到 [REA 仓库](https://github.com/morluto/rea)。

## 许可

MIT，见 [LICENSE](./LICENSE)。REA 本身是独立项目，遵循它自己的许可；本包只声明如何连到它。
