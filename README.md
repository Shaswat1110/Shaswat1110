<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:115E59,100:38BDF8&height=185&section=header&text=Shaswat%20Tiwari&fontSize=46&fontColor=F8FAFC&fontAlignY=36&desc=ML%20Engineering%20%7C%20Full-Stack%20%7C%20Measured%20Systems&descSize=16&descAlignY=59&animation=fadeIn" alt="Shaswat Tiwari — ML Engineering, Full-Stack, Measured Systems" />

<a href="https://github.com/Shaswat1110">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=2800&pause=1000&color=38BDF8&center=true&vCenter=true&width=900&lines=Builds+ML+systems%2C+then+measures+them+honestly;RoadVision%3A+road+segmentation%2C+0.846+mIoU+on+116+unseen+cars;Supply+Chain+Copilot%3A+plain-English+to+SQL%2C+89%25+accurate;League+Predictor%3A+20%2C000+simulated+seasons%2C+7+leagues;Open+to+SDE+%2F+ML+engineering+internships" alt="Animated intro" />
</a>

<p>
  <a href="https://www.linkedin.com/in/shaswattiwari1110"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://leetcode.com/u/Shaswat1110"><img src="https://img.shields.io/badge/LeetCode-Shaswat1110-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode"/></a>
  <a href="https://mail.google.com/mail/?view=cm&fs=1&to=shaswattiwari1110@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://komarev.com/ghpvc/?username=Shaswat1110&style=flat-square&color=38BDF8&label=PROFILE+VIEWS" alt="Profile views"/>
</p>

</div>

---

## A little about me

<img align="right" src="assets/profile.png" width="170" alt="Shaswat Tiwari"/>

I'm a third-year **B.Tech CSE** student at **SMIT, Sikkim**, and I build end-to-end ML and full-stack systems that I can put numbers on.

I like to understand how something works at the concept level first, then build it and run it to see if it holds up. That's why I care less about a model that "works" and more about *knowing how well it works*: I test on data it has never seen (in RoadVision, whole cars are held out, so near-identical frames of the same car can't leak into the test set), confirm close results with a statistical test, and gate every deploy behind automated checks. Three personal projects and a hackathon build are below, each with numbers I can defend.

<br clear="right"/>

---

### What I work on

🧠 **Machine learning:** computer vision, segmentation, probabilistic forecasting, ranking and retrieval, with error analysis instead of just a headline score.  
🛠️ **Full-stack:** FastAPI and React apps with auth, background jobs, ONNX export and real test suites (pytest, Vitest, Playwright, axe).  
🚀 **Shipping:** Docker, GitHub Actions CI/CD, scheduled refresh-and-deploy pipelines, and checks that gate every publish.

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

**🚗 RoadVision** — Road-Scene Segmentation

SegFormer-B0 vs DeepLabV3+ on dashcam video, tested on **116 cars it never saw**. **0.846 vs 0.843 mIoU** (a tie, confirmed by paired bootstrap). Dropping the 9% most uncertain pixels removes **~86%** of errors.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/> <img src="https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/> <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>

<a href="https://github.com/Shaswat1110/RoadVision"><img src="https://img.shields.io/badge/View_repo-115E59?style=flat-square&logo=github&logoColor=white" alt="View repo"/></a>

</td>
<td width="50%" valign="top">

**🔎 Supply Chain Copilot** — Text-to-SQL

Plain-English questions over **99,441 orders**, read-only SELECT queries with one error-driven retry. Accuracy **79% → 89%** on a 56-question gold set, plus cited BM25 policy search and role-based login.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/> <img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black" alt="DuckDB"/> <img src="https://img.shields.io/badge/BM25-334155?style=flat-square" alt="BM25"/> <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/> <img src="https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black" alt="Render"/>

<a href="https://github.com/Shaswat1110/supply-chain-copilot"><img src="https://img.shields.io/badge/View_repo-115E59?style=flat-square&logo=github&logoColor=white" alt="View repo"/></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**⚽ League Predictor** — Football Season Forecasts

Title, top-four, relegation and top-scorer odds for **7 leagues** from **20,000 simulated seasons**. Beats a baseline on log loss in **6 of 7 leagues**; refreshes and deploys twice a day.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/Poisson_+_Elo-334155?style=flat-square" alt="Poisson + Elo"/> <img src="https://img.shields.io/badge/Monte_Carlo-334155?style=flat-square" alt="Monte Carlo"/> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/> <img src="https://img.shields.io/badge/Cloudflare_Pages-F38020?style=flat-square&logo=cloudflarepages&logoColor=white" alt="Cloudflare Pages"/>

<a href="https://github.com/Shaswat1110/league-predictor"><img src="https://img.shields.io/badge/View_repo-115E59?style=flat-square&logo=github&logoColor=white" alt="View repo"/></a> <a href="https://league-predictor.pages.dev"><img src="https://img.shields.io/badge/Live_site-38BDF8?style=flat-square&logo=cloudflarepages&logoColor=black" alt="Live site"/></a>

</td>
<td width="50%" valign="top">

**🏆 Candidate Ranking** — Hackathon Project

Two-stage ranker for **100,000 profiles**: BM25 + embeddings fused with RRF to a top 1,000, then cross-encoder reranking. Runs in **under 10 s** on CPU (limit: 5 min) with O(1) memory.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/BM25-334155?style=flat-square" alt="BM25"/> <img src="https://img.shields.io/badge/Sentence_Transformers-334155?style=flat-square" alt="Sentence Transformers"/> <img src="https://img.shields.io/badge/Cross--Encoder-334155?style=flat-square" alt="Cross-Encoder"/> <img src="https://img.shields.io/badge/RRF-334155?style=flat-square" alt="RRF"/> <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas"/>

<a href="https://github.com/Shaswat1110/redrob-hackathon-ranking"><img src="https://img.shields.io/badge/View_repo-115E59?style=flat-square&logo=github&logoColor=white" alt="View repo"/></a>

</td>
</tr>
</table>

## Tools I use

**Languages**

<p>
<img src="https://skillicons.dev/icons?i=c,cpp,python,java,js,ts" alt="C, C++, Python, Java, JavaScript, TypeScript"/>
</p>

**Frameworks, ML and web**

<p>
<img src="https://skillicons.dev/icons?i=pytorch,sklearn,fastapi,react,nodejs,spring" alt="PyTorch, scikit-learn, FastAPI, React, Node.js, Spring Boot"/>
</p>

**Tools and databases**

<p>
<img src="https://skillicons.dev/icons?i=git,github,githubactions,docker,kafka,maven,mysql,sqlite,vscode" alt="Git, GitHub, GitHub Actions, Docker, Kafka, Maven, MySQL, SQLite, VS Code"/>
</p>

**AI / ML:** Deep Learning · Computer Vision · Vision Transformers · Diffusion Models · Generative AI · Text-to-SQL / RAG  
**Also:** NumPy · Pandas · ONNX · DuckDB · Playwright · SQL

## Currently exploring

- **Virtual try-on:** human parsing, pose, garment alignment, ViT, thin-plate spline warping and diffusion models. Co-writing a theory paper with a faculty mentor.
- **Neuromorphic computing:** a proof of concept in [`neuromorphic-poc`](https://github.com/Shaswat1110/neuromorphic-poc).

## GitHub activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Shaswat1110&show_icons=true&hide_border=true&rank_icon=github&theme=transparent&title_color=38BDF8&icon_color=38BDF8&text_color=64748B" height="165" alt="GitHub stats"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Shaswat1110&layout=compact&hide_border=true&theme=transparent&title_color=38BDF8&text_color=64748B" height="165" alt="Most used languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Shaswat1110&hide_border=true&background=00000000&ring=38BDF8&fire=38BDF8&currStreakLabel=38BDF8&sideLabels=64748B&dates=64748B&currStreakNum=64748B&sideNums=64748B" height="165" alt="GitHub streak"/>
  <img src="https://leetcard.jacoblin.cool/Shaswat1110?theme=dark&font=JetBrains%20Mono&ext=activity&border=0" height="165" alt="LeetCode stats"/>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Shaswat1110/Shaswat1110/output/github-contribution-grid-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Shaswat1110/Shaswat1110/output/github-contribution-grid-snake.svg"/>
    <img alt="Animated GitHub contribution graph" src="https://raw.githubusercontent.com/Shaswat1110/Shaswat1110/output/github-contribution-grid-snake.svg" width="100%"/>
  </picture>
</p>

<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:38BDF8,50:115E59,100:0F172A&height=90&section=footer" alt="" />
</div>
