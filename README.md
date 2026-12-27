<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a0b2e,50:7c2d6e,100:c2410c&height=220&section=header&text=Varsha%20A%20S&fontSize=56&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=AI%2FML%20Engineer%20%C2%B7%20Bangalore%2C%20India&descAlignY=58&descSize=18" alt="Varsha A S — AI/ML Engineer" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=D946EF&center=true&vCenter=true&width=720&lines=AI%2FML+Engineer;Computer+Vision+%C2%B7+VLMs+%C2%B7+Secure+GenAI%2FRAG;5%C3%97+Claude+Certified;Building+and+shipping+production+ML+products" alt="AI/ML Engineer · Computer Vision · VLMs · Secure GenAI/RAG · 5× Claude Certified" />

[![Portfolio](https://img.shields.io/badge/Portfolio-varshaas07.github.io-7c2d6e?style=for-the-badge&logo=googlechrome&logoColor=white)](https://varshaas07.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-varshaas-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/varshaas)
[![Followers](https://img.shields.io/github/followers/varshaas07?style=for-the-badge&logo=github&label=Followers&color=c2410c)](https://github.com/varshaas07?tab=followers)

</div>

## 👩‍💻 About me

```python
class VarshaAS:
    role       = "AI/ML Engineer"
    based_in   = "Bangalore, India 🇮🇳"
    education  = "BE in AI/ML (2021–2025)"
    certified  = "5× Claude — Architect, Developer & Associate"

    experience = [
        "Youstar Sports (11 months) — computer-vision, VLM and player Re-ID pipelines",
        "TCS — application management, Python automation, APIs and debugging",
    ]

    strengths  = ["Computer Vision", "Multimodal VLMs", "GenAI / RAG", "FastAPI"]
    building   = "Secure, evaluated AI products — not just demos"

    def philosophy(self) -> str:
        return "Build it, measure it, then ship it."
```

---

## 🏗️ How I build

**Sports video intelligence**

```mermaid
flowchart LR
    V["🎥 Match video"] --> D["Detection"]
    D --> M["CNN / Transformer / ConvLSTM"]
    M --> R["Player Re-ID"]
    R --> A["FastAPI"]
    style V fill:#1a0b2e,color:#fff,stroke:#d946ef
    style M fill:#7c2d6e,color:#fff,stroke:#d946ef
    style A fill:#c2410c,color:#fff,stroke:#fb923c
```

**Secure GenAI / RAG**

```mermaid
flowchart LR
    Q["❓ Query"] --> RBAC["🔐 RBAC check"]
    RBAC --> F["FAISS retrieval"]
    F --> L["LLM answer + citations"]
    style Q fill:#1a0b2e,color:#fff,stroke:#d946ef
    style RBAC fill:#7c2d6e,color:#fff,stroke:#d946ef
    style L fill:#c2410c,color:#fff,stroke:#fb923c
```

| Concern | How I handle it |
| --- | --- |
| **Access control** | RBAC is a hard filter *before* retrieval, so the LLM never sees chunks a role is not cleared for |
| **Evaluation** | Measured, not assumed — 0/10 RBAC leakage attempts succeeded in my Secure RAG evals |
| **Trust** | AI drafts are verified against the source before anything is published, as in DocSync |
| **Honesty** | Limits are written in the README, next to the numbers |

---

## 🚀 Featured projects

### 🔐 [Secure Enterprise RAG](https://github.com/varshaas07/secure-enterprise-rag)
Multimodal PDF chatbot where role-based access is enforced at retrieval, not after generation — the model only ever sees documents your role can read. Includes an evals suite: 60 tasks, 0/10 leakage, 100% retrieval hit-rate@3.

`Streamlit` · `LangChain` · `FAISS` · `Gemini` · `Supabase Auth`

### 📝 [DocSync Agent](https://github.com/varshaas07/docsync-agent)
An AI agent that detects when code changes make documentation stale, drafts grounded updates, verifies every claim against the code, and proposes them for human approval. It never edits your repo directly. 13/13 tests passing, 0 hallucinated claims published in fixture evals.

`Python` · `AST` · `Git diff` · `Evals`

### ⚽ Football Action Detection & Player Re-ID
Computer-vision pipelines for sports video at Youstar Sports — action recognition and player re-identification with CNN/Transformer/ConvLSTM models, served through REST APIs. More on my [portfolio](https://varshaas07.github.io).

`PyTorch` · `OpenCV` · `VLMs` · `FastAPI`

---

## 🧰 Tech stack

**👁️ Computer Vision & Multimodal**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)

**🤖 GenAI & RAG**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI%20API-412991?style=for-the-badge&logo=openai&logoColor=white)

**⚙️ ML, APIs & Tools**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

---

## 🏅 Certifications — 5× Claude

- Claude Architect Professional
- Claude Developer Professional
- Claude Architect — Foundations (CCAR-F)
- Claude Developer — Foundations (CCDV-F)
- Claude Associate — Foundations (CCAO-F)

---

## 📊 GitHub stats

<div align="center">

<img src="https://github-stats-extended.vercel.app/api?username=varshaas07&show_icons=true&hide_border=true&bg_color=1a0b2e&title_color=d946ef&icon_color=fb923c&text_color=ffffff" alt="Varsha's GitHub stats" />

</div>

---

## 🤝 Let's connect

Always up for a conversation about **computer vision, multimodal models, or secure GenAI/RAG**.

[![Portfolio](https://img.shields.io/badge/Portfolio-varshaas07.github.io-7c2d6e?style=for-the-badge&logo=googlechrome&logoColor=white)](https://varshaas07.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-varshaas-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/varshaas)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:c2410c,50:7c2d6e,100:1a0b2e&height=110&section=footer" alt="" />

</div>
