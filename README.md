# Social Media & Emotional Wellbeing Analysis

A sample comprehensive data analysis project using GitHub Copilot. 

## 📋 Overview

This repository contains:
- **GitHub Copilot prompts** - Structured prompts for AI-assisted analysis. Reusable and customisable.
- **Data cleaning pipeline** - Preprocessing and validation of social media usage datasets
- **Statistical analysis** - Hypothesis testing and correlation analysis
- **Machine learning models** - Predictive models for identifying at-risk users
- **Executive report** - Business-focused insights and recommendations
- **Visualization suite** - Comprehensive charts and dashboards

All you need to take is the prompts in .github/prompts to start your own analysis and data folder. The files in this repo are just to show you what it would look like with a specific dataset. Everything was produced by GHCP. 

Dataset was obtained from Kaggle:https://www.kaggle.com/datasets/emirhanai/social-media-usage-and-emotional-well-being 

If you don't use Jupyter Notebook, all you need to do is modify the instructions in the prompt files or any other customisation in terms of libraries and preferred analysis.

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- Jupyter Notebook
- Required packages: pandas, numpy, scikit-learn, matplotlib, seaborn, plotly, scipy

## 📁 Project Structure

```
ghcopilotdemos/
├── .github/
│   └── prompts/                 # GitHub Copilot prompts
│       └── report_generation.prompt.md
├── data/
│   ├── raw/                     # Original datasets
│   └── cleaned/                 # Processed datasets
├── notebooks/
│   ├── data_cleaning.ipynb      # Data preprocessing pipeline
│   └── data_analysis.ipynb      # Statistical & ML analysis
├── reports/
│   ├── executive_report.md      # Executive summary for stakeholders
│   ├── data_quality_report.md   # Data validation results
│   └── *.png                    # Visualization outputs
├── plan/
│   └── analysis_plan.md         # Analysis framework & methodology
├── README.md
└── requirements.txt
```

## 🤖 Using GitHub Copilot Prompts

This project includes structured prompts in `.github/prompts/` to guide GitHub Copilot in generating analysis artifacts.

### How to Use Copilot Prompts

1. **Access the prompts**
   - Prompts are located in `.github/prompts/`
   - Each prompt file is named after the task it performs (e.g., `report_generation.prompt.md`)
   - Recommended order of usage
    - analysis_planning
    - data_processing
    - data_analysis
    - report_generation

2. **Using with GitHub Copilot Chat**
   - Open GitHub Copilot Chat in VS Code
   - Input / and enter the prompt you want to use for the agent to follow instructions in the prompt
   - GHCP Agent will read the prompt and generate analysis accordingly

3. **Available Prompts**

   - **report_generation.prompt.md**
     - Purpose: Generate executive reports from analysis results
     - Requirements: Completed analysis notebooks, visualization files, and analysis plan
     - Output: Professional stakeholder-ready report with key findings and recommendations
     - Usage: After completing statistical analysis phase

### Prompt Format & Best Practices

To create custom prompts:
1. Follow the structure in existing prompt files
2. Be specific about data sources and expected outputs
3. Include acceptance criteria for validation
4. Store in `.github/prompts/` with descriptive filename

## 📊 Analysis Pipeline

### Phase 1: Data Cleaning
- Validate data types and handle missing values
- Identify and document data quality issues
- Generate data quality report
- **Output**: `reports/data_quality_report.md`

### Phase 2: Exploratory Data Analysis
- Compute summary statistics
- Create distribution visualizations
- Analyze relationships between variables
- **Output**: `reports/*_distributions.png`, correlation matrices

### Phase 3: Hypothesis Testing
- Test 4 explicit hypotheses about engagement and wellbeing
- Perform statistical tests (Pearson correlation, ANOVA, regression)
- Validate findings with multiple analysis methods
- **Output**: `reports/hypothesis_relationships.png`

### Phase 4: Predictive Modeling
- Build Random Forest and Logistic Regression models
- Feature importance analysis
- Model performance evaluation
- **Output**: `reports/feature_importance.png`

### Phase 5: User Segmentation
- Cluster users by behavioral patterns
- Identify at-risk user populations
- Create actionable user segments
- **Output**: `reports/cluster_profiles.png`, `reports/at_risk_segmentation.png`

### Phase 6: Report Generation
- Synthesize findings into executive report
- Generate visualizations reference documentation
- Create actionable recommendations with owners
- **Output**: `reports/executive_report.md`

