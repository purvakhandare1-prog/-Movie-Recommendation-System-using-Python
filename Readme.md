🎬 Movie Recommendation System (MovieLens Dataset)
📌 Project Overview

This project is a simple Movie Recommendation Analysis system built using the MovieLens dataset.
It performs data cleaning, exploratory data analysis (EDA), and generates insights such as top-rated movies based on user ratings.

🎯 Objectives
Understand movie rating patterns
Analyze most popular and highly rated movies
Merge multiple datasets (movies + ratings)
Build a basic recommendation logic using statistics
📂 Dataset Description

The project uses two datasets:

1. Movies Dataset
movieId → Unique ID of each movie
title → Name of the movie
genres → Movie categories (Action, Comedy, etc.)
2. Ratings Dataset
userId → Unique ID of user
movieId → Movie identifier
rating → Rating given by user (0.5 to 5)
timestamp → Time of rating
🛠️ Technologies Used
Python 🐍
Pandas 📊
NumPy 🔢
Jupyter Notebook / Google Colab
🔍 Steps Performed
1. Data Loading
Loaded movies and ratings datasets using Pandas.
2. Data Cleaning
Checked missing values
Checked duplicate entries
3. Data Merging
Merged movies and ratings datasets using movieId
4. Exploratory Data Analysis (EDA)
Distribution of ratings
Most common genres
Average rating per movie
5. Feature Engineering
Calculated:
Average rating per movie
Number of ratings per movie
6. Filtering
Filtered movies with minimum number of ratings (50+) to ensure reliability
7. Sorting
Sorted movies based on average rating to find top-rated movies
📊 Key Insights
Most movies have ratings between 3.0 and 4.0
Drama is the most common genre in the dataset
Highly rated movies are not always the most popular
Filtering by number of ratings improves recommendation quality
🧠 Key Learnings
How to merge datasets using Pandas
GroupBy operations for aggregation
Importance of filtering for reliable insights
Basic recommendation system logic using statistics
📈 Future Improvements
Build weighted rating system (IMDB formula)
Add content-based recommendation system
Implement collaborative filtering (ML approach)
Deploy as a web app
👩‍💻 Author
Purva Khandare
Aspiring Data Scientist 🚀
Skills: Python, Pandas, NumPy

⭐ Conclusion

This project demonstrates a basic but strong foundation in data analysis and recommendation logic using real-world movie data.