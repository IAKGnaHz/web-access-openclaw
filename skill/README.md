<img width="879" height="376" alt="image" src="https://github.com/user-attachments/assets/a87fd816-a0b5-4264-b01c-9466eae90723" />

给 Agent 装上完整联网能力的联网规则与浏览器桥接组件。

这个仓库最初面向 Claude Code 设计，但执行层已经尽量做成通用组件，可适配到 Codex、OpenClaw 等支持本地命令 / HTTP 工具调用的 Agent 环境。它补上的是：**联网策略 + CDP 浏览器操作 + 站点经验积累**。

> 推荐必读：[Web Access：一个 Skill，拉满 Agent 联网和浏览器能力](https://mp.weixin.qq.com/s/rps5YVB6TchT9npAaIWKCw) ，完整介绍了 Web-Access Skill 的开发细节与 Agent Skill 设计哲学，帮助你也能写出类似通用、高上限的 Skill

---

## v2.3 能力

| 能力 | 说明 |
|------|------|
| 联网工具自动选择 | 搜索工具 / 网页提取工具 / curl / Jina / CDP，按场景自主判断，可任意组合 |
| CDP Proxy 浏览器操作 | 直连用户日常 Chrome，天然携带登录态，支持动态页面、交互操作、视频截帧 |
| 三种点击方式 | `/click`（JS click）、`/clickAt`（CDP 真实鼠标事件）、`/setFiles`（文件上传） |
| 并行分治 | 多目标时分发子 Agent 并行执行，共享一个 Proxy，tab 级隔离 |
| 站点经验积累 | 按域名存储操作经验（URL 模式、平台特征、已知陷阱），跨 session 复用 |
| 媒体提取 | 从 DOM 直取图片/视频 URL，或对视频任意时间点截帧分析 |

**v2.3 更新：**
- **浏览哲学重构** — 更清晰的「像人一样思考」框架，强调目标驱动而非步骤驱动
- **Jina 积极推荐** — 明确鼓励在合适场景主动使用 Jina 节省 token
- **子 Agent prompt 指引优化** — 明确加载写法，增加避免动词暗示执行方式的说明

## 安装

### Claude Code

```text
帮我安装这个 skill：https://github.com/eze-is/web-access
```

### 手动安装（Claude / Codex / OpenClaw 通用）

```bash
git clone https://github.com/eze-is/web-access /path/to/web-access
```

建议额外设置环境变量，便于不同 Agent 共享同一份仓库：

```bash
export WEB_ACCESS_HOME=/path/to/web-access
```

如果你用 Codex，可将仓库放到 `~/.codex/skills/web-access`；如果你用 OpenClaw，则放到其 rules / skills 约定目录，并让 Agent 加载 [SKILL.md](./SKILL.md) 作为联网行为规则。

## 前置配置（CDP 模式）

CDP 模式需要 **Node.js 22+** 和 Chrome 开启远程调试：

1. Chrome 地址栏打开 `chrome://inspect/#remote-debugging`
2. 勾选 **Allow remote debugging for this browser instance**（可能需要重启浏览器）

运行环境检查：

```bash
bash "${WEB_ACCESS_HOME:-/path/to/web-access}/scripts/check-deps.sh"
```

## CDP Proxy API

Proxy 通过 WebSocket 直连 Chrome（兼容 `chrome://inspect` 方式，无需命令行参数启动），提供 HTTP API：

```bash
# 启动（20 分钟无请求自动退出）
node "${WEB_ACCESS_HOME:-/path/to/web-access}/scripts/cdp-proxy.mjs" &

# 页面操作
curl -s "http://localhost:3456/new?url=https://example.com"     # 新建 tab
curl -s -X POST "http://localhost:3456/eval?target=ID" -d 'document.title'  # 执行 JS
curl -s -X POST "http://localhost:3456/click?target=ID" -d 'button.submit'  # JS 点击
curl -s -X POST "http://localhost:3456/clickAt?target=ID" -d '.upload-btn'  # 真实鼠标点击
curl -s -X POST "http://localhost:3456/setFiles?target=ID" \
  -d '{"selector":"input[type=file]","files":["/path/to/file.png"]}'        # 文件上传
curl -s "http://localhost:3456/screenshot?target=ID&file=/tmp/shot.png"     # 截图
curl -s "http://localhost:3456/scroll?target=ID&direction=bottom"           # 滚动
curl -s "http://localhost:3456/close?target=ID"                             # 关闭 tab
```

## 使用

安装后让 Agent 按 [SKILL.md](./SKILL.md) 的规则执行联网任务即可：

- "帮我搜索 xxx 最新进展"
- "读一下这个页面：[URL]"
- "去小红书搜索 xxx 的账号"
- "帮我在创作者平台发一篇图文"
- "同时调研这 5 个产品的官网，给我对比摘要"

## 设计哲学

> Skill = 哲学 + 技术事实，不是操作手册。讲清 tradeoff 让 AI 自己选，不替它推理。

详见 [SKILL.md](./SKILL.md) 中的浏览哲学部分。

## 适配状态

| 环境 | 状态 | 说明 |
|------|------|------|
| Claude Code | 已原生适配 | 原始设计目标，直接按 skill 使用 |
| Codex | 已提供规则文件 | 读取 [CODEX.md](./CODEX.md) 与 [SKILL-CODEX.md](./SKILL-CODEX.md)，复用 `scripts/` |
| OpenClaw | 可适配 | 前提是支持本地命令、HTTP 工具调用和多步 Agent 规则 |

Codex 使用者可直接从 [CODEX.md](./CODEX.md) 开始；如果需要纯 Codex 规则文件，读取 [SKILL-CODEX.md](./SKILL-CODEX.md)。

## License

MIT · 作者：[一泽 Eze](https://github.com/eze-is)

<img width="1280" height="306" alt="image" src="https://github.com/user-attachments/assets/2afa25c2-3730-413e-b40f-94e52567249d" />
