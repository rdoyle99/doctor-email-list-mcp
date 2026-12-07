# Doctor Email List MCP Server & Agent Plugin

Public, zero-auth **Streamable-HTTP MCP server** and multi-agent skill for querying US healthcare provider reference data built from the federal CMS Doctors and Clinicians National Downloadable File, the CMS-to-NUCC Healthcare Provider Taxonomy Crosswalk, hospital email-domain benchmarks, and the live CMS NPPES NPI Registry API v2.1.

- **Remote MCP Endpoint:** `https://doctor-email-list.com/api/mcp` (Stateless JSON-RPC 2.0 Streamable-HTTP, zero API keys)
- **Documentation & Client Guides:** [https://doctor-email-list.com/mcp](https://doctor-email-list.com/mcp)
- **Server Discovery Card:** [https://doctor-email-list.com/.well-known/mcp/server-card.json](https://doctor-email-list.com/.well-known/mcp/server-card.json)

## Quick Install

### Install as an Agent Skill
```bash
npx skills add rdoyle99/doctor-email-list-mcp
```

### Claude Code
```bash
claude mcp add --transport http doctor-email-list https://doctor-email-list.com/api/mcp
```

### OpenAI Codex CLI
```bash
codex mcp add doctor-email-list --url https://doctor-email-list.com/api/mcp
```

### Cursor / Claude Desktop (`.mcp.json` / `.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "doctor-email-list": {
      "type": "http",
      "url": "https://doctor-email-list.com/api/mcp"
    }
  }
}
```

## Available Read-Only Tools

| Tool | Parameters | Description |
|---|---|---|
| `list_clinician_specialties` | `query?` | List all 56 CMS Medicare clinician specialties with distinct NPI counts and canonical URLs |
| `get_specialty_by_state` | `specialty`, `state?` | Clinician counts, female %, telehealth %, group-practice %, and per-100k resident density |
| `lookup_nucc_taxonomy` | `query`, `limit?` | Search 353 10-char NUCC taxonomy codes (`207RC0000X`), 2-char Medicare codes (`06`), or keywords |
| `get_health_system_email_format` | `query`, `limit?` | Look up hospital web domains, SMTP status (`locked`, `catch_all`, `unconfirmed`), and pattern format |
| `search_npi_registry` | `npi?`, `last_name?`, `first_name?`, `state?`, `taxonomy?` | Live CMS NPPES NPI Registry v2.1 lookup joined with CMS state/specialty clinician counts |

## Reference Links
- [NUCC Healthcare Provider Taxonomy Directory (353 codes)](https://doctor-email-list.com/taxonomy)
- [Medicare Specialty Codes Crosswalk](https://doctor-email-list.com/medicare-specialty-codes)
- [US Physician Supply, APP Ratio & Group Consolidation Report (2026)](https://doctor-email-list.com/reports/us-physician-shortage-2026)
- [Health System Email Domain Formats Benchmark](https://doctor-email-list.com/health-system-email-formats)
- [Data Provenance & Methodology](https://doctor-email-list.com/data)
