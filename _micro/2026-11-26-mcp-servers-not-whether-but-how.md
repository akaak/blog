---
layout: micro
date: 2026-11-26
---

_**MCP Servers: Not Whether, but How**_

Whether to build an MCP server for your product is not a question any more. GitHub, Cloudflare, Datadog, Klaviyo and many others already ship one. Customers expect their AI tools to reach your product the same way they expect an API. The real question now is how to design and support it.

**Design:** start from what users actually do, not one tool per API endpoint, or try [Code Mode](https://blog.cloudflare.com/code-mode-mcp/) for very large APIs.

**Develop and grow:** ship a small core set first, then add opt-in toolsets filtered by permissions ([a good read](https://www.anthropic.com/engineering/writing-tools-for-agents)). #goodread

**Monitor and improve:** track which tools get called and how often they fail, and let the data decide what goes in the core set.

An MCP server is a product, not a wrapper. Design it, ship it, measure it, improve it.

🧰🤖
