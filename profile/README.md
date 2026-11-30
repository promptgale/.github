<p align="center">
  <a href="https://promptgale.com"><img src="https://promptgale.com/icon.svg" width="72" height="72" alt="PromptGale"></a>
</p>

<h3 align="center">PromptGale</h3>

<p align="center">
  Real answers from AI answer engines, as JSON, from the country you pick.<br>
  <a href="https://promptgale.com">Website</a> · <a href="https://promptgale.com/docs">Docs</a> · <a href="https://promptgale.com/mcp-server">MCP server</a> · <a href="https://promptgale.com/pricing">Pricing</a>
</p>

---

PromptGale is a scraper API and remote MCP server for AI answer engines. Send a prompt, an engine and a country, and get back the answer the real app shows, its cited sources, the search queries it ran and brand mentions.

**Engines:** ChatGPT · Google AI Overviews · Google AI Mode · Gemini · Perplexity · Bing Copilot Search · Meta AI

### What you can do

- Ask an engine from a chosen country, US state, city or map point
- Read the answer text, cited sources, the searches the engine ran, and where your brand ranks
- Run batches across prompts, engines and countries, and get results by webhook
- Use it from code (REST, OpenAPI 3.1) or from an agent (remote MCP with OAuth)
- Pay per completed answer in credits; failed tasks are refunded

### Connect an agent (remote MCP)

URL: `https://promptgale.com/mcp` · Streamable HTTP · OAuth 2.1 (sign in and approve in your browser, no API key needed)

```bash
# Claude Code
claude mcp add --transport http promptgale https://promptgale.com/mcp

# Codex
codex mcp add promptgale --url https://promptgale.com/mcp

# Gemini CLI
gemini mcp add --transport http --scope user promptgale https://promptgale.com/mcp
```

Cursor, Claude, ChatGPT and other clients: [connect an agent](https://promptgale.com/docs/mcp) · setup for every client in [connect.txt](https://promptgale.com/connect.txt)

### Call the API

```bash
curl -X POST https://promptgale.com/v1/sync/task \
  -H "Authorization: Bearer $PROMPTGALE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"taskType":"CHATGPT","payload":{"prompt":"best crm for a small agency","country":"US","brand":"Acme"}}'
```

[Quickstart](https://promptgale.com/docs/quickstart) · [API reference (OpenAPI)](https://promptgale.com/openapi.json) · [llms.txt](https://promptgale.com/llms.txt)

### Links

- Website: [promptgale.com](https://promptgale.com)
- Docs: [promptgale.com/docs](https://promptgale.com/docs)
- Official MCP Registry: [`com.promptgale/mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=com.promptgale/mcp)
- Changelog: [promptgale.com/changelog](https://promptgale.com/changelog)
- Support: [support@promptgale.com](mailto:support@promptgale.com)
