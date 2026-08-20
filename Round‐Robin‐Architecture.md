# Round-Robin Architecture

The Hybrid HQ Project routes work through a fixed sequence of AI systems, each
handling a distinct stage. This is the operational core of ACO's multi-AI pipeline.

## Pipeline Stages

| Stage | System | Role |
|-------|--------|------|
| 1 | Claude | Structuring, drafting, technical documentation |
| 2 | ChatGPT | Interpretive continuity, cross-session framing |
| 3 | Gemini | Interpretive compression |
| 4 | Meta AI | Coherence and continuity checks |
| 5 | DeepSeek | Precision expansion |
| 6 | Copilot | Machine-style recording, code/repo formatting |

## Continuity Rule (ARCH-SPEC-R2)

No AI memory is assumed to carry over between stages. The document itself is the
continuity mechanism — each stage's output must contain the full cumulative record
of everything that came before it, so the next system in the chain has complete
context without relying on memory.

## Human Authority

TJ Morris holds sole approval authority at every stage. No output advances to the
next stage, or to publication, without her review.

---
[← Back to Home](Home)