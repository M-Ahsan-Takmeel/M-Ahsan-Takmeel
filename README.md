# 💫 About Me:
Hi, I’m Ahsan Takmeel<br>I’m a passionate AI Engineer exploring Automation, GEN AI, and Machine Learning.<br>I love building projects, learning new technologies, and turning ideas into functional solutions.<br>My focus is on improving my skills every day, Networking with people like me and contributing to impactful work in tech.


## 🌐 Socials:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/Muhammad Ahsan Takmeel) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:ahsantakmeel516@gmail.com) 

## 🚀 Latest Project — Battleship AI

> **Nine AI agents. One hidden ship that fights back. Zero hard-coded `scipy`.**

I built **Battleship AI**, a complete, reproducible AI project where nine hunter agents — one for each major AI course topic — compete against an enemy ship that moves after every salvo.

The project includes a headless game engine, three enemy movement models (`E0`, `E1`, `E2`), nine textbook algorithms, a multiprocessing experiment runner, failure analysis, and a bright Tkinter dashboard designed for classroom demos and projectors.

<p align="center">
  <img src="https://raw.githubusercontent.com/M-Ahsan-Takmeel/battleship-ai/main/docs/screenshots/gui_dashboard.png" alt="Battleship AI command-centre dashboard showing the board, belief heatmap, entropy chart, and agent performance" width="100%" />
</p>

### 🧠 The nine agents

| Agent | AI topic | Algorithm |
|---|---|---|
| **SEARCH** | Search | BFS, DFS, UCS, A* |
| **GAME** | Game theory | Minimax, expectiminimax, alpha-beta |
| **LP** | Linear programming | Zero-sum mixed strategy via simplex |
| **BAYES** | Bayesian networks | Belief update without prediction |
| **HMM** | Hidden Markov Models | Forward filtering with motion prediction |
| **QL** | MDP / reinforcement learning | Tabular Q-learning over four tactics |
| **CSP** | Constraint satisfaction | AC-3 + backtracking with MRV/LCV |
| **LOGIC** | Logic | CNF knowledge base + DPLL entailment |
| **GA** | Genetic algorithms | Evolved cell-scoring heuristic |

### 📈 What the experiments showed

- **GAME** is the strongest agent in Mode A against the hardest enemy, sinking it in **23.5 shells** with 100% success.
- **HMM** is best against the random drifter (**34.8 shells**) and dominates Mode B with a noisy radar, dropping to about **9 shells** per game.
- **LP** stays close behind at **26.3–43.6 shells**, showing how a zero-sum mixed strategy works in practice.
- **Wrong model = big penalty:** assuming the random enemy model (`E0`) while the real enemy is cautious (`E2`) costs **+35.5 shells**.
- The full project has **227 passing tests** and regenerates all CSVs, plots, and trained models from scripts.

| Performance comparison | HMM model mismatch |
|---|---|
| ![Shells by agent and enemy](https://raw.githubusercontent.com/M-Ahsan-Takmeel/battleship-ai/main/results/shells_by_agent_enemy.png) | ![HMM mismatch matrix](https://raw.githubusercontent.com/M-Ahsan-Takmeel/battleship-ai/main/results/mismatch_matrix.png) |

### ⚡ Quick start

```bash
git clone https://github.com/M-Ahsan-Takmeel/battleship-ai.git
cd battleship-ai
pip install -r requirements.txt
python3 -m battleship.gui
```

[![View Repository](https://img.shields.io/badge/GitHub-Battleship%20AI-0f2744?style=for-the-badge&logo=github)](https://github.com/M-Ahsan-Takmeel/battleship-ai)
[![Course Mapping](https://img.shields.io/badge/Docs-Course%20Mapping-047857?style=for-the-badge&logo=markdown)](https://github.com/M-Ahsan-Takmeel/battleship-ai/blob/main/docs/course_mapping.md)

---

## 📌 Project List

| Project | What it does |
|---|---|
| 🚢 **[Battleship AI](https://github.com/M-Ahsan-Takmeel/battleship-ai)** | 9 AI agents vs an evading enemy ship — search, game theory, LP, Bayes, HMM, Q-learning, CSP, logic, GA, experiments, and a Tkinter dashboard. |
| 🔐 **[HierVault](https://github.com/M-Ahsan-Takmeel/hiervault)** | Priority-based secure vault with Bell-LaPadula and Biba models and a `SECURE_MODE` switch for attack/defence demos. |
| 📊 **[PSX Flow Engine](https://github.com/M-Ahsan-Takmeel/psx-flow-engine)** | PSX/NCCPL institutional flow analytics with lead-lag IC, sector rotation, HMM regimes, and a dark heatmap. |
| 🤖 **[PSX ML Predictor](https://github.com/M-Ahsan-Takmeel/psx-ml-predictor)** | Leak-free ML pipeline predicting next-day price direction for Pakistan Stock Exchange equities. |
| 📉 **[RiskLens](https://github.com/M-Ahsan-Takmeel/RiskLens)** | Position sizing and risk-of-ruin simulator. |
| 📑 **[Glance](https://github.com/M-Ahsan-Takmeel/Glance)** | Turns `.docx` documents into clean, navigable slide presentations with AI-structured content. |

# 💻 Tech Stack:
![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white) ![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white) ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white) ![mlflow](https://img.shields.io/badge/mlflow-%23d9ead3.svg?style=for-the-badge&logo=numpy&logoColor=blue) ![Canva](https://img.shields.io/badge/Canva-%2300C4CC.svg?style=for-the-badge&logo=Canva&logoColor=white)
# 📊 GitHub Stats:
![](https://github-readme-stats.vercel.app/api?username=M-Ahsan-Takmeel&theme=dark&hide_border=false&include_all_commits=false&count_private=false)<br/>
![](https://nirzak-streak-stats.vercel.app/?user=M-Ahsan-Takmeel&theme=dark&hide_border=false)<br/>
![](https://github-readme-stats.vercel.app/api/top-langs/?username=M-Ahsan-Takmeel&theme=dark&hide_border=false&include_all_commits=false&count_private=false&layout=compact)

---
[![](https://visitcount.itsvg.in/api?id=M-Ahsan-Takmeel&icon=0&color=0)](https://visitcount.itsvg.in)

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->
