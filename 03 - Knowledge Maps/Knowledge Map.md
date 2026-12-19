---
type: map
language: en
---

# Knowledge Map

```mermaid
flowchart TD
  KM["Knowledge Management"] -->|provides knowledge to| KE["Knowledge Engineering"]
  KE -->|can construct| KG["Knowledge Graph"]
  KE -->|supports| AI["AI Knowledge Engine"]
  KG -->|can supply structured knowledge to| AI
  AI -->|can use knowledge from| KM
```

[[Knowledge Map.canvas|Open the editable Canvas]]

| Subject | Predicate | Object |
|---|---|---|
| [[Knowledge Management]] | `provides_knowledge_to` | [[Knowledge Engineering]] |
| [[Knowledge Engineering]] | `can_construct` | [[Knowledge Graph]] |
| [[Knowledge Engineering]] | `supports` | [[AI Knowledge Engine]] |
| [[Knowledge Graph]] | `can_supply_structured_knowledge_to` | [[AI Knowledge Engine]] |
| [[AI Knowledge Engine]] | `can_use_knowledge_from` | [[Knowledge Management]] |

The diagram and Canvas are manual snapshots of the properties.
