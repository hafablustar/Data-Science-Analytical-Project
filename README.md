# Data-Science-Analytical-Project
What Makes a Movie Well-Rated?  Exploring and Predicting Audience Ratings from Movie Characteristics

# What Makes a Movie Well-Rated? Predicting Audience Ratings from Movie Characteristics

## Project Overview

What makes a movie well-rated by audiences? Is it the genre, production budget, runtime, or MPAA classification?

This project explores the relationship between movie characteristics and audience ratings through exploratory data analysis (EDA) and predictive modeling. Using a dataset of movies released between 1989 and 2014, we investigated which characteristics are associated with higher audience ratings and whether these features can be used to predict movie ratings.

The project combines data cleaning, statistical analysis, data visualization, and machine learning to identify patterns in audience preferences and evaluate the predictive power of selected movie characteristics.

## Research Questions

This project focuses on three main research questions:

1. How do audience ratings vary across movie genres and MPAA classifications?
2. How are movie runtime and production budget associated with audience ratings?
3. Can selected movie characteristics predict audience ratings better than a mean-rating baseline?

## Dataset

**Dataset:** Movies Performance and Feature Statistics

**Source:** [Kaggle – Movies Performance and Feature Statistics](https://www.kaggle.com/datasets/thedevastator/movies-performance-and-feature-statistics)

The original dataset contains 7,545 rows and 12 columns. The first 510 rows represent movie records, while the remaining rows contain other information.

After data cleaning and preprocessing, 506 movies were retained for the final analysis.

The dataset includes variables such as:

- Movie title
- Genre
- MPAA classification
- Production budget
- Box office gross revenue
- Runtime
- Release date and year
- Audience rating
- Number of audience ratings
- Movie summary

**Target Variable:** Audience Rating

**Predictor Variables:** Budget, Runtime, Genre, and MPAA Rating.

## Tools and Technologies

The project was completed using:

- Python
- Pandas – Data manipulation and cleaning
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical visualizations
- Scikit-learn – Machine learning and model evaluation
- Jupyter Notebook – Analysis and development environment

## Methodology

The project was completed in four main stages:

### 1. Data Cleaning and Preprocessing

- Extracted the 510 movie records from the original dataset.
- Examined missing values, duplicate records, and inconsistencies.
- Converted numerical variables and release dates into appropriate data types.
- Created a Release Year variable.
- Identified two conflicting Jurassic Park III records and excluded them from the final analysis.
- Created cleaned and analysis-ready datasets.

The final analysis dataset contained 506 movies.

### 2. Exploratory Data Analysis (EDA)

Explored the relationships between audience ratings and different movie characteristics.

The analysis included:

- Overall distribution of audience ratings.
- Average audience ratings by movie genre.
- Relationship between runtime and audience ratings.
- Relationship between production budget and audience ratings.
- Audience ratings across MPAA classifications.
- Audience ratings across release years.
- Correlation analysis between numerical variables.

### 3. Predictive Modeling

Developed and compared machine learning models to predict audience ratings.

**Target variable:** Audience Rating

**Features used:**
- Budget
- Runtime
- Genre
- MPAA Classification

The dataset was divided into:
- 80% training data (405 movies)
- 20% testing data (101 movies)

A fixed random seed of 42 was used to support reproducibility.

The following models were evaluated:

- Mean Rating Baseline
- Linear Regression
- K-Nearest Neighbors (KNN)
- Random Forest (100 trees)

Five-fold cross-validation was performed on the training data to select the best-performing model.

### 4. Model Evaluation

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

Additional analysis included prediction error diagnostics, robustness checks, and permutation feature importance.

## Key Findings

The exploratory data analysis revealed several interesting patterns:

**1. Movie Genre and Audience Ratings**

- Average audience ratings varied across genres.
- Fantasy (7.44) and Drama (7.25) had the highest average ratings among genres with at least 20 movies.
- Family (6.09) and Romance (6.36) had the lowest average ratings.

**2. Runtime and Audience Ratings**

- Runtime had a moderate positive correlation with audience ratings (r = 0.376).
- Longer movies tended to receive higher ratings, although there was considerable variation.

**3. Production Budget and Audience Ratings**

- Production budget had almost no correlation with audience ratings (r = 0.022).
- Higher production spending did not necessarily correspond to higher audience ratings.

**4. Predictive Feature Importance**

Permutation importance indicated that runtime contributed the most to the model's predictive performance, followed by genre and budget. MPAA classification added very little predictive value.

## Predictive Modeling Results

Linear Regression was selected as the best-performing model based on five-fold cross-validation.

Its performance was evaluated against the other models using 101 previously unseen test movies.

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Mean Baseline | 0.666 | 0.837 | -0.002 |
| Linear Regression | 0.569 | 0.717 | 0.263 |
| K-Nearest Neighbors | 0.563 | 0.758 | 0.177 |
| Random Forest | 0.596 | 0.782 | 0.125 |

**Best Model: Linear Regression**

Key results:
- Achieved an RMSE of 0.717.
- Improved RMSE by 14.3% compared with the mean baseline.
- Explained approximately 26.3% of the variation in audience ratings.
- Achieved an average prediction error of approximately 0.57 rating points.

Although K-Nearest Neighbors achieved a slightly lower MAE, Linear Regression performed best in terms of RMSE and R-squared.

## Conclusion

The analysis suggests that movie characteristics have varying relationships with audience ratings.

Genre and runtime showed meaningful associations with ratings, while production budget had almost no linear relationship with audience scores.

Linear Regression outperformed the mean-rating baseline, demonstrating that selected movie characteristics can provide some predictive value. However, the model still struggled to accurately predict movies with exceptionally high or low ratings.

Overall, the findings suggest that factors beyond basic movie characteristics, such as storytelling, acting, and audience expectations, may play an important role in determining how audiences rate movies.

## Limitations

Several limitations should be considered when interpreting the results:

- The dataset contains only 506 movies released between 1989 and 2014.
- The sample primarily consists of major movie releases and may not represent the entire film industry.
- Some genres have relatively few observations.
- Two conflicting Jurassic Park III records were excluded from the analysis.
- Production budgets were not adjusted for inflation.
- Only four predictor variables were used in the predictive models.
- The findings identify associations rather than causal relationships.

## Future Improvements

Potential improvements to this project include:

- Expanding the dataset to include more movies and a wider range of release years.
- Incorporating additional features such as directors, actors, studios, and movie summaries.
- Adjusting production budgets for inflation.
- Performing additional model tuning and repeated cross-validation.
- Exploring more advanced machine learning approaches.

## Project Presentation

[View the Full Project Presentation – Gamma](INSERT_YOUR_GAMMA_PRESENTATION_LINK)

## Repository Contents

- `notebooks/` – Jupyter Notebook containing the complete analysis.
- `data/` – Original dataset and processed datasets, where permitted.
- `presentation/` – Final project presentation.
- `requirements.txt` – Required Python packages.
- `Group14_Final_Outputs/` – Generated figures, processed data, tables, and model evaluation results.

## How to Run This Project

There are two ways to reproduce the analysis.

### Option 1: Run Locally (Jupyter Notebook or VS Code)

1. Download the project ZIP package and extract it.
2. Make sure the folder contains:
   - `14+_Movies_-_Movie_Ratings_Project.ipynb`
   - `movies_performance.zip`
   - `requirements.txt`
3. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open the project notebook.
6. Restart the kernel and select Run All.

### Option 2: Run Using Google Colab

1. Open the notebook in Google Colab.
2. The notebook's first code cell downloads the dataset from Google Drive.
3. Make sure you have an internet connection.
4. Select Runtime → Restart Session.
5. Run all notebook cells in order.

The notebook generates a `Group14_Final_Outputs` folder containing processed datasets, figures, tables, and model evaluation results.

### Requirements

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn (version 1.2 or newer)
- Jupyter
- gdown (for downloading the dataset automatically)

All required packages are listed in `requirements.txt`.

A random seed of 42 was used throughout the project to support reproducibility.

## Project Contributors

Group 14 – Georgia State University

- Hayley Vu
- Aisha Yahya
- Hafsa Siddiq
- Pavon Gurung

Course: Fundamentals of Data Science

