# Hi, I'm Dhanush 👋

**MS CS @ Binghamton University (Dec 2026)** · ML / LLM Systems Engineer

I build and evaluate ML and LLM systems — fine-tuning vision-language models, multi-agent evaluation harnesses, and high-performance numerical code.
Comfortable across the stack, with a focus on ML engineering, model serving, and
applied research.

🎯 **Open to new-grad / early-career roles** — ML engineering · inference / model serving · software engineering

📍 Raleigh, NC · 📫 dhanush.kankanala@proton.me · 🔗 [LinkedIn](https://linkedin.com/in/dhanush-kankanala)

---

## 🔭 Featured Projects

### LLM Code-Review Security Benchmark · *first-author research (code released after review)*
Multi-agent evaluation harness (Developer vs. Administrator agents) measuring how LLMs approve
flawed code under persuasion. Found a **12.7-point** robustness drop across **5 models** over
**15,000** runs, validated with McNemar significance tests.
`Python` · `LiteLLM` · `Azure OpenAI` · `Pydantic` · `SciPy`

### [Debate-Failure Monitors vs. an Insider Agent](https://github.com/dhanush2001/Debate) · *M.S. capstone*
Three GPT-4o-mini agents debate CommonsenseQA while one insider argues for a wrong answer. The
insider raises the debate failure rate from **17% to 65%** (380 paired questions), and of
**14** failure monitors, one inverts under attack (AUROC **0.68 → 0.17**).
`Python` · `LiteLLM` · `OpenRouter` · `scikit-learn` · `pandas`

### [LLaVA-Med + mHC — Medical Vision-Language Model](https://github.com/dhanush2001/LLaVA-Med)
Extended Microsoft's 7B biomedical VLM by implementing DeepSeek's **mHC residual module**
(Sinkhorn-Knopp projection onto the Birkhoff polytope), raising open-ended **PathVQA** accuracy
from **23.2% to 29.0%** (overall 57.2% to 59.1%). Fine-tuned with LoRA and DeepSpeed ZeRO-2.
`PyTorch` · `Hugging Face Transformers` · `LoRA/PEFT` · `DeepSpeed`

### [Matrix Computation Engine — High-Performance Linear Algebra](https://github.com/dhanush2001/matrix_computation_engine)
Multithreaded linear-algebra library in C (matmul, matrix-vector, dot, AXPY) with **tiled
cache-blocking** for maximum cache reuse and native performance tuning.
`C` · `pthreads` · `Makefile`

### [3S-Testing — Synthetic Data for Subgroup Evaluation](https://github.com/dhanush2001/3S-Testing)
Added a DDPM synthetic-data generator alongside the existing CTGAN baseline, with automated
fidelity checks; the DDPM generator had **36%** lower average evaluation error than CTGAN under
subgroup and marginal-shift conditions.
`Python` · `SYNTHCITY` · `pandas`

### [OmniBookReact — App-less Ride Booking](https://github.com/dhanush2001/OmniBookReact)
Book a ride from the web or by plain SMS with no app to install: one ASP.NET Core REST API behind
a React + Leaflet web client and an SMS gateway built on the open-source SMSdroid app.
`React` · `JavaScript` · `ASP.NET Core` · `C#` · `SQL Server`

<sub>More: [Celeste](https://github.com/dhanush2001/Celeste) — interactive 3D visualization of ESA datasets with Firebase real-time sync (VR + Android).</sub>

---

## 🛠️ Tech Stack

**Languages:** Python · SQL · Java · C/C++ · JavaScript · TypeScript
**ML / LLM:** PyTorch · Hugging Face Transformers · LoRA/PEFT · DeepSpeed · LLM evaluation / LLM-as-judge · multi-agent systems · Azure OpenAI
**Backend / Web:** FastAPI · Flask · Spring Boot · Node.js · React · ASP.NET Core · REST APIs · Pydantic
**Data:** pandas · NumPy · SciPy · statistical testing · synthetic data · anomaly detection
**Databases:** PostgreSQL · MySQL · MongoDB · Firebase
**Systems & Tools:** Git · GitHub Actions · Linux/Unix · pthreads · Makefile

---

🏆 *3rd Place — Deloitte Quantum Sustainability Challenge 2026 (Team BU Quantum)*
