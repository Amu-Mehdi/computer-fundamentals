# 📁 assets

This folder holds images, diagrams, and other media used across the repository.

## Purpose
- Store screenshots
- Store diagrams (e.g., Mermaid exports, draw.io files)
- Store any other visual assets referenced in chapter READMEs

## Naming Convention
Use descriptive names that indicate the chapter and topic:

```
ch01-input-process-output.png
ch02-timeline-history.svg
ch03-motherboard-diagram.svg
ch07-cpu-pipeline.png
```

Format: `ch{NN}-{topic}.{ext}`

- `ch01` — two-digit chapter number
- `topic` — short kebab-case description
- `ext` — prefer `.svg` or `.png`

## How to Reference
From a chapter README, reference assets like this:

```markdown
![Input-Process-Output](../assets/ch01-input-process-output.png)
```

From the repository root README, use:

```markdown
![Timeline](../assets/ch02-timeline-history.svg)
```

## Chapter Asset Index

### Chapter 01 — Introduction to Computers
| File | Description |
|---|---|
| `ch01-input-process-output.png` | Diagram of input → process → output |
| `ch01-computer-types.svg` | Types of computers overview |

### Chapter 02 — History and Generations
| File | Description |
|---|---|
| `ch02-timeline-history.svg` | Timeline from abacus to modern AI |
| `ch02-five-generations.svg` | The five computer generations |
| `ch02-turing-machine.svg` | Turing machine components |
| `ch02-von-neumann-architecture.svg` | Stored-program architecture |
| `ch02-moore-law.svg` | Transistor count growth chart |

### Chapter 03 — Hardware
_To be added._

### Chapter 04 — Software
_To be added._

## Mermaid Diagrams

Most diagrams in this repository are written directly in Markdown using **Mermaid**. These do not need to be exported to `assets/` unless:

- You want a static image for a slide or PDF
- You need to embed the diagram outside GitHub (e.g., a blog post)
- The Mermaid syntax is too complex for GitHub rendering

When exporting a Mermaid diagram, name it following the convention above and add it to the Chapter Asset Index.

## Recommended Tools

| Tool | Use |
|---|---|
| [Mermaid Live Editor](https://mermaid.live) | Preview and export Mermaid diagrams |
| [draw.io](https://app.diagrams.net) | Freeform diagrams (save as `.drawio` + `.svg`) |
| [Excalidraw](https://excalidraw.com) | Hand-drawn style diagrams |

## Notes
- Prefer SVG or PNG for diagrams
- Keep file sizes small (under ~200 KB per image)
- Do not store large videos here; use external links instead
- Keep the Chapter Asset Index up to date when adding new files
- If a diagram exists as Mermaid in the chapter, no need to duplicate it here unless required