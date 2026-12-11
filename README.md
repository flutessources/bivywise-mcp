# BivyWise MCP Server — European Outdoor Gear Comparator & Trek Pack Solver

Official remote **Model Context Protocol (MCP)** connector (`streamable-http`) and **OpenAPI 3.1** specification for [**BivyWise**](https://bivywise.com) — the independent European hiking, bivouac, ultralight trekking, and mountaineering gear comparator (`2,002` verified gear references across `14` categories and `11` European specialist retailers, calibrated to **ISO 23537-1** sleeping bag comfort & **ASTM F3340-18** sleeping pad R-Value standards).

- **Website**: [https://bivywise.com](https://bivywise.com)
- **Remote MCP Endpoint (`Streamable HTTP`)**: `https://bivywise.com/api/mcp`
- **OpenAPI 3.1 Specification**: `https://bivywise.com/openapi.json`
- **AI & Developer Hub**: [https://bivywise.com/ia](https://bivywise.com/ia)
- **Dynamic `llms.txt`**: [https://bivywise.com/llms.txt](https://bivywise.com/llms.txt)
- **Authentication**: Public read-only (`No Auth` required)
- **Languages**: `fr`, `en`, `de`, `es`, `it`

---

## Exposed MCP Tools (Read-Only, Deterministic, < 50 ms)

1. **`search_gear`** — Search and rank across 2,002 verified outdoor gear items by category (`tente`, `duvet`, `matelas`, `sac`, `chaussures`, `batons`, `feu`, `popote`, `eau`, `couche_base`, `couche_isolante`, `couche_externe`, `extremites`, `securite_elec`), maximum weight in grams, maximum EUR budget, seasonal rating, and scoring priority (`balanced`, `ultralight`, `comfort`, `budget`).
2. **`compare_gear`** — Side-by-side head-to-head comparison of any 2 to 4 items across verified weight delta, ISO/ASTM thermal & waterproof ratings, 6-pillar objective `/100` scores, Bayesian field-review consensus, and lowest verified European prices.
3. **`solve_expedition_pack`** — Constrained 7-slot bivouac pack solver (shelter, sleeping bag, sleeping pad, backpack, stove, pot, water filter) under an exact EUR budget for European treks (`GR20`, `Tour du Mont-Blanc (TMB)`, `HRP`, `Stevenson`, `Vercors`, `Winter`, `4000m Alpine`).
4. **`inspect_product`** — Complete technical fact sheet, Pareto-lighter and cheaper alternatives, instant head-to-head duel links, and live European merchant offers.

---

## Quick Connect

### Claude (`claude.ai` / Claude Desktop)
Add as a Remote MCP Connector:
```text
https://bivywise.com/api/mcp
```

### Cursor / Windsurf / Generic MCP Client (`mcp.json`)
```json
{
  "mcpServers": {
    "bivywise": {
      "type": "streamable-http",
      "url": "https://bivywise.com/api/mcp"
    }
  }
}
```

### ChatGPT Actions / OpenAPI 3.1 Clients
Import schema directly from:
```text
https://bivywise.com/openapi.json
```

---

## Editorial Independence & Privacy
- **Zero sponsored rankings**: `/100` technical scores are computed strictly from physical lab specifications and Bayesian-smoothed field consensus ([Methodology & Transparency Charter](https://bivywise.com/transparence)).
- **Zero cookies / Zero PII**: Stateless read-only queries ([Legal & Privacy Policy](https://bivywise.com/mentions-legales)).


## Google Gemini CLI Extension

Install directly in Gemini CLI:

``bash
gemini extensions install https://github.com/flutessources/bivywise-mcp
``n
