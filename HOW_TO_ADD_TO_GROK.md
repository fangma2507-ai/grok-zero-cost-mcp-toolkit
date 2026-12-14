# 如何在 Grok 中添加 Hosted MCP（最简单步骤）

## 方法（适用于 Grok App / 网页版）

1. 打开 Grok
2. 找到 **Connectors**（连接器 / 工具连接）入口
3. 点击 **New Connector** 或 **Custom Connector** / **Add MCP**
4. 填写以下信息：

### 推荐先添加这两个（零认证）

**DeepWiki**
- Name: DeepWiki
- Server URL: `https://mcp.deepwiki.com/mcp`
- 其他保持默认

**Cloudflare Docs**（备选）
- Name: Cloudflare Docs
- Server URL: `https://docs.mcp.cloudflare.com/mcp`

### 推荐添加（需要一次授权）

**GitHub Official**
- Name: GitHub
- Server URL: `https://api.githubcopilot.com/mcp/`
- 保存后按提示完成 GitHub OAuth 登录即可

**Context7**
- Name: Context7
- Server URL: `https://mcp.context7.com/mcp`

5. 保存后，新开一个对话，直接问：
   - “列出当前可用的工具”
   - 或 “用 deepwiki 查询某个仓库”

如果工具出现并能返回结果，就说明添加成功。

---

## 如果界面找不到 Connectors

- 在设置 / Settings 里找 “Tools”、“MCP”、“Connectors” 或 “Integrations”
- 部分版本在侧边栏或对话输入框附近有工具图标

添加完成后直接告诉我测试结果，我可以继续帮你验证和扩展。
