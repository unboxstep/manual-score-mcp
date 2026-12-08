# Assembly Manual Score (MCP server)

A free, remote MCP server by [UnboxStep](https://unboxstep.com) that scores an assembly manual.
Give it a public link to a PDF assembly manual and it returns a score out of 100 on 23 criteria based on IEC/IEEE 82079-1, plus the places where customers will most likely get stuck, each with its page and a fix.

This repository holds documentation and connection details only. The server is hosted by UnboxStep; there is nothing to install.

## Connect

```
https://app.unboxstep.com/api/functions/mcp
```

- Transport: Streamable HTTP
- No sign-in, no API key
- Official MCP Registry name: `com.unboxstep/manual-score`

**Claude:** add "UnboxStep Manual Score" from the [Claude directory](https://claude.ai/directory/unboxstep-manual-score), or go to Settings > Connectors > Add custom connector and paste the URL.

**Gemini:** on gemini.google.com go to Settings > Connected Apps > Add a custom app and paste the URL (Google offers custom apps to personal accounts in the US, in English).

**Any MCP client** that supports remote Streamable HTTP servers:

```json
{
  "mcpServers": {
    "unboxstep-manual-score": {
      "type": "http",
      "url": "https://app.unboxstep.com/api/functions/mcp"
    }
  }
}
```

Then ask, for example: *"Score this assembly manual: https://example.com/manual.pdf"*

## Tool: `grade_manual` (read-only)

| Input | Required | What it is |
|---|---|---|
| `pdf_url` | Yes | A public https link to the manual PDF, up to 50 MB and 200 pages |
| `category` | No | The product category, for example furniture, shed, bed or other |

It returns the score out of 100 and its band, the 3 places where customers will most likely get stuck (page, step, problem and fix), and a private link to the result page, where the full report (all 23 criteria) opens with a work e-mail. A score takes about a minute.

**Limits:** AI assistants share a daily pool of scores; when it is used up, the tool says so and points to the web page. Only public PDF links work; to score a file on your computer, use the [web page](https://unboxstep.com/tools/assembly-manual-score).

## Links

- Score a manual on the web: https://unboxstep.com/tools/assembly-manual-score
- Docs and privacy: https://unboxstep.com/tools/assembly-manual-score/mcp
- Assembly manual ratings: https://unboxstep.com/ratings
- State of Assembly Manuals 2027 report: https://unboxstep.com/research/state-of-assembly-manuals-2027

## Privacy

The PDF is read by an AI model to score it, kept in private storage and never published. Result links are private. Full privacy details: https://unboxstep.com/tools/assembly-manual-score/mcp#privacy

Questions or deletion requests: support@unboxstep.com
