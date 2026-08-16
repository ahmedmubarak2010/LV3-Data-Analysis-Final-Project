# GitHub Machine Learning Repository Data Analysis

A data analysis project that collects GitHub repository data from the GitHub API, cleans and prepares the dataset with Pandas, stores it in SQLite, and analyzes it using SQL and Python visualizations.

## Project Overview

The project focuses on repositories related to **Machine Learning**. Repository data is collected directly from the GitHub API, transformed into a structured dataset, cleaned, stored in a SQLite database, and analyzed to identify popularity patterns, programming-language distributions, and repository creation trends.

## Project Objectives

- Collect repository data from the GitHub API.
- Convert the API response from JSON into a Pandas DataFrame.
- Select and prepare the required columns.
- Extract values from nested fields such as `owner` and `license`.
- Handle missing values and duplicate records.
- Prepare date fields and rename columns for SQL analysis.
- Save and verify the cleaned dataset as `github_projects.csv`.
- Store the dataset in SQLite in a `Repositories` table.
- Perform filtering, searching, logical, sorting, limiting, aggregate, and grouping SQL queries.
- Create Python visualizations using Matplotlib.
- Interpret the main findings from the analysis.
- Manage and publish the project using Git and GitHub.

## Data Source

The project uses the GitHub Search Repositories API with the following query:

`https://api.github.com/search/repositories?q=machine+learning&sort=stars&order=desc&per_page=100`

The API returns repository information in JSON format, which is converted into a Pandas DataFrame for preparation and analysis.

## Dataset

The final cleaned dataset is saved as:

`github_projects.csv`

The analysis uses the following main fields:

- `name`
- `owner`
- `language`
- `stars`
- `forks`
- `watchers`
- `open_issues`
- `created_date`
- `updated_date`
- `license`

## Technologies Used

- **Python**
- **Requests** – API data collection
- **Pandas** – data preparation and analysis
- **SQLite** – data storage and SQL analysis
- **Matplotlib** – data visualization
- **Git & GitHub** – version control and project publishing
- **Google Colab / Jupyter Notebook** – project development

## Project Tasks

### Task 1 – Data Collection & Preparation

The project collects repository data from the GitHub API and converts the JSON response into a Pandas DataFrame. The dataset is explored, reduced to the required columns, cleaned, and prepared for database analysis.

The preparation process includes extracting nested values, handling missing values, removing duplicate records, converting date columns, renaming columns, and saving the final dataset as `github_projects.csv`.

### Task 2 – Store & Analyze the Data

The cleaned dataset is imported into a SQLite database using a table named `Repositories`.

The SQL analysis includes:

- Filtering repositories with more than 10,000 stars.
- Searching for repository names containing `Machine`.
- Applying `AND`, `OR`, and `NOT` logical operators.
- Sorting repositories by stars.
- Identifying the Top 10 repositories by stars.
- Calculating the total number of repositories.
- Calculating the average number of stars.
- Grouping repositories by programming language.
- Using `HAVING` to focus on languages with more than 5 repositories.

Python visualizations are then used to highlight popular repositories and repository creation trends over time.

### Task 3 – Version Control & Project Ethics

Git was used to initialize the project repository, check repository status, stage files, create commits, connect the local repository to GitHub, and publish the project online.

The project also includes an ethics reflection covering:

- The importance of verifying data collected from public APIs.
- The importance of documenting data sources.
- The effect of missing or inaccurate data on analysis and decision-making.

## Key Insights

Based on the analyzed dataset:

- The dataset contains **100 GitHub repositories**.
- **TensorFlow** is the most popular repository in the dataset, with about **197K stars**.
- **Transformers** follows with about **164K stars**.
- Python is the most common programming language in the dataset.
- The SQL analysis and visualizations are used together to identify repository popularity, language distribution, and creation trends.

## Repository Contents

- `LV3_SecondTermProject_Ahmed_DECI4_S_417872.ipynb` – complete project notebook.
- `github_projects.csv` – cleaned dataset.
- `github_projects.db` – SQLite database.
- Git/GitHub evidence screenshots – project version-control evidence.

## Project Workflow

```text
GitHub API
    ↓
JSON Response
    ↓
Pandas DataFrame
    ↓
Data Cleaning & Preparation
    ↓
github_projects.csv
    ↓
SQLite Database
    ↓
SQL Analysis
    ↓
Matplotlib Visualizations
    ↓
Insights & Conclusions
```

## GitHub Repository

[View the project on GitHub](https://github.com/ahmedmubarak2010/LV3-Data-Analysis-Final-Project)

## Contact & Connect

**Ahmed Mubarak** – Data Analysis, AI & Programming Enthusiast

- 🌐 **Portfolio:** [ahmed-mubarak-portfolio-one.vercel.app](https://ahmed-mubarak-portfolio-one.vercel.app/)
- 💻 **GitHub:** [@ahmedmubarak2010](https://github.com/ahmedmubarak2010)
- 🔗 **LinkedIn:** [Ahmed Mubarak](https://www.linkedin.com/in/ahmed-mubarak-8564aa303/)
- 📧 **Email:** [mubarakxahmed2010@gmail.com](mailto:mubarakxahmed2010@gmail.com)

Feel free to connect with me or check out my portfolio and other projects.

## Author

**Ahmed Mubarak**

Data Analysis Project – Level 3, Second Term
