# web-access for Codex

本文件定义 `web-access` 在 Codex 中的使用规则。

目标不是把 Codex 变成 Claude Code，而是让 Codex 在执行联网、网页读取、登录态浏览器操作、并行调研等任务时，复用本仓库已经整理好的策略和 CDP 浏览器桥接能力。

## 适用场景

以下任务默认应优先参考本文件与 [SKILL-CODEX.md](./SKILL-CODEX.md)：

- 联网搜索、资料核实、网页抓取
- 访问动态渲染页面
- 访问需要登录态的网站
- 操作网页界面，如点击、滚动、上传文件
- 多来源并行调研
- 需要直接读取图片、视频、DOM 内容的任务

## Codex 中的能力映射

将 [SKILL-CODEX.md](./SKILL-CODEX.md) 中的抽象能力映射为 Codex 当前可用能力：

- 搜索工具：Codex 可用的联网搜索能力
- 网页提取工具：Codex 可用的网页读取 / 抓取能力
- `curl`：终端命令
- Jina：通过 `r.jina.ai/...` 或等价方式读取页面
- 浏览器 CDP：调用本仓库 `scripts/cdp-proxy.mjs` 暴露的本地 HTTP API
- 子 Agent：Codex 的 delegate / spawn agent 能力

重点是按“能力”思考，不按“产品名”思考。

## 路径约定

推荐安装位置：

```bash
~/.codex/skills/web-access
```

推荐设置环境变量：

```bash
export WEB_ACCESS_HOME=~/.codex/skills/web-access
```

如果未设置 `WEB_ACCESS_HOME`，默认按当前仓库根目录推断。

## Codex 执行规则

### 1. 先判断是否真的需要联网

如果任务不依赖外部信息，不要为了“显得完整”强行联网。

### 2. 优先选择最便宜、最直接的路径

默认顺序：

1. 搜索工具，用于发现来源
2. 网页提取工具 / Jina，用于读正文
3. `curl`，用于拿原始 HTML 或结构化字段
4. CDP 浏览器，用于登录态、交互、动态页面、反爬站点

### 3. 进入浏览器层后，不预设固定步骤

先观察 DOM，再决定点击、滚动、提取还是跳转。

常用方式：

- `GET /new?url=...`
- `POST /eval?target=...`
- `POST /click?target=...`
- `POST /clickAt?target=...`
- `POST /setFiles?target=...`
- `GET /scroll?target=...`
- `GET /screenshot?target=...`
- `GET /close?target=...`

### 4. 保持最小侵入

- 默认只操作自己创建的后台 tab
- 不主动关闭用户已有 tab
- 任务结束关闭自己创建的 tab

### 5. 对事实核实优先找一手来源

搜索结果只能用于定位，不应用于直接证明事实。

## Codex 中的推荐工作流

### 前置检查

```bash
bash "${WEB_ACCESS_HOME:-$PWD}/scripts/check-deps.sh"
```

### 手动启动代理

```bash
node "${WEB_ACCESS_HOME:-$PWD}/scripts/cdp-proxy.mjs" &
```

### 访问本地 API

```bash
curl -s "http://localhost:3456/new?url=https://example.com"
curl -s -X POST "http://localhost:3456/eval?target=ID" -d 'document.title'
```

详细接口见 [references/cdp-api.md](./references/cdp-api.md)。

## 子 Agent 写法

如果 Codex 需要把多个独立调研目标分给子 Agent，prompt 应明确目标和约束，不应把具体手段写死。

推荐写法：

```text
读取 /path/to/web-access/CODEX.md 和 /path/to/web-access/SKILL-CODEX.md。
你的目标是获取 xxx，并自行选择搜索、网页提取、curl 或 CDP 浏览器方式。
如果需要浏览器登录态或动态页面，优先使用 web-access 的本地 CDP Proxy。
只操作你自己创建的 tab，结束后自行关闭。
```

避免写法：

```text
去搜索 xxx
```

因为这会把子 Agent 锚死在搜索动作上，而不是围绕目标做判断。

## 站点经验

站点经验存放在：

```text
references/site-patterns/
```

确定目标站点后，应优先检查是否已有经验文件；完成复杂站点操作后，也应补充新经验。

## OpenClaw 兼容关系

如果后续还要适配 OpenClaw，可继续复用：

- 本文件里的能力映射思路
- [SKILL-CODEX.md](./SKILL-CODEX.md) 里的 Codex 规则
- [SKILL.md](./SKILL.md) 里的通用策略原则
- `scripts/` 下的执行层

真正需要改写的主要是“规则文件格式”和“Agent 调度接口”。
