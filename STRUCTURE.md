# Repository structure

This is a navigation guide to the repository's main entry points, not a
manifest of every source or generated metadata file. The project contains a
Laegna division-by-zero essay and a research collection connecting the 1908
*Kybalion* with later Laegna/SpiReason interpretations.

## Project root

| Path | Purpose |
|---|---|
| [README.md](./README.md) | Root introduction and the project's Laegna division-by-zero framing. Read it as the project's proposal, not as independent mathematical or physical validation. |
| [ChatGPT_FirstImpression.md](./ChatGPT_FirstImpression.md) | A long-form treatment of zero, infinity, logarithmic scales, and proposed Laegna interpretations. It includes both formal questions and speculative physical analogies; compare claims with the Kybalion evidence and testing guides before treating them as established science. |
| [Kybalion/](./Kybalion/) | Source materials, historical notes, connector data, and reader-facing essays about *The Kybalion* and Laegna/SpiReason. |
| [STRUCTURE.md](./STRUCTURE.md) | This file: a map of the files to seek first. |

## `Kybalion/`

### Source and orientation

| Path | Purpose |
|---|---|
| [README.md](./Kybalion/README.md) | Identifies the local 1908 edition, sets source/licensing cautions, and indexes the main essays. |
| [Kybalion.pdf](./Kybalion/Kybalion.pdf) | Local scan of the primary book. Prefer it when checking exact wording or page appearance. |
| [AiLysis/](./Kybalion/AiLysis/) | Search and machine-accessibility materials for the book: OCR, page-number metadata, descriptive metadata, and OCR page formats. Start at its [README](./Kybalion/AiLysis/README.md); use the [searchable OCR](./Kybalion/AiLysis/kybalionstudyofh00init_djvu.txt) to find passages, then verify quotations against the PDF. |

### Reader-facing documents

| Path | Purpose |
|---|---|
| [Kybalion - Reader Guide.md](./Kybalion/Kybalion%20-%20Reader%20Guide.md) | Suggested reading paths, glossary, exercises, claim-reading method, and documented limits. |
| [Kybalion - SpiReason Comments.md](./Kybalion/Kybalion%20-%20SpiReason%20Comments.md) | Human-readable map of the Laegna/SpiReason connections and their evidence boundaries. |
| [Kybalion - Commentary Critics.md](./Kybalion/Kybalion%20-%20Commentary%20Critics.md) | Criticism of dated explanatory claims, while distinguishing those from the source text and its historical interest. |
| [Kybalion - AI Commentaries.md](./Kybalion/Kybalion%20-%20AI%20Commentaries.md) | Scientific context, evidence labels, and questions for evaluating or testing proposed connections. |
| [Spheres.md](./Kybalion/Spheres.md) | A bounded Laegna scale/octave analogy, with selected source material and cautions against treating analogy as validated physics. |
| [Modernism In Kybalion.md](./Kybalion/Modernism%20In%20Kybalion.md) | Chapter VIII's flexible plane taxonomy, scope-count comparisons, and guidance for refining abstractions without reifying them. |

### Connector and research data

| Path | Purpose |
|---|---|
| [Connectors/README.md](./Kybalion/Connectors/README.md) and [README.json](./Kybalion/Connectors/README.json) | Overview of the human–AI connector and its evidence labels. |
| [Connectors/InitTask.md](./Kybalion/Connectors/InitTask.md) | Original task brief. It is intentionally not named `InitTaskDone.md`: the broad research scope is not fully exhausted. |
| [Connectors/TaskListDone.md](./Kybalion/Connectors/TaskListDone.md) | Task ledger, source-search criteria, connector workflow, research links, outputs, and remaining work. |
| [Connectors/research-notes.md](./Kybalion/Connectors/research-notes.md) and [research-notes.json](./Kybalion/Connectors/research-notes.json) | Durable source trail, chapter/page map, representative search results, methodological decisions, and coverage limits. |
| [Connectors/topics.md](./Kybalion/Connectors/topics.md) and [topics.json](./Kybalion/Connectors/topics.json) | Topic-by-topic links between the book and later Laegna/SpiReason readings. Keep the Markdown and JSON entries synchronized. |
| [Connectors/claims-and-tests.md](./Kybalion/Connectors/claims-and-tests.md) and [claims-and-tests.json](./Kybalion/Connectors/claims-and-tests.json) | Claim register separating textual statements, interpretations, analogies, hypotheses, and evidence requirements. |
| [Connectors/Classic/](./Kybalion/Connectors/Classic/) | Curated first-mention and historical-milestone material. Start with its [README](./Kybalion/Connectors/Classic/README.md) and [first-mentions.md](./Kybalion/Connectors/Classic/first-mentions.md); the records do not claim exhaustive priority research. |

## Suggested routes

- **Check the source:** open the [PDF](./Kybalion/Kybalion.pdf), search the
  [OCR](./Kybalion/AiLysis/kybalionstudyofh00init_djvu.txt), and confirm the
  result against the page image.
- **Understand the relationship:** read the
  [connector overview](./Kybalion/Connectors/README.md), then its
  [research notes](./Kybalion/Connectors/research-notes.md),
  [topic map](./Kybalion/Connectors/topics.md), and
  [claims register](./Kybalion/Connectors/claims-and-tests.md).
- **Read as a person:** start with the
  [Reader Guide](./Kybalion/Kybalion%20-%20Reader%20Guide.md), then select the
  [SpiReason comments](./Kybalion/Kybalion%20-%20SpiReason%20Comments.md),
  [critics](./Kybalion/Kybalion%20-%20Commentary%20Critics.md),
  [AI commentary](./Kybalion/Kybalion%20-%20AI%20Commentaries.md),
  [Spheres](./Kybalion/Spheres.md), or
  [Modernism article](./Kybalion/Modernism%20In%20Kybalion.md).
- **Continue the research:** read the original [task](./Kybalion/Connectors/InitTask.md)
  alongside its [completion ledger](./Kybalion/Connectors/TaskListDone.md).

## Reading the evidence

The collection deliberately distinguishes what the 1908 book says, what a
later author proposes, what follows from a mathematical definition, and what
has been measured independently. A cited source or a valid mathematical
derivation does not automatically establish a physical interpretation.
Research coverage and known gaps are recorded in the connector's
[research notes](./Kybalion/Connectors/research-notes.md).
