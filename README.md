# Pokemon Data Analytics and Interactive Explorer

This project implements a comprehensive data pipeline and analytical toolset for exploring the Pokemon universe (Generations 1-2). Using Python, the notebook integrates real-time API consumption, data cleaning, custom visualization, and automated strategic evaluation to identify optimal team configurations.

## Core Components

### Data Engineering (ETL)
The application follows a strict ETL (Extract, Transform, Load) workflow to ensure data integrity:
* **Extraction:** Automated fetching of primary stats, types, and high-quality animated sprites from the PokeAPI.
* **Transformation:** Filtering of raw JSON responses into structured Python dictionaries and Pandas DataFrames, with specific focus on Fire-type attributes and Base Stat Totals (BST).
* **Loading:** Data is indexed in memory for instantaneous retrieval during interactive sessions.

### Advanced UI Rendering
The notebook features a specialized interface built with IPython Display:
* **HTML/CSS Integration:** Custom-styled data cards that display animated sprites, color-coded type badges, and dynamic stat bars.
* **Interactive Menu:** A persistent command-loop that allows users to query the dataset by name or ID without restarting the kernel.

### Strategic Analysis and Modeling
* **Team Optimization:** An algorithmic approach to selecting the "Elite Six" based on multi-variable performance metrics.
* **Power Formulas:** Calculation of maximum damage potential by cross-referencing Pokemon stats with move-set base power.
* **Predictive Classification:** Implementation of Scikit-Learn pipelines (Naive Bayes) to analyze and categorize move descriptions and effects obtained via BeautifulSoup scraping.

## Technical Stack
* **Data Processing:** Pandas, Requests, BeautifulSoup4
* **Machine Learning:** Scikit-Learn (MultinomialNB, CountVectorizer)
* **Visualization:** Matplotlib, IPython.display (HTML/CSS)
* **API Source:** PokeAPI
