# Configuration Examples

## Grok App / Web Connectors（最简单）

1. 进入 Connectors → Custom / New Connector
2. 填写：
   - Name: DeepWiki
   - Server URL: `https://mcp.deepwiki.com/mcp`
3. 保存并测试

对 GitHub Official：
- Server URL: `https://api.githubcopilot.com/mcp/`
- 按提示完成 OAuth，或添加 Header：`Authorization: Bearer <your-fine-grained-pat>`

## xAI API / SDK 示例（Python）

```python
from xai_sdk import Client
from xai_sdk.tools import mcp
import os

client = Client(api_key=os.getenv("XAI_API_KEY"))

chat = client.chat.create(
    model="grok-4",  # 使用当前可用模型
    tools=[
        mcp(
            server_url="https://mcp.deepwiki.com/mcp",
            server_label="deepwiki"
        ),
        # 如已配置 GitHub Official
        # mcp(
        #     server_url="https://api.githubcopilot.com/mcp/",
        #     server_label="github",
        #     # authorization 可通过 headers 或 SDK 参数传入
        # ),
    ]
)
```

## 注意事项

- Grok 的 Remote MCP 目前支持 Streamable HTTP 和 SSE
- 使用 `allowed_tools` 参数可以限制模型只能调用特定工具，降低风险
- 本地 stdio MCP 需要额外隧道（Cloudflare Tunnel 免费版）才能变成 Remote，不推荐作为首选
