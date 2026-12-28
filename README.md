# Finding Risk Profiles in Company Finances

**Data & AI internship at BIAT (Banque Internationale Arabe de Tunisie), Risk Department, May to July 2025**

Can clustering help a bank read the financial health of the companies it lends to? I spent seven weeks testing that question on real, anonymized data.

📘 **[Read the full report](internship-report.pdf)**

## The project

- **Data:** 109,381 rows and 157 variables, with labels in French financial abbreviations
- **Goal:** group companies with similar financial profiles, without giving the model a target
- **Method:** CRISP-DM

## What I did

1. **Understood the data:** built a dictionary of the variables and translated them into English.
2. **Cleaned it:** fixed inconsistent units, capped outliers and handled missing values.
3. **Reduced it:** tested PCA, UMAP and Pearson filtering.
4. **Clustered it:** compared K-Means and Gaussian Mixture Models.
5. **Explained it:** turned the clusters into profiles a risk team can read.

## Results

| Approach | Silhouette (higher is better) | Davies-Bouldin (lower is better) |
|---|---|---|
| **PCA + K-Means (chosen)** | **0.865** | **0.588** |
| Pearson filtering + K-Means | 0.992 | 0.418 |
| UMAP + PCA + K-Means | 0.486 | 0.746 |
| GMM on PCA | 0.299 | 3.225 |

PCA + K-Means gave four profiles, from financially healthy companies to likely stressed ones.

## What I learned

The best score was not the best model. Pearson filtering scored highest, but extreme outliers made its clusters unrealistic. I chose the approach that made financial sense.

Most of the work was also not modelling. It was understanding and cleaning the data.

## Limits

This was an exploratory study. The clusters are meant to support a risk analyst, not to decide on a loan.

## Confidentiality

This repository contains only the report. The bank's data and the code are not published.

## Tools

Python · Pandas · NumPy · scikit-learn · UMAP

## Thank you

To Mr. Nader Trigui for his trust and support during the internship.

---

**Sahar Bahloul** · [Portfolio](https://saharbahloul.sahar-bahloul.workers.dev) · [LinkedIn](https://www.linkedin.com/in/sahar-bahloul-94b693237/)
