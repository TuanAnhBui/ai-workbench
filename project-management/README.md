# Project Management — 21-Day AI Workbench Mission Control

Two **100% offline, zero-CDN** HTML apps that share the same browser `localStorage` progress state (double-click either file in Chrome or Edge on Windows or Mac):

1. **`workbench-dashboard.html`** — **Daily Execution & Progress Tracker** (C4 Zoom `L0 → L1 → L2 → Expand All`, clickable Day `1–21` pills, `YOU` vs. `AGENT` task checklists, unlocked capabilities, skills, copyable test packs, and JSON progress Export/Import).
2. **`architecture-graph.html`** — **ADR & Architecture Review Board (ARB) Directed Graph** (interactive SVG node-and-arrow diagram with 4 trust-zone boundaries, red dashed Docker sandbox security cage, C4 Zoom `L0 → L1 → Full L2`, 3 one-click ARB flow traces, **synced green completion status**, and **1-click Export SVG / Print PDF** for ADRs, Confluence, and review-board slides).

## Features
- **3-Level C4 Zoom (`L0 Big Picture` → `L1 Pillar Components` → `L2 Deep Architecture` + `Expand All`):** Start simple with 4 plain-language pillars on Day 1, zoom into any box as you build it, and expand the full production architecture as you progress toward Day 21.
- **One-Click Day Selection (`Day 1` – `Day 21`):** Instantly highlights the architecture boxes built on that day (toggle between **`Only Day X`** and **`Cumulative Up to Day X`**).
- **Progress Tracking & Standard Status Colors:**
  - **Green** = Completed
  - **Amber** = Partially built / In progress
  - **Blue Ring** = Active selected day's build target
  - **Muted** = Upcoming
- **Per-Day Capabilities, Skills & Test Packs:** Every day displays its plain-language objective, clickable `YOU (Manual)` vs. `AGENT` task checklist, unlocked capabilities, recommended skills (`grill-me`, `workbench-task-runner`, `tdd`, `workbench-adversarial-review`), and copyable verification test commands.
- **Persistent Progress (`localStorage` + JSON Backup):** Checkmarks save automatically in your browser. Use **Export JSON / Import JSON** to back up snapshots (e.g., `progress-snapshot.json`) or transfer progress between machines.
