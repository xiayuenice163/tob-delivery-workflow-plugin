# 阶段按需注入

原则：只加载当前阶段和 Active 任务需要的上下文，不把整个工作区塞入会话。

## 全阶段必读

1. `ACTIVE.md`
2. 当前客户 `open-questions.md`
3. 当前客户档案
4. 相关 pitfalls P0/P1（最多 3 条）
5. Active 任务包 `task.json` 和 `docs[]`

## 阶段追加

| Skill | 只追加 |
|---|---|
| requirement-intake | 需求接入规范、客户输入原文、代码能力扫描 |
| solution-design | 已确认需求基线、方案规范、必要竞品证据 |
| commercial-support | 产品模块骨架、已确认方案、研发会签状态 |
| delivery-docs | 已确认方案、交付边界、环境与版本事实 |
| requirement-feedback | 交付结果、代码锚点、复用/产品化证据 |
| monthly-sync | 客户台账、在途文档版本、上次会议决议 |
| inner-field-tob-reuse | 当前内场功能、主要客户档案、复用评估纪律 |

其他客户全量文档、无关历史正文和插件安装说明不注入。
