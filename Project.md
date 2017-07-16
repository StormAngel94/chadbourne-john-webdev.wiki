The issue with finding movies of interest is that the generic genre terms are very broad and can encompass many different kinds of movies.  Sci-fi for instance could be either romance or action, or even both.  This makes it very difficult to find movies of interest.  The proposed solution of this project is to create a web of movies connected by tags which allow for users to locate movies they might be interested in, based on user generated tags.  These should go beyond general genres such as "Sci-fi" or "Fantasy" and start to target more specific things, such as "Space Voyage" or "Alternate History." This would then allow users to search for movies using a movie they liked as a starting point, and the site would then limit searches to objects with those tags based on other user's input.  

Domain Objects:
* Movie
  * Can have a tag
  * Can belong to a series
* User
  * Can follow movies
  * Can favorite tags
* Tag
  * Can be attached to movies
  * Can be Favorited by users
* Series
  * Can have tags
  * Can have movies

Users:
* Watcher (someone looking for a movie)
 Actions:
  * Search for movies by tags
  * Tag a movie based on content
  * Upvote a movie
  * Comment on a movie
 User Relations:
  * Can follow a producer
  * Can follow a critic
 Object Relations:
  * Can favorite a tag
  * Can favorite a movie
* Critic (someone who reviews movies)
 Actions:
  * Search for movies by tag
  * Review a movie
  * Tag a movie based on content
  * Approve of a movie
 User Relations:
  * Can follow a producer
  * Can follow a critic
 Object Relations:
  * Can favorite a tag
  * Can favorite a movie
* Moderator
 Actions:
  * Moderate Reviews/Comments
  * Remove Inappropriate Tags
  * Move Comments between movies
 User Relations:
  * Can "watch" trouble users to keep an eye on them
  * Can "assist" users with problems (separate list from watch to differentiate, for long term troubleshooting)
 Object Relations:
  * Can ban tags
  * Can approve tags