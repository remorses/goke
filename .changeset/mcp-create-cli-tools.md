---
'@goke/mcp': minor
---

**`createCliTools()`** returns CLI commands as plain MCP tools plus a `callTool` function, without a server. Use it to mount a goke CLI on `@modelcontextprotocol/server` 2.x, or on any other MCP implementation.

```ts
const { tools, callTool } = createCliTools({ cli })
server.setRequestHandler('tools/list', () => ({ tools }))
server.setRequestHandler('tools/call', ({ params }) => callTool(params.name, params.arguments))
```
