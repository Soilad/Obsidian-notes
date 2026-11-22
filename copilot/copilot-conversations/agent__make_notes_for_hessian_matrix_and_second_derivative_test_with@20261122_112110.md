---
epoch: 1795326670979
mode: agent
backendId: claude
sessionId: "70e0521a-aeea-402c-9a59-8dc0e69212a0"
topic: "make notes for hessian matrix and second derivative test wit…"
model: '{"baseModelId":"sonnet","effort":"medium"}'
tags:
  - copilot-conversation
usage: '{"usedTokens":52110,"contextWindow":1000000,"inputTokens":2,"outputTokens":266,"cacheReadTokens":50683,"cacheWriteTokens":1159,"updatedAt":1795331315681}'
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

**user**: we also dont have beta and gamma functions
<!-- copilot-message {"notes":["VIT/MAT/1001/Practice FAT Paper.md"]} -->
[Timestamp: 2026/11/22 12:38:18]

**ai**: I removed Beta and Gamma from the practice paper. They were only used in Q8(b), and no other note mentions them.

- **[[Practice FAT Paper]]:** Q8(b) is still the integral $\int_0^{\pi/2}\sin^5\theta\cos^3\theta\,d\theta$. It now says to use the substitution $u=\sin\theta$ instead of Beta/Gamma. The answer key is updated to match: $\int_0^1 u^5(1-u^2)\,du = \tfrac16-\tfrac18 = \tfrac1{24}$, the same value as before.
- **[[Deleted syllabus]]:** I added "beta and gamma functions" to the list, so future questions skip them.

I didn't touch your edits to [[Second Derivative Test]].
<!-- copilot-message {"tools":["Read (read): VIT/MAT/1001/Deleted syllabus.md","Grep (read): VIT/MAT/1001","Edit (edit): VIT/MAT/1001/Practice FAT Paper.md","Edit (edit): VIT/MAT/1001/Deleted syllabus.md"]} -->
[Timestamp: 2026/11/22 12:38:18]