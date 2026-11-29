# Changelog

## Unreleased

### English

- Make ordinary recall index-first: reuse sufficient current Context; otherwise check index status, browse current summaries, and open relevant original decisions.
- Keep focused L2 briefs optional, with existing freshness checks and exact-source fallback. Empty candidates do not establish that no relevant decision exists.
- Document read-only `list`/`get` fallback for missing, stale, or oversized indexes. Recall does not automatically reindex, recover writes, upgrade an installation, or change user data.
- Clarify project-scoped host routing and fresh-session verification in the connection guide. Installing a Skill alone does not prove automatic selection.
- Add a cover and move the optional brief diagram out of the primary reading path. Writer, revision, recovery, CLI, and installer behavior are unchanged.

### 中文

- 普通召回默认先使用充分的当前 Context；不足时检查索引状态、浏览当前摘要，再打开相关决定原文。
- L2 主题 brief 保持可选，保留已有新鲜度校验与原文回退。空候选不代表不存在相关决定。
- 索引缺失、过期或过大时只读回退到 `list/get`；召回不自动重建索引、恢复写入、升级安装或改动用户数据。
- 接入指南补充项目范围内的 host 路由与新会话检查。仅安装 Skill 不代表后续任务一定自动选用。
- 添加封面，将可选 brief 机制图移出主要阅读路径。Writer、revision、恢复、CLI 和安装器行为保持不变。
