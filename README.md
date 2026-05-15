# Power BI Skills for Cortex Code

Custom [Cortex Code](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code) skills for Power BI + Snowflake workflows. These skills help Solutions Engineers, data engineers, and analysts bridge the gap between Power BI semantic models and Snowflake.

## Skills

| Skill | Description |
|-------|-------------|
| [powerbi-best-practices-analyzer](powerbi-best-practices-analyzer/) | Four-domain audit of a Power BI model against Snowflake best practices with actionable SQL fixes |
| [powerbi-reverse-engineer](powerbi-reverse-engineer/) | Convert a Power BI semantic model into a Snowflake Semantic View with complete DDL output |

## Prerequisites

- [Cortex Code](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code) installed and configured
- A Power BI `.pbit` or `.pbix` file, **or** the [Power BI Modeling MCP Server](https://github.com/microsoft/powerbi-modeling-mcp) running with an open model

## Installation

### Option A: Cortex Code CLI (Terminal)

From your terminal, use the `cortex` CLI to add skills directly from GitHub:

```bash
cortex skill add https://github.com/sfc-gh-jcrittenden/power-bi-cortex-code/powerbi-best-practices-analyzer
cortex skill add https://github.com/sfc-gh-jcrittenden/power-bi-cortex-code/powerbi-reverse-engineer
```

Or clone the repo first and install from a local path:

```bash
git clone https://github.com/sfc-gh-jcrittenden/power-bi-cortex-code.git
cortex skill add ./power-bi-cortex-code/powerbi-best-practices-analyzer
cortex skill add ./power-bi-cortex-code/powerbi-reverse-engineer
```

Verify installation:

```bash
cortex skill list
```

### Option B: Cortex Code Desktop (Manual Install)

If the CLI skill installer encounters SSH/authentication issues, you can install manually:

1. **Clone the repository** via HTTPS:

   ```bash
   git clone https://github.com/sfc-gh-jcrittenden/power-bi-cortex-code.git /tmp/power-bi-cortex-code
   ```

2. **Copy the skill folders** into your Cortex Code skills directory:

   ```bash
   cp -r /tmp/power-bi-cortex-code/powerbi-best-practices-analyzer ~/.snowflake/cortex/skills/
   cp -r /tmp/power-bi-cortex-code/powerbi-reverse-engineer ~/.snowflake/cortex/skills/
   ```

3. **Restart Cortex Code** (or start a new session) to pick up the new skills.

4. **Verify** by checking that both skills appear in the session. You can invoke them with:
   - `/powerbi-best-practices-analyzer`
   - `/powerbi-reverse-engineer`

## Usage

### Best Practices Analyzer

Provide a `.pbit`/`.pbix` file or connect via the Power BI Modeling MCP Server:

```
> Analyze my Power BI file at ~/reports/sales-model.pbit
```

Produces a prioritized findings report across four domains:
- **Data Modeling** — star schema adherence, calculated tables/columns, numeric precision
- **DAX Measures** — base measure patterns, CALCULATE overuse, format strings
- **Power Query / Connector** — M transforms that should live in Snowflake, connector type, relative date filters
- **Performance / Security** — RLS placement, MEDIAN on large tables, DirectQuery anti-patterns

### Reverse Engineer

Convert a Power BI model into a Snowflake Semantic View:

```
> Convert ~/reports/sales.pbit to a semantic view in ANALYTICS_DB.REPORTING
```

Produces a single `.sql` file containing:
- Supporting database objects (date tables, transformation views, Dynamic Tables)
- `CREATE OR REPLACE SEMANTIC VIEW` DDL with tables, relationships, and converted metrics
- Documentation of unconverted DAX measures requiring manual review

## Input Methods

Both skills support two input methods:

| Method | When to Use |
|--------|-------------|
| **File-based** (`.pbit` / `.pbix`) | You have the Power BI template or report file locally |
| **Power BI Modeling MCP Server** | You have Power BI Desktop open or access to a Fabric workspace |

To use the MCP Server, install and start it:

```bash
npx @microsoft/powerbi-modeling-mcp@latest --start
```

## Related Resources

- [Snowflake + Power BI Best Practices](https://medium.com/snowflake/snowflake-and-power-bi-best-practices-and-recent-improvements-183e2d970c0c)
- [Snowflake Semantic Views](https://docs.snowflake.com/en/user-guide/views-semantic/overview)
- [Power BI Modeling MCP Server](https://github.com/microsoft/powerbi-modeling-mcp)
- [Microsoft Power BI Guidance](https://learn.microsoft.com/en-us/power-bi/guidance/overview)

## License

Apache 2.0
