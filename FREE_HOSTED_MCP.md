# Free / Zero-Auth Hosted Remote MCP Servers

更新时间：2026-12-14

优先选择这些已经托管的服务，**无需你部署任何服务器**。

## 推荐优先级

### Tier 1：高可信 + 零 Key

1. **DeepWiki**  
   URL: `https://mcp.deepwiki.com/mcp`  
   用途：针对任意公开 GitHub 仓库提问、阅读生成的 wiki  
   认证：无  
   备注：非常适合扩展 Grok 的代码理解能力

2. **Context7**  
   URL: `https://mcp.context7.com/mcp`  
   用途：查询最新库文档  
   认证：可选免费 API Key（提高限额）

3. **GitHub Official Hosted MCP**  
   URL: `https://api.githubcopilot.com/mcp/`  
   用途：仓库管理、Issues、PRs、代码搜索、Actions 等  
   认证：OAuth（推荐）或 Fine-grained PAT  
   许可证：MIT  
   官方仓库：https://github.com/github/github-mcp-server

### Tier 2：文档类（零 Key）

- Cloudflare Docs: `https://docs.mcp.cloudflare.com/mcp`
- Microsoft Learn: `https://learn.microsoft.com/api/mcp`

### Tier 3：其他社区零认证端点（使用前自行验证可用性）

- 部分 SEO / 审计 / 组件库 MCP（来自社区列表，长期可用性需监控）

## 添加后如何测试

在 Grok 对话中直接说：
- “使用 deepwiki 工具查询 github/github-mcp-server 仓库的主要功能”
- “列出当前可用的 MCP 工具”

如果工具出现并能返回结果，即配置成功。

## 监控建议

- 定期检查服务是否返回 200 / 正常 tools/list
- 记录每日调用量，避免触发对方限流
- 准备备用服务（本仓库会持续更新）
