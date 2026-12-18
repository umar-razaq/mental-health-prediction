# MindScope – Mental Health Prediction

**Live Demo:** [MindScope](https://mindscope-eumv.onrender.com)

*Note: The application is hosted on Render's free tier. If it has been inactive, the initial loading may take up to a minute. Subsequent visits should be faster.*

A machine learning-based web application that estimates a mental health score (a continuous score from ~3 to ~10) based on user-provided lifestyle and behavioural information such as social media habits, study time, sleep, physical activity, and stress level. This is a **regression** problem since the target is a number, not a category.

## Overview

The Mental Health Prediction System is designed to analyze student-related data and generate predictions using machine learning techniques.

The project combines data analysis, machine learning, and web development to provide an interactive interface through which users can submit information and receive model-generated predictions.

It demonstrates the practical application of machine learning by integrating a trained model into a web-based application.

## Objectives

- Explore the potential relationship between social media usage and students' mental health.
- Perform data preprocessing and exploratory data analysis.
- Apply machine learning techniques to develop a predictive model.
- Integrate the trained model into a web application.
- Understand the practical implementation of machine learning in a real-world-style application.

## Features

- Machine learning-based predictions.
- Interactive web-based user interface.
- Python-based backend.
- Integration of a trained machine learning model.
- Data analysis and model development using Jupyter Notebook.

## Technologies Used

### Programming Languages

- Python
- HTML
- CSS
- JavaScript

### Machine Learning and Data Analysis

- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

### Dataset

**Dataset Name:** Student Social Media And Mental Health Impact

The project uses a dataset containing student-related information about social media usage and mental health.

The dataset is provided in CSV format and is used for data exploration, preprocessing, model development, and training.

## Machine Learning Workflow

The machine learning development process includes the following stages:

1. Data loading and exploration.
2. Data cleaning and preprocessing.
3. Exploratory Data Analysis (EDA).
4. Feature selection and preparation.
5. Model training.
6. Model evaluation.
7. Saving the trained model.
8. Integrating the model into the web application.

The trained model is saved as a Pickle (`.pkl`) file and loaded by the Python backend to generate predictions.

## Project Structure

```text
mental-health-prediction/
│
├── report/
│   └── MindScope ML Project Report.pdf
│
├── .gitignore
├── .python-version
├── ML_project.ipynb
├── Mental_Health_Model.pkl
├── README.md
├── Student Social Media And Mental Health Impact.csv
├── index.html
├── main.py
├── requirements.txt
├── script.js
└── style.css
```

## Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/umar-razaq/mental-health-prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd mental-health-prediction
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**For Windows:**

```bash
venv\Scripts\activate
```

**For macOS:**

```bash
source venv/bin/activate
```

**For Linux:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

Start the Python backend using the appropriate command for the framework configured in `main.py`.

Open the application in your web browser using the local URL displayed by the backend.

## Limitations

- Predictions depend on the quality and characteristics of the dataset.
- Model performance may vary when applied to data outside the training dataset.
- The model is developed for educational purposes and is not intended for clinical use.

## Disclaimer

This project is developed for educational and academic purposes only. It is not a medical diagnostic tool and should not be used as a substitute for professional mental health assessment, diagnosis, or treatment.

## Author

**Umar Razaq**

BS Computer Science

## Project Report

The complete semester project report, including methodology, model development, evaluation, and results.

[View Semester Project Report (PDF)](report/MindScope%20ML%20Project%20Report.pdf)

## License

This project is intended for educational and academic purposes.