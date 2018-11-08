
### Problem Statement
Every day we come across a number of movies that we may want to watch sometime later and hence would like to conveniently keep a track of them. Or for that matter we would even like to keep a track of movies we have already watched. There are applications such as IMDB that provide that option of adding movies to a watchlist, but this important feature gets buried and lost within myriad of other things being push on top of it. This creates a gap in user experience. Currently available movie database applications provide necessary user and/or critic reviews to assist users with what they want to watch but doesn't put necessary focus helping users create their curated list based on their interest.

### Proposed Solution
We propose to create this application with the problem stated above. That is focus mainly on two things,
* provide users with information regarding a movies - which will help them filter out what they like
* create/update/delete personal watchlists - which will elegantly keep a track of movies a user wants to watch/or has watched.

This application intends to provide options such as reviews, critic reviews, etc, to help a user decide what to watch and while at the same time allowing them to add them to a watchlist which can be referred back to when they desire. 

### Domain Objects
* Movie
* Watchlist
* Actor

### Human Users
* Admin - super user
* Resident - regular registered user
* Critic - a special user who can effectively critique a movie

### User Goals
#### Admin
* Delete Resident
* Approve/Delete critic
* Delete movie reviews

#### Resident
* Search movies
* Create movie watchlist
* Review movies

#### Critic
* Review movies as a critic
* Rate Movies
* Search Movies

### User - Other Users Relationships
#### Admin
* Delete a Resident
* Approve/Delete a critic

#### Resident
* View reviews of a critic
* Vote/Downvote critic reviews

#### Critic
* Request critic access from Admin user
* Endorse a review made by a regular user

### User - Domain Objects Relationships
#### Admin
* Delete Resident's watchlist
* Search movies

#### Resident
* Search movies
* Create watchlist
* Edit watchlist

#### Critic
* Review movies
* Search movies

### Domain objects - Other Domain Objects Relationship
#### Movie
* Movie has actors
* Movie may belong to zero or more Watchlists

#### Watchlist
* Watchlist has zero or more movies

#### Actor
* An actor belongs to at least one movie

### API Usage Details

The API which we are going to use for the project is The Movie Database(TMDb).
On the home page we will allow the user to search for movies with any keyword like movie_name, region, language, actors. Once the user hit the search button we will make a GET /search/movie request to fetch all the movies related to this search.

[ https://api.themoviedb.org/3/search/movie?api_key=<<api_key>>&query=terminator](https://api.themoviedb.org/3/search/movie?api_key=<<api_key>>&query=terminator)

The application will now list all the movies that are fetched by the above request. The user can then click on any of the movie and see the details of the movie. Once the user select a movie we will make a GET/movie/{movie_id} request to fetch the details of the movie.

[https://api.themoviedb.org/3/movie/{movie_id}](https://api.themoviedb.org/3/movie/{movie_id})

The user can also get the cast details by clicking on the “view cast” option after selecting the movie. We will fetch the credits by GET /movie/{movie_id}/credits.
 
[https://api.themoviedb.org/3/movie/{movie_id}/credits?api_key=<<api_key>>](https://api.themoviedb.org/3/movie/{movie_id}/credits?api_key=<<api_key>>)


