<div align="center">
 
<h1>🛡️ EvidenceGuard AI — Evidence-Grounded AI System</h1>
 
<h3>Building AI systems that don't just generate answers, but can support them with relevant evidence.</h3>
 
![Status](https://img.shields.io/badge/status-Work%20in%20Progress-yellow)
![Version](https://img.shields.io/badge/latest-Version%202-blue)
![n8n](https://img.shields.io/badge/built%20with-n8n-EA4B71?logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4?logo=googlegemini&logoColor=white)
![Pinecone](https://img.shields.io/badge/vector%20DB-Pinecone-3ECF8E)
 
> 🚧 **Project Status:** Version 1 and Version 2 are working prototypes. Evaluation results will be added as the project progresses.
 
</div>
 
---
 
## 📑 Table of Contents
 
1. [Overview](#-overview)
2. [Problem Statement](#-problem-statement)
3. [What We're Building](#-what-were-building)
4. [Versions at a Glance](#-versions-at-a-glance)
5. [Version 1: How It Works](#-version-1-how-it-works)
6. [Version 2: Stronger Verification](#-version-2-stronger-verification)
7. [Getting Started](#-getting-started)
8. [Example Test Claims](#-example-test-claims)
9. [Roadmap](#-roadmap)
10. [Known Limitations](#-known-limitations)
11. [Security and Privacy](#-security-and-privacy)
12. [Documentation](#-documentation)
13. [Contributing](#-contributing)
14. [Author](#-author)
 
---
 
## 🔍 Overview
 
EvidenceGuard AI is a project focused on checking claims against real evidence. A user uploads a research paper, types a claim and receives a verdict supported by quotes from that paper.
 
It also recognises when the paper does not provide enough evidence, and suggests an experiment to test the claim.
 
The goal is to move beyond plausible answers towards answers that are **grounded in verifiable supporting evidence.**
 
▶️ **Demo (Version 1):** [Watch the video](https://github.com/krishchobe/Evidence-AI/blob/50953cf0abb64a2e778cb822a51bdd0b3f1390aa/screenshots/version-1/EvidenceAI.mp4)
 
🌐 **Website:** [evidence-ai-system.lovable.app](https://evidence-ai-system.lovable.app) (connect your own n8n webhook to use it)
 
![EvidenceGuard website](https://github.com/krishchobe/Evidence-AI/blob/4eac9e95617d8b8b2cb9a77c572196a5442f2236/screenshots/version-1/website-overview.png)
 
---
 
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
 
---
 
## 💡 What We're Building
 
The project is built around three key components:
 
1. **Evidence Retrieval:** Find the passages in a paper that are closest to a claim.
2. **Claim Verification:** Judge the claim against those passages and check that each quote really appears in them.
3. **Experiment Planning:** Suggest how the claim could be tested, considering budget, time and equipment.
 
---
 
## 🧭 Versions at a Glance
 
| Capability | Version 1 | Version 2 |
|---|:-:|:-:|
| PDF upload and claim check | ✅ | ✅ |
| Quotes with page numbers | ✅ | ✅ |
| Quote verification in code | ✅ | ✅ |
| Suggested experiment and feasibility | ✅ | ✅ Detailed |
| Claim splitting | — | ✅ |
| Counter-evidence search | — | ✅ |
| Re-ranking and surrounding context | — | ✅ |
| Second model review | — | ✅ |
| Verdict for each part of a claim | — | ✅ |
| "What the paper does not answer" | — | ✅ |
 
---
 
## 🟢 Version 1: How It Works
 
Version 1 follows this process:
 
1. **Upload:** The user uploads a text-based research paper.
2. **Indexing:** The text is split into passages, embedded with Gemini and stored in Pinecone.
3. **Claim:** The user enters a claim and optional constraints.
4. **Retrieval:** The eight closest passages are retrieved.
5. **Analysis:** Gemini returns a verdict, evidence, a suggested experiment and a feasibility view.
6. **Quote Check:** Quotes not found in the passages are removed.
 
### Architecture
 
![Version 1 architecture](https://github.com/krishchobe/Evidence-AI/blob/2368dbd90a11351c6a97801d6709160ecec56fd3/architecture/Version-1-Architecture.png)
 
### n8n Workflow
 
![Version 1 workflow](https://github.com/krishchobe/Evidence-AI/blob/4f073f740c321c1b8bf770c0de534e86d1edf369/screenshots/version-1/v1-complete-agent.png)
 
### Flow
 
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
 
### Result
 
![Version 1 claim assessment](https://github.com/krishchobe/Evidence-AI/blob/de228d45ed7335267642c753a7b2397130aac22a/screenshots/version-1/V1-supported-claim-assestment.png)
 
**Workflow file:** [`workflow.json`](https://github.com/krishchobe/Evidence-AI/blob/d72b5d1ef464e3ddf802e01b28671034be49e018/workflows/workflow.json)
 
---
 
## 🔵 Version 2: Stronger Verification
 
A passage can discuss the same topic without supporting the claim. A statement such as *"X is the only cause in all conditions"* may sound close to the evidence while claiming far more than it shows. Version 2 is designed to catch that difference.
 
### What's new compared with Version 1
 
| Upgrade | What it does |
|---|---|
| **Claim splitting** | Breaks a claim into up to four separate statements |
| **Two-way search** | Searches for supporting and opposing passages |
| **Re-ranking** | Reorders passages by relevance using `bge-reranker-v2-m3` |
| **Context expansion** | Adds text from neighbouring passages |
| **Second review** | A different Gemini model judges each quote without seeing the first opinion |
| **Rule-based verdict** | Code decides the result from the reviewed evidence |
| **Detailed experiment** | Adds hypothesis, variables, control group, limitations and assumptions |
 
### How it works
 
1. **Split:** The claim is divided into separate statements.
2. **Search:** Queries for and against each statement are embedded and searched.
3. **Rank:** Results are merged, re-ranked and expanded with nearby text.
4. **Analyse:** Gemini assesses each passage against each statement.
5. **Verify:** Quotes are checked in code, then reviewed by a second model.
6. **Decide:** Code assigns a status to each statement and an overall verdict.
 
### Flow
 
```mermaid
flowchart TD
    A["Claim"] --> B["Split into Statements"]
    B --> C["Search for Support and Counter-Evidence"]
    P[("Pinecone")] --> C
    C --> D["Re-rank and Add Context"]
    D --> E["Analyse Evidence"]
    E --> F["Check Quotes"]
    F --> G["Second Model Review"]
    G --> H["Rule-Based Verdict"]
    H --> I["Claim Breakdown, Evidence and Experiment"]
```
 
*If the second review is unavailable, the result is marked as not independently verified and given low confidence.*
 
<!-- After uploading the files, remove this line and the closing line below it.
### Architecture
 
![Version 2 architecture](architecture/Version-2-Architecture.png)
 
### n8n Workflow
 
![Version 2 workflow](screenshots/version-2/v2-complete-agent.png)
 
### Result
 
![Version 2 claim breakdown](screenshots/version-2/v2-claim-breakdown.png)
 
**Workflow file:** [`workflow-v2.json`](workflows/workflow-v2.json)
-->
 
---
 
## 🚀 Getting Started
 
### Prerequisites
 
- An **n8n** instance with a public `https` address
- A **Google Gemini** API key
- A **Pinecone** account and API key
 
### Setup
 
1. Create a **classic dense** Pinecone index with dimension **3072** and metric **cosine**.
2. Import the workflow for the version you want into a blank n8n workflow.
3. In the **Config** node, fill in your Pinecone host, Pinecone API key and Gemini API key.
4. Publish the workflow and copy the **Production URL** from **Website Request**.
5. Open the [website](https://evidence-ai-system.lovable.app) and paste the URL into **Settings**.
6. Upload a paper, enter a claim and click **Check claim**.
 
> ⚠️ Both versions use the same webhook path, so publish only one at a time.
 
---
 
## 🧪 Example Test Claims
 
For a paper on lithium-ion battery capacity fade:
 
| Goal | Claim | Expected |
|---|---|---|
| Supported | "Growth of the SEI layer is a cause of lithium-ion battery degradation." | Supported |
| Overstated | "SEI growth is the only cause of capacity loss at all temperatures." | Not Supported |
| Unrelated | "Drinking coffee improves human memory." | Not Enough Evidence |
 
Results depend on the paper and the model, so read the quotes before relying on a verdict.
 
---
 
## 🚀 Roadmap
 
- [x] Upload a paper and check a claim (Version 1)
- [x] Show quotes with page numbers
- [x] Claim splitting, counter-evidence search and second review (Version 2)
- [ ] Publish Version 2 workflow and screenshots
- [ ] Establish evaluation metrics and labelled test cases
- [ ] Support scanned pages, tables and figures
- [ ] Add hybrid (keyword and semantic) search
- [ ] Add user accounts, history and downloadable reports
 
---
 
## 🚧 Known Limitations
 
- Accuracy has not yet been measured.
- Scanned PDFs are not supported; tables and figures are not properly handled.
- A real quote can still be misinterpreted.
- Experiment and feasibility results are AI suggestions that need expert review.
- Version 2 takes longer and uses more of the API limits than Version 1.
 
---
 
## 🔐 Security and Privacy
 
- **Never commit API keys.** Shared workflow files should contain placeholders only.
- **Prompt injection:** claims and document text are treated as data, and the models are told to ignore instructions inside them. Keep testing this.
- **Open webhook:** it has no sign-in, so do not share your Production URL.
- **Private documents:** uploaded text is processed by Google Gemini and Pinecone. Review their data policies first.
 
---
 
## 📘 Documentation
 
A full case study with product requirements, architecture, testing and roadmap:
👉 [`EvidenceAI-Case-study-PRD`](https://github.com/krishchobe/Evidence-AI/blob/bf4f92c24749dd960fd7c003fd4345653fac55e2/documents/EvidenceAI_Case_Study_PRD.pdf)
 
---
 
## 🤝 Contributing
 
Issues and pull requests are welcome.
 
1. Fork the repository and create a branch: `git checkout -b feature/my-improvement`
2. Make your change and test it in n8n.
3. **Sanitize any workflow JSON** before committing (no keys, hosts, IDs or personal data).
4. Open a pull request describing what changed and why.
 
---
 
## 👤 Author
 
**Krish Chobe**
🔗 [LinkedIn](https://www.linkedin.com/in/krish-chobe-761361368/) · ✉️ krishchobe@gmail.com
 
If this project helped you, please ⭐ the repository.
 
---
 
## 🙏 Acknowledgements
 
[n8n](https://n8n.io), [Google Gemini](https://ai.google.dev), [Pinecone](https://www.pinecone.io) and [Lovable](https://lovable.dev).
 
