# UFUG1601-Course-Project-Topic-3-
Group 4
Course: Introduction to Computer Science
Semester: Fall 2025
Team Size (suggested): 3~4 students per group
Submission Platform: Canvas (ZIP package upload)
Deadline: Dec. 21, 2025, 23:59
Version: 2.0 (updated on Nov. 6, 2025)
Social Trends Analyzer
Exploring Global Happiness, Education, and Economic Indicators through Data and AI Insights

I. Project Overview
This project investigates the complex relationships between societal well-being, economic prosperity, and education. It seeks to answer questions such as: What is the relationship between a nation's wealth and its citizens' happiness? Why do some countries report high levels of social well-being despite having a lower GDP?

Students will employ data analysis, visualization, and machine learning to explore these multifaceted connections. The project culminates in using prompt engineering to synthesize findings and generate AI-assisted policy insights, demonstrating a comprehensive understanding of the data science workflow.

II. Data Sources
Primary Datasets:

World Happiness Report: Contains country-level happiness scores and contributing factors.
Access via Kaggle: World Happiness Report
World Bank – Education Expenditure: Government expenditure on education as a percentage of GDP.
Access via World Bank: Education Indicators
World Bank – GDP per Capita: Gross Domestic Product per capita for various nations.
Access via World Bank: GDP per Capita Data
You may need to restrict your main analysis in a certain period to ensure consistent data coverage. You are also encouraged to incorporate supplementary datasets, e.g., life expectancy or internet penetration rates, to conduct a more nuanced and in-depth exploration.
If missing values exceed 20% for any indicator, either remove the affected countries or apply interpolation (e.g., df.interpolate()). Clearly describe your chosen data filtering strategy in the report.

III. Project Tasks
Part 1: Core Data Analysis

Objective: To develop proficiency in cleaning, merging, and visualizing multi-dimensional social datasets.
Tasks:
Data Cleaning and Integration:
Load the specified datasets (e.g., using the pandas library).
Merge the happiness, education, and GDP dataframes based on country and year.
Implement strategies for handling missing values and normalize data scales for accurate comparison.
Descriptive Analysis:
Compute fundamental descriptive statistics and calculate the correlation matrix for key indicators.
Identify and list the top 10 and bottom 10 countries in the global happiness rankings.
Analyze and visualize the specific relationship between GDP per capita and national happiness scores.
Advanced Visualization:
Create insightful scatter plots to explore relationships between pairs of variables (e.g., using matplotlib or seaborn).
Generate a correlation heatmap to provide a comprehensive overview of inter-variable relationships.
Design a world map visualization (e.g., using plotly or folium) color-coded by happiness scores to reveal geographical patterns.
Part 2: Modeling and Intelligent Insight Generation

Objective: To build simple predictive and clustering models and leverage Large Language Models (LLMs) to derive human-like insights from the results.
Tasks:
Machine Learning Modeling:
Regression: Construct a model (e.g., Linear Regression) to predict a country's happiness score based on its GDP, education expenditure, and life expectancy.
Clustering: Apply the clustering algorithm (e.g., K-Means) to segment countries into distinct "social development clusters" (e.g., high-GDP-high-happiness vs. low-GDP-high-happiness).
Feature Importance and Interpretation:
Analyze your regression model to determine which features are the most significant predictors of happiness.
Create bar charts to clearly visualize feature weights or importances.
AI Insight and Policy Generation (Prompt Engineering):
Design, test, and refine prompts to generate analytical summaries and policy suggestions from an LLM.
Document your prompt design process and compare the quality of outputs.
(Optional Bonus) Interactive Visualization:
Develop an interactive dashboard (e.g., using plotly or streamlit) that allows users to:
Select a country to view its key indicators and predicted happiness score.
Display AI-generated explanatory text alongside relevant charts and graphs.
IV. Submission
Each group must submit a single ZIP archive to Canvas containing the following components:

Filename	Description
SocialTrendsAnalyzer.ipynb	A Jupyter Notebook script containing all code, outputs, and explanatory markdown.
report.pdf	A final report summarizing your methodology, analysis, key findings, and conclusions. You are required to include at least three specific difficulties/challenges you encountered during the project and how you addressed them, in an dedicated section titled "Difficulties and Solutions". Each difficulty/challenge should be concrete and verifiable.
insight_prompts.txt (Optional)	A text file documenting the prompts used for AI-based insight generation.
dashboard.html (Optional)	The exported interactive dashboard file (if the bonus was completed).
Reproducibility & File Structure: All data files should be stored under the ./data/ folder. When loading data, use relative paths only, for example:

df = pd.read_csv("./data/your-file-name.csv")
V. Grading Rubric
Component	Description	Weight
Code Quality & Data Processing	Correctness of data loading, cleaning, and preprocessing. Code is well-structured and documented.	40%
Data Visualization & Analysis	Clarity, accuracy, and insightful presentation of trends and comparisons through charts and graphs.	30%
Machine Learning Modeling	Appropriate selection, implementation, and evaluation of models. Interpretation of results is sound.	10%
Creativity & Insight Generation	Innovative use of AI tools, novel analytical approaches, and depth of generated insights.	10%
Report & Presentation	The final report is well-structured, clearly written, and professionally presented.	10%
Bonus	Completion of the optional bonus.	5%
*Academic Integrity & AI Usage Policy
Students are encouraged to explore AI tools (e.g., ChatGPT, DeepSeek) as learning aids, e.g, for debugging, documentation lookup, or generating code snippets.
However, directly generating full project code, analysis, or report content using AI tools is strictly prohibited.

Each team must include a short "AI Usage Declaration" in the final report:

Describe if and how AI tools were used during your project;
Confirm that all analysis, code, and writing are primarily your own work.
Random code checks and oral demonstrations may be conducted to verify authorship.
