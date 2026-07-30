# 会话书挡（所有业务 Skill 共用）

这是插件运行协议，不是独立业务 Skill。

## 进入业务 Skill

1. 读取工作区 `ACTIVE.md`（存在时）。
2. 读取当前客户 `open-questions.md` 与客户档案。
3. Active 指向任务包时，读取 `task.json`、`check.md` 和 `docs[]`。
4. 从 `pitfalls.md` 选取与当前主题相关的 P0/P1，最多 3 条。
5. 首次进入该任务时输出不超过 10 行的面包屑：

```text
Active: <客户> · <主题> · <阶段>
状态: <planning|in_progress|blocked|verify|done>
必读: <路径>
坑库: <相关条目或无>
边界: <一句>
今天从哪起: <一句>
```

同一连续会话内无需每轮重复展示，但必须持续服从 Active 边界。

## 退出业务 Skill

阶段产出经用户确认，或用户说“收工/finish/告一段落”时：

1. 回写 `open-questions.md` 的新问题、承诺和状态变化。
2. 正式文档有内容变化时升小版本并写明变化。
3. 对可复用教训提出一句 yes/no 晋升建议；用户同意后才写坑库/铁律/案例。
4. 更新 `ACTIVE.md`、任务包 `task.json`；可选追加个人 journal（决策/gotcha/下次开场）。

四项未执行完，不宣称任务已收工。
