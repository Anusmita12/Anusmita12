<img src="assets/banner.svg" width="100%" alt="Anusmita Baruah. Full-stack development and machine learning.">

<p align="center">
  <img src="https://img.shields.io/badge/Focus-Full--stack%20development-ff9ec4?style=flat-square&labelColor=2a1c3d" alt="Focus: full-stack development">
  <img src="https://img.shields.io/badge/Also-Machine%20learning-b9a2ff?style=flat-square&labelColor=2a1c3d" alt="Also: machine learning">
  <img src="https://img.shields.io/badge/Open%20source-GSSoC%202026-ffd08a?style=flat-square&labelColor=2a1c3d" alt="Open source: GSSoC 2026">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/anusmita-baruah-560245334/"><img src="https://img.shields.io/badge/LinkedIn-Connect-ff9ec4?style=flat-square&labelColor=2a1c3d" alt="LinkedIn"></a>
  <a href="mailto:anushmita120@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-b9a2ff?style=flat-square&labelColor=2a1c3d&logo=gmail&logoColor=white" alt="Email"></a>
</p>

## About me

I'm Anusmita. I build full-stack applications and machine learning projects, from a contest platform that safely runs other people's code to models that read medical images.

- **Building:** [Online Judge](https://github.com/Anusmita12/online-judge)
- **Practising:** data structures and algorithms, working through the [Blind 75 in C++](https://github.com/Anusmita12/dsa-practice)
- **Contributing to:** open source through GSSoC 2026

## Tech stack

**Languages**

<img src="https://skillicons.dev/icons?i=python,cpp,ts" height="44" alt="Python, C++, TypeScript">

**Frontend**

<img src="https://skillicons.dev/icons?i=nextjs,react,tailwind" height="44" alt="Next.js, React, Tailwind CSS">

**Backend and databases**

<img src="https://skillicons.dev/icons?i=fastapi,flask,postgres,redis" height="44" alt="FastAPI, Flask, PostgreSQL, Redis">

**Machine learning**

<img src="https://skillicons.dev/icons?i=pytorch,sklearn" height="44" alt="PyTorch, scikit-learn">

**Tools**

<img src="https://skillicons.dev/icons?i=docker,git,github,githubactions,vercel" height="44" alt="Docker, Git, GitHub, GitHub Actions, Vercel">

## Projects

<p align="center">
  <a href="https://github.com/Anusmita12/online-judge"><img src="assets/online-judge.svg" width="400" alt="Online Judge: runs Python, C++ and Java submissions in isolated containers, with live contests"></a>
  <a href="https://github.com/Anusmita12/paypal"><img src="assets/tradepilot.svg" width="400" alt="TradePilot AI: a purchasing agent that negotiates quotes, with owner approval before payment"></a>
  <a href="https://github.com/Anusmita12/QuietCost"><img src="assets/quietcost.svg" width="400" alt="QuietCost: simulates what cities pay when supportive housing is delayed"></a>
  <a href="https://github.com/Anusmita12/infrabeacon"><img src="assets/infrabeacon.svg" width="400" alt="InfraBeacon: citizens report infrastructure problems with geotagged photos that AI classifies"></a>
  <a href="https://github.com/Anusmita12/atomquest-goaltracker"><img src="assets/goaltracker.svg" width="400" alt="GoalTracker: set, approve and review employee goals"></a>
</p>

<details>
<summary><b>Online Judge:</b> features and technical highlights</summary>
<br>

- Runs each submission in its own Docker container, with no network and limits on time, memory and processes
- Queues submissions in Redis, and recovers them if a worker crashes
- Hosts timed contests with a live leaderboard ranked by ICPC rules
- **Stack:** FastAPI, PostgreSQL, Redis, Docker, Next.js, TypeScript, and a process supervisor in C

</details>

<details>
<summary><b>TradePilot AI:</b> features and technical highlights</summary>
<br>

- The agent gathers quotes, negotiates and explains trade-offs, while the server controls prices and payments
- Any change to the approved cart needs a new approval from the owner
- Drafts evidence for payment disputes from stored records
- Tested offline with simulated suppliers and a PayPal stand-in, not yet against the live services
- **Stack:** FastAPI, PostgreSQL, React, TypeScript, PayPal API, Gemini

</details>

<details>
<summary><b>QuietCost:</b> features and my contribution</summary>
<br>

- Built by a team for the USAII Global AI Hackathon 2026
- Compares the cost of acting now with waiting, using a Markov model and 1,000 simulation runs, and shows results as ranges
- **My part:** the data pipeline, with loaders for five datasets, data quality checks and model calibration
- **Stack:** Python, FastAPI, Next.js, TypeScript, Gemini

</details>

<details>
<summary><b>InfraBeacon:</b> features and my contribution</summary>
<br>

- Built by a team to report potholes, broken lights, garbage and waterlogging
- Uses Gemini Vision to identify the problem and its severity, and checks for duplicate reports within 15 metres
- Shows reports on maps and heatmaps, with an admin dashboard
- **My part:** work on the Flask backend
- **Stack:** Flask, Flutter, Firestore, Cloud Run, Google Maps, Gemini

</details>

<details>
<summary><b>GoalTracker:</b> features and technical highlights</summary>
<br>

- Built for AtomQuest Hackathon 1.0
- Employees set weighted goals, managers approve or return them, and admins follow progress across the company
- Includes quarterly check-ins, CSV export and an audit trail
- **Stack:** Next.js, TypeScript, PostgreSQL, Tailwind CSS, Recharts
- **Live:** [atomquest-goal-portal-three.vercel.app](https://atomquest-goal-portal-three.vercel.app)

</details>

## Research ML projects

<p align="center">
  <a href="https://github.com/Anusmita12/conformal-skintone-prediction"><img src="assets/skin-tone.svg" width="400" alt="Skin Tone Conformal Prediction: tests whether skin cancer classifiers stay reliable across every skin tone"></a>
  <a href="https://github.com/Anusmita12/retinal_fundus"><img src="assets/retinal.svg" width="400" alt="Retinal CVD Risk: predicts cardiovascular risk from eye scans with a CNN and a graph of similar patients"></a>
  <a href="https://github.com/Anusmita12/cvd_prototype"><img src="assets/cvd.svg" width="400" alt="Heart Disease Prediction: sorts patients into risk levels with an ensemble of four models"></a>
  <a href="https://github.com/Anusmita12/spam-email-classifier"><img src="assets/spam.svg" width="400" alt="Spam Classifier: flags spam messages with a confidence score in a small web app"></a>
</p>

<details>
<summary><b>Research ML projects:</b> technical details</summary>
<br>

| Project | Approach |
|---|---|
| **Skin Tone Conformal Prediction** | Trains on one skin image dataset and tests on another, then checks reliability for each skin tone, including when the tone is unknown |
| **Retinal CVD Risk** | Combines ResNet18 with a graph attention network: 81.2% accuracy and 0.843 AUC on a dataset of 2,903 patients |
| **Heart Disease Prediction** | Combines logistic regression, SVM, random forest and XGBoost, with SMOTE for class imbalance |
| **Spam Classifier** | Compares Naive Bayes, logistic regression and a linear SVM. The final model is logistic regression with TF-IDF |

</details>

## Open source: GSSoC 2026

| Project | What I added | Status |
|---|---|---|
| [SahiDawa](https://github.com/RatLoopz/sahidawa-india) | Side-by-side medicine comparison with searchable selection | [Merged](https://github.com/RatLoopz/sahidawa-india/pull/353), labelled *exceptional quality* |
| [CodeLens](https://github.com/kunalverma2512/CodeLens) | Fixed mobile menu overflow and scrolling, and added Escape to close | [Merged](https://github.com/kunalverma2512/CodeLens/pull/93), labelled *exceptional quality* |
| [Hybrid Recommender](https://github.com/leonagoel/hybrid-recommender) | Dark and light mode that remembers your choice | [Merged](https://github.com/leonagoel/hybrid-recommender/pull/202) |
| [AI Dev Assistant](https://github.com/imDarshanGK/AI-dev-assistant) | Thumbnails for shared analysis results | [Open](https://github.com/imDarshanGK/AI-dev-assistant/pull/948) |

## GitHub stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Anusmita12&hide=stars,issues&hide_rank=true&hide_border=true&bg_color=1c1329&title_color=ff9ec4&text_color=cdbfe0&icon_color=ffd08a&show_icons=true&disable_animations=true" height="165" alt="GitHub stats for Anusmita12">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Anusmita12&layout=compact&disable_animations=true&hide=jupyter%20notebook&hide_border=true&bg_color=1c1329&title_color=ff9ec4&text_color=cdbfe0" height="165" alt="Most used languages">
</p>
