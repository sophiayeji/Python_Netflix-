# Python_Netflix-.
1. Outline 
Performing exploratory data analysis on Netflix movies dataset to uncover trends in genres, release years, and ratings.
I work for a movie production company that specilizes in nostalogic styles so I can more understand movie trend for 90s through researching and data analysis. for upcomouing production of movie.

2. Raw data

<img width="376" height="400" alt="Image" src="https://github.com/user-attachments/assets/f9cffa68-e03e-4255-b6f5-25ec349d05b0" />

3. Project Instruction
   Perform exploratory data analysis on the netflix_data.csv data to understand more about movies from the 1990s decade.
   What was the most frequent movie duration in the 1990s? Save an approximate answer as an integer called duration (use 1990 as the decade's start year).
   A movie is considered short if it is less than 90 minutes. Count the number of short action movies released in the 1990s and save this integer as short_movie_count.

4. Codes
# Importing pandas and matplotlib
import pandas as pd
import matplotlib.pyplot as plt

# Read in the Netflix CSV as a DataFrame
netflix_df = pd.read_csv("netflix_data.csv")

# Filter the data for type "Movie"
netflix_movie = netflix_df[netflix_df["type"] == "Movie"]

# Filter the release_year for 1990s
netflix_movie_90s = netflix_movie[(netflix_movie["release_year"] >= 1990) & (netflix_movie["release_year"] < 2000)]

# To visualize the distribution for the movie duration, use the filtered column data
plt.hist(netflix_movie_90s["duration"])
plt.title('Distribution of movie duration in 1990s')
plt.xlabel('Duration (minutes)')
plt.ylabel('Number of Movies')
plt.show()

duration = 100 

#Filter for the short action movies 
#1) action movies
action_movies_1990s = netflix_movie_90s[netflix_movie_90s["genre"] == "Action"]
#2) count the number of less than 90min

short_movie_count = (action_movies_1990s["duration"] < 90).sum()
print(short_movie_count)
