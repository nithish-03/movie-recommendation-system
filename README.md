# movie-recommendation-system
A Movie Recommendation System using Python, Pandas, and Collaborative Filtering to identify movies based on user rating similarities.
# Movie Recommendation System

## Project Overview

The **Movie Recommendation System** is a machine learning project that recommends movies based on users' rating patterns and similarities between movies.

The project uses Collaborative Filtering to identify relationships between movies by analysing how different users rate them. Based on these rating patterns, the system suggests movies that may be relevant to users who have watched a particular movie.

## Objectives

- Analyse movie and user rating datasets.
- Perform data cleaning and preprocessing.
- Explore movie ratings through statistical analysis and visualisation.
- Build a user-movie rating matrix.
- Calculate similarities between movies using correlation.
- Generate movie recommendations based on rating similarities.

## Technologies Used

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualisation:** Matplotlib, Seaborn
- **Recommendation Technique:** Collaborative Filtering
- **Similarity Measure:** Pearson Correlation
- **Development Environment:** Jupyter Notebook / Google Colab

## Dataset

The project uses two datasets:

1. **Movie Dataset (`Movie.csv`)** – Contains movie information, including movie IDs and titles.
2. **Rating Dataset (`rating.csv`)** – Contains user IDs, movie IDs, and ratings provided by users.

The two datasets are combined using the movie ID to create a dataset containing movie information and user ratings.

For computational efficiency, the project uses the first 1 million records after merging the datasets.

**Note:** The CSV dataset files are required to execute the notebook and should be placed in the appropriate project directory.

## Project Workflow

### 1. Data Collection
Import the movie and rating datasets.

### 2. Data Preprocessing
- Select the required columns.
- Remove unnecessary movie information.
- Merge movie and rating datasets.
- Use a subset of 1 million records for analysis.

### 3. Exploratory Data Analysis
- Calculate average movie ratings.
- Analyse the number of ratings received by each movie.
- Examine rating distributions.
- Visualise movie rating patterns.

### 4. Building the Recommendation System

Create a user-movie pivot table where:
- Rows represent users.
- Columns represent movies.
- Values represent user ratings.

### 5. Movie Similarity Calculation

Use Pearson Correlation to measure the relationship between movies based on users' rating patterns.

Movies with higher positive correlation scores are considered more similar in terms of user preferences.

### 6. Movie Recommendations

The recommendation function accepts a movie title and calculates its correlation with other movies to identify similar titles.

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/movie-recommendation-system.git
```

### Step 2: Navigate to the Project Directory

```bash
cd movie-recommendation-system
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Step 4: Add the Dataset

Place `Movie.csv` and `rating.csv` in the project directory.

Update the dataset paths in the notebook if necessary.

### Step 5: Run the Notebook

```bash
jupyter notebook
```

Open `Movie_recommendation.ipynb` and execute the cells.

## Example Usage

```python
recommend_movie('Toy Story (1995)')
```

The function returns movies with the highest correlation scores based on the selected movie's user-rating patterns.

Other example movies used in the notebook:

- American President, The (1995)
- Toy Story (1995)
- Taxi Driver (1976)

## Key Learning Outcomes

- Understanding Collaborative Filtering.
- Working with real-world movie rating data.
- Performing Exploratory Data Analysis.
- Creating pivot tables for recommendation systems.
- Applying correlation-based similarity techniques.
- Building a basic movie recommendation function using Python.

## Future Improvements

- Implement a recommendation system using user-based and item-based filtering.
- Apply a minimum rating threshold to improve recommendation quality.
- Exclude the input movie from recommendation results.
- Explore advanced recommendation algorithms.
- Develop a web application using Flask or Django.
- Build an interactive interface for movie recommendations.

## Author

**Nithish U.**

Machine Learning | Artificial Intelligence | Python

---

*This project was developed to explore recommendation systems, data analysis, and collaborative filtering techniques using Python.*
