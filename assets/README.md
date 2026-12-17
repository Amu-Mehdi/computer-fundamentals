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

### Chapter 05 — Operating Systems
_All diagrams are written as Mermaid in `notes.md` and render directly on GitHub. Export to `assets/` only if needed for slides or PDFs._

| File | Description |
|---|---|
| `ch05-os-layers.svg` | User → programs → OS → hardware stack |
| `ch05-os-manager.svg` | Manager building: process, memory, file, device, security, UI |
| `ch05-os-families.svg` | Linux kernel → Android / distros; Darwin → macOS / iOS; NT → Windows |
| `ch05-kernel-vs-user-space.svg` | Sequence: app (user space) → kernel → disk → back to app |
| `ch05-process-vs-thread.svg` | Process with shared memory and threads vs another process with separate memory |
| `ch05-process-thread-table.svg` | Comparison table: memory, creation cost, failure impact |
| `ch05-memory-management.svg` | Two processes → main memory ↔ disk (virtual memory) |
| `ch05-file-management.svg` | Project folder → code folder, images folder → main file |
| `ch05-device-management.svg` | Program → OS → printer driver → printer |
| `ch05-gui-vs-cli.svg` | Same goal (make a folder) via GUI path vs CLI command |
| `ch05-boot-process.svg` | Power button → firmware → POST → boot disk → bootloader → kernel → services → login |
| `ch05-scheduling-states.svg` | State diagram: new → ready → running → waiting → finished |
| `ch05-scheduling-methods.svg` | FIFO, Round-Robin, Priority scheduling |
| `ch05-linux-distros.svg` | Decision tree: programming → Ubuntu; Windows-like → Mint; stay on Windows → VM/WSL |
| `ch05-deadlock.svg` | Two threads each holding one lock and waiting for the other |
| `ch05-multiuser-permissions.svg` | Administrator vs normal user access to system settings and home folder |
| `ch05-realtime-vs-distributed.svg` | Real-time OS (hard/soft) vs distributed OS (many computers, one view) |
| `ch05-double-click-sequence.svg` | Sequence: double-click → OS → disk → memory → scheduler → window opens |

### Chapter 06 — Computer Architecture
_All diagrams are written as Mermaid in `notes.md` and render directly on GitHub. Export to `assets/` only if needed for slides or PDFs._

| File | Description |
|---|---|
| `ch06-von-neumann-model.svg` | Shared memory holding both instructions and data |
| `ch06-fetch-decode-execute.svg` | The fetch → decode → execute cycle |
| `ch06-cpu-components.svg` | CPU with control unit, ALU, and registers |
| `ch06-system-components.svg` | Input → memory ↔ CPU → output overview |
| `ch06-three-buses.svg` | Data, address, and control buses side by side |
| `ch06-memory-read-sequence.svg` | Sequence: address → control "read" → data comes back |
| `ch06-isa-flow.svg` | Source code → compiler/interpreter → machine instructions → CPU |
| `ch06-load-add-store.svg` | `c = a + b` broken into LOAD, LOAD, ADD, STORE |
| `ch06-32-vs-64-bit.svg` | Address space and memory ceiling comparison |
| `ch06-32-vs-64-bit-tree.svg` | 32-bit vs 64-bit program compatibility tree |
| `ch06-x86-vs-arm.svg` | x86 vs ARM comparison table |
| `ch06-arm-advantages.svg` | Low power → longer battery → less heat → fanless |
| `ch06-harvard-model.svg` | Separate instruction and data memories and paths |
| `ch06-von-neumann-vs-harvard.svg` | Side-by-side comparison of the two models |
| `ch06-risc-vs-cisc.svg` | One CISC instruction vs several RISC instructions for the same job |
| `ch06-pipeline-table.svg` | Pipeline timing table for three instructions across five steps |
| `ch06-multicore.svg` | One big task split across four cores |
| `ch06-interrupt-sequence.svg` | Keyboard interrupt → CPU saves state → handler → resume |
| `ch06-polling-vs-interrupt.svg` | Polling loop vs interrupt-driven waiting |
| `ch06-specialized-chips.svg` | Decision tree: CPU, GPU, TPU, FPGA |
| `ch06-click-to-window.svg` | Full flow: click → interrupt → load → fetch → execute → window appears |
| `ch06-summary-card.svg` | Visual summary card of all key concepts |

### Chapter 07 — CPU
_All diagrams are written as Mermaid in `notes.md` and render directly on GitHub. Export to `assets/` only if needed for slides or PDFs._

| File | Description |
|---|---|
| `ch07-fetch-decode-execute.svg` | The fetch → decode → execute → store cycle |
| `ch07-cpu-three-team.svg` | Control Unit, ALU, and Registers inside the CPU |
| `ch07-clock-ticks.svg` | Clock ticks driving work steps |
| `ch07-clock-power-factors.svg` | Power per core = ticks per second × work per tick |
| `ch07-core-thread.svg` | 4 cores, 8 threads mapping |
| `ch07-cache-hierarchy.svg` | Registers → L1 → L2 → L3 → RAM → Disk |
| `ch07-cache-lookup-flow.svg` | Decision flow: L1? → L2? → L3? → RAM |
| `ch07-cpu-vs-gpu.svg` | CPU strong cores vs GPU many small cores |
| `ch07-cpu-name-decoder.svg` | Brand → tier → generation → model → suffix |
| `ch07-hyperthreading-gantt.svg` | One core with two threads timeline |
| `ch07-chip-manufacturing.svg` | Sand → silicon → wafer → lithography → cut → test → package |
| `ch07-thermal-throttling-loop.svg` | Heavy load → heat → throttle → cool → repeat |
| `ch07-double-click-flow.svg` | Double-click → load to RAM → threads → cache → CU → ALU → registers → memory |
| `ch07-memory-example-table.svg` | Example memory layout for 5 + 3 |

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