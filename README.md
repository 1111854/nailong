# 💋 小魅 · 角色扮演 Web 应用（云端版）

AI 角色扮演聊天网页应用（单文件 Flask），支持多账号、好感度系统、后宫群聊、PWA 离线安装。**云端部署版**：不依赖本机，电脑关机也能访问。

> ⚠️ 本仓库**只含代码**。运行期数据（`users.json` 用户数据、`secret.key` 会话密钥）由云端平台在运行时自动生成，已在 `.gitignore` 排除。

## 云端部署要求

1. **DAPI 环境变量**：在云平台（Render/Railway）的环境变量里设 `DAPI = <你的 DeepSeek API key>`（密钥不写进代码）。不设的话聊天会走兜底，无法真正 AI 回复。
2. 启动命令：`gunicorn web_roleplay:app --bind 0.0.0.0:$PORT --workers 1 --threads 8 --timeout 0`（`workers=1` 是必须的，SSE 流 + 文件锁只在单进程内成立）
3. 健康检查：`/api/session`

## 文件结构

- `web_roleplay.py` — Flask 应用（后端 + 前端单文件），端口读 `$PORT`（本地默认 8000）
- `requirements.txt` — flask / openai / gunicorn
- `Procfile` / `render.yaml` — 平台启动配置
- `static/` — PWA 图标

## 本地运行（开发）

```bash
pip install -r requirements.txt
python web_roleplay.py     # http://127.0.0.1:8000
```

## 版本记录

- **v10（2026-08-01）**：修复数值条/状态卡"每次不更新"的致命 bug——前端 SSE `stats` 事件 `labels` 变量作用域越界导致 `ReferenceError` 打断整个回复流；`done` 事件改为携带服务端权威完整数值，每次回复必更新。
