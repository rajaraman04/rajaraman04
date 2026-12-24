<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/profile/intro-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/profile/intro-light.svg"><img src="./assets/profile/intro-dark.svg" width="100%" alt="Rajaraman Rajagopalan • Applied AI Engineer • Open to Full Time and Internship roles"></picture>

### 👋 I build AI systems that check their own work.

I’m Rajaraman. I build AI applications and backend systems, investigate where they fail, and measure whether my fixes work.

🎓 M.S. in Computer Science · Binghamton University, SUNY · 4.0 GPA · Expected May 2027  
📍 Binghamton, NY · Open to remote, hybrid and on-site roles across the US

<a href="https://www.rajaraman.dev"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/profile/portfolio-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/profile/portfolio-light.svg"><img src="./assets/profile/portfolio-dark.svg" width="23%" alt="Portfolio"></picture></a> <a href="https://github.com/rajaraman04/rajaraman04/raw/main/Resume_Rajaraman_Rajagopalan.pdf"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/profile/resume-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/profile/resume-light.svg"><img src="./assets/profile/resume-dark.svg" width="23%" alt="Download résumé"></picture></a> <a href="https://www.linkedin.com/in/rajaraman04/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/profile/linkedin-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/profile/linkedin-light.svg"><img src="./assets/profile/linkedin-dark.svg" width="23%" alt="LinkedIn"></picture></a> <a href="mailto:rajaramansiva667@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/profile/mail-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/profile/mail-light.svg"><img src="./assets/profile/mail-dark.svg" width="23%" alt="Email Rajaraman"></picture></a>

## 💼 Professional Experience

### NutriScan · AI Engineer / Backend Intern
**Sep 2026 – Present**

- I validate Gemini’s nutrition estimates through two layers of checks and monitor results for failures.
- I tested the pipeline against **42 adversarial cases** to see which inputs could produce unreliable results.

### Universal Instruments · Design Project Intern
**May – Jun 2025**

- I connected **four LoRaWAN sensors** to a dashboard for solar manufacturing.
- I built a React page so staff could enter readings manually when sensor data was unavailable.

[Explore my work experience →](https://www.rajaraman.dev/#experience)

## ⚡ Engineering highlights

<a href="https://github.com/rajaraman04/PolicyPilot"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/profile/metric1-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/profile/metric1-light.svg"><img src="./assets/profile/metric1-dark.svg" width="49%" alt="PolicyPilot: 9 → 0 fabricated citations across a 39-question evaluation."></picture></a> <a href="https://github.com/rajaraman04/PolicyPilot"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/profile/metric2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/profile/metric2-light.svg"><img src="./assets/profile/metric2-dark.svg" width="49%" alt="PolicyPilot: observed first query fell from about 85s to 5s, excluding startup."></picture></a>

<a href="https://github.com/rajaraman04/AgenticVision"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/profile/metric3-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/profile/metric3-light.svg"><img src="./assets/profile/metric3-dark.svg" width="49%" alt="Agentic Vision: 10 of 10 math errors detected in the evaluation."></picture></a> <a href="https://github.com/rajaraman04/AutoML_Project"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/profile/metric4-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/profile/metric4-light.svg"><img src="./assets/profile/metric4-dark.svg" width="49%" alt="AutoML: 60+ tracked MLflow runs."></picture></a>

<sub>Each card links to the code. First-query timings are my own observations and exclude server startup.</sub>

## 🔍 What broke and how I fixed it

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/profile/loop-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/profile/loop-light.svg"><img src="./assets/profile/loop-dark.svg" width="100%" alt="Build a solution → find edge cases → trace the cause → rerun the tests"></picture>

### [PolicyPilot](https://github.com/rajaraman04/PolicyPilot) · Agentic RAG for compliance

A policy answer can sound convincing even when the cited page doesn’t support it. I built a verifier that checks each document and page against the retrieved sources.

**9 → 0 fabricated citations** on a 39-question evaluation. The trade-off was lower citation coverage.

<details>
<summary>Why coverage fell · Open the citation check</summary>

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/profile/citations-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/profile/citations-light.svg"><img src="./assets/profile/citations-dark.svg" width="100%" alt="A reference to page 99 is marked unverified when only page 8 was retrieved."></picture>

The verifier marks unsupported references as `[unverified]`. In the baseline comparison, citation coverage went from 76.7% to 66.1% because those references no longer counted as evidence.

Python · LangGraph · FastAPI · ChromaDB · [Read the case study](https://www.rajaraman.dev/projects/policypilot)

</details>

### [Agentic Vision](https://github.com/rajaraman04/AgenticVision) · Document intelligence

A clean receipt kept failing my arithmetic checks. I compared the scan, hand-labeled values and model output. The model had read promotional text as a discount.

**10/10 genuine math errors detected** in the evaluation. The correction loop reconciled 6 of those 10 cases.

<details>
<summary>How I separated extraction errors from validator errors</summary>

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/profile/invoice-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/profile/invoice-light.svg"><img src="./assets/profile/invoice-dark.svg" width="100%" alt="A receipt with an invented discount triggers an arithmetic mismatch."></picture>

All five flags on clean documents came from the same extraction error. I kept the arithmetic check, bounded the retries and retained unresolved attempts for review.

Python · Claude Vision · Pydantic · Docker · [Read the case study](https://www.rajaraman.dev/projects/agentic-vision)

</details>

### [AutoML Platform](https://github.com/rajaraman04/AutoML_Project) · Model comparison and tuning

A prediction request could contain every required value in the wrong order. I saved the feature names during training and rebuilt each incoming row against that schema.

**0.973 cross-validation ROC-AUC** with CatBoost on 1,000 synthetic samples, with 0.979 on the held-out test split.

<details>
<summary>How I checked feature order and compared validation with test scores</summary>

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/profile/features-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/profile/features-light.svg"><img src="./assets/profile/features-dark.svg" width="100%" alt="The prediction pipeline reorders Fare and Age to match the training schema."></picture>

I reused the fitted categorical encoders at prediction time. I also tested different splits. On Titanic, one LightGBM run scored 83.01% in cross-validation and 74.30% on the test set. That gap is why I report both.

Python · Optuna · MLflow · PyTorch · [Read the case study](https://www.rajaraman.dev/projects/automl)

</details>

### [GN-BigGAN](https://github.com/ML-FinalProject/GN-GAN) · Graduate research

In a two-person project at Binghamton, we studied GAN training stability on CIFAR-10. At the checkpoints we evaluated, standard SGD with exponential moving averages achieved a lower FID than the dynamic variant. [See the comparison](https://www.rajaraman.dev/projects/gn-biggan)

## 🛠️ Tools I use

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/profile/stack-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/profile/stack-light.svg"><img src="./assets/profile/stack-dark.svg" width="100%" alt="Python, LangChain, LangGraph, FastAPI, PyTorch, MLflow, MongoDB and Docker"></picture>

**Primary language** · Python  
**Also worked with** · C++, TypeScript, JavaScript, SQL  
**AI and evaluation** · RAG, multimodal extraction, Pydantic, pytest  
**Applications and delivery** · Node.js, React, Streamlit, GitHub Actions

**AWS certifications** · AWS Certified AI Practitioner · AWS Certified Cloud Practitioner

## 🧬 GitHub activity

<a href="https://github.com/rajaraman04?tab=overview"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/profile/activity-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/profile/activity-light.svg"><img src="./assets/profile/activity-dark.svg" width="100%" alt="52-week public GitHub calendar snapshot through 2026-12-24. 36 active days."></picture></a>

<sub>Public GitHub activity through 24 December 2026. Each column is a week. Larger nodes represent higher daily activity levels. The connections are decorative.</sub>

## 🥾 Beyond the keyboard

Outside work, I’m usually at the gym chasing a better lift or out on a hiking trail. The same stubbornness that makes me profile a slow function until I find the bottleneck is what gets me up the next hill.

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/profile/trail-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/profile/trail-light.svg"><img src="./assets/profile/trail-dark.svg" width="100%" alt="See you on the trail."></picture>

### Let’s build AI people can rely on.

If your team is shipping LLM-powered products where accuracy and trust matter, [email me](mailto:rajaramansiva667@gmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/rajaraman04/).
