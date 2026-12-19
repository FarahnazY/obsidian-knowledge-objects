---
type: index
language: en
---

# Knowledge Object Index

- [[KO-001 - From Knowledge Management to AI Knowledge Engine]]
- [[Knowledge Management]]
- [[Knowledge Engineering]]
- [[Knowledge Graph]]
- [[AI Knowledge Engine]]

## Optional Dataview queries

```dataview
TABLE WITHOUT ID file.link AS "Knowledge Object", id AS "ID", domain AS "Domain", version AS "Version", status AS "Status", validation AS "Validation"
FROM "02 - Knowledge Objects"
WHERE type = "knowledge-object"
SORT id ASC
```

```dataview
TABLE WITHOUT ID file.link AS "Concept", id AS "ID", domain AS "Domain", status AS "Status"
FROM "01 - Concepts"
WHERE type = "concept"
SORT id ASC
```

```dataview
TABLE WITHOUT ID file.link AS "Note", id AS "ID", validation AS "Validation"
FROM "01 - Concepts" OR "02 - Knowledge Objects"
WHERE validation = "pending"
SORT id ASC
```
