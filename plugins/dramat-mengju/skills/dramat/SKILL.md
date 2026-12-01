---
name: dramat
description: 使用梦剧AI短剧创作能力：登录后查看/创建短剧项目、向画布提交剧本、与画布 Agent 对话创作、生成图像/视频、查询任务状态、浏览技能市场。通过梦剧AI远程 MCP（dramat_* 工具）执行，在浏览器中完成 OAuth 授权。
---

# dramat：梦剧AI短剧创作

当用户希望在梦剧AI中创作短剧、生成画面或分镜、查看项目与任务状态时使用本 Skill。
所有操作通过 Remote MCP 的 `dramat_*` 工具完成；工具输出 JSON，可直接解析。

## 前置检查

1. 确认梦剧AI插件的 `dramat-mengju` MCP 连接已授权。在 Codex 的 MCP 连接管理中打开授权页，使用 `https://www.mengjuai.com` 的账号完成登录。
2. 先调用 `dramat_get_capabilities` 获取能力说明与推荐流程。
3. 用 `dramat_list_teams` 确认团队；不指定 `team_id` 时使用账号默认（个人）团队。

## 工具速查

```text
# 能力与团队
dramat_get_capabilities            # 能力说明、创作流程、当前团队
dramat_list_teams                  # 团队列表（含个人团队）

# 项目
dramat_list_projects [page] [page_size]
dramat_get_project (project_id)
dramat_create_project (name, source_mode, style_id, character_nationality,
                       aspect_ratio, image_model_id, video_model_id,
                       [source_file_id|source_filename, one_click])

# 剧本产物（画布对话前置）
dramat_create_artifact (canvas_id, content, [title])
dramat_get_artifact (artifact_id)

# 画布对话创作
dramat_canvas_bootstrap (canvas_id)            # 取 node_id
dramat_chat_send (canvas_id, message, source_artifact_id|workflow_run_id,
                  [request_id, selected_skill_keys])
dramat_chat_status (run_id)                    # 轮询到 done/error

# 生成任务
dramat_generate_run (canvas_id, node_id, tool_key, client_submission_id,
                     [prompt|input_json, drama_id, episode_id])
dramat_generate_status (run_uid)
dramat_generate_retry (run_uid)
dramat_generate_cancel (run_uid)

# 技能市场与统一会话
dramat_list_skills [keyword] [scope] [category]
dramat_list_conversations
dramat_create_conversation [title] [idempotency_key]
dramat_send_conversation_message (session_id, content, [idempotency_key, selected_skill_keys])
```

## 典型编排

1. **建项目**：`dramat_list_skills` / `dramat_list_projects` 了解风格与模型后，
   用 `dramat_create_project` 创建项目。`source_mode=pending` 时，先用已登录梦剧AI的 CLI
   `dramat asset upload` 上传源文件并传 `source_file_id`。
2. **传剧本**：`dramat_create_artifact` 把剧本正文写入画布，记录返回的 `artifact_id`。
3. **对话创作**：`dramat_chat_send`（携带 `source_artifact_id` 与创作指令）返回 `run_id`，
   再用 `dramat_chat_status` 轮询到 `done`。
4. **生成画面/分镜**：`dramat_canvas_bootstrap` 取 `node_id` →
   `dramat_generate_run` → `dramat_generate_status` 轮询。

## 幂等与重试

- `chat_send`：同一逻辑操作复用同一 `request_id`（UUID）。
- `generate_run`：同一生成复用同一 `client_submission_id`（7–64 位字母数字或 `_ -`），
  命中唯一索引防重复扣费。
- `conversation` 相关：复用 `idempotency_key`。

轮询超时不是失败：用 `chat_status` / `generate_status` 继续查询即可，不要重复提交。

## 常见错误

- `401`：登录失效，引导用户在 MCP 连接管理中重新完成 OAuth 授权。
- `403`：无团队权限，用 `dramat_list_teams` 核对并传正确的 `team_id`。
- `TEAM_REQUIRED` / `NOT_TEAM_MEMBER`：检查 `team_id` 参数。
- `429`：限流，稍后重试。
