# Power BI Reverse Engineer

A [Cortex Code](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code) skill that converts a Power BI semantic model into a [Snowflake Semantic View](https://docs.snowflake.com/en/user-guide/views-semantic/overview) with complete DDL output.

## What It Does

1. **Extracts** the full semantic model from a `.pbit`/`.pbix` file or a live Power BI model via the [Power BI Modeling MCP Server](https://github.com/microsoft/powerbi-modeling-mcp)
2. **Analyzes** Power Query M expressions to identify source tables, data sources, and transformations
3. **Maps** DAX measures to SQL metrics (simple aggregations, ratios, time intelligence patterns)
4. **Generates** a single `.sql` file containing all database objects and the `CREATE SEMANTIC VIEW` DDL

## Installation

```bash
cortex skill add /path/to/power-bi-cortex-code/powerbi-reverse-engineer
```

## Usage

### File-based reverse engineering

```
> Convert ~/reports/sales.pbit to a semantic view in ANALYTICS_DB.REPORTING
```

### MCP-based reverse engineering (live model)

```
> Reverse engineer the model open in Power BI Desktop called "Customer 360"
```

### Fabric workspace model

```
> Convert semantic model "Finance Reporting" from workspace "Corp Finance" to FINANCE_DB.SEMANTIC_LAYER.FINANCE_SV
```

## Output

A single `.sql` file with three sections:

### Section 1: Supporting Database Objects

- Date dimension tables (converted from DAX `CALENDAR`)
- Helper views for materialized FK columns
- **Power Query transformation views/Dynamic Tables** that replicate M expression logic in Snowflake SQL

### Section 2: Semantic View DDL

```sql
CREATE OR REPLACE SEMANTIC VIEW <db>.<schema>.<name>
  TABLES (...)
  RELATIONSHIPS (...)
  FACTS (...)
  DIMENSIONS (...)
  METRICS (...)
  COMMENT = '...'
  AI_SQL_GENERATION '...'
  AI_QUESTION_CATEGORIZATION '...'
;
```

### Section 3: Unconverted Items

DAX measures that could not be automatically converted, documented with the original DAX expression and reason.

## DAX Conversion Coverage

| DAX Pattern | Conversion |
|-------------|-----------|
| Simple aggregations (SUM, COUNT, AVG, MIN, MAX) | Converted to SQL metrics |
| DIVIDE | Converted to DIV0(...) |
| DISTINCTCOUNT | Converted to COUNT(DISTINCT ...) |
| Year-over-year (SAMEPERIODLASTYEAR) | Converted with date filter logic |
| Period wrappers (MTD/QTD/YTD) | Documented in AI_SQL_GENERATION |
| Rolling calculations (DATESINPERIOD) | Documented in AI_SQL_GENERATION |
| Display/formatting (FORMAT, UNICHAR) | Skipped (UI-only) |
| Complex DAX (CALCULATETABLE, SUMMARIZE) | Best-effort conversion or documented for manual review |

## Power Query Transformation Mapping

The skill identifies M expression transformations and maps them to Snowflake objects:

| M Pattern | Snowflake Object |
|-----------|-----------------|
| `Table.SelectRows` | `WHERE` clause in a VIEW |
| `Table.AddColumn` | Computed column in a VIEW |
| `Table.RenameColumns` | `AS` alias in a VIEW |
| `Table.Group` | `GROUP BY` in a DYNAMIC TABLE |
| `Table.Join` / `Table.NestedJoin` | `JOIN` in a VIEW or DYNAMIC TABLE |
| `Value.NativeQuery` | SQL used directly (reviewed for Snowflake compatibility) |

## References

- [Snowflake Semantic Views](https://docs.snowflake.com/en/user-guide/views-semantic/overview)
- [Cortex Analyst](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst/cortex-analyst)
- [Power BI Modeling MCP Server](https://github.com/microsoft/powerbi-modeling-mcp)
