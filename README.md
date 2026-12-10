# Grill

交互式意图探索 skill：用真实案例 **先给结论 → 人纠偏 → 归纳规则 → 冻结文档**。  
仓库名 / 技能名都是 **grill**；触发词也认 `skill grill`。

不是机器学习。是可审查的规则归纳，给 Cursor、Claude Code、Codex、Trae、OpenClaw/Workbuddy 等能加载 `SKILL.md` 的宿主用。

## 安装

```bash
git clone git@github.com:chmjk12-sketch/grill.git
```

把 `SKILL.md` 拷到宿主的 skills 目录，文件夹名 `grill`：

| 宿主 | 路径 |
|---|---|
| Cursor | `~/.cursor/skills/grill/` |
| Claude Code | `~/.claude/skills/grill/` |
| Codex | `~/.codex/skills/grill/` |
| Trae | 其 skills 扫描目录下的 `grill/` |
| OpenClaw / Workbuddy | `~/.agents/skills/grill/` 或项目 `.agents/skills/grill/` |

项目内也可以放 `.cursor/skills/grill/` 或 `.agents/skills/grill/`。

## 用法

对 Agent 说：`grill`、`用真实数据纠偏`、`先给结论我纠正`。

Agent 应从仓库/库/导出表取真实样本，每案先下判断，再根据 `同意` / 纠正句 / `跳过同类` 收规则。未冻结前不改生产主链。

协议正文见 [`SKILL.md`](SKILL.md)。

## 许可

MIT
