# Does Having More Songs Make a Music Genre More Popular?

Music is an essential part of life for many people, but certain genres are far more popular than others. This depends on whether a genre is heavily supported by fans or not. My goal with this study was to find the correlation, if any, between the amount of songs there are of a certain genre in this dataset, and the rating of popularity for that genre, if such relationship existed. In order to do this I took average popularity ratings for each genre in the CORGIS Music dataset.

## The Genres With the Highest Popularity

![Top 10 Genres by Average Popularity](images/top_10_genres.png)

While looking at initial ratings for popularity, I wasn’t expecting what I found. For average popularity ratings, sympho black metal is the highest at about 0.644. Right below it are pop punk, techno, and rap metal, in that order. Though some genres in this list are very specific and wouldn’t typically be thought of as main stream music genres, they clearly deserve to be called popular according to this data. Thus genre size and popular, in terms of averages, are not dependent on each other. This inspired me to see if genre size was directly related to genre average popularity.

## Popularity Does Not Always Mean More Songs

![Top 10 Most Common Genres](images/most_common_genres.png)

Following my first step, I looked to see which genres were represented the most in the data set. Hip hop, blues-rock, chanson, and CCM (contemporary christian music) had the highest number of songs, in that order. Despite hip hop being second on this list, it didn’t average very popular. This implies that having many songs of a genre in a set of data, doesn’t mean that the overall popularity of that genre will increase. As previously mentioned, genre popularity can also depend on other factors.

## Does Genre Size Actually Affect Popularity?

![Genre Size vs. Average Popularity](images/genre_size_vs_popularity.png)

To analyze this further, I created a scatter plot of average popularity score vs number of songs in a genre. Each point represents a genre. The higher a genre’s point is on the plot, the more popular the genre is, on average, and the further right on the plot it is, the more songs exist of that genre. If genres with more songs were to also be more popular, then we would expect to see more of an upward slope to the plotted points. Instead, they are rather spread out. I also found the correlation coefficient between genre size and average popularity to be 0.076. Since 0.076 is close to 0, there is virtually no linear relationship between these two variables.

## What Does This Tell Us About Music Popularity?

From the visual data, genre size, in terms of quantity of songs, is not associated with how popular the genre is on average. Some genres with the most songs of any in the data, in some cases average less popular than genres with fewer songs. Clearly there are several variables that contribute to a genre’s popularity, on average, in addition to size. These could include things like how many people are exposed to the genre, general preferences of people, and current, in style, genres, to name a few. Because of this, it can be concluded, based on this data, size of a genre is independent of average popularity.