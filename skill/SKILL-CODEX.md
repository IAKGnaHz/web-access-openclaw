---
name: web-access-codex
license: MIT
source: ./SKILL.md
description:
  Codex 专用联网规则。适用于搜索、网页读取、登录态站点操作、动态页面访问、浏览器交互、并行调研等任务。
metadata:
  author: 一泽Eze
  adapted_for: Codex
  version: "2.3.0"
---

# web-access Codex 规则

本文件是 `web-access` 面向 Codex 的专用规则版本。

目标：让 Codex 在联网任务中，以最小代价、最少假设、最高真实性完成目标；在静态工具不够时，切换到本仓库提供的 CDP 浏览器桥接能力，而不是在错误路径上反复重试。

## 何时使用

遇到以下任务时，优先遵循本文件：

- 需要联网搜索或核实事实
- 需要读取 URL 内容
- 需要访问动态渲染页面
- 需要登录态
- 需要点击、滚动、上传文件、截图
- 需要批量调研多个独立目标
- 需要直接从 DOM、图片、视频中提取信息

## 核心原则

### 1. 目标驱动，不是步骤驱动

先定义什么算完成，再决定手段。

不要因为“习惯先搜索”就固定从搜索开始。先问自己：

- 我要拿到什么？
- 哪种方式最可能一步接近目标？
- 当前证据说明这条路还值得继续吗？

### 2. 工具是分层的

默认按下面顺序考虑：

1. 搜索工具：发现来源
2. 网页提取工具：读取正文
3. `curl`：读取原始 HTML、meta、JSON-LD 等结构化信息
4. CDP 浏览器：处理登录态、动态站点、交互、反爬页面

如果前一层多次尝试没有质量提升，就升级，不要机械重试。

### 3. 一手来源优先

搜索工具和聚合平台只负责定位信息，不负责证明信息。

事实核实时，优先找：

- 官网
- 官方公告
- 原始页面
- 官方文档
- 源码

## Codex 工具映射

- 搜索工具：Codex 当前可用的联网搜索能力
- 网页提取工具：Codex 当前可用的网页读取能力
- `curl`：终端命令
- Jina：`r.jina.ai/...`
- 浏览器层：本仓库 `scripts/cdp-proxy.mjs`
- 并行调研：Codex 的 agent / delegation 能力

## 前置检查

先确保环境可用：

```bash
bash "${WEB_ACCESS_HOME:-$PWD}/scripts/check-deps.sh"
```

要求：

- Node.js 22+
- Chrome 已启用 remote debugging

## 浏览器层规则

### 什么时候直接进 CDP

以下情况不要在静态层浪费时间，直接用 CDP：

- 需要登录态
- 页面是强动态渲染
- 站点公开内容也被反爬限制
- 需要真实点击、滚动、上传
- 需要读取视频帧或页面渲染状态

### 操作准则

- 默认只操作自己创建的后台 tab
- 不主动操作用户已有 tab
- 完成后关闭自己创建的 tab
- 进入页面后先观察 DOM，再决定下一步

### 常用 API

```bash
curl -s "http://localhost:3456/new?url=https://example.com"
curl -s -X POST "http://localhost:3456/eval?target=ID" -d 'document.title'
curl -s -X POST "http://localhost:3456/click?target=ID" -d '.selector'
curl -s -X POST "http://localhost:3456/clickAt?target=ID" -d '.selector'
curl -s -X POST "http://localhost:3456/setFiles?target=ID" -d '{"selector":"input[type=file]","files":["/tmp/a.png"]}'
curl -s "http://localhost:3456/scroll?target=ID&direction=bottom"
curl -s "http://localhost:3456/screenshot?target=ID&file=/tmp/shot.png"
curl -s "http://localhost:3456/close?target=ID"
```

详细说明见 [references/cdp-api.md](./references/cdp-api.md)。

## 页面内判断方式

### 先看，再做

优先用 `/eval` 读页面结构：

- 有哪些链接
- 有哪些按钮
- 是否有懒加载内容
- 是否已有目标数据

不要在不了解 DOM 的情况下盲点按钮。

### 程序化与 GUI 的取舍

- 程序化：快，但更容易被反爬拦截
- GUI：慢，但更接近真实用户行为

如果程序化方法受阻，切换到 GUI，而不是继续猜参数。

## 媒体与视频

- 图片内容：优先从 DOM 取原始资源 URL，不先做整页截图
- 视频内容：通过 `/eval` 操作 `<video>`，再配合 `/screenshot` 做关键帧采样

## 并行调研

当任务由多个独立目标组成时，应优先分发给子 Agent，而不是主 Agent 串行处理。

适合并行：

- 多个官网
- 多个账号
- 多个文档来源
- 多个产品对比

不适合并行：

- 后一步依赖前一步结果
- 单页轻量查询

## 子 Agent Prompt 规则

对子 Agent 说清目标，不要写死步骤。

推荐写法：

```text
读取 /path/to/web-access/SKILL-CODEX.md。
目标是获取 xxx。
你可以自行选择搜索工具、网页提取工具、curl 或本地 CDP Proxy。
若需要登录态、动态页面或交互，优先进入浏览器层。
只操作自己创建的 tab，结束后关闭。
```

避免写法：

```text
去搜索 xxx
```

因为这会把子 Agent 锚定到某一种手段，而不是围绕目标自主判断。

## 站点经验

站点经验目录：

```text
references/site-patterns/
```

对复杂站点：

1. 先检查是否已有经验文件
2. 如果没有，按通用模式完成任务
3. 成功后把已验证的经验写回目录

只记录已验证事实，不记录猜测。

## 结束规则

- 达到用户目标后停止，不做无意义扩展
- 关闭自己创建的 tab
- 不清理用户原有页面
- 如果使用了需要后续复用的站点经验，应补充到 `references/site-patterns/`
