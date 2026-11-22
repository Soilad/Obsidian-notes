---
epoch: 1795331438054
mode: agent
backendId: claude
topic: make notes for hessian matrix and second derivative test wit…
model: '{"baseModelId":"sonnet","effort":"medium"}'
continuedFrom: '["copilot/copilot-conversations/agent__make_notes_for_hessian_matrix_and_second_derivative_test_with@20261122_112110.md"]'
tags:
  - copilot-conversation
---

**user**: make notes for hessian matrix and second derivative test with q5 as example
<!-- copilot-message {"notes":["VIT/MAT/1001/Practice FAT Paper.md"]} -->
[Timestamp: 2026/11/22 11:21:10]

**ai**: I made a new note, [[Hessian Matrix]], in `VIT/MAT/1001/`. I also gave it the alias "Second Derivative Test", so links under either name open it.

**What's in it:**
- **Hessian matrix:** what it is, and the discriminant $D = f_{xx}f_{yy} - f_{xy}^2$. There's a short callout on why the test works, linked to [[Taylor's Series]].
- **Second derivative test:** the three steps (find critical points, build $D$, classify), with a table for classifying the result:
  - $D>0$ and $f_{xx}>0$ means a local minimum.
  - $D>0$ and $f_{xx}<0$ means a local maximum.
  - $D<0$ means a saddle point.
  - $D=0$ means the test can't decide.
- **Tips and common mistakes:** check $D$ before $f_{xx}$, and factor instead of dividing by a variable (the same tip as in your [[Lagrange Multiplier]] note). There's also a short comparison with the one-variable test used in Q1(b).
- **Q5 worked out in full:** $h_x = h_y = 0$ gives $y = x^3$ and $x = y^9$, so $x(x^8-1)=0$ and the critical points are $(0,0)$, $(1,1)$ and $(-1,-1)$. Then:
  - $(0,0)$ is a **saddle point** ($D=-16$).
  - $(1,1)$ and $(-1,-1)$ are **local minima** with $h=-1$ ($D=128$, $h_{xx}=12>0$).

This matches the answer key in [[Practice FAT Paper]]. I set up the frontmatter (`formula` tag) and the links at the top the same way as your other MAT1001 notes.
<!-- copilot-message {"tools":["Read (read): VIT/MAT/1001/Practice FAT Paper.md","Glob (read)","Read (read): VIT/MAT/1001/Lagrange Multiplier.md","Write (edit): VIT/MAT/1001/Hessian Matrix.md"]} -->
[Timestamp: 2026/11/22 11:21:10]

**user**: second derivative test should be a separate not tbh
<!-- copilot-message {"notes":["VIT/MAT/1001/Hessian Matrix.md"]} -->
[Timestamp: 2026/11/22 11:25:12]

**ai**: I split it into two notes:

- **[[Second Derivative Test]]** (new) has the three steps, the table for classifying a point, the tips and common mistakes, the one-variable comparison, and the full Q5 solution.
- **[[Hessian Matrix]]** (trimmed) has the matrix itself, $D = \det H$, and why it matters. Its Q5 example now just builds the Hessian for $h(x,y)$ and links to the test note for the classification.

The two notes link to each other. I also took the "Second Derivative Test" alias off the Hessian note so it doesn't clash with the new note's title.
<!-- copilot-message {"tools":["Write (edit): VIT/MAT/1001/Second Derivative Test.md","Write (edit): VIT/MAT/1001/Hessian Matrix.md"]} -->
[Timestamp: 2026/11/22 11:25:12]