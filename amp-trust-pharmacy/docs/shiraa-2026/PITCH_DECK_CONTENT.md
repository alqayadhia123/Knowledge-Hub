# SHIRAA 2026 — Pitch deck content (8 slides)
**Project:** AMP-Trust Pharmacy  
**Track framing:** Work and Digital Economy  
**Hybrid positioning:** Research platform for biotechnology with a proposed SaaS / Enterprise model.

## Slide 1 — Project identity
**AMP-Trust Pharmacy**  
A research platform with a commercial direction for biotechnology.  
Initial peptide-sequence inspection • physicochemical descriptors • evidence traceability • optional descriptive AI explanation.  
Footer: Research prototype — not a diagnostic or therapeutic tool.

## Slide 2 — Problem
- Initial peptide-analysis workflows can require multiple tools and sources.
- Results may be difficult to trace to their method, source, or database version.
- Descriptive computational metrics can be mistakenly interpreted as proof of biological activity or safety.
**Opportunity:** organize initial computational inspection and make evidence boundaries explicit.

## Slide 3 — Target users and value
- Researchers and universities: repeatable initial analysis and clearer descriptor summaries.
- Biotechnology laboratories: consistent presentation and review of screening outputs.
- R&D teams: traceability and collaboration.
- Biotechnology companies: a digital workflow that may evolve into an institutional service.
The value proposition remains a hypothesis to validate with users.

## Slide 4 — Proposed solution
1. Input: normalize and validate a standard amino-acid sequence.
2. Calculate: molecular weight, theoretical pI, aromaticity, instability index, and GRAVY.
3. Evidence passport (planned): record source, method, version, and validation status.
4. Report (planned): present values, provenance, and limitations in a reviewable format.
**Current:** validation, calculation, and display. **Planned:** evidence passport and fuller exports.

## Slide 5 — Role of AI
**Deterministic layer — Biopython ProtParam**
- Runs in the application.
- Calculates descriptors from the sequence.
- Is not a language-model prediction.
**Optional interpretation — Cent AI**
- Intended to explain descriptors only.
- Current client payload contains descriptor values, not the peptide sequence.
- Last observed connection attempt returned HTTP 401; successful integration is not verified.
No antimicrobial activity, toxicity, safety, or therapeutic efficacy judgement is produced.

## Slide 6 — Trust and scientific boundaries
- Known: descriptive values calculated using a documented library.
- Not known: biological activity, toxicity, therapeutic safety, or clinical efficacy.
- Planned: traceable evidence records, database identifiers, versions, retrieval dates, and evidence status.
Principle: no traceable evidence, no unsupported claim. AI-generated text is not experimental evidence.

## Slide 7 — Business model and expected impact
**SaaS hypothesis:** limited free tier and paid researcher plans.  
**Enterprise hypothesis:** institutional workspaces and report management for labs/teams.  
**Expected impact:** less manual organization and more reviewable initial computational workflows.  
Pricing, willingness to pay, revenue, and market demand are not yet validated.

## Slide 8 — Roadmap and success measures
- Current prototype: sequence validation and five descriptive calculations.
- Evidence phase: traceable sources, evidence passport, report exports, automated tests.
- Evaluation phase: reference datasets, similarity-aware splits, and leakage prevention before any prediction-model claims.
- Commercial validation: user interviews and a small pilot.
Proposed measures: validation-test pass rate, descriptor agreement with independent calculations, evidence provenance coverage, secret-free repository, and successful pilot task completion.

## Speaker notes / disclosure
The prototype, Streamlit interface, Biopython calculations, and Cent AI client predate this hackathon preparation. Disclose these as prior work. Do not claim planned features as completed. The Cent AI integration is currently unverified due to the last observed HTTP 401 response.
