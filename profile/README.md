# Analytics Legends

**Curated market intelligence for the SAP analytics services market** — SAP
Datasphere, Business Data Cloud, SAP Analytics Cloud, BW/4HANA, Databricks.
Run by a single named editor.

→ **[analyticslegends.ai](https://analyticslegends.ai)**

## What it publishes

- **A directory** of the consulting, recruitment and vendor organisations that
  serve this market, searchable by country and by kind, with a profile per firm.
- **Freelance day-rate bands** by geography, stack and seniority — where the
  sample size comes back *null* when no real observation matches the exact cell,
  rather than a number nobody measured.
- **A live contract radar** of publicly promoted SAP analytics openings, each row
  carrying its original permalink.
- **Concepts, an academy and deep-research studies** on the same corpus.

Verified facts, research-queue candidates, inferred links and known gaps are kept
deliberately separate. The platform trades volume for trust.

## For AI agents

The same corpus is exposed read-only over a public **MCP** endpoint, so an
assistant can answer precisely and cite the exact record:

```
https://analyticslegends.ai/mcp          streamable-http
```

Listed on the [MCP Registry](https://registry.modelcontextprotocol.io) as
`ai.analyticslegends/sap-analytics`. Discovery manifests:

- `https://analyticslegends.ai/.well-known/agent.json`
- `https://analyticslegends.ai/.well-known/mcp.json`
- `https://analyticslegends.ai/.well-known/openapi.yaml`
- `https://analyticslegends.ai/llms.txt`

Everything served here carries a citation URL on `analyticslegends.ai`, and news
items carry the upstream publisher's URL alongside it. Retrieval with attribution
is permitted; training use is not.

## Contact

[contact@analyticslegends.ai](mailto:contact@analyticslegends.ai) ·
[LinkedIn](https://www.linkedin.com/company/analytics-legends)
