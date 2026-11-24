---
epoch: 1795508573697
mode: agent
backendId: claude
sessionId: "b1a2da91-4e75-41a6-b169-9d0d83131214"
topic: "add the formula for $e^xsinx$ and $e^xcosx$ integration in {…"
model: '{"baseModelId":"sonnet","effort":"medium"}'
tags:
  - copilot-conversation
usage: '{"usedTokens":44375,"contextWindow":1000000,"inputTokens":2,"outputTokens":298,"cacheReadTokens":42718,"cacheWriteTokens":1357,"updatedAt":1795508618031}'
---

**user**: add the formula for $e^xsinx$ and $e^xcosx$ integration in {VIT/MAT/1001} with the formula template
[Timestamp: 2026/11/24 13:52:53]

**ai**: 
[Timestamp: 2026/11/24 13:52:53]

**user**: continue
[Timestamp: 2026/11/24 13:53:18]

**ai**: I created `VIT/MAT/1001/Integration of e^x sinx and e^x cosx.md` from the Formula template. I haven't opened it in Obsidian.

It gives the general formulas for $\int e^{ax}\sin bx\,dx$ and $\int e^{ax}\cos bx\,dx$, then the $a=b=1$ case you asked for:
- $\int e^x\sin x\,dx=\frac{e^x}{2}(\sin x-\cos x)+C$
- $\int e^x\cos x\,dx=\frac{e^x}{2}(\sin x+\cos x)+C$

The note also has the parts-twice derivation, tips, uses and two worked examples. I checked the formulas by hand but didn't run anything.

I picked the filename and linked the note to `[[Fourier Series]]` myself. Tell me if you'd rather have a different name or link.
<!-- copilot-message {"tools":["Glob (read)","Read (read): Templates/Formula.md","Read (read): VIT/MAT/1001/Fourier Series.md","Grep (read): VIT/MAT/1001","Write (edit): VIT/MAT/1001/Integration of e^x sinx and e^x cosx.md"]} -->
[Timestamp: 2026/11/24 13:53:18]