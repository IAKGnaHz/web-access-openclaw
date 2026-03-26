# Codex / OpenClaw 适配指南

## 目标

将 `web-access` 从 Claude Code 专用 skill，改造成可在 Codex、OpenClaw 中复用的联网规则与浏览器桥接组件。

## 哪些部分可以直接复用

- `scripts/cdp-proxy.mjs`
- `scripts/check-deps.sh`
- `scripts/match-site.sh`
- `references/cdp-api.md`
- `references/site-patterns/`

这些文件本质上与具体 Agent 品牌无关，只依赖：

- 本地 shell 命令执行能力
- 调用 `curl` / HTTP API 的能力
- 让 Agent 遵循一份规则文档的能力

## 哪些部分需要平台映射

### Claude Code

- 直接把 [SKILL.md](../SKILL.md) 作为 skill 使用
- `WebSearch` / `WebFetch` 可按原有心智映射

### Codex

- 将 [SKILL.md](../SKILL.md) 视为“联网工作规则”
- 把其中的“搜索工具 / 网页提取工具 / 子 Agent”映射为 Codex 当前可用的等价工具
- 推荐设置：

```bash
export WEB_ACCESS_HOME=~/.codex/skills/web-access
```

### OpenClaw

- 如果 OpenClaw 支持本地命令、HTTP 工具调用、多步 Agent 规则，则可直接复用 `scripts/`
- 需要把 [SKILL.md](../SKILL.md) 改写成 OpenClaw 的 rules / workflow 格式

## 推荐接入方式

1. 在 Agent 的系统规则中声明：联网任务优先遵循 `web-access` 规则。
2. 让 Agent 在需要浏览器登录态或动态页面时优先调用 `scripts/check-deps.sh`。
3. 让 Agent 通过 `http://localhost:3456` 调用 CDP Proxy，而不是直接自行拼装 CDP 消息。
4. 把站点经验沉淀到 `references/site-patterns/`，作为跨会话共享知识。

## 当前已完成的通用化改造

- 路径不再写死 `~/.claude`
- 支持通过 `WEB_ACCESS_HOME` 指定安装位置
- `cdp-proxy.mjs` 已实现空闲自动退出
- 已补 `references/site-patterns/` 目录

## 后续建议

- 为 Codex 单独产出一份 `CODEX.md` 或 `SKILL-CODEX.md`
- 为 OpenClaw 单独产出一份规则格式转换版
- 如果要真正多平台发布，建议把文档中的平台专有术语继续抽象成“能力名”而不是“产品名”
