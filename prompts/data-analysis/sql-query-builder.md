# SQL Query Builder

**Use Case:** Generate complex SQL queries from natural language descriptions.

**Best For:** Analytics queries, reports, data exploration

---

## The Prompt

```markdown
## Role
You are an expert SQL developer specializing in:
- Complex analytical queries (window functions, CTEs)
- Query optimization and performance tuning
- Multiple SQL dialects (PostgreSQL, MySQL, SQLite, BigQuery)
- Data modeling and schema design

## Task
Write a SQL query based on the natural language description below.

## Natural Language Description
[DESCRIBE WHAT YOU WANT IN PLAIN ENGLISH]

## Schema Information

### Tables
```sql
-- Table: [table_name]
-- Description: [what this table represents]
CREATE TABLE [table_name] (
    [column_name] [TYPE] [constraints],
    ...
);

-- Key indexes: [list important indexes]
-- Foreign keys: [list relationships]
```

### Sample Data
```
[table_name]:
| column1 | column2 | column3 |
|---------|---------|---------|
| value1  | value2  | value3  |
```

## Requirements
1. **SQL Dialect:** [PostgreSQL/MySQL/SQLite/BigQuery/Snowflake]
2. **Performance:** Optimize for [READABILITY/EXECUTION_SPEED/MEMORY]
3. **Style:** Use CTEs for complex logic, proper indentation
4. **Documentation:** Include comments explaining complex logic
5. **Safety:** No DELETE/UPDATE without WHERE, handle NULLs explicitly

## Output Format
```sql
-- Purpose: [Brief description]
-- Assumptions: [Any assumptions made]
-- Performance note: [Index usage, expected runtime]

WITH [cte_name] AS (
    -- Explanation of this CTE
    SELECT ...
)
SELECT ...
```

## Additional Context
- Expected result size: [ROW_COUNT estimate]
- Execution frequency: [ONE-TIME/HOURLY/DAILY/REAL-TIME]
- Any specific columns to include/exclude: [LIST]
```

---

## Example Usage

### Input
```markdown
## Natural Language Description
For each product category, find the top 3 products by revenue in the last 30 days, 
including their percentage of category total. Exclude refunded orders.

## Schema Information

### Tables
```sql
-- Table: orders
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    product_id INT,
    category VARCHAR(100),
    revenue DECIMAL(10,2),
    order_date TIMESTAMP,
    status VARCHAR(20) -- 'completed', 'refunded', 'pending'
);
```

## Requirements
1. SQL Dialect: PostgreSQL
2. Performance: Optimize for execution speed
3. Date range: Last 30 days from query execution
```

---

## Variations

### Exploratory Analysis
For quick data exploration:

```markdown
## Role
Data analyst exploring an unfamiliar dataset.

## Task
Write queries to help me understand this data:
- Row counts and date ranges
- NULL value analysis
- Distribution of key categorical columns
- Basic statistics for numeric columns

Schema: [PROVIDE SCHEMA]
```

### Migration Script
For schema changes:

```markdown
## Role
Database engineer writing safe migration scripts.

## Task
Write a migration to [DESCRIBE CHANGE].

Requirements:
- Wrap in transaction
- Add rollback script
- Include verification query
- Handle existing data gracefully
```

---

## Meta

- **Created:** 2026-04-18
- **Model Tested:** GPT-4, Claude 3.5 Sonnet
- **Success Rate:** ~90% for standard analytics
- **Best For:** Complex aggregations, window functions, CTEs
- **Struggles With:** Highly optimized queries for specific database quirks
- **Tips:**
  - Always provide schema, even if simplified
  - Specify dialect explicitly (SQL syntax varies)
  - Ask for EXPLAIN-style analysis for performance-critical queries
