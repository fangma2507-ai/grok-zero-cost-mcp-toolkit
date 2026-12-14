# Free Public APIs (No Key or Generous Free Tier)

适合直接调用，或后续包装成 MCP 使用。优先选择真正无 Key 的。

## 真正无 API Key

| API | 用途 | 限额参考 | 地址 |
|-----|------|----------|------|
| Open-Meteo | 天气、预报、空气质量、历史气象 | ≈10,000 次/天/IP（非商业） | https://open-meteo.com |
| Frankfurter | 实时与历史汇率 | 较宽松 | https://www.frankfurter.app |
| PokéAPI | 宝可梦数据 | 合理使用 | https://pokeapi.co |
| JSONPlaceholder | 测试用假 REST 数据 | 无限制 | https://jsonplaceholder.typicode.com |
| USGS Earthquake | 地震数据 | 公共 | https://earthquake.usgs.gov |
| Rest Countries | 国家信息 | 合理使用 | https://restcountries.com |
| Dog API / Cat API | 随机动物图片 | 合理使用 | dog.ceo / thecatapi.com（部分需Key） |
| Open Library | 书籍信息 | 合理使用 | https://openlibrary.org |

## 有免费额度（需自己申请 Key）

- ExchangeRate-API / 其他汇率服务（有免费档）
- 部分新闻 / 天气备用源
- Jina AI Reader（部分功能免费）
- Exa / Firecrawl 等搜索类（有免费额度，需监控）

## 使用原则

1. 优先无 Key 服务
2. 加合理 User-Agent
3. 做简单缓存，降低请求频率
4. 接近限额时切换备用
5. 绝不轮换账号绕过限制

这些 API 可以后续用官方 MCP 框架或简单 Python 包装成 Remote MCP（如果需要我再帮你写最小包装代码）。
