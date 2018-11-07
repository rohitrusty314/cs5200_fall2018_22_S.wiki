
### Problem Statement


### Proposed Solution

### Domain Objects
* Movie
* Watchlist
* Actor

### Human Users
* Admin
* Resident
* Critic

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

### Potential API to Used