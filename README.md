# Grill

交互式意图探索 skill：**先用白话判断你要什么 → 你随口纠偏 → 归纳约定 → 冻结**。  
仓库名 / 技能名都是 **grill**；也认 `skill grill`。

对象是**用户真实意图**，不是某个业务项目。

给 Cursor、Claude Code、Codex、Trae、OpenClaw/Workbuddy 等能加载 `SKILL.md` 的宿主用。

默认像聪明人聊天：判断 + 理由 + 一个自然跟进。越快收敛越好（借「你想我猜」的对半刀，无硬轮次上限）。结构化短文只在冻结（或你要留档）时出现，不每轮甩表格和选项菜单。

## 安装

```bash
git clone https://github.com/chmjk13/grill.git
```

把本目录拷到（或软链到）宿主 skills 下，文件夹名必须是 `grill`：

| 宿主 | 路径 |
|---|---|
| Cursor | `~/.cursor/skills/grill/` |
| Claude Code | `~/.claude/skills/grill/` |
| Codex | `~/.codex/skills/grill/` |
| Trae | 其 skills 扫描目录下的 `grill/` |
| OpenClaw / Workbuddy | `~/.agents/skills/grill/` 或项目 `.agents/skills/grill/` |

一键示例（Codex，软链）：

```bash
git clone https://github.com/chmjk13/grill.git ~/.agents/skills/grill
ln -sfn ../../.agents/skills/grill ~/.codex/skills/grill
```

Cursor 示例：

```bash
git clone https://github.com/chmjk13/grill.git ~/.cursor/skills/grill
```

装好后**新开** Agent / Codex 会话再说 `grill`（长会话可能还没刷到新 skill）。

## 用法

对 Agent 说：`grill` 或 `grill me`（整句触发词；不要写成 `grill cursor`）。

Agent 应先对你**当前这句话**用白话下判断，你随便纠正或点头即可；不必使用固定标签。不要自动去翻最近打开的仓库。只有你点名真实样本时才用数据对齐口径。够了再说停 / 冻结，拿一份好扫的意图短文。

协议见 [`SKILL.md`](SKILL.md)；正反示例见 [`references/protocol.md`](references/protocol.md)。

## 许可

MIT
