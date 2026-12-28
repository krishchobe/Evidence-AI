# 🛡️ EvidenceGuard AI — Evidence-Grounded AI System
 
**Building AI systems that don't just generate answers, but can support them with relevant evidence.**
 
![Status](https://img.shields.io/badge/status-Work%20in%20Progress-yellow)
 
> 🚧 **Project Status:** Version 1 is a working prototype. Version 2 is under active development. Workflows, architecture and evaluation results will be updated as the project progresses.
 
---
 
## 📑 Table of Contents
 
1. [Overview](#-overview)
2. [Problem Statement](#-problem-statement)
3. [What We're Building](#-what-were-building)
4. [How It Works](#️-how-it-works)
5. [Current Development](#-current-development)
6. [Roadmap](#️-roadmap)
 
---
 
## 🔍 Overview
 
EvidenceGuard AI is a project focused on checking claims against real evidence. A user uploads a research paper, types a claim and receives a verdict supported by quotes from that paper.
 
It also recognises when the paper does not provide enough evidence, and suggests an experiment to test the claim.
 
The goal is to move beyond plausible answers towards answers that are **grounded in verifiable supporting evidence.**

View Demo : ![demo-vedio-link](https://github.com/krishchobe/Evidence-AI/blob/50953cf0abb64a2e778cb822a51bdd0b3f1390aa/screenshots/version-1/EvidenceAI.mp4)
 
🌐 **Website:** [evidence-ai-system.lovable.app](https://evidence-ai-system.lovable.app) (connect your own n8n webhook to use it)

![agent](https://github.com/krishchobe/Evidence-AI/blob/4eac9e95617d8b8b2cb9a77c572196a5442f2236/screenshots/version-1/website-overview.png)

![agent](https://github.com/krishchobe/Evidence-AI/blob/4f073f740c321c1b8bf770c0de534e86d1edf369/screenshots/version-1/v1-complete-agent.png)
 
## ❗ Problem Statement
 
Large Language Models can generate fluent and convincing responses, but those responses are not always accurate or supported by the source.
 
Even when a RAG system retrieves relevant text, that does not guarantee the answer is supported by it.
 
Some key challenges include:
 
- **Hallucinations:** AI systems may generate information that is incorrect or unsupported.
- **Retrieval relevance:** Retrieved text may discuss the topic without settling the question.
- **Evidence alignment:** An answer may claim more than the evidence shows.
- **Insufficient evidence:** Systems may answer confidently when information is incomplete.
- **Reliability:** It can be difficult to tell whether a response can be trusted.
 
**The central question behind EvidenceGuard AI is:**
 
*Does the evidence an AI system retrieves genuinely support the claim?*
 
## 💡 What We're Building
 
The project is built around three key components:
 
1. **Evidence Retrieval:** Find the passages in a paper that are closest to a claim.
2. **Claim Verification:** Judge the claim against those passages and check that each quote really appears in them.
3. **Experiment Planning:** Suggest how the claim could be tested, considering budget, time and equipment.
 
## ⚙️ How It Works
 
Version 1 follows this process:
 
1. **Upload:** The user uploads a text-based research paper.
2. **Indexing:** The text is split into passages, embedded with Gemini and stored in Pinecone.
3. **Claim:** The user enters a claim and optional constraints.
4. **Retrieval:** The eight closest passages are retrieved.
5. **Analysis:** Gemini returns a verdict, evidence, a suggested experiment and a feasibility view.
6. **Quote Check:** Quotes not found in the passages are removed.

![architecture](https://github.com/krishchobe/Evidence-AI/blob/2368dbd90a11351c6a97801d6709160ecec56fd3/architecture/Version-1-Architecture.png)
 
### Workflow
 
```mermaid
flowchart TD
    A["Upload Research Paper"] --> B["Split and Embed"]
    B --> C[("Pinecone")]
    D["Enter a Claim"] --> E["Retrieve Passages"]
    C --> E
    E --> F["Analyse Claim"]
    F --> G["Check Quotes"]
    G --> H{"Supported by a real quote?"}
    H -->|Yes| I["Evidence-Backed Verdict"]
    H -->|No| J["Not Enough Evidence"]
```
 
*Verdicts can be Supported, Partially Supported, Contradicted or Not Enough Evidence.*
 
## 🧪 Current Development
 
**Version 1 (available):** [`workflow.json`](workflow.json)
 
To run it, import the file into n8n, fill in your Pinecone host and API keys in the **Config** node, publish it, and paste the Production URL into the website settings. The Pinecone index must be a classic dense index with dimension **3072** and metric **cosine**.

 ![assesment](https://github.com/krishchobe/Evidence-AI/blob/de228d45ed7335267642c753a7b2397130aac22a/screenshots/version-1/V1-supported-claim-assestment.png)
 
**Version 2 (in development):** built and tested with stand-in services; testing with real services is still to be done.
 
- Splitting a claim into separate statements.
- Searching for evidence that disagrees.
- Re-ranking passages and adding surrounding text.
- A second model review of every quote.
- Richer experiment plans.
 
## 🛣️ Roadmap
 
- [x] Upload a paper and check a claim (Version 1).
- [x] Show quotes with page numbers.
- [ ] Validate Version 2 on real papers.
- [ ] Establish evaluation metrics and test cases.
- [ ] Support scanned pages, tables and figures.
- [ ] Add hybrid (keyword and semantic) search.
- [ ] Publish updated architecture and workflow screenshots.
 
---
 
## 🚧 Work in Progress
 
This repository is an ongoing independent project. Accuracy has not yet been measured, and AI results need human review.
 
**Everything is under development and will be updated as the project evolves.**

## 🔐 Security and Privacy

- **No API keys are stored in this repository.** The workflow files contain no credentials. You connect your own in n8n.
- **Gmail tools can send email.** The agent can send messages from your account. Keep the system-prompt rules, review the recipient settings, and test with your own addresses first.
- **Prompt injection:** customer messages are treated as untrusted text and the agent is told not to follow instructions inside them. Keep testing this.
- **Personal data:** customer emails and names are processed by the connected services. Review each provider's data policy before using real customer data.
- **Before committing your own exports,** remove credential IDs, folder and file IDs, email addresses and webhook IDs.

---

## 📘 Documentation

A full case study with product requirements, architecture, test plan, risks and roadmap:
👉 [`EvidenceAI-Case-study-PRD`](https://github.com/krishchobe/Evidence-AI/blob/bf4f92c24749dd960fd7c003fd4345653fac55e2/documents/EvidenceAI_Case_Study_PRD.pdf)

---

## 🤝 Contributing

Issues and pull requests are welcome.

1. Fork the repository and create a branch: `git checkout -b feature/my-improvement`
2. Make your change and test it in n8n.
3. **Sanitize any workflow JSON** before committing (no credentials, IDs or personal data).
4. Open a pull request describing what changed and why.

---


## 👤 Author

**Krish Chobe**
🔗 [LinkedIn](https://www.linkedin.com/in/krish-chobe-761361368/)  · ✉️ krishchobe@gmail.com

If this project helped you, please ⭐ the repository.

---

## 🙏 Acknowledgements

[n8n](https://n8n.io), [Google Gemini](https://ai.google.dev), [Pinecone](https://www.pinecone.io), and the open-source community behind LangChain-style RAG tooling.
 
