# Billboard Hot 100 Recommendation System

This project uses Spotify audio features from Billboard Hot 100 songs from 1999–2019 to explore music trends and build a song recommendation system.

The dataset included features such as danceability, energy, valence, acousticness, loudness, tempo, artist, year, explicit status, and Billboard ranking. Since the original dataset had many missing values, we merged it with another dataset by song and artist, removed duplicate/unnecessary columns, normalized numerical features, and split the data into training and testing sets.

We explored questions such as which artists appeared most often on the Billboard Hot 100, whether explicit or non-explicit songs were more popular, which features were related to danceability, and how danceability, energy, and valence changed over time.

For rank prediction, we tested Linear Regression and Random Forest. Linear Regression had an MAE of 26.03 and R² of 0.04, while Random Forest performed better with an MAE of 21.41 and R² of 0.23. This showed that Billboard rank is difficult to predict from audio features alone.

The recommendation system used Euclidean distance to find songs with similar audio features. Songs with smaller distances were considered more similar, and the final recommendations were ranked using a composite score based on artist similarity and normalized distance.

Tools used: Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, and Jupyter Notebook.

Contributors: Yeseo Han, Vismay Ravikumar, Esenia Hernandez  
Mentor: Charis Xiong
