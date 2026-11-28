# linxi-polish-chinese

用于审校、润色和基于已有材料起草中文论文、技术报告、工作汇报、交流总结和文学随笔的 Agent Skill。它会先确认读者、用途和改动范围，再处理文章主线、中文句法、段落节奏和批注，同时保留事实、术语及证据限定。

## 安装到 Codex

在需要使用该 Skill 的项目根目录执行以下命令。

```sh
git clone --depth 1 https://github.com/stellariums/linxi-polish-chinese.git .agents/skills/linxi-polish-chinese
```

也可以下载仓库 ZIP，将解压后的目录重命名为 `linxi-polish-chinese`，放入项目的 `.agents/skills/`。如需跨项目使用，可以放入用户主目录下的 `.agents/skills/`。安装后在 Codex 中输入 `$linxi-polish-chinese` 选中这个 Skill。参见 [Codex Skill 文档](https://learn.chatgpt.com/docs/build-skills)。

## 用法示例

- 学术润色 · `$linxi-polish-chinese 润色这段摘要，保留术语、数据和结论的证据强度。`
- 汇报重写 · `$linxi-polish-chinese 按批注修改这份交流总结，突出我亲自做过的事和已确认的收获。`
- 散文审校 · `$linxi-polish-chinese 先列出这篇随笔中指代不清和节奏重复的地方，给出候选改法，保留叙述者的口吻。`

## 文件

- [SKILL.md](SKILL.md) 任务模式、文体选择和执行流程
- [表达规则](references/rules.md) 中文句法、证据强度和分文体示例
- [汇报与多轮修订](references/reports-and-revisions.md) 个人收获、材料归属和批注处理
- [审校清单](references/review-checklist.md) 交付前的事实、逻辑和语言核对
- [Codex 界面配置](agents/openai.yaml) 显示名称和默认提示

## 许可证

[MIT](LICENSE)
