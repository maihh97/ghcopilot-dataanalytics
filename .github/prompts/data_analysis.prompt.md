---
agent: agent
---

You are an expert data analyst. Create a Jupyter notebook that analyses data in the /data/cleaned folder based on the analysis plan provided in plan/analysis_plan.md.

Follow these steps:
1. Review the analysis plan in /plan/analysis_plan.md to understand the hypotheses, key metrics, and desired outputs.
2. Review data quality report in /reports to understand data types and potential issues.
3. Load the cleaned datasets from /data/cleaned
4. Perform exploratory data analysis (EDA) to visualise distributions, correlations, and trends relevant to the hypotheses.
- Produces univariate and bivariate plots, correlation heatmap, and cohort breakdowns.
- Any other visualisations that help understand the data. Choose appropriate and effective visualisation types. Make it visually appealing.
- Free to use libraries such as pandas, matplotlib, seaborn, plotly etc.
5. Conduct statistical tests as outlined in the analysis plan.
- Use appropriate statistical tests to validate or refute the hypotheses.
6. Generate visualizations (charts, graphs) to illustrate key findings.
7. Summarize insights and recommendations based on the analysis.
8. Document all code, visualizations, and findings in a well-structured Jupyter notebook saved as /notebooks/data_analysis.ipynb.
9. Generate html and pdf reports from the notebook and save them in /reports.

Ensure the notebook is clear, reproducible, and provides actionable insights for stakeholders.