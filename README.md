# 易梦 Codex 插件市场

易梦的 Codex 插件市场提供 [`dramat`](plugins/dramat) 插件。插件包含易梦远程 MCP 配置及短剧创作 Skill。

| 安装标识 | 展示名 | 连接地址 | 版本 |
| --- | --- | --- | --- |
| `dramat@yimeng` | 易梦 | `https://yimengaigc.com/mcp` | `1.0.0` |

Codex 通过 HTTP 连接易梦 MCP。每位用户在浏览器中用自己的易梦账号完成 OAuth 授权。

## 安装

打开[易梦安装指引](https://yimengaigc.com/plugin/)，选择 Codex，复制安装内容。使用 Git 市场时，Codex 先添加市场，再安装 `dramat@yimeng`。

从本地验证时，进入包含 `.agents/plugins/marketplace.json` 的市场根目录，执行：

```bash
codex plugin marketplace add .
codex plugin add dramat@yimeng
```

安装后重新加载插件或新建 Codex 会话，按提示在浏览器中登录易梦并确认授权。可以用“查看我的易梦短剧项目”验证连接。

## 随包 Skills

| Skill | 展示名 | 用途 |
| --- | --- | --- |
| `dramat` | 易梦 | 项目、剧本、画布对话创作、图像/视频生成、技能市场 |

Skill 依赖 DramaLink Remote MCP，需先完成授权。

## 更新

```bash
codex plugin marketplace upgrade yimeng
codex plugin add dramat@yimeng
```

更新后新建 Codex 任务验证。未授权时 `/mcp` 返回 `401` 并给出 `WWW-Authenticate: Bearer`
与保护资源元数据地址，`/.well-known/oauth-authorization-server`、
`/.well-known/oauth-protected-resource/mcp` 返回 `200`，这是预期状态。

## OAuth 端点

| 端点 | 说明 |
| --- | --- |
| `GET /.well-known/oauth-authorization-server` | 授权服务器元数据 |
| `GET /.well-known/oauth-protected-resource/mcp` | 保护资源元数据 |
| `POST /oauth/register` | 动态客户端注册（RFC 7591） |
| `GET /oauth/authorize` | 浏览器授权确认页 |
| `POST /oauth/token` | 授权码兑换 / 刷新令牌 |
| `POST /oauth/revoke` | 撤销令牌 |

Scope：`dramat:project:read`、`dramat:project:write`、`dramat:canvas:write`、
`dramat:task:write`、`dramat:media:write`。

## 许可

插件与 Skill 内容归 DramaLink 所有，随 DramaLink 服务提供。
