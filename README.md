# Varsha A S

### I build ML systems that have to work outside the notebook.

AI/ML Engineer in Bangalore, working across computer vision, multimodal models and secure GenAI/RAG. My favourite problems are the ones where the model is only half the job — the other half is access control, evaluation, APIs and proof that it actually works.

[Portfolio](https://varshaas07.github.io) · [LinkedIn](https://www.linkedin.com/in/varshaas) · [Secure Enterprise RAG](https://github.com/varshaas07/secure-enterprise-rag) · [DocSync Agent](https://github.com/varshaas07/docsync-agent)

| 5× Claude certified | 11 months sports CV at Youstar | 0/10 RBAC leakage attempts succeeded | 13/13 DocSync tests passing |
| :---: | :---: | :---: | :---: |

---

```python
In [1]:  varsha.summary()
Out[1]:  {
             "role": "AI/ML Engineer",
             "based_in": "Bangalore, India",
             "education": "BE in AI/ML (2021–2025)",
             "focus": ["computer vision", "VLMs", "secure RAG", "evals"],
             "rule": "build it, measure it, then ship it",
         }
```

## 01 — Selected work

| Project | What it is | Proof |
| --- | --- | --- |
| **[Secure Enterprise RAG](https://github.com/varshaas07/secure-enterprise-rag)** | Multimodal PDF chatbot where role-based access is enforced *before* retrieval, so the LLM never sees documents a role cannot read | 60-task eval suite · 0/10 leakage · 100% retrieval hit-rate@3 |
| **[DocSync Agent](https://github.com/varshaas07/docsync-agent)** | Detects when code changes make docs stale, drafts updates, verifies every claim against the code, and proposes them for human approval — it never edits your repo directly | 13/13 tests · 0 hallucinated claims published in fixture evals |
| **Football Action Detection & Player Re-ID** | Sports-video pipelines at Youstar: action recognition and player re-identification served through REST APIs. More on my [portfolio](https://varshaas07.github.io) | CNN / Transformer / ConvLSTM · PyTorch · FastAPI |

Honest limits live in each project's README, next to the numbers — synthetic eval corpora, offline drafters, and what is not built yet are all labelled as such.

## 02 — Two systems I keep coming back to

**Seeing:** match video → detection → CNN / Transformer / ConvLSTM → player Re-ID → API

**Answering safely:** question → RBAC check → FAISS retrieval → LLM answer with citations

The pattern in both: put the guardrail *before* the model, then measure whether it held.

## 03 — Experience

- **TCS** — Application Management Engineer. Debugging application failures, API testing with Postman, SQL, Kafka, deployment and automation that reduced failed cases, working with the client daily.
- **Youstar Sports** — AI/ML Intern, Jan–Nov 2025. Computer-vision, VLM and player Re-ID pipelines with PyTorch and FastAPI.
- **BE in AI/ML**, 2021–2025.

## 04 — Tools I reach for

```python
In [2]:  varsha.tools()
Out[2]:  {
             "vision":  ["PyTorch", "OpenCV", "TensorFlow", "Hugging Face"],
             "genai":   ["LangChain", "FAISS", "Claude", "OpenAI API", "RAG evals"],
             "ml":      ["scikit-learn", "Pandas", "NumPy", "feature engineering"],
             "ship":    ["FastAPI", "Streamlit", "Python", "Git", "MySQL", "Supabase"],
         }
```

## 05 — Certifications

Five Claude certifications: Architect Professional, Developer Professional, and the Architect (CCAR-F), Developer (CCDV-F) and Associate (CCAO-F) Foundations.

---

```python
In [3]:  varsha.connect()
Out[3]:  "Computer vision, multimodal models, or secure GenAI/RAG — happy to talk."
```

[Portfolio](https://varshaas07.github.io) · [LinkedIn](https://www.linkedin.com/in/varshaas)
