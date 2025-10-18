🚀 Software Developer Salary Predictor & Explorer
This project is a web application built with Streamlit that serves two main purposes:

Predict the estimated annual salary for a software developer based on their country, education level, and years of professional experience.

Explore key trends and data distributions within the tech industry using a subset of the Stack Overflow Developer Survey data.

✨ Features--->
1. Salary Prediction Page (Predict)
Input Fields: Select your Country, Education Level, and Years of Professional Experience (using a slider).

Prediction: Provides a dynamic, data-driven salary estimate using a pre-trained machine learning model.

2. Data Exploration Page (Explore)
Country Distribution: A Pie Chart visualizing the distribution of survey respondents across different countries.

Experience vs. Salary: A Scatter Plot showing the relationship between years of professional coding experience and reported salary.

Salary by Education: A Box Plot illustrating how salary ranges vary across different education levels.

🛠️ Tech Stack and Dependencies--->
The application is built using Python and relies on the following key libraries:

Streamlit: For creating and running the interactive web application.

Pandas: For data manipulation and cleaning of the CSV file.

Scikit-learn: For the machine learning model (Decision Tree Regressor) used for prediction.

Plotly: For creating interactive and visually appealing data visualizations.

NumPy: For efficient numerical operations, particularly in the prediction logic.

📊 Data Source--->
The data used for this project is sourced from a subset of the Stack Overflow Developer Survey. The model is trained on selected features from this public dataset.
