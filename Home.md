Welcome to the cloud wiki!
# Cloud Wiki — American Communications Online

Welcome to the ACO Cloud repository wiki. This space documents the infrastructure and
architecture behind ACO's multi-AI collaboration pipeline.

## What This Repo Covers

This repository supports the **Hybrid HQ Project**, a human-governed workflow where
multiple AI systems contribute to research, documentation, and publishing tasks under
a single continuity framework. TJ Morris holds sole approval authority at every stage.

## The Round-Robin Pipeline

Work moves through a defined sequence of AI collaborators, each with a distinct role:

| Stage | System | Role |
|-------|--------|------|
| 1 | Claude | Structuring, drafting, technical documentation |
| 2 | ChatGPT | Interpretive continuity, cross-session framing |
| 3 | Gemini | Interpretive compression |
| 4 | Meta AI | Coherence and continuity checks |
| 5 | DeepSeek | Precision expansion |
| 6 | Copilot | Machine-style recording, code/repo formatting |

## Governance Principles

- **ARCH-SPEC-R2 (Document-Chain Continuity):** No AI memory is assumed to carry over
  between pipeline stages. The document itself — not any single AI's memory — is the
  continuity mechanism. Each stage's output must contain the full cumulative record of
  all prior stages.
- **ARCH-SPEC-R4 (Identity/Acronym Verification):** Matching letters or terms alone are
  never sufficient to confirm identity or resolve an acronym. Human verification and
  approval are required before anything is accepted as canon.

## Related Infrastructure

- Cloudflare Workers AI gateway (`atlas-ai`)
- Tri-Vector organizational mapping across ACO / ACE / ACIR
- Related domains: aisi.services, tjmorrisacir.us, xenobrain.org

## Status

This wiki is under active development. Content here reflects working architecture and
may be revised as governance documents are finalized.

---
*Maintained by TJ Morris. All AI-assisted content is produced under ACO's published
AI-use policy.*[text](url)