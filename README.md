<a id="top"></a>

<p align="center">
  <img src="docs/images/banner.webp" alt="Titanic Survival Analysis: who survived the Titanic, and what made the difference" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/language-Python-1E3A5F?style=flat-square&logo=python&logoColor=white" alt="language: Python" />
  <img src="https://img.shields.io/badge/format-Jupyter%20notebook-1E3A5F?style=flat-square&logo=jupyter&logoColor=white" alt="format: Jupyter notebook" />
  <img src="https://img.shields.io/badge/data-891%20passengers-1E3A5F?style=flat-square" alt="data: 891 passengers" />
</p>

<p align="center">
  <a href="#overview"><b>Overview</b></a> &nbsp;•&nbsp; <a href="#findings"><b>Findings</b></a> &nbsp;•&nbsp; <a href="#method"><b>Method</b></a> &nbsp;•&nbsp; <a href="#getting-started"><b>Getting started</b></a> &nbsp;•&nbsp; <a href="#limitations"><b>Limitations</b></a>
</p>

## Overview

An exploration of 891 Titanic passengers in Python. The notebook cleans the data, charts it and looks for patterns in who survived. Overall, 38% of the passengers in this dataset did.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/animated/survival-dark.svg" />
    <img src="docs/animated/survival-light.svg" alt="Out of every 100 people, 74 women and 19 men survived. The ship rocks on the waves below." width="100%" />
  </picture>
</p>

## Findings

<p align="center">
  <img src="docs/images/survival-rates.webp" alt="Survival rates by sex, class, age and family size" width="100%" />
</p>

| Factor | Higher survival | Lower survival |
| :--- | :--- | :--- |
| **Sex** | Women, 74% | Men, 19% |
| **Class** | First class, 63% | Third class, 24% |
| **Age** | Children aged 12 or under, 58% | Adults |
| **Family size** | Two to four people, 58% | Five or more, 16% |

Sex made the biggest difference, then class. A small family helped, but people in large families survived least, even less often than those travelling alone (30%).

## Method

1. Check the data for missing values and duplicates. Age, cabin and port have gaps.
2. Fill missing ages with the median and mark missing cabins as unknown.
3. Look for outliers in age and fare, and keep them, because they are real people.
4. Add family size, travelling alone and age group.
5. Chart survival against each of these.

The full work, with every chart, is in [`Titanic_Analysis.ipynb`](Titanic_Analysis.ipynb). The figure above is drawn from [`Titanic.csv`](Titanic.csv) and leaves out passengers whose age is unknown in the age chart.

## Built with

<p align="center">
  <img src="https://img.shields.io/badge/Python-1E3A5F?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/pandas-1E3A5F?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/NumPy-1E3A5F?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/Matplotlib-1E3A5F?style=for-the-badge" alt="Matplotlib" />
  <img src="https://img.shields.io/badge/seaborn-1E3A5F?style=for-the-badge" alt="seaborn" />
  <img src="https://img.shields.io/badge/Jupyter-1E3A5F?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter" />
</p>

## Getting started

```bash
git clone https://github.com/MahmoudNagiubX/Titanic-Survival-Analysis.git
cd Titanic-Survival-Analysis
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Titanic_Analysis.ipynb
```

## Limitations

- This describes patterns. It doesn't include a prediction model or statistical tests.
- In the notebook, 177 missing ages are filled with the median, which makes the adult group look larger than it really was.
- The notebook leaves out a few babies whose age rounds to zero, so its child rate can differ slightly from the figure above.

## Data

The data comes from the [Kaggle Titanic dataset](https://www.kaggle.com/c/titanic).

---

<p align="center">
  Built by <a href="https://github.com/MahmoudNagiubX"><b>Mahmoud Nagiub</b></a>, Software Engineering student at the Egyptian Chinese University
  <br />
  <a href="https://github.com/MahmoudNagiubX">GitHub</a> &nbsp;•&nbsp; <a href="https://www.linkedin.com/in/mahmoudnagiubb/">LinkedIn</a> &nbsp;•&nbsp; <a href="#top">Back to top</a>
</p>
