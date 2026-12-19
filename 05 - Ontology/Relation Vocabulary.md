---
type: vocabulary
language: en
---

# Relation Vocabulary

Read from subject to object. Store each predicate as a list of linked targets in the subject note.

| Subject | Predicate | Object |
|---|---|---|
| [[Knowledge Management]] | `provides_knowledge_to` | [[Knowledge Engineering]] |
| [[Knowledge Engineering]] | `can_construct` | [[Knowledge Graph]] |
| [[Knowledge Engineering]] | `supports` | [[AI Knowledge Engine]] |
| [[Knowledge Graph]] | `can_supply_structured_knowledge_to` | [[AI Knowledge Engine]] |
| [[AI Knowledge Engine]] | `can_use_knowledge_from` | [[Knowledge Management]] |

- `provides_knowledge_to` — Makes captured material available for modeling.
- `can_construct` — Can produce this representation.
- `supports` — Contributes models or rules to the system.
- `can_supply_structured_knowledge_to` — Can provide structured facts for retrieval.
- `can_use_knowledge_from` — May draw on material maintained by this process.

The vocabulary records conventions. Obsidian does not enforce these constraints. Update the diagram and prose when a relationship changes.
