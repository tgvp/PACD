# Project — Data Preprocessing

Choose **one dataset** and prepare it for analysis in a Jupyter notebook. Show what you found in the original data, explain your decisions, and demonstrate how you checked the result.

## Submission and oral defence

| Component | Date | Weight in the final grade |
| :--- | :--- | :--- |
| Jupyter notebook (`.ipynb`) | Submit via the course Moodle page by **7 January 2027** | 10% (2 out of 20 points) |
| Oral presentation and defence | **7 January 2027** | 20% (4 out of 20 points) |

Upload your notebook to the project assignment on the [course Moodle platform](https://moodle.deisi.ulusofona.pt/). Before submitting, restart the kernel and run all cells in order. Include the dataset filename and explain where to place the CSV so the work can be reproduced.

## Datasets

- [Breast Cancer](Datasets/breast-cancer.csv)
- [Diabetes](Datasets/diabetes.csv)
- [Student Performance — Mathematics](Datasets/student-mat.csv)
- [Student Performance — Portuguese](Datasets/student-por.csv)
- [Wine Quality](Datasets/wine-quality.csv)

## Assessment criteria

### Jupyter notebook — 10%

| Criterion | What to show |
| :--- | :--- |
| Organisation and reproducibility | Use headings and short Markdown explanations to connect the steps. Make sure the notebook runs from the original CSV to the final table. |
| Data inspection | Describe what each row represents. Check data types, missing values, duplicates, inconsistent categories and unusual values. Report which issues you found. |
| Preprocessing decisions | Explain why each treatment suits the data. Justify decisions to retain, change or remove values and columns. |
| Validation | Compare the original and processed data. Use counts, summaries or plots to show what changed and identify any remaining limitations. |

### Oral presentation and defence — 20%

Use the submitted notebook to explain your work. Select examples that show how your decisions affected the data.

| Criterion | What to demonstrate |
| :--- | :--- |
| Clarity and structure | Introduce the dataset and guide the audience from the main data quality issues to the final result. |
| Technical understanding | Explain how your code works and why you chose each preprocessing method over plausible alternatives. |
| Interpretation of results | Use evidence from the notebook to explain the impact of your choices and their limitations. |
| Answers to questions | Refer to specific cells or outputs when defending your decisions and discuss how a different approach might change the result. |

## Papers

>
> - [`Cancer`](https://arxiv.org/pdf/2202.02131)
> - [`Diabetes`](https://www.sciencedirect.com/science/article/pii/S1877050920300557)
> - [`Wine`](https://www.sciencedirect.com/science/article/pii/S0167923609001377)
> - [`Students`](https://repositorium.uminho.pt/server/api/core/bitstreams/991a0e2b-249d-466d-afef-937d975ff7fc/content)
