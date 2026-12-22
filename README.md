<div align="center">

<img src="docs/images/banner.webp" alt="Titanic Survival Analysis: who survived the Titanic, and what made the difference" width="100%" />

**An exploration of 891 Titanic passengers in Python: cleaning the data, charting it and finding the patterns.**

<img src="https://img.shields.io/badge/Python-1E3A5F?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/pandas-1E3A5F?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas" />
<img src="https://img.shields.io/badge/seaborn-1E3A5F?style=for-the-badge" alt="seaborn" />
<img src="https://img.shields.io/badge/Jupyter-1E3A5F?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter" />

[Findings](#findings) · [Method](#method) · [Run it](#run-it) · [Limitations](#limitations)

</div>

## Findings

<img src="docs/images/survival-rates.webp" alt="Survival rates: women 74%, men 19%; first class 63%, second 47%, third 24%; children under 13 58%; alone 30%, families of two to four 58%, families of five or more 16%" width="100%" />

Overall, 38% of the passengers in this dataset survived.

- **Being a woman mattered most.** 74% of women survived, against 19% of men.
- **Class came next.** 63% of first class survived, against 24% of third class.
- **Children did better than adults.** 58% of children aged 12 or under survived.
- **A small family helped, a large one didn't.** Families of two to four people survived more often than people travelling alone, but families of five or more survived least.

## Method

1. Check the data for missing values and duplicates. Age, cabin and port have gaps.
2. Fill missing ages with the median and mark missing cabins as unknown.
3. Look for outliers in age and fare, and keep them, because they are real people.
4. Add family size, travelling alone and age group.
5. Chart survival against each of these.

The full work, with every chart, is in [`Titanic_Analysis.ipynb`](Titanic_Analysis.ipynb). The figure above is drawn from [`Titanic.csv`](Titanic.csv) and leaves out passengers whose age is unknown in the age chart.

## Run it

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

[Kaggle Titanic dataset](https://www.kaggle.com/c/titanic)

## Author

Built by **Mahmoud Nagiub**, Software Engineering student at the Egyptian Chinese University. More projects on [my GitHub profile](https://github.com/MahmoudNagiubX).
