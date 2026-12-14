# Free Services Backup List (Zero / Low Cost)

最后更新：2026-12-14

按优先级排序。优先 Hosted Remote MCP，其次真正无 Key 的公共 API。

## Hosted Remote MCP（推荐直接添加）

### Tier S（高可信 + 零认证）
| 服务 | URL | 用途 | 认证 | 备注 |
|------|-----|------|------|------|
| DeepWiki | `https://mcp.deepwiki.com/mcp` | 公开 GitHub 仓库 Wiki + 问答 | 无 | Cognition 官方，稳定 |
| Microsoft Learn | `https://learn.microsoft.com/api/mcp` | Microsoft 官方文档搜索 | 无 | 官方 |
| Cloudflare Docs | `https://docs.mcp.cloudflare.com/mcp` | Cloudflare 开发者文档 | 无 | 官方 |

### Tier A（官方 / 高星 + 免费额度）
| 服务 | URL | 用途 | 认证 | 备注 |
|------|-----|------|------|------|
| GitHub Official | `https://api.githubcopilot.com/mcp/` | 仓库、Issue、PR、代码搜索、Actions | OAuth / PAT | 最强 GitHub 工具 |
| Context7 | `https://mcp.context7.com/mcp` | 最新库文档与示例 | 可选免费 Key | Upstash，文档类首选 |

### Tier B（社区 / 其他免费 Hosted）
- 部分来自 mcp.tc、mcpfinder.org、Glama 的免费 Remote 端点（使用前用 tools/list 验证可用性）
- YouTube Transcript 类免费 Hosted（如 youtube-transcript.ai 相关）
- 部分浏览器 / 调试 MCP（Chrome DevTools MCP 等，通常需本地或特定环境）

## 真正无 Key 公共 API（可直接用或包装成 MCP）

| API | 用途 | 限额参考 | 官方 |
|-----|------|----------|------|
| Open-Meteo | 天气、空气质量、历史气象 | 约 10k/天/IP（非商业） | open-meteo.com |
| Frankfurter | 汇率 | 无严格公开限额 | frankfurter.app |
| PokéAPI | 宝可梦数据 | 合理使用 | pokeapi.co |
| JSONPlaceholder | 测试用假数据 | 无限制 | jsonplaceholder.typicode.com |
| USGS Earthquake | 地震数据 | 公共 | earthquake.usgs.gov |
| Nominatim | 地理编码 | 需合理 User-Agent + 缓存 | nominatim.org |

## 监控与切换策略

1. 优先使用 Tier S（零认证）
2. 接近限额时自动降级到备用服务
3. 定期（每周）用 tools/list 检查 Hosted 端点是否存活
4. 记录每日调用量（可在本仓库 Issues 中维护简单日志）

## 不推荐（除非明确授权）

- 需要信用卡绑定的“免费试用”
- 需要自部署且无免费托管方案的服务
- 来源不明的第三方 Key 分享
