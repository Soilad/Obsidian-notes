---
epoch: 1796241636729
mode: agent
backendId: claude
sessionId: "2fb4d0dc-574b-49fd-8b23-a89cd75b53c1"
topic: "make a markdown of all the most reoccuring formulas for mode…"
model: '{"baseModelId":"opus","effort":"high"}'
tags:
  - copilot-conversation
usage: '{"usedTokens":238849,"contextWindow":1000000,"inputTokens":2,"outputTokens":8,"cacheReadTokens":238513,"cacheWriteTokens":326,"updatedAt":1796242214776}'
---

**user**: make a markdown of all the most reoccuring formulas for modern physics pyqs
[Timestamp: 2026/12/03 01:30:36]

**ai**: Your past papers are scanned PDFs (no text layer), so I'm reading the page images to tally which formulas come up most.(5) turned out to be a duplicate of (1). Checking the remaining big files for duplicates before reading further.Done reading all 13 PDFs (about 69 unique papers, since two files were exact duplicates). Checking a couple of your existing notes so the sheet uses the same notation.Writing the sheet now.Three wikilinks ended up inside math blocks, where they won't render as links. Fixing those.I made [[PYQ Formula Sheet]] in `VIT/PHY/1008/`. It ranks formulas by how many past papers used them.

**Source:** I read all 13 PDFs in `PYQs/`. They're scanned images, so I read them page by page. That came to about 69 unique CAT and FAT papers from Fall 2021-22 to Winter 2022-23. Two files are exact copies: `PHY1008 (5)` is the same as `(1)`, and `(13)` is the same as `(3)`. The counts are my own tally, so treat them as roughly right, give or take a couple.

**Most repeated (20+ papers each):**
- Particle in a box, $E_n = \frac{n^2h^2}{8mL^2}$ (~35, most common overall)
- $M = \chi H$, $B = \mu_0(H+M)$, $\mu_r = 1+\chi$ (~30, almost every FAT Q5)
- Newton's rings (~27)
- de Broglie wavelength (~24)
- Uncertainty principle (~21)
- Group/phase velocity (~21). Two cases come back again and again: ripples give $v_g = \frac32 v_p$ and gravity waves give $v_g = \frac12 v_p$.
- Grating equation (~20)
- Conductivity $\sigma = e(n\mu_e + p\mu_h)$ (~20)

The sheet also covers the 10–20 tier and the less common ones, organised by module. Each section links to your existing notes, and I checked that every link opens a real note. I added shortcuts too, like $E_1 \approx 37.7/L^2$ eV with $L$ in Å, and the phase-reversal trap in thin-film questions.

**Error in your notes:** [[Group Velocity]] and [[Random ahh formulas]] say $v_g = 1.6\,v_p$. For ripples it should be $v_g = 1.5\,v_p$. I flagged this in the sheet but didn't change those notes.

**Exam pattern** (also at the top of the sheet):
- **CAT-1:** interference and diffraction
- **CAT-2:** one resolving-power or grating question, then quantum
- **FAT:** Q1 is the particle in a box, Q2–Q4 are semiconductors, Q5–Q6 are magnetism
<!-- copilot-message {"tools":["Bash (execute)","Read (read): VIT/PHY/1008/PYQs/PHY1008 (2).pdf","Read (read): VIT/PHY/1008/PYQs/PHY1008 (7).pdf","Read (read): VIT/PHY/1008/PYQs/PHY1008 (10).pdf","Read (read): VIT/PHY/1008/PYQs/PHY1008 (11).pdf","Read (read): VIT/PHY/1008/PYQs/PHY1008-1.pdf","Read (read): VIT/PHY/1008/PYQs/PHY1008 (8).pdf","Read (read): VIT/PHY/1008/PYQs/PHY1008 (9).pdf","Read (read): VIT/PHY/1008/PYQs/PHY1008 (1).pdf","Read (read): VIT/PHY/1008/PYQs/PHY1008 (5).pdf","Read (read): VIT/PHY/1008/PYQs/PHY1008 (12).pdf","Read (read): VIT/PHY/1008/PYQs/PHY1008 (3).pdf","Read (read): VIT/PHY/1008/PYQs/PHY1008.pdf","Write (edit): VIT/PHY/1008/PYQ Formula Sheet.md","Edit (edit): VIT/PHY/1008/PYQ Formula Sheet.md"]} -->
[Timestamp: 2026/12/03 01:30:36]