# AMP-Trust Pharmacy — Streamlit prototype

This folder contains the public-safe Streamlit interface for the AMP-Trust Pharmacy research prototype.

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Streamlit Community Cloud

Select this repository, branch `main`, and set the main file path to `amp-trust-pharmacy/app.py`.

## Scope and limitations

The current app validates standard amino-acid sequences and calculates descriptive physicochemical properties with Biopython. It does not predict antimicrobial activity, toxicity, or therapeutic safety. These descriptors are not experimental evidence.

No raw research datasets, trained model weights, Kaggle outputs, credentials, or private records are included in this folder.

## SHIRAA 2026 submission materials

The following source-format materials are maintained under [docs/shiraa-2026](docs/shiraa-2026/):

- [Project Definition Canvas](docs/shiraa-2026/PROJECT_DEFINITION.md)
- [Eight-slide pitch deck content](docs/shiraa-2026/PITCH_DECK_CONTENT.md)
- [Demo video script](docs/shiraa-2026/VIDEO_SCRIPT.md)
- [Evidence manifest and status disclosure](docs/shiraa-2026/EVIDENCE_MANIFEST.md)

These Markdown files are the repository's editable source versions. The previously generated binary PowerPoint (.pptx) and Word (.docx) downloads have not been uploaded as binary files in this commit.
