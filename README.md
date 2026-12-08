# Cian public guide and website search

The Cian MCP server lets compatible assistants read Cian’s public product guide, find public Cian websites, and search supported sites for information with a source link. The first searchable site is M-SParc (Menai Science Park), including its tenant directory.

The endpoint at `https://imcian.ai/mcp` uses Streamable HTTP. It is hosted by Cian, requires no Cian account or API key, and provides three read-only tools for public information. No local server installation is needed.

## Connect in VS Code

1. Select the **Copilot** harness in Chat. Open the Command Palette, run **Chat: Open Customizations**, and select **MCP Servers**.
2. Select **Add Server**, choose **HTTP**, and enter `https://imcian.ai/mcp`.
3. Name the server `cian-public-guide`. Choose **Global**, then **Copilot Global**. Review any server trust prompt before accepting it.
4. In Copilot Chat, ask one of the questions below and check that Copilot calls the Cian tool and shows the source link.

To configure it manually, add the entry under `mcpServers` in your Copilot `mcp-config.json` or the workspace root’s `.mcp.json`.

```json
{
  "mcpServers": {
    "cian-public-guide": {
      "type": "http",
      "url": "https://imcian.ai/mcp",
      "tools": ["get_cian_guide", "find_public_site", "search_public_site"]
    }
  }
}
```

See the [VS Code instructions for MCP servers](https://code.visualstudio.com/docs/agent-customization/mcp-servers) and the [Copilot configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration#portable-configuration).

## Tools

| Tool | Inputs | What it does |
| --- | --- | --- |
| `get_cian_guide` | None | Reads the public guide to trying Cian and connecting a website. |
| `find_public_site` | `query` and optional `after` | Finds a public Cian site by organisation name or domain and indicates whether it supports public search. |
| `search_public_site` | `site` and `query` | Looks up information on a supported site and returns the source URL to cite. `site` can be an organisation name or domain. |

## Try a question

- “Use the Cian MCP server to read the product guide and tell me how to try a demo.”
- “Use the Cian MCP server to find the Menai Science Park website and check whether it supports public search.”
- “Use the Cian MCP server to look up Data Cymru on `m-sparc.ai`. Give me the tenant directory URL you used.” The directory is at [m-sparc.ai/tenant-companies](https://www.m-sparc.ai/tenant-companies/).

To try the website product, open the [Cian homepage](https://imcian.ai/) and select **Try Cian**.

## Server information

- [Official MCP Registry entry for `ai.imcian/public-guide`](https://registry.modelcontextprotocol.io/v0.1/servers/ai.imcian%2Fpublic-guide/versions/latest)
- [MCP server card](https://imcian.ai/.well-known/mcp/server-card.json)
- [Public Cian guide](https://imcian.ai/.well-known/cian-public-content)
- [Cian website directory](https://imcian.ai/websites/)
