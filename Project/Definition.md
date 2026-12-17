# Project — Data Preprocessing and Exploratory Data Analysis

Your final deliverable is a **Jupyter notebook presenting an exploratory data analysis (EDA)** of **one dataset**.

Start with a question about the data. Inspect the original CSV, explain your preprocessing decisions and check their effects. Then explore the cleaned data using summary statistics and visualisations. Examine distributions, compare groups or investigate relationships between variables.

Conclude with your main findings. Explain how they answer your question, point to the evidence in your notebook and discuss what the data cannot tell you.

## Submission and oral defence

| Component | Date | Weight in the final grade |
| :--- | :--- | :--- |
| Jupyter notebook (`.ipynb`) | Submit via the course Moodle page by **7 January 2027** | 10% (2 out of 20 points) |
| Oral presentation and defence | **7 January 2027** | 20% (4 out of 20 points) |

Upload your notebook to the [project assignment on Moodle](https://moodle.deisi.ulusofona.pt/mod/assign/view.php?id=1567). Before submitting, restart the kernel and run all cells in order. Include the dataset filename and explain where to place the CSV so the work can be reproduced.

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
| Organisation and reproducibility | Use headings and short Markdown explanations to connect the steps. Make sure the notebook runs from the original CSV through the final analysis. |
| Data inspection | Describe what each row represents. Check data types, missing values, duplicates, inconsistent categories and unusual values. Report which issues you found. |
| Preprocessing decisions | Explain why each treatment suits the data. Justify decisions to retain, change or remove values and columns. |
| Validation | Compare the original and processed data. Use counts, summaries or plots to show what changed and identify any remaining limitations. |
| Exploratory data analysis | Choose summaries and clearly labelled plots that address your question. Interpret the patterns you find and support your conclusions with evidence. |

### Oral presentation and defence — 20%

Present your question and main findings using the submitted notebook. Explain how your preprocessing decisions affected the analysis.

| Criterion | What to demonstrate |
| :--- | :--- |
| Clarity and structure | Introduce the dataset and guide the audience from your initial question through data preparation to your findings. |
| Technical understanding | Explain how your code works and why you chose each preprocessing method over plausible alternatives. |
| Interpretation of results | Explain what your plots and statistics reveal about the data and where the evidence limits your conclusions. |
| Answers to questions | Refer to specific cells or outputs when defending your decisions and discuss how a different approach might change the result. |

## Papers

>
> - [`Cancer`](https://arxiv.org/pdf/2202.02131)
> - [`Diabetes`](https://www.sciencedirect.com/science/article/pii/S1877050920300557)
> - [`Wine`](https://www.sciencedirect.com/science/article/pii/S0167923609001377)
> - [`Students`](https://repositorium.uminho.pt/server/api/core/bitstreams/991a0e2b-249d-466d-afef-937d975ff7fc/content)
