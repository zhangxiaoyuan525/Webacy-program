# Smart-Contract Risk Analytics (Webacy Externship)

Statistical analysis of smart-contract security risk data, completed during a data analytics externship with **Webacy** (Aug–Oct 2024).

## Questions

1. Which security risk tags are most common across smart contracts?
2. Which risks tend to appear together?
3. Can contracts be grouped into risk profiles based on the tags they share?

## Notebooks

| Notebook | Methods |
|---|---|
| [`Frequency_and_Correlation_Analysis.ipynb`](Frequency_and_Correlation_Analysis.ipynb) | Tag frequency counts, phi coefficients between binary risk tags, correlation heatmaps |
| [`Clustering_Analysis_of_Smart_Contract_Risk_Tags_.ipynb`](Clustering_Analysis_of_Smart_Contract_Risk_Tags_.ipynb) | Jaccard distance between tag sets, hierarchical clustering, dendrograms |

Both notebooks open directly in Google Colab with the badge at the top of each file.

## Data

About 1,000 smart-contract records with binary risk tags, provided by Webacy for the externship. The notebooks load the data from a URL at runtime; no data files are stored in this repository.

## Tools

Python · pandas · NumPy · SciPy · matplotlib · seaborn
