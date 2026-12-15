<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:115E59,100:38BDF8&height=185&section=header&text=Shaswat%20Tiwari&fontSize=46&fontColor=F8FAFC&fontAlignY=36&desc=ML%20Engineering%20%7C%20Full-Stack%20%7C%20Measured%20Systems&descSize=16&descAlignY=59&animation=fadeIn" alt="Shaswat Tiwari — ML Engineering, Full-Stack, Measured Systems" />

<a href="https://github.com/Shaswat1110">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=2800&pause=1000&color=38BDF8&center=true&vCenter=true&width=760&lines=Building+ML+systems+and+measuring+them+honestly;0.846+mIoU+on+116+unseen+cars;89%25+text-to-SQL+accuracy+on+a+56-question+gold+set;20%2C000+simulated+seasons+across+7+leagues;Open+to+SDE+%2F+ML+engineering+internships" alt="Animated intro" />
</a>

<p>
  <a href="https://www.linkedin.com/in/shaswattiwari1110"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://leetcode.com/u/Shaswat1110"><img src="https://img.shields.io/badge/LeetCode-Shaswat1110-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode"/></a>
  <a href="mailto:shaswattiwari1110@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://drive.google.com/file/d/13N7e9WGMaTcE8nKTOzo0Z4LQlj6fZhLQ/view?usp=sharing"><img src="https://img.shields.io/badge/Resume-View_PDF-115E59?style=flat-square&logo=googledrive&logoColor=white" alt="Resume"/></a>
  <img src="https://komarev.com/ghpvc/?username=Shaswat1110&style=flat-square&color=38BDF8&label=PROFILE+VIEWS" alt="Profile views"/>
</p>

</div>

---

## A little about me

<table>
<tr>
<td width="200" valign="middle" align="center">

<img src="assets/profile.png" width="180" alt="Shaswat Tiwari"/>

</td>
<td valign="middle">

I'm a third-year **B.Tech CSE** student at **SMIT, Sikkim** (CGPA 8.03), and I build end-to-end ML and full-stack systems that I can put numbers on.

I care less about a model that "works" and more about *knowing how well it works*: splitting data by car instead of by image to stop leakage, confirming ties with a paired bootstrap, and gating every deploy behind checks. Three projects are live on my GitHub, each with an evaluation I can defend.

</td>
</tr>
</table>

## What I work on

<table>
<tr>
<td width="33%" valign="top">

### Machine learning

Computer vision, segmentation, probabilistic forecasting, ranking and retrieval, with honest evaluation and error analysis.

</td>
<td width="33%" valign="top">

### Full-stack

FastAPI and React apps with auth, background jobs, ONNX export and real test suites (pytest, Vitest, Playwright, axe).

</td>
<td width="33%" valign="top">

### Shipping

Docker, GitHub Actions CI/CD, scheduled refresh-and-deploy pipelines, and checks that gate every publish.

</td>
</tr>
</table>

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

### [RoadVision](https://github.com/Shaswat1110/RoadVision)

Road-scene segmentation on dashcam video. **SegFormer-B0 vs DeepLabV3+** on 7,895 training images, tested on 1,005 held-out images from **116 unseen cars**.

- **0.846 vs 0.843 mIoU**, a tie confirmed with a paired bootstrap
- **54%** of errors sit within 4 px of class edges
- Dropping the 9% most uncertain pixels removes **~86%** of errors
- DeepLabV3+ is **1.5x faster** on CPU (84 ms vs 126 ms)

<sub>Python · PyTorch · ONNX · FastAPI · React · TypeScript</sub>

</td>
<td width="50%" valign="top">

### [Supply Chain Analytics Copilot](https://github.com/Shaswat1110/supply-chain-copilot)

Ask supply chain questions in plain English. **Text-to-SQL** over **99,441 orders**, read-only and SELECT-only, with one error-driven retry.

- **79% → 89%** execution accuracy on a 56-question gold set
- BM25 policy search with citations (12/14 right in top 3)
- Role-based login (scrypt, signed tokens, rate limits)
- Docker, CI and Render deploy

<sub>Python · FastAPI · DuckDB · BM25 · React · Docker</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [League Predictor](https://github.com/Shaswat1110/league-predictor) · [live](https://league-predictor.pages.dev)

Title, top-four, relegation and top-scorer odds for **7 leagues** from a Poisson + Elo model and **20,000 simulated seasons**.

- Beats a baseline on held-out log loss in **6 of 7 leagues**
- 80% ranges hold the real points total for **78-90%** of clubs
- Refreshes and deploys **twice a day** via GitHub Actions

<sub>Python · Poisson · Elo · Monte Carlo · Cloudflare Pages</sub>

</td>
<td width="50%" valign="top">

### [Intelligent Candidate Ranking](https://github.com/Shaswat1110/redrob-hackathon-ranking)

Hackathon project: a two-stage ranker for **100,000 candidate profiles**. BM25 + dense embeddings fused with RRF to a top 1,000, then cross-encoder reranking, all precomputed offline.

- Runtime ranker finishes in **under 10 s** on CPU (limit was 5 min)
- O(1) memory using only Python and Pandas

<sub>Python · BM25 · Sentence Transformers · Cross-Encoder · RRF</sub>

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
<img src="https://skillicons.dev/icons?i=pytorch,sklearn,numpy,pandas,fastapi,react,nodejs,spring" alt="PyTorch, scikit-learn, NumPy, Pandas, FastAPI, React, Node.js, Spring Boot"/>
</p>

**Tools and databases**

<p>
<img src="https://skillicons.dev/icons?i=git,github,githubactions,docker,kafka,maven,mysql,sqlite,vscode" alt="Git, GitHub, GitHub Actions, Docker, Kafka, Maven, MySQL, SQLite, VS Code"/>
</p>

**AI / ML:** Deep Learning · Computer Vision · Vision Transformers · Diffusion Models · Generative AI · Text-to-SQL / RAG  
**Also:** ONNX · DuckDB · Playwright · SQL

## Currently exploring

- **Virtual try-on:** human parsing, pose, garment alignment, ViT, thin-plate spline warping and diffusion models. Co-writing a theory paper with a faculty mentor.
- **Neuromorphic computing:** a proof of concept in [`neuromorphic-poc`](https://github.com/Shaswat1110/neuromorphic-poc).
- **Deep learning, formally:** Elite + Silver medalist in NPTEL's Deep Learning (IIT Ropar, 87%).

## Certifications and experience

- 🏅 **Deep Learning, Elite + Silver Medalist** · NPTEL, IIT Ropar
- 📚 **Supervised Machine Learning: Regression and Classification** · [DeepLearning.AI and Stanford Online](https://coursera.org/share/4588a71c3687ee73bf9eaf0549a70b81)
- 📚 **Advanced Learning Algorithms** · [DeepLearning.AI and Stanford Online](https://coursera.org/share/aafddaaf6ef9804b68c66fd570dc7c63)
- ☕ **J.P. Morgan Software Engineering Virtual Experience** · [Forage](https://www.theforage.com/completion-certificates/Sj7temL583QAYpHXD/E6McHJDKsQYh79moz_Sj7temL583QAYpHXD_6a33d4fb315e8f0712c2a425_1782150190086_completion_certificate.pdf): Kafka listener in a Spring Boot service
- 🎤 **Reverb Debate Club** · Asian Parliamentary and Oxford tournaments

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
