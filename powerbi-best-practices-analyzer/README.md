# Power BI Best Practices Analyzer

A [Cortex Code](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code) skill that audits a Power BI semantic model against Snowflake and Power BI best practices. Produces a prioritized findings report with severity ratings and actionable Snowflake SQL/DDL fixes.

## What It Does

Performs a four-domain analysis of a Power BI semantic model:

| Domain | Sub-skill | What It Checks |
|--------|-----------|---------------|
| **A. Data Modeling** | `data-modeling/` | Star schema adherence, calculated tables/columns that should be pushed to Snowflake, numeric precision, auto date/time tables, missing metadata |
| **B. Relationships** | `data-modeling/` | Bi-directional cross-filtering, many-to-many joins, inactive relationships, referential integrity, relationships on calculated columns |
| **C. DAX Measures** | `dax-measures/` | Repeated aggregation logic, IF/SWITCH without .EAGER, CALCULATE overuse, format strings, time intelligence placement |
| **D. Power Query** | `power-query/` | M transforms that should live in Snowflake, custom SQL in Power Query, relative date filtering, ODBC vs native connector, Import vs DirectQuery sizing |
| **E. Performance / Security** | `performance-security/` | RLS in Power BI vs Snowflake row access policies, MEDIAN/DISTINCTCOUNT on large tables, visual count, cross-filtering, composite model patterns |

## Installation

```bash
cortex skill add /path/to/power-bi-cortex-code/powerbi-best-practices-analyzer
```

## Usage

### File-based analysis

```
> Analyze my Power BI file at ~/reports/sales-model.pbit
```

### MCP-based analysis (live model)

```
> Audit the model open in Power BI Desktop called "Sales Analytics"
```

### Fabric workspace model

```
> Analyze semantic model "Finance Model" in workspace "Finance Team"
```

## Output

A markdown report (`<filename>_bpa_report.md`) with:

- **Severity-ranked findings** (Critical / High / Medium / Low)
- **Summary scorecard** by category
- **Snowflake SQL/DDL** for every applicable finding (views, Dynamic Tables, row access policies, etc.)
- **Top 5 recommended actions** prioritized by impact

### Severity Guide

| Level | Meaning |
|-------|---------|
| CRITICAL | Incorrect results or severe performance degradation |
| HIGH | Significant performance impact or major architectural anti-pattern |
| MEDIUM | Best practice violation with moderate impact |
| LOW | Minor improvement, documentation, or maintenance issue |

## Skill Structure

```
powerbi-best-practices-analyzer/
  SKILL.md                    # Main skill (routing + report generation)
  data-modeling/SKILL.md      # Categories A + B checks
  dax-measures/SKILL.md       # Category C checks
  power-query/SKILL.md        # Category D checks
  performance-security/SKILL.md  # Category E checks
```

## References

- [Snowflake + Power BI Best Practices](https://medium.com/snowflake/snowflake-and-power-bi-best-practices-and-recent-improvements-183e2d970c0c)
- [Microsoft Power BI Guidance](https://learn.microsoft.com/en-us/power-bi/guidance/overview)
- [DirectQuery Model Guidance](https://learn.microsoft.com/en-us/power-bi/guidance/directquery-model-guidance)
- [Power BI Modeling MCP Server](https://github.com/microsoft/powerbi-modeling-mcp)
