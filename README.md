# Grill

交互式意图探索 skill： **先判断你要什么 → 你纠偏 → 归纳规则 → 冻结**。  
仓库名 / 技能名都是 **grill**；也认 `skill grill`。

对象是**用户真实意图**，不是某个业务项目。报销组队纠偏只是催生它的练习，不是产品范围。

给 Cursor、Claude Code、Codex、Trae、OpenClaw/Workbuddy 等能加载 `SKILL.md` 的宿主用。

## 安装

```bash
git clone git@github.com:chmjk13/grill.git
```

把本目录拷到宿主 skills 下，文件夹名 `grill`：

| 宿主 | 路径 |
|---|---|
| Cursor | `~/.cursor/skills/grill/` |
| Claude Code | `~/.claude/skills/grill/` |
| Codex | `~/.codex/skills/grill/` |
| Trae | 其 skills 扫描目录下的 `grill/` |
| OpenClaw / Workbuddy | `~/.agents/skills/grill/` 或项目 `.agents/skills/grill/` |

## 用法

对 Agent 说：`grill` 或 `grill me`（整句触发词；不要写成 `grill cursor`）。

Cursor 只在**新开的 Agent 对话**里刷新用户 skills。装好后须新开聊天；当前长会话里打触发词，目录里可能还没有 grill。

Agent 应先对你**当前这句话**下判断，再根据 `同意` / 纠正句收规则。不要自动去翻最近打开的仓库。只有你点名真实样本时才用数据对齐口径。

协议见 [`SKILL.md`](SKILL.md)。

## 许可

MIT
