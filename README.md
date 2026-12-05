<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:111827,55:374151,100:F97316&text=GIT%20%26%20ML%20PRACTICE&fontSize=44&fontColor=FFFFFF&fontAlignY=38&desc=Version%20control%20fundamentals%20%2B%20a%20first%20regression%20notebook&descSize=14&descAlignY=60&descColor=FFEDD5" width="100%" alt="Git learning banner"/>

**Where I practised Git, GitHub and my first end-to-end regression workflow.**

[![Git](https://img.shields.io/badge/Git-Version%20Control-F05032?style=flat-square&logo=git&logoColor=white)](https://git-scm.com)
[![GitHub](https://img.shields.io/badge/GitHub-Practice-181717?style=flat-square&logo=github&logoColor=white)](https://github.com)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org)

[Overview](#overview) · [Screenshot](#screenshot) · [What's inside](#whats-inside) · [Run it](#run-it) · [Results](#results)

</div>

---

## Overview

This is my starter repository for learning **Git and GitHub** while building a small machine-learning notebook. It intentionally stays simple: one Python script, one practice notebook, and a couple of Power BI files used to practise committing binary files.

The notebook is a genuine first attempt: it fits a linear regression to temperature → ice-cream-sales data, notices that the relationship is U-shaped, then improves the fit with polynomial features. The comments and conclusions are kept as they were written while learning.

### Screenshot

![Executed regression notebook](docs/screenshots/notebook.png)

> Rendered from the executed notebook (`practice/ICS_DataSet.ipynb`) after running the full pipeline.

---

## What's inside

| Path | Description |
|---|---|
| `hello.py` | First script: prints `Hello Git!` |
| `practice/ICS_DataSet.ipynb` | Linear vs polynomial regression on ice-cream sales |
| `practice/Ice_cream selling data.csv` | 49-row dataset used by the notebook |
| `practice/ICS_DataSet.html` | Rendered notebook (open in a browser) |
| `practice/*.pbix` | Power BI files used to practise committing binary assets |

### The notebook workflow

1. Load the CSV with pandas and inspect it with `df.info()` / `df.corr()`.
2. Split features and target, then create an 80/20 train/test split (`random_state=42`).
3. Fit `LinearRegression` and score it with R².
4. Observe underfitting: the scatter plot is clearly non-linear.
5. Add `PolynomialFeatures(degree=4)`, refit, and compare scores.

---

## Results

| Model | Train R² | Test R² |
|---|---|---|
| Linear regression | 0.066 | **−0.575** |
| Polynomial regression (degree 4) | 0.959 | **0.805** |

The negative test R² is the useful lesson: a straight line is worse than predicting the mean when the data is U-shaped. A degree-4 polynomial captures the curve and generalises reasonably to the held-out rows.

> This is a learning exercise on 49 rows, not a validated model. A real analysis would use cross-validation and report RMSE/MAE alongside R².

---

## Run it

```powershell
git clone https://github.com/Madhavan0409/git-learning.git
cd git-learning

python hello.py
```

Expected output:

```text
Hello Git!
```

Run the notebook:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install jupyterlab pandas scikit-learn matplotlib

jupyter lab practice/ICS_DataSet.ipynb
```

Or execute it from the command line:

```powershell
jupyter nbconvert --to notebook --execute --inplace "practice\ICS_DataSet.ipynb"
jupyter nbconvert --to html "practice\ICS_DataSet.ipynb"
```

---

## Git skills practised

```bash
git init
git status
git add .
git commit -m "message"
git branch
git checkout -b feature
git merge feature
git remote add origin <url>
git push -u origin main
git pull
git log --oneline --graph
```

Also practised: writing commit messages, resolving a merge conflict, and handling binary files (`.pbix`, `.xlsx`) in Git.

---

## Next steps

- [ ] Add a proper train/validation/test workflow.
- [ ] Compare polynomial degrees with cross-validation.
- [ ] Report RMSE and MAE, not just R².
- [ ] Add a `.gitignore` for notebook checkpoints.
- [ ] Turn the notebook into a small reusable script.

---

<div align="center">

**Built by [Madhavan C.](https://github.com/Madhavan0409)**

Part of the [Madhavan0409 AI & Data portfolio](https://github.com/Madhavan0409)

</div>
