# Composite Index Investigation Notes

## Query Investigated

```sql
SELECT *
FROM employees
WHERE department = 'Sales'
  AND salary > 50000;
```

## Original Index

```sql
CREATE INDEX idx_salary_department ON employees(salary, department);
```

This index was present in the schema but did not help this query pattern enough as data grew.

## Issue Observed

- `EXPLAIN ANALYZE` showed planner behavior consistent with poor index utilization for this filter pattern.
- The leading index column (`salary`) was not aligned with the equality-first access path on `department`.
- Result: higher scan cost and slower execution as row count increased.

## Incorrect Index Experiment

The index above (`salary, department`) was treated as the ineffective ordering case for this workload.
Even with both columns included, ordering prevented efficient filtering for the dominant predicate pattern.

## Fixed Index

```sql
DROP INDEX IF EXISTS idx_salary_department;
CREATE INDEX idx_department_salary ON employees(department, salary);
```

## Why the Fix Works

- Composite indexes follow the **left-most prefix rule**.
- With `(department, salary)`, PostgreSQL can quickly narrow rows by `department = 'Sales'` first, then apply `salary > 50000`.
- This reduces scanned rows and improves plan cost and execution time.

## Performance Improvement Summary

- Better planner alignment with query predicates.
- Lower I/O and fewer tuples visited for common reporting filters.
- More stable performance as table size increases.