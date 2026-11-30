# Trustworthy Large Language Models (LLM2601 / ELL8299-2601)  
## Course Introduction — Detailed Notes

**Source**: Course introduction video and slides by Prof. Tanmoy Chakraborty (IIT Delhi), with contributions from co-instructors Mosam, Soris, and industry partners from IBM (Gorov, Din, Jatin).  
**Course code**: ELL8299-2601 | LLM2601  
**Official site**: [lcs2.in/llm2601](https://lcs2.in/llm2601)  
**First batch**: NPTEL, starting January 2027  

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/da46d9fd-e767-458b-bff3-07d4496dece2" />

### 1. Course Overview

This course focuses on **trustworthiness** of Large Language Models rather than architectural evolution or core advances in LLM design.  

Key framing question:  
> Can we trust these LLMs when deploying them for real tasks (healthcare, law, agriculture, and beyond)?

New frontier models appear every month with improving accuracy, but the critical open problems lie in **privacy, security, bias, factuality, uncertainty, and interpretability**.  

The course is designed for students who care about **responsible use** of LLMs. Most content comes from papers published in the last 2 years in top NLP and security venues.

**Instructors**:
- Prof. Tanmoy Chakraborty (Electrical Engineering + School of AI, IIT Delhi) — primary
- Mosam
- Soris
- Industry: Gorov, Din, Jatin (IBM)

---

### 2. Tentative Course Content (8 Modules)

```mermaid
flowchart TD
    A[Foundations of LLMs<br/>Light treatment] --> B[Privacy]
    B --> C[Security]
    C --> D[Bias and Fairness]
    D --> E[Watermarking]
    E --> F[Hallucination and Factuality]
    F --> G[Uncertainty]
    G --> H[Interpretability<br/>Favorite module]
    
    style A fill:#8B0000,color:#fff
    style H fill:#8B0000,color:#fff
```

#### Module-wise Breakdown

| Module | Core Topics | Key Emphasis from Transcript |
|--------|-------------|------------------------------|
| **1. Foundations of LLMs** | Transformers & self-attention; Pre-training & scaling; Instruction fine-tuning; Decoding strategies; Alignment & preference optimization | **Light coverage only**. What is a language model? How to evaluate neural LMs / Transformers. Pre-training → fine-tuning → instruction fine-tuning → alignment. Not the main focus of the course. |
| **2. Privacy** | Fundamentals; Text sanitization; Memorization; Membership inference attacks; Prompt & ICL leakage; Prompt injection attacks; Differential privacy; DP-SGD; DP-based Text Sanitization | Foundations of privacy → text sanitization → memorization & membership inference → prompt/ICL leakage → prompt injection → defenses (DP-based and other sanitization). |
| **3. Security** | Adversarial attacks; Jailbreaking techniques; Transferability of attacks; Safety training failures; Training data poisoning; Alignment faking; Indirect prompt injection; Memory poisoning in agentic systems; Monitoring & verification; Automated red teaming | Adversarial & jailbreaking attacks + transferability. Safety training failures, data poisoning, alignment faking (highly relevant). Memory poisoning in agents, monitoring, automated red teaming. |
| **4. Bias and Fairness** | Foundations of fairness; Social & algorithmic bias; Fairness metrics & benchmarks; Bias in pre-training, tokenization, and RLHF; Debiasing techniques; Limitations of current approaches; Policy & governance considerations | Foundations → social/algorithmic bias → metrics → bias in pre-training/tokenization/RLHF → debiasing methods → limitations & governance. |
| **5. Watermarking** | Motivation & applications; Properties of effective watermarks; Formal problem formulation; Red-Green watermarking; Training-time & decoding-time watermarking; Threat models & attacks | Formal problem formulation, Red-Green watermarking, training-time vs decoding-time methods, threat models. |
| **6. Hallucination and Factuality** | Causes of hallucinations; Hallucination detection benchmarks; Evaluation metrics; Decoding-based mitigation; Post-hoc verification; Self-correction; Retrieval-Augmented Generation | Major causes, detection benchmarks, evaluation metrics, decoding-based mitigation, post-hoc verification, RAG for hallucination reduction. |
| **7. Uncertainty** | Confidence estimation; Self-knowledge; Semantic uncertainty; Unsupported claim detection; Claim-level risk estimation; Abstention & deferral; Risk-controlled generation; Evidence grounding; Auditability; Grounded & governed LLMs | Quantifying uncertainty: confidence, self-knowledge, semantic uncertainty, claim-level risk, abstention, risk-controlled generation, grounding, auditability. |
| **8. Interpretability** | Attention & feature attribution; Mechanistic interpretability; Probing methods; Logit Lens; Activation patching; Neuron-level analysis; Circuits & causal abstraction; Linear representation hypothesis; Dictionary learning; Transcoders & cross-coders | **Favorite module**. Distinction: Explainability (explain the output) vs Interpretability (why the model produced it — circuits, neurons, layers). Goal: identify layers/circuits responsible for unsafe behavior or privacy leakage, then intervene. Techniques include mechanistic interpretability, Logit Lens, neuron-level analysis, circuits, linear representation hypothesis, transcoders/cross-coders. |

---

### 3. Prerequisites

**Official stance**: “There is no such prerequisite as such. You should be excited about language and you should have willingness to learn something new.”

| Category | Requirements | Notes |
|----------|--------------|-------|
| **Soft** | Excitement about language!<br>Willingness to learn | Most important |
| **Mandatory** | Data Structures & Algorithms<br>Machine Learning<br>Python programming | Official prerequisites |
| **Desirable** | NLP<br>Deep Learning<br>Intro to LLMs | Helpful but not required |

**This course will NOT cover**:
- Details of NLP, Machine Learning, Deep Learning, and Advances in LLMs (architectural advances)
- Coding practice

Students are expected to use small models (< 7B, e.g., GPT-2 class) via Hugging Face and experimentally verify claims themselves.

---

### 4. Reference Materials for Foundational Knowledge

#### Reference Books (optional)
- *Speech and Language Processing*, Dan Jurafsky and James H. Martin  
  https://web.stanford.edu/~jurafsky/slp3/
- *Foundations of Statistical Natural Language Processing*, Chris Manning and Hinrich Schütze
- *Natural Language Processing*, Jacob Eisenstein  
  https://github.com/jacobeisenstein/gt-nlp-class/blob/master/notes/eisenstein-nlp-notes.pdf
- *A Primer on Neural Network Models for Natural Language Processing*, Yoav Goldberg  
  http://u.cs.biu.ac.il/~yogo/nnlp.pdf

These help with basics for those less familiar with LMs. There is no single textbook for the course itself.

#### Journals
Computational Linguistics, TACL, JMLR, TMLR, TOIS, TDSC, etc.

#### Conferences
- NLP/ML: ACL, EMNLP, NAACL, AAAI, ICML, NeurIPS, ICLR
- Security: CCS, S&P (IEEE Security & Privacy), USENIX Security, NDSS

**Note**: Most course content comes from papers published in the last ~2 years in these venues.

---

### 5. Learning Approach & Philosophy

- **Hugging Face is your friend** — get hands-on with small models (< 7B parameters).
- Core principle:  
  > “Never believe in any hypothesis until you experience it or experimentally verify this.”
- The course emphasizes reading recent papers and understanding real deployment risks rather than coding drills or architecture design.
- Interpretability is positioned as a practical tool: once you know which layers/circuits cause privacy leakage or unsafe behavior, you can intervene (“tighten those screws”).

---

### 6. Who Should Take This Course?

Anyone curious about the **responsible uses of LLMs** and the open challenges of making them trustworthy for high-stakes domains (healthcare, law, agriculture, etc.).

**First offering**: NPTEL batch starting January 2027.

---

*Notes compiled from course introduction slides and video transcript. All content is grounded in the provided materials.*
