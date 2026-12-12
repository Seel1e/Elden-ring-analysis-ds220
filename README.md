# Is the DLC Power Creep? Elden Ring Data Analysis (DS 220 Project 2)

A pandas data analysis of *Elden Ring* and its *Shadow of the Erdtree* expansion: 10 questions on
weapons, stats, affinities, bosses, armor and spells, answered with pandas, NumPy, Matplotlib and Seaborn.

**Live site:** (https://seel1e.github.io/Elden-ring-analysis-ds220/)

| File | What it is |
|---|---|
| `index.html` | Rendered notebook (the GitHub Pages home page) |
| `EldenRing_Analysis.ipynb` | The Jupyter notebook with all code and outputs |
| `data/eldenringScrap/` | Raw CSVs from Kaggle (scraped from the Fextralife wiki) |
| `requirements.txt` | Python packages needed to rerun it |

## Rerun it

```bash
pip install -r requirements.txt
jupyter notebook EldenRing_Analysis.ipynb   
```

To regenerate the web page after edits: `jupyter nbconvert --to html EldenRing_Analysis.ipynb --output index`
