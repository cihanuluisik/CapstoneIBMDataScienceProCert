# SpaceX Falcon 9 First Stage Landing Prediction

Capstone project for the IBM Data Science Professional Certificate. The goal is to predict whether a Falcon 9 first stage will land successfully, helping estimate launch cost and reuse potential.

**Data collection:** `11-spacex-data-api.ipynb` pulls launch records from the SpaceX API; `12-spacex-data-webscraping.ipynb` scrapes Falcon 9 launch history from Wikipedia with BeautifulSoup.

**Data wrangling:** `13-spacex-data-wrangling.ipynb` cleans the dataset, explores launch sites and orbits, and creates a binary landing outcome label.

**Exploratory analysis:** `21-spacex-eda-data-visualisation.ipynb` visualizes trends with Pandas, Matplotlib, and Seaborn and engineers features; `22-spacex-eda-sql.ipynb` queries launch data with SQL.

**Geospatial analysis:** `32-spacex-folium-map.ipynb` maps launch sites and outcomes with Folium and analyzes proximity to coastlines, cities, and transport links.

**Interactive dashboard:** `31-spacex-dash-app.py` is a Plotly Dash app for filtering by launch site, payload range, and success rates.

**Machine learning:** `41-predictive-models.ipynb` trains and compares Logistic Regression, SVM, and Decision Tree models using GridSearchCV to predict first-stage landing success.

# FINAL REPORT

The final task of this capstone project is to create a presentation that summarizes the results of all tasks completed in the previous modules and labs. The presentation should tell a clear and engaging story of your data science journey throughout the project and be easy to follow.

In the next exercise, a PowerPoint template will be provided to help you begin creating your slide-based report; however, you may add additional slides, charts, and tables as needed.

This presentation is expected to be more detailed and technical than a typical high-level presentation intended for an executive audience.

After completing the detailed report, you should be able to easily condense it into a high-level presentation for executives and other stakeholders.

Once you have completed the PowerPoint presentation, it must be converted to PDF format before submission.

The final assignment includes one question worth 15 points and will be evaluated based on completeness, accuracy, clarity, and overall presentation quality.

The main grading will be based on the PDF presentation you have uploaded, which should include the following components:

### Grading Components

| Requirement | Points |
|-------------|--------|
| Link to GitHub repository with all completed notebooks and Python files | 1 |
| Completed presentation submitted in PDF format | 1 |
| Executive Summary slide | 1 |
| Introduction slide | 1 |
| Data collection and data wrangling methodology slides | 1 |
| EDA and interactive visual analytics methodology slides | 1 |
| Predictive analysis methodology slides | 1 |
| EDA with visualization results slides | 1 |
| EDA with SQL results slides | 1 |
| Interactive map results using Folium | 1 |
| Plotly Dash dashboard results slides | 1 |
| Predictive analysis (classification) results slides | 1 |
| Conclusion slide | 1 |
| Creativity beyond the given template | 1 |
| Innovative insights | 1 |
| **Total** | **15** |