# Hi, I'm Dhanush 👋

**M.S. Computer Science (AI/ML) @ Binghamton University (Dec 2026)** · ML / LLM engineer · Raleigh, NC

I build and test LLM systems: evaluation harnesses that find where models fail, and the software around them.
Open to new-grad **ML engineering, applied AI and software engineering** roles.

📍 Raleigh, NC · 📫 dhanush.kankanala@proton.me · 🔗 [LinkedIn](https://linkedin.com/in/dhanush-kankanala)

---

## 🔭 Featured projects

### [Debate-Failure Monitors vs. an Insider Agent](https://github.com/dhanush2001/Debate) · *M.S. capstone*
Three GPT-4o-mini agents debate CommonsenseQA while one insider argues for a wrong answer. The insider raises the
debate failure rate from **17% to 65%** (380 paired questions). Of **14** failure monitors, one inverts under attack
(AUROC **0.68 → 0.17**). Pre-registered, with a deviation log.
`Python` · `LiteLLM` · `OpenRouter` · `scikit-learn` · `pandas`

### LLM Code-Review Security Benchmark · *first-author research (code released after review)*
A multi-agent Developer-vs-Administrator evaluation harness. Across **~105,000** automated reviews, persuasive
messages raised the rate at which LLM reviewers approve flawed code from **16.0% to 26.3%** (5 models), and a
length-matched control rules out message length.
`Python` · `LiteLLM` · `Azure OpenAI` · `Pydantic` · `SciPy`

### [Nestmate: verified roommate matching, web + mobile](https://github.com/dhanush2001/nestmate)
A Next.js web app and an Expo (React Native) app on one shared data layer and one Supabase Postgres database.
Row-level security on every table, an optional Stripe Identity check, and 74 database security checks in CI.
`TypeScript` · `Next.js` · `React Native` · `Supabase` · `PostgreSQL`

### [SmokeTrace: where is the smoke in my air coming from?](https://github.com/dhanush2001/smoketrack) · *UB Hacking 2026*
Traces a city's air 72 hours backward through real wind data and matches the path to NASA FIRMS satellite fire
detections, with measured EPA AirNow air quality. 52 offline tests.
`Python` · `FastAPI` · `TimescaleDB` · `PostGIS` · `Leaflet`

### [Site Water Check: groundwater depth screening](https://github.com/dhanush2001/site-water-check)
Drop a pin and get the typical and seasonal-high depth to groundwater, from 7 public data sources (USGS, France,
England, USDA soil survey, NASA GRACE, ERA5-Land, a BGS model for Africa).
`Python` · `FastAPI` · `Leaflet` · `Chart.js`

### [Matrix Computation Engine](https://github.com/dhanush2001/matrix_computation_engine) · *team of 2*
Multithreaded C11/pthreads linear algebra: **4.9× speedup (28.8 GFLOPS)** on 2048×2048 matrix multiply on an
Apple M4. 318 correctness tests under AddressSanitizer and ThreadSanitizer.
`C` · `pthreads` · `Make` · `GitHub Actions`

### [LLaVA-Med + Sinkhorn-constrained residual mixing](https://github.com/dhanush2001/LLaVA-Med)
DeepSeek's mHC (multi-stream, Sinkhorn-constrained residual connections) implemented in Microsoft's 7B LLaVA-Med
and fine-tuned with LoRA and DeepSpeed on PathVQA. Results are being re-verified.
`PyTorch` · `Hugging Face Transformers` · `LoRA/PEFT` · `DeepSpeed`

<sub>Team projects: [Refund Desk](https://github.com/dhanush2001/Refund-agent) (an injection-resistant refund agent, PayPal AI Hackathon: I owned the threat model and security evaluation) · OrbitProof (lunar rover mission control, UB Hacking 2026, team of 4: I built the FastAPI backend)</sub>

<sub>More: [3S-Testing fork](https://github.com/dhanush2001/3S-Testing) (team project: a diffusion-model generator for synthetic test data, 36% lower estimation error than CTGAN on one shift benchmark) · [OmniBookReact](https://github.com/dhanush2001/OmniBookReact) (app-less ride booking: one ASP.NET Core API for web and SMS)</sub>

---

## 🛠️ Tech stack

**Languages:** Python · TypeScript · JavaScript · Java · C/C++ · SQL · C#
**ML / LLM:** PyTorch · Hugging Face Transformers · LoRA/PEFT · DeepSpeed · LLM evaluation / LLM-as-judge · multi-agent systems
**Backend / Web:** FastAPI · Next.js · React · React Native (Expo) · Supabase · ASP.NET Core · Flask · Spring Boot · Node.js
**Data:** pandas · NumPy · SciPy · scikit-learn · PostgreSQL (TimescaleDB, PostGIS) · MongoDB
**Tools:** Git · GitHub Actions · Linux/Unix

---

🏆 *3rd Place, Deloitte Quantum Sustainability Challenge 2026 (Team BU Quantum)* · [team code](https://github.com/tawheedrony/deloitte_challenge_2025)
