# 短剧创作 Codex 插件市场

易梦、蜜糖和梦剧共用此 Codex 插件市场。每个插件包含本站的远程 MCP 配置及短剧创作 Skill。

| 安装标识 | 展示名 | 连接地址 | 版本 |
| --- | --- | --- | --- |
| `dramat@yimeng` | 易梦 | `https://yimengaigc.com/mcp` | `1.0.0` |
| `dramat-mitang@yimeng` | 蜜糖 | `https://www.mitangtv.com/mcp` | `1.0.0` |
| `dramat-mengju@yimeng` | 梦剧AI | `https://www.mengjuai.com/mcp` | `1.0.0` |

Codex 通过 HTTP 连接对应站点的 MCP。每位用户在浏览器中用该站点的账号完成 OAuth 授权。

## 安装

在本机添加市场，再执行目标站点对应的安装命令：

```bash
codex plugin marketplace add https://github.com/lingxicz/yimeng-codex-marketplace.git --ref v1.1.0
```

如果此前已从 `main` 添加过 `yimeng` 市场，先执行 `codex plugin marketplace upgrade yimeng` 刷新已有市场。

```bash
# 易梦
codex plugin add dramat@yimeng
# 蜜糖
codex plugin add dramat-mitang@yimeng
# 梦剧
codex plugin add dramat-mengju@yimeng
```

安装后重新加载插件或新建 Codex 会话，按提示在浏览器中登录选择的站点并确认授权。可以让 Codex 查看该站点的短剧项目来验证连接。

## 随包 Skills

| Skill | 展示名 | 用途 |
| --- | --- | --- |
| `dramat` | 对应站点品牌 | 项目、剧本、画布对话创作、图像/视频生成、技能市场 |

Skill 依赖 DramaLink Remote MCP，需先完成授权。

未授权时 `/mcp` 返回 `401` 并给出 `WWW-Authenticate: Bearer`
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

插件与 Skill 内容归 DramaLink 所有，随各站点服务提供。
