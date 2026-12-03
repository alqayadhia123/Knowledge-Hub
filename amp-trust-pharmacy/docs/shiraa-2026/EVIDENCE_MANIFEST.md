# Evidence manifest — AMP-Trust Pharmacy / SHIRAA 2026
Prepared: 2026-12-03

## Supported by current repository source
- Streamlit application: `amp-trust-pharmacy/app.py`.
- Input normalization and validation: standard amino-acid alphabet; sequence length 2–500.
- Biopython ProtParam descriptors: molecular weight, theoretical pI, aromaticity, instability index, and GRAVY.
- Optional Cent AI client: request payload contains descriptor values; peptide sequence is not transmitted by this client implementation.
- Secret lookup: Streamlit Secrets first, environment-variable fallback.

## User-observed runtime evidence
- The public Streamlit app displayed successful descriptor calculations for the sample sequence `GIGKFLHSAKKFGKAFVGEIMNS`.
- The latest Cent AI attempt displayed `AuthenticationError (HTTP 401)`.
- The current live Cent AI integration is not verified as successful.

## Not present or not verified
- No validated antimicrobial-activity prediction model.
- No toxicity or safety prediction model.
- No experimental validation.
- No curated AMP evidence database integrated into the current application.
- No automated test run performed as part of this submission-pack preparation.
- No market validation, paying customers, pricing validation, or revenue.

## Prior-work disclosure
The Streamlit prototype, Biopython calculations, and Cent AI client existed before the current hackathon submission preparation. Describe these as prior work. Claim new work only when supported by dated commits, actual test output, or recorded demonstrations.

## Public project links
- App: https://amp-trust-pharmacy-abdo.streamlit.app/
- Repository folder: https://github.com/alqayadhia123/knowledge-hub/tree/main/amp-trust-pharmacy

## Security
Never commit API keys, tokens, passwords, real personal data, or private research records.
