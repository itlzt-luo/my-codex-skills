# 我的 Codex Skills

本地 Git 仓库，按目录维护五个技能。每个目录包含技能说明 `SKILL.md` 和界面配置 `agents/openai.yaml`。

| 技能 | 用途 | 本机安装目录 |
| --- | --- | --- |
| [evidence-debugging](evidence-debugging/SKILL.md) | 复现故障、验证根因 | `~/.codex/skills/` |
| [evidence-verification](evidence-verification/SKILL.md) | 核实测试结果与交付范围 | `~/.codex/skills/` |
| [minimal-implementation](minimal-implementation/SKILL.md) | 复用现有能力，控制改动范围 | `~/.codex/skills/` |
| [review-feedback](review-feedback/SKILL.md) | 核实并处理代码审查意见 | `~/.codex/skills/` |
| [idea-code-intelligence](idea-code-intelligence/SKILL.md) | 通过 IntelliJ MCP 分析代码 | `~/.agents/skills/` |

## 本地维护

仓库与安装目录各自独立。修改仓库后，先对比安装目录，确认没有需要保留的本机改动，再手动同步。以下示例在仓库根目录执行。

```sh
git status --short
git diff -- evidence-debugging
diff -ru "$HOME/.codex/skills/evidence-debugging" ./evidence-debugging
```

确认差异后，在仓库中按技能提交。这里以排障技能为例。

```sh
git add -- evidence-debugging
git diff --cached --check
git diff --cached
git commit -m "更新排障技能"
```

前四个技能的来源说明见各自的 `SKILL.md`，请保留相应的 `LICENSE.txt`。IDEA 技能需要单独配置 `intellij_index` MCP 服务。
