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
_All diagrams are written as Mermaid in `notes.md` and render directly on GitHub. Export to `assets/` only if needed for slides or PDFs._

| File | Description |
|---|---|
| `ch03-hardware-overview.svg` | Input → CPU ↔ RAM ↔ Storage → Output cycle |
| `ch03-input-output-flow.svg` | User ↔ computer input/output flow |
| `ch03-motherboard-components.svg` | Motherboard parts (socket, RAM slots, PCIe, chipset, etc.) |
| `ch03-psu-power-flow.svg` | City power → PSU → motherboard, GPU, disks |
| `ch03-boot-sequence.svg` | Power button → BIOS/UEFI → POST → OS → login |
| `ch03-cooling-chain.svg` | CPU → thermal paste → heatsink → fan → outside air |
| `ch03-assembly-steps.svg` | Eight assembly steps in order |
| `ch03-run-program-sequence.svg` | Sequence diagram: click Run → output on monitor |

### Chapter 04 — Software
_All diagrams are written as Mermaid in `notes.md` and render directly on GitHub. Export to `assets/` only if needed for slides or PDFs._

| File | Description |
|---|---|
| `ch04-software-vs-hardware.svg` | Flow: user → software → hardware → result → back to user |
| `ch04-system-vs-application.svg` | Layered stack: user → application → system software → drivers → hardware |
| `ch04-firmware-vs-driver.svg` | Firmware inside the part vs driver inside the OS |
| `ch04-boot-sequence.svg` | Power button → firmware → hardware check → boot device → OS → drivers → apps |
| `ch04-driver-translation.svg` | OS ("print!") → driver (translator) → printer ("ok!") |
| `ch04-utility-tools.svg` | Utility toolbox: antivirus, compressor, backup, disk cleaner, task manager |
| `ch04-install-update-uninstall.svg` | Download → install → use → update loop / uninstall |
| `ch04-license-decision-tree.svg` | Source open? → open source / paid? → commercial / free / trial |
| `ch04-open-source-families.svg` | Open source split: permissive (MIT, Apache, BSD) vs copyleft (GPL) |
| `ch04-web-app-sequence.svg` | Sequence: user → browser → server → database → back to user |
| `ch04-versioning-parts.svg` | Version 2.5.3 broken into major . minor . patch |
| `ch04-compiler-vs-interpreter.svg` | Source code → compiler (before run) / interpreter (while running) → execute |
| `ch04-sdlc-cycle.svg` | Requirements → design → implementation → testing → release → maintenance → loop |
| `ch04-copyright-flow.svg` | Creator → copyright holder → license → user |
| `ch04-day-in-the-life.svg` | Power on → firmware → OS → drivers → editor → code → license check → release 1.0.0 → maintain |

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