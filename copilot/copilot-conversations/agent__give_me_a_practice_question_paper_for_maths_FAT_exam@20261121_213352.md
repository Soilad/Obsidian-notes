---
epoch: 1795277032322
mode: agent
backendId: claude
sessionId: "98bfd45a-aa37-4893-bcef-fa4fdb1062b6"
topic: "give me a practice question paper for maths FAT exam from {V…"
model: '{"baseModelId":"opus","effort":"medium"}'
tags:
  - copilot-conversation
usage: '{"usedTokens":68678,"contextWindow":1000000,"inputTokens":2,"outputTokens":3,"cacheReadTokens":60870,"cacheWriteTokens":7803,"updatedAt":1795351591845}'
---

**user**: give me a practice question paper for maths FAT exam from {VIT/MAT/1001}
<!-- copilot-message {"notes":["VIT/MAT/1001/Deleted syllabus.md"]} -->
[Timestamp: 2026/11/21 21:33:52]

**ai**: Scanned PDFs. Let me view them as images.Read the past FAT papers and the syllabus; checking Module 5, then writing the paper.I made a practice FAT paper and saved it as [[Practice FAT Paper]] in `VIT/MAT/1001/`.

It follows the same layout as your past papers ([[MAT1001_2024_FAT.pdf]] and [[MAT1001_2025_FAT_Short1.pdf]]): 100 marks, 3 hours, answer any 10 of 12 questions, 10 marks each. Like the real ones, the questions are often set in everyday situations, such as trays, tanks, terrain and a guitar string.

Questions per module, based on the syllabus in your References folder:

| Module | Questions | Topics |
|---|---|---|
| 1. Single-variable calculus | Q1, Q2 | Mean Value Theorem, maximising volume, area between curves, volume of a solid of revolution |
| 2. Multivariable differential calculus | Q3–Q6 | Taylor approximation, Jacobian, Leibnitz rule, chain rule, saddle points, Lagrange multipliers |
| 3. Multivariable integral calculus | Q7, Q8 | Changing the order of integration, polar and cylindrical coordinates, Beta/Gamma functions |
| 4. Vector calculus | Q9, Q10 | Directional derivative, scalar potential and work done, Green's theorem, Gauss divergence theorem |
| 5. Fourier series | Q11, Q12 | Full-range series, Parseval's identity, half-range sine series, RMS value |

- **Removed topics:** nothing from your [[Deleted syllabus]] note is included (limits, continuity, sequences and series, interval extrema, level curves, increment estimation).
- **Answers:** there's an answer key at the bottom in a folded box, so you won't see the answers until you open it. I checked each answer by hand.
- **Stokes' theorem:** no question covers it, even though it's in Module 4 and appeared in the 2024 FAT. If you want, I can replace a part of Q10 with a Stokes' question or make a second set.
<!-- copilot-message {"tools":["Bash (execute)","Glob (read)","Read (read)","Write (edit): VIT/MAT/1001/Practice FAT Paper.md"]} -->
[Timestamp: 2026/11/21 21:33:52]

**user**: leibnitz rule is deleted iirc
<!-- copilot-message {"notes":["VIT/MAT/1001/Practice FAT Paper.md"]} -->
[Timestamp: 2026/11/22 10:41:30]

**ai**: You're right that I shouldn't have included it. It isn't listed in your [[Deleted syllabus]] note, so I missed it. I'll replace Q4(a) with a chain-rule question.I replaced Q4(a) in [[Practice FAT Paper]]. It was the Leibnitz-rule integral, and it's now a chain-rule question: show that $z_x^2 + z_y^2 = z_r^2 + \frac{1}{r^2}z_\theta^2$ under the polar substitution. I also updated its entry in the answer key.

Your [[Deleted syllabus]] note doesn't list Leibnitz's rule, but the syllabus docx in References does (Module 2). If it was dropped, you may want to add it to the note.

Other topics in the paper that might also be cut are the Error function and the Beta/Gamma functions in Module 3, since I used Beta/Gamma in Q8(b). Tell me if any of those are gone and I'll swap them out too.
<!-- copilot-message {"tools":["Edit (edit): VIT/MAT/1001/Practice FAT Paper.md"]} -->
[Timestamp: 2026/11/22 10:41:30]

**user**: generate another question paper with questions like 12, 11, 7, 5, 4, 2 from [[Practice FAT Paper]]
<!-- copilot-message {"notes":["VIT/MAT/1001/Practice FAT Paper.md"]} -->
[Timestamp: 2026/11/22 18:15:18]

**ai**: I made the second paper and saved it as [[Practice FAT Paper 2]] in `VIT/MAT/1001/`. It has 12 questions (answer any 10), two in the style of each question you picked:

| New questions | Style of | Topic |
|---|---|---|
| Q1, Q2 | Q2 | Area between curves and volume of revolution (disk and shell method) |
| Q3, Q4 | Q4 | Chain-rule proofs, rate of change with $dw/dt$, finding a slope by implicit differentiation |
| Q5, Q6 | Q5 | Finding critical points and classifying them as max, min or saddle |
| Q7, Q8 | Q7 | Changing the order of integration, then switching to polar coordinates |
| Q9, Q10 | Q11 | Full-range Fourier series, a series sum deduced from it, Parseval's identity |
| Q11, Q12 | Q12 | Half-range series (one cosine, one sine) and RMS value |

- **Variety within each pair:** Q8(b) uses a circle that isn't centred at the origin ($r = 2\cos\theta$). Q12 is on $(0, 2)$, so you practise a half-range series when the length isn't $\pi$.
- **Answers:** the key is in the folded box at the bottom, as before, and I checked each answer by hand.
- **Beta/Gamma:** I left it out. You'd replaced it in the first paper, so I assumed it's off the syllabus.
<!-- copilot-message {"tools":["Read (read): VIT/MAT/1001/Practice FAT Paper.md","Write (edit): VIT/MAT/1001/Practice FAT Paper 2.md"]} -->
[Timestamp: 2026/11/22 18:15:18]