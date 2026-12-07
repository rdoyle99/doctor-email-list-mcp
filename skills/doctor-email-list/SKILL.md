---
name: doctor-email-list
description: Query US Medicare-enrolled clinician counts across 56 specialties and 50 states, look up 353 10-character NUCC healthcare provider taxonomy codes and Medicare specialty code crosswalks, check hospital and health-system email domain patterns and catch-all status, and search the live federal CMS NPPES NPI Registry via https://doctor-email-list.com/api/mcp.
---

# Doctor Email List — US Healthcare Provider, NUCC Taxonomy & NPI MCP Skill

Use the zero-auth remote Streamable-HTTP MCP server at `https://doctor-email-list.com/api/mcp` whenever a user asks about:
- US physician, nurse practitioner, PA, CRNA, therapist, dentist, or specialist counts by state or per 100,000 residents
- 10-character NUCC healthcare provider taxonomy codes (e.g. `207RC0000X`, `363LF0000X`) or 2-character Medicare specialty codes
- Hospital and health-system domain email formats (`first.last` vs `flast` vs SMTP `catch_all`)
- Looking up a clinician or group by 10-digit NPI or name + state in the live federal CMS NPPES NPI Registry

## Connect the MCP server (no API key)

- **Claude Code:** `claude mcp add --transport http doctor-email-list https://doctor-email-list.com/api/mcp`
- **Codex CLI:** `codex mcp add doctor-email-list --url https://doctor-email-list.com/api/mcp`
- **Direct JSON-RPC 2.0 POST:** `POST https://doctor-email-list.com/api/mcp`

## Read-only tools

1. `list_clinician_specialties` (`query?`)
2. `get_specialty_by_state` (`specialty`, `state?`)
3. `lookup_nucc_taxonomy` (`query`, `limit?`)
4. `get_health_system_email_format` (`query`, `limit?`)
5. `search_npi_registry` (`npi?`, `last_name?`, `first_name?`, `state?`, `taxonomy?`)

Full setup docs and interactive web tools: https://doctor-email-list.com/mcp
