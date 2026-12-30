---
"web-components-language-server": patch
"@wc-toolkit/jetbrains-plugin": patch
---

Fixed the MCP server's `http` mode by replacing the deprecated HTTP+SSE transport with Streamable HTTP. Clients should now connect to `/mcp` instead of `/sse`.
