---
type: index
language: en
---

# Semantic Relations Index

| Subject | Predicate | Object |
|---|---|---|
| [[Knowledge Management]] | `provides_knowledge_to` | [[Knowledge Engineering]] |
| [[Knowledge Engineering]] | `can_construct` | [[Knowledge Graph]] |
| [[Knowledge Engineering]] | `supports` | [[AI Knowledge Engine]] |
| [[Knowledge Graph]] | `can_supply_structured_knowledge_to` | [[AI Knowledge Engine]] |
| [[AI Knowledge Engine]] | `can_use_knowledge_from` | [[Knowledge Management]] |

## Optional Dataview queries

```dataview
TABLE WITHOUT ID file.link AS "Subject", provides_knowledge_to AS "provides_knowledge_to", can_construct AS "can_construct", supports AS "supports", can_supply_structured_knowledge_to AS "can_supply_structured_knowledge_to", can_use_knowledge_from AS "can_use_knowledge_from"
FROM "01 - Concepts"
WHERE type = "concept"
SORT id ASC
```
