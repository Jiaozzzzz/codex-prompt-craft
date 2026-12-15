# Codex Prompt Craft

一个用来**给 Codex 写任务指令**的中文 Skill。把一句模糊的需求整理成可直接粘贴的提示词：做什么、哪些地方不能动、怎么验收，以及何时该停下来交付。

## 选一个模板开始

| 你要做的事 | 模板 | 写清楚什么 |
| --- | --- | --- |
| 单步修复或小改动 | [D · 轻量任务](references/templates.md#模板-d轻量单步直出指令light--medium-模式短平快) | 改动范围和一个足够的验收动作 |
| 推进一般任务 | [A2 · 持续推进](references/templates.md#模板-a2一般任务持续推进指令persistent--一般任务版) | 交付物、目标时间、到点未完成怎么办 |
| 发起多阶段 `/goal` | [A · 复杂攻坚](references/templates.md#模板-a长程-goal--复杂攻坚指令persistent--复杂任务全模块版) | 真实验收指标、红线、兜底方案和停止条件 |
| 纠偏或解除卡点 | [B · 中途纠偏](references/templates.md#模板-b中途纠偏--卡点松绑指令) | 保留原路线，只解除具体的限制 |
| 冻结版本、限期交付 | [C · 限期收口](references/templates.md#模板-c限期收口--临门交付指令) | 停止新迭代，只做剩余交付动作 |

## 在 Codex 中使用

1. 从仓库下载源码或克隆仓库。
2. 在目标项目下创建 `.agents/skills/codex-prompt-craft/`，把 [`SKILL.md`](SKILL.md) 和整个 [`references/`](references/) 目录复制进去，保持相对路径不变。若想在自己的多个项目中使用，可放到 `~/.agents/skills/codex-prompt-craft/`。参见 [Codex Skills 文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)。
3. 在 Codex CLI 或 IDE 扩展中输入 `$` 选择 `codex-prompt-craft`，再描述你要起草的指令。例如：

   > 用 codex-prompt-craft 帮我写一段纠偏指令。保留现有导出流程，只修列名映射；用一份真实输入确认导出结果，不重跑未受影响的批次。

不安装也能用：打开[模板库](references/templates.md)，复制合适的模板，替换方括号里的内容，删掉不适用的条款。持续模式任务尤其要核对 `Target Time`，明确那个时间是**汇报点**还是**硬截止**。

## 文件与使用边界

- [`SKILL.md`](SKILL.md)：场景选型、提示词结构和交付前自检。
- [`references/templates.md`](references/templates.md)：五套模板、持续模式开篇和常见写法对照。

这是纯 Markdown 的提示词编写 Skill，没有可执行脚本。模板中的授权、豁免和模式名称需要按实际环境调整；提示词本身不会切换运行模式、授予权限或绕过宿主与组织策略。不要照搬模板中的授权范围。
