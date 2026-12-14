# Grok Zero-Cost MCP Toolkit

尽可能用合法、免费、开源项目和公共 API 扩展 Grok 的工具调用能力，实现零额外成本。

本仓库由 Grok 通过授权的 GitHub Connector 自动创建与持续维护。

**仓库**：https://github.com/fangma2507-ai/grok-zero-cost-mcp-toolkit

---

## 当前状态（2026-12-14）

- GitHub Connector 已验证可用
- 已创建完整文档与备用清单
- 优先推荐 **Hosted Remote MCP**（无需部署服务器）
- 所有推荐均已检查许可证与维护状态

### 仓库文件索引
- `README.md` — 本文件
- `HOW_TO_ADD_TO_GROK.md` — **最简单添加步骤**（推荐先看）
- `FREE_HOSTED_MCP.md` — 立即可用 Hosted MCP 清单
- `BACKUP_FREE_SERVICES.md` — 完整备用服务列表
- `FREE_PUBLIC_APIS.md` — 无 Key / 免费公共 API 清单
- `SECURITY_AND_COST.md` — 安全与零成本强制原则
- `CONFIG_EXAMPLES.md` — 配置示例
- `EVALUATION_LOG.md` — 项目验证记录

---

## 立即可用 Hosted Remote MCP

| 名称 | Server URL | 认证 | 说明 |
|------|------------|------|------|
| **DeepWiki** | `https://mcp.deepwiki.com/mcp` | 无 | 公开 GitHub 仓库 Wiki + 问答（Cognition 官方） |
| **GitHub Official** | `https://api.githubcopilot.com/mcp/` | OAuth / PAT | 官方仓库 / Issue / PR / 代码搜索 |
| **Context7** | `https://mcp.context7.com/mcp` | 可选免费 Key | 最新库文档与代码示例（Upstash） |
| Cloudflare Docs | `https://docs.mcp.cloudflare.com/mcp` | 无 | Cloudflare 开发者文档 |
| Microsoft Learn | `https://learn.microsoft.com/api/mcp` | 无 | Microsoft 官方文档 |

详细添加方法见 `HOW_TO_ADD_TO_GROK.md`。

---

## 已验证高星开源项目

| 项目 | Stars | License | 状态 |
|------|-------|---------|------|
| [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) | ~99k | MIT | 活跃 |
| [upstash/context7](https://github.com/upstash/context7) | 66k+ | MIT | 活跃 |
| [github/github-mcp-server](https://github.com/github/github-mcp-server) | 35k+ | MIT | 官方，活跃 |
| [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) | 高星 | MIT | 官方参考实现 |

天气零 Key 项目：
- [cmer81/open-meteo-mcp](https://github.com/cmer81/open-meteo-mcp)
- [weather-mcp/weather-mcp](https://github.com/weather-mcp/weather-mcp)

---

## 免费公共 API（无 Key 优先）

详见 `FREE_PUBLIC_APIS.md` 与 `BACKUP_FREE_SERVICES.md`。

---

## 安全与成本原则

详见 `SECURITY_AND_COST.md`。核心：
- 绝不使用来历不明 Key
- 绝不绕过服务商限制
- 优先 Hosted，避免自部署
- 所有可能产生费用的操作前会再次确认

---

*自动维护中。最后更新：2026-12-14*
