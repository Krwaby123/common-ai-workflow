# 文档同步自动门禁钩子（`Stop` Hook）

> 解决 AI 改完业务源码后“顺手忘了更新需求文档与需求台账”的老大难问题。

## 工作原理

`doc_sync_guard.py` 挂载在 Agent 的 `Stop` 生命周期钩子上（在 AI 准备结束本轮回复前自动触发，纯本地只读校验，耗时通常 `< 200ms`）：

1. **只拦截真正的业务源码改动**：执行 `git status --porcelain`，仅筛查最近 30 分钟内被修改过的业务源码（自动忽略 `Application.java`、`pom.xml`、`bootstrap.*`、`application*`、`logback*` 等 `RL-B10` 本机禁提文件，避免对前几天遗留脏文件误报）。
2. **零硬编码动态匹配归属需求**：自动扫描 `<docs-root>/需求记录/*/(01-需求与设计.md, 02-开发清单.md)`，根据本次改动源码的文件名/词干自动反查它归属哪个需求目录。
3. **校验最后修改时间（带 90 秒并发宽限窗口）**：
   - 检查 `<docs-root>/common/需求台账.md` 是否已同步更新；
   - 检查归属需求的 `01-需求与设计.md` 或 `04-变更记录.md` 是否已同步更新（若为全新类无法唯一匹配，则要求至少任意 1 个需求的 `01`/`04` 已同步）。
4. **未同步则自动拦截**：返回 `{"decision": "continue", "reason": "【文档同步门禁】..."}`，驱动 AI 当轮补齐文档后再结束；当次已被续跑（`continuationActive=true`）或非正常结束时自动放行，防止死循环。

---

## 快速接入（2 步）

### 第 1 步：复制文件到业务代码仓库 `.agents/`
```text
<your-repo>/
└── .agents/
    ├── hooks.json
    ├── doc_sync_guard.json        # 可选：项目本地配置（见下方）
    └── hooks/
        └── doc_sync_guard.py
```

### 第 2 步：配置文档库路径（二选一，环境变量优先）

- **方式 A（推荐）：配置环境变量**
  ```bash
  # Windows PowerShell
  $env:AI_WORKFLOW_DOCS_ROOT = "D:\your-project-docs"

  # macOS / Linux
  export AI_WORKFLOW_DOCS_ROOT="/path/to/your-project-docs"
  ```
- **方式 B：在 `.agents/doc_sync_guard.json` 中配置**（建议加入 `.gitignore`，避免提交本机路径）
  ```json
  {
    "docs_root": "D:/your-project-docs",
    "source_prefixes": ["src/main/", "src/"],
    "recent_edit_window_seconds": 1800,
    "doc_sync_grace_seconds": 90
  }
  ```

> 若 `AI_WORKFLOW_DOCS_ROOT` 与 `doc_sync_guard.json` 均未配置，脚本会安全返回 `{"decision": "allow"}`，不会阻塞正常开发。
