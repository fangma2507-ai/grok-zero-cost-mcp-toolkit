# Grok Zero-Cost MCP Toolkit

**目标**：尽可能用合法、免费、开源项目和公共 API 扩展 Grok 的工具调用能力，实现零额外成本。

本仓库由 Grok 自动创建与维护，基于你授权的 GitHub Connector。

**仓库地址**：https://github.com/fangma2507-ai/grok-zero-cost-mcp-toolkit

---

## 当前状态（2026-12-14）

- GitHub Connector 已连接并验证可用
- 已搜索并评估多个高星 MCP 项目
- 优先推荐 **已托管（Hosted Remote MCP）** 的服务，无需你部署服务器
- 所有推荐均检查许可证（优先 MIT / Apache-2.0）、维护活跃度、无付费要求

---

## 一、立即可用的零 Key / 免费 Hosted Remote MCP（推荐优先添加）

这些可以直接在 Grok → Connectors → Custom Connector 中添加，无需部署、无需 API Key（或使用你自己的 GitHub 账户）：

| 名称 | Server URL | 说明 | 认证 | 状态检查 |
|------|------------|------|------|----------|
| DeepWiki | `https://mcp.deepwiki.com/mcp` | 查询任意公开 GitHub 仓库的文档与知识 | 无 | 推荐 |
| Context7 | `https://mcp.context7.com/mcp` | 最新库文档查询 | 可选免费 Key | 推荐 |
| GitHub Official Hosted | `https://api.githubcopilot.com/mcp/` | 官方 GitHub 仓库/Issue/PR 操作 | OAuth 或 PAT | 强烈推荐 |
| Cloudflare Docs | `https://docs.mcp.cloudflare.com/mcp` | Cloudflare 文档搜索 | 无 | 可用 |
| Microsoft Learn | `https://learn.microsoft.com/api/mcp` | Microsoft 文档与示例 | 无 | 可用 |

**添加步骤（Grok 端）**：
1. 打开 Grok App / 网页 → Connectors
2. 选择 New / Custom Connector
3. 填入 Server URL
4. 如需认证则按提示完成 OAuth 或填入 Header
5. 保存后在对话中测试工具是否出现

---

## 二、高质量开源 MCP 项目（已评估）

### 官方 / 高可信
- **modelcontextprotocol/servers** (≈92k stars)  
  官方参考实现：Fetch、Filesystem、Git、Memory、Time 等。  
  https://github.com/modelcontextprotocol/servers

- **github/github-mcp-server** (≈35k stars, MIT)  
  GitHub 官方。支持 Hosted + 本地 Docker。  
  https://github.com/github/github-mcp-server

### 社区精选列表
- **punkpeye/awesome-mcp-servers** (≈99k stars, MIT)  
  最全面的 MCP Server 收集。  
  https://github.com/punkpeye/awesome-mcp-servers

### 天气（真正零 Key）
- **cmer81/open-meteo-mcp** (MIT)  
  基于 Open-Meteo 免费 API。  
  https://github.com/cmer81/open-meteo-mcp

- **weather-mcp/weather-mcp** (MIT)  
  多数据源（NOAA + Open-Meteo），无 Key。  
  https://github.com/weather-mcp/weather-mcp

---

## 三、免费公共 API（无 Key 优先）

- **Open-Meteo**：天气、空气质量、历史数据。非商业免费，约 10k 次/天/IP。https://open-meteo.com
- Frankfurter：汇率（无 Key）
- 其他：PokéAPI、JSONPlaceholder、USGS 地震、Nominatim（需合理 User-Agent）等

---

## 四、安全与成本原则（严格执行）

- 绝不使用来历不明的 API Key
- 绝不轮换账号绕过限制
- 所有 Key 只通过环境变量或系统密钥管理
- 创建任何可能产生费用的操作前会先征求确认（本仓库零费用）
- 优先 Hosted Remote MCP，避免自部署
- 定期检查限额与服务可用性

---

## 五、下一步可执行操作

我（Grok）可以继续：
1. 向本仓库添加更详细的配置示例文件
2. 添加免费服务备用清单与监控建议
3. 检查具体 MCP 项目的最新 commit、安全 issue
4. 生成最小权限 GitHub PAT 使用指南
5. 创建测试用 Issue 或文档

**你只需要做的最少操作**：
- 在 Grok Connectors 中添加上面推荐的 Hosted MCP URL（尤其是 DeepWiki 和 GitHub Official）
- 如果要用 GitHub Official Hosted MCP，完成一次 OAuth 授权（或告诉我你是否已有 PAT）

添加完成后告诉我结果，我可以帮你验证工具是否真正可用。

---

*本仓库由授权的 GitHub Connector 自动创建与更新。最后更新：2026-12-14*
