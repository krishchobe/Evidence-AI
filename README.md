# Evidence AI — Research Evidence Verification

**An evidence-grounded research assistant that checks a scientific claim against an uploaded paper, surfaces traceable passages, and suggests a possible experiment.**

[![Project status](https://img.shields.io/badge/status-V1%20prototype-blue)](#project-status)
[![Workflow](https://img.shields.io/badge/orchestration-n8n-orange)](https://n8n.io/)
[![LLM](https://img.shields.io/badge/LLM-Google%20Gemini-4285F4)](https://ai.google.dev/)
[![Vector database](https://img.shields.io/badge/vector%20database-Pinecone-7B61FF)](https://www.pinecone.io/)

> **Project status:** Version 1 is a working prototype. Version 2 has been built and tested with stand-in services; real-service validation and formal evaluation remain outstanding. This project is not a substitute for expert scientific review.

## The problem

Research claims can take time to verify. Readers must search long papers, locate relevant passages, and decide whether those passages actually support the claim. General-purpose AI tools can produce confident explanations without reliably showing whether the source supports them.

A basic PDF chatbot is not enough: a passage can discuss the same topic without supporting the claim, and a generated quotation may not exist in the source.

**The central question:** does the evidence retrieved from a paper genuinely support the claim being checked?

## Demo

The demo video and original application screenshots are supplied as project assets, but have not yet been transferred into this repository. They will be linked here once the binary assets are committed. The case-study PDF is intended to live at `docs/EvidenceAI_Case_Study_PRD.pdf`.

## What Evidence AI does

1. Accepts a research-paper PDF through a simple web interface.
2. Extracts and chunks the paper text.
3. Creates embeddings and stores passages with metadata in Pinecone.
4. Retrieves relevant passages for a user-submitted scientific claim.
5. Generates a structured assessment with one of four verdicts:
   - **Supported**
   - **Partially Supported**
   - **Contradicted**
   - **Not Enough Evidence**
6. Displays evidence quotes and page information, with access to the full passage.
7. Suggests an experiment and notes practical feasibility considerations.

## Version 1 workflow

The current V1 path is:

```mermaid
flowchart TD
    A[Website: upload PDF] --> B[n8n webhook and request validation]
    B --> C[Extract PDF text]
    C --> D[Clean and split into passages]
    D --> E[Gemini embeddings]
    E --> F[(Pinecone vector index)]
    G[Website: submit claim] --> H[Embed claim]
    H --> I[Retrieve top 8 passages]
    F --> I
    I --> J[Gemini structured analysis]
    J --> K[Code-based quote presence check]
    K --> L[Return verdict, evidence and experiment]
    L --> M[Website results]
```

### Technical components

| Component | Role |
|---|---|
| Lovable | User-facing paper upload and claim-checking interface |
| n8n | Webhook, routing, ingestion, retrieval and response orchestration |
| Google Gemini API | Text embeddings and structured claim analysis |
| Pinecone | Vector storage and semantic passage retrieval |
| JavaScript | Text processing, request validation and quote-presence checks |

### Important implementation detail

V1 checks whether model-generated quotations appear in retrieved passages. This is a useful traceability safeguard, but **quote presence alone does not prove that a passage logically entails a claim or that the claim is scientifically true**. The verdict therefore remains an AI-assisted assessment requiring human review.

## Version 2 direction

Version 2 is intended to improve the quality of verification by adding:

- Claim decomposition into smaller statements.
- Retrieval for both supporting and opposing evidence.
- Passage re-ranking and surrounding-context expansion.
- A second model review of evidence quotations.
- More explicit unresolved-claim reporting and richer experiment planning.

The V2 workflow has been built and tested with stand-in services. Validation against real services and a representative paper set is still required.

## Repository structure

```text
Evidence-AI/
├── README.md
├── docs/
│   └── README.md
├── assets/
│   ├── demo/
│   └── screenshots/
│       └── v1/
└── workflows/
    └── v1/
```

The asset and workflow directories are reserved for the original demo, screenshots, and sanitised n8n export. They are not populated yet; no placeholder or unverified workflow export is presented as a working download.

## Running the prototype

The original V1 n8n workflow export is not currently included in this repository. Once a sanitised export is added, the intended setup is:

1. Import the workflow into n8n.
2. Configure Gemini and Pinecone credentials using n8n Credentials (not hard-coded keys).
3. Configure a Pinecone dense index compatible with the embedding dimension used by the workflow.
4. Activate the workflow and copy its production webhook URL.
5. Configure the website to call that webhook.
6. Upload a text-based research PDF and submit a claim for assessment.

Do not commit API keys, access tokens, private paper collections, or credential-bearing workflow exports.

## Current limitations

- No formal accuracy benchmark has been established.
- Testing so far has used a limited sample-paper set.
- Scanned PDFs, tables and figures are not reliably handled.
- Semantic entailment is not independently proven by the quote-presence check.
- Retrieval quality, counter-evidence coverage and model consistency need systematic evaluation.
- Suggested experiments are AI-generated ideas and require expert review.

## Roadmap

- [x] Upload a paper and check a claim (V1 prototype).
- [x] Display evidence quotes and page information.
- [x] Check that generated quotes occur in retrieved passages.
- [ ] Add sanitised, reproducible n8n workflow exports.
- [ ] Validate V2 with real Gemini and Pinecone services.
- [ ] Build a labelled evaluation set and report retrieval/verdict metrics.
- [ ] Improve scanned-PDF, table and figure support.
- [ ] Evaluate semantic entailment and contradiction handling.

## Author

**Krish Chobe**  
Independent project — AI automation, retrieval-augmented generation and research tooling.

---

*Evidence AI is an evolving prototype. Its outputs should be treated as research assistance, not authoritative scientific conclusions.*
