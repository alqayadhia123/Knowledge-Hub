# AMP-Trust Pharmacy — Project Definition Canvas
## SHIRAA 2026 | Hybrid research and commercial direction

**Project identity:** AMP-Trust Pharmacy  
**Product direction:** AMP-Trust BioScreen (proposed product label; retain the registered hackathon project name unless the platform permits a formal change).  
**Sector framing:** Biotechnology research platform with a proposed SaaS / Enterprise business model. The team's registered track remains **Work and Digital Economy**; biotechnology is the target market.

## Problem
Researchers and biotechnology laboratories use fragmented tools and sources for initial peptide-sequence inspection. It can be difficult to organize calculated properties, connect each result to its calculation method and source, and distinguish computational descriptors from experimental evidence. This creates workflow friction and a risk of over-interpreting descriptive metrics.

## Target users
- University researchers and academic laboratories.
- Biotechnology laboratories.
- Research and development teams.
- Biotechnology companies exploring computational research workflows.

## Proposed solution
A web-based research workflow that validates standard amino-acid sequences, calculates descriptive physicochemical properties, and progressively adds traceable evidence records and reviewable reports. An optional language-model component may explain descriptors in cautious language, without replacing scientific validation.

## Current prototype — verified from repository source
- Streamlit web interface.
- Normalizes pasted sequence text and accepts standard amino-acid symbols.
- Validates sequence length from 2 to 500 residues.
- Calculates five Biopython ProtParam descriptors: molecular weight, theoretical isoelectric point (pI), aromaticity, instability index, and GRAVY.
- Optional Cent AI client receives descriptor values only; the peptide sequence is not included in the request payload.
- The latest user-observed Cent AI attempt returned HTTP 401. Successful live AI integration is therefore **not verified**.

## AI role and boundaries
Cent AI is intended as an optional descriptive explanation layer for computed descriptors. It must not claim antimicrobial activity, toxicity, safety, efficacy, therapeutic suitability, or clinical outcomes. The deterministic calculations remain separate from generated interpretation.

## Evidence and trust approach
Future evidence records should capture the source name, stable record identifier, retrieval date, database/version, evidence type, and validation status. Calculated descriptors must be labelled as calculated; experimentally measured activity must be represented separately and only when supported by a traceable source.

## Value proposition
The platform aims to reduce manual effort in the initial computational inspection workflow and improve traceability and reviewability of research outputs. This value proposition is a hypothesis and must be tested with target users.

## Business model hypothesis
- **SaaS:** limited free tier and paid researcher plans for project history and structured reports.
- **Enterprise:** institutional workspaces, team collaboration, and report management for laboratories and companies.
- No paying customers, validated willingness-to-pay, revenue, or pricing evidence is claimed at this stage.

## Success measures proposed for future validation
1. Input-validation tests pass for valid, invalid, empty, and boundary-length sequences.
2. Descriptor calculations match independently checked reference values within a predefined tolerance.
3. Every imported evidence item has traceable source metadata.
4. No API keys, credentials, or real personal data are committed.
5. A pilot user can complete an analysis and correctly interpret the warnings without assistance.

## Risks and limitations
- No validated antimicrobial-activity prediction model is present in the repository.
- No toxicity or safety prediction model is present.
- No experimental validation is included.
- The current prototype is a research/education tool, not a diagnostic or therapeutic product.
- Commercial demand and operational costs remain to be validated.

## Prior-work disclosure
The Streamlit prototype, Biopython descriptor calculations, and Cent AI client existed before this submission-preparation work. They must be disclosed as prior work. Only dated commits, test runs, or demonstrations completed during the hackathon period should be described as hackathon-period achievements.
