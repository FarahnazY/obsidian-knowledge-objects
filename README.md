# From a Simple Note to a Knowledge Object

A hands-on Obsidian companion to Farahnaz Yazdani’s article. The question behind the exercise is simple. If a repair report mentions a **possible** cause, can we reuse its content without turning a hypothesis into a fact?

[Original note](00%20-%20Inbox/Knowledge%20and%20AI%20-%20Raw%20Note.md) · [Composite object KO-001](02%20-%20Knowledge%20Objects/KO-001%20-%20From%20Knowledge%20Management%20to%20AI%20Knowledge%20Engine.md) · [Concept index](06%20-%20Indexes/Knowledge%20Object%20Index.md)

```mermaid
flowchart TD
  KM["Knowledge Management"] -->|provides knowledge to| KE["Knowledge Engineering"]
  KE -->|can construct| KG["Knowledge Graph"]
  KE -->|supports| AI["AI Knowledge Engine"]
  KG -->|can supply structured knowledge to| AI
  AI -->|can use knowledge from| KM
```

## Try it in five minutes

1. Download the repository ZIP, extract it, and open the folder containing this README as a vault in [Obsidian](https://obsidian.md/). No community plugin is required for the core exercise.
2. Open **00 - Inbox** and read the four working definitions. Compare them with **KO-001** in **02 - Knowledge Objects** in Reading view. GitHub displays the underlying embed syntax.
3. In **01 - Concepts**, edit the Definition section of **Knowledge Graph**. Add “Each claim can link to its evidence.” Open KO-001 again. The embedded definition should reflect your edit while the original Inbox note stays unchanged. Undo the edit after the exercise.
4. Inspect the `can_construct` property in **Knowledge Engineering**. Compare it with the labeled arrow in **03 - Knowledge Maps**. Changing a property requires a separate update to the Canvas and diagram.
5. Search for `path:"02 - Knowledge Objects" [validation:pending]`. Expect one draft. What evidence would you need before marking it reviewed?

## Extend the example

Enable the core Templates plugin and set its folder to `99 - Templates`. Create a new note under **02 - Knowledge Objects**, run **Templates: Insert template**, choose **Knowledge Object Template** and replace KO-NEW with KO-002. Give it a new question and embed `![[Knowledge Graph#Definition]]`. Check how a single edit affects both objects.

The two index notes in **06 - Indexes** include static links. To run the live tables, install and enable Dataview from Community plugins. The queries use DQL only. No plugin code or personal workspace settings are bundled.

## Scope

The package illustrates a model under review. The vocabulary and examples are proposals. The metadata version does not freeze embedded content. Preserve a release snapshot to reproduce an earlier state.

## License

This project is licensed under the
Creative Commons Attribution 4.0 International (CC BY 4.0).

You are free to share and adapt the materials,
provided appropriate credit is given.

License: https://creativecommons.org/licenses/by/4.0/

[Earlier article](https://www.linkedin.com/pulse/beyond-product-reviews-knowledge-engineering-farahnaz-yazdani-stwwe/) · [Properties](https://obsidian.md/help/properties) · [Embeds](https://obsidian.md/help/embeds) · [Dataview](https://blacksmithgu.github.io/obsidian-dataview/)
