# Evidence AI — Documentation

This folder is intended to contain the original project case study and technical documentation.

## Project case study

The supplied PDF should be stored with its original filename:

`EvidenceAI_Case_Study_PRD.pdf`

It documents the product problem, V1 architecture, implementation choices, V2 direction, testing scope, limitations and roadmap. The PDF binary has not yet been committed to this repository.

## Technical notes

- **V1:** paper ingestion, passage chunking, Gemini embeddings, Pinecone retrieval, structured claim analysis and code-based quote-presence checking.
- **V2:** claim splitting, supporting and opposing retrieval, re-ranking, context expansion and second-pass quote review. It still needs validation with real services.
- **Safety:** use n8n Credentials for secrets. Never publish API keys in workflow exports.
- **Evaluation:** no formal accuracy benchmark has been established. Quote presence is not proof of entailment or scientific truth.
