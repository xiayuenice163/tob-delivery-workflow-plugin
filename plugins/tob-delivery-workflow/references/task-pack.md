# 任务上下文包

长任务使用：

```text
customers/<客户代号>/tasks/<短名>/
├── task.json
├── README.md
├── check.md
├── research/
└── design.md
```

正式交付正文仍放在 `customers/<代号>/NN-标题-vX.md`。任务包只承载状态、索引、研究和检查清单，避免双源真相。

## task.json 最小字段

```json
{
  "id": "QL-T5-bastion-ws",
  "customer": "QL",
  "title": "堡垒机接入 Workspace",
  "status": "in_progress",
  "stage": "verify",
  "docs": ["customers/QL/11-xxx-v1.md"],
  "boundary": "一句范围边界",
  "blockers": [],
  "updated": "2026-07-30"
}
```

状态：`planning → in_progress → blocked/verify → done`。

预计跨多个会话、已有多份同主题正式文档、或用户明确要求跟踪时建包；一次性问答不建。
