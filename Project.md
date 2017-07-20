## Description

### Problem Statement

A TV show portal where the user can browse for different TV Series. The website should allow the user to interact with the content on the website for example liking or reviewing the show. The website should also allow interaction among different users.

### Solution

The solution would be to create a network utilizing APIs such as The Movie Database API(tmdb) for TV shows. The website will have sign-in options from social networks like Facebook and Google. The website will also allow browsing based on average rating, genre etc. 

### Potential Domain Objects

1. TV Shows
2. Actors
3. Genre
4. Favorite List


### Potential Human Users and goals

1. Guest User
   * Browse through latest shows
   * Search for shows based on name

2. Registered User
   * Browse, search and read info about shows as well as favorite list made by the user
   * Mark shows as favorite
   * Read, like/dislike critic's review
   * Has a Profile

3. Critic
   * Browse, search and read info about shows as well as media collections accessible to critics
   * Review the show and public collection
   * Has a profile
   * Read, like/dislike other critic's review

### Human to Human Relations

1. Registered User:
   * A registered user can be friends with other registered user and critics.
   * A registered user can send message to another registered user or critic.

2. Critics:
   * A critic can be friends with other registered critics and users.
   * A critic can send a message to other critic or user

3. Guest User
   * Can read only information about the TV shows 
   * Can view critics on the websites

### Human to domain objects relationship

1. Registered User:
   * Can mark a TV show as favorite
   * Can read info about a show
   * Can follow an actor

2. Critics
   * Can follow actors
   * Can review various shows

3. Guest User:
   * Can read about shows

### Domain to Domain 

1. Media
   * Can have multiple Actors/Producers
   * Can have multiple Genres

2. Actors
   * Can be under multiple shows
   * Can be under multiple genres

3. Genre
   * Can have multiple shows
   * Can have multiple actors

4. Favorite List
   * Can have multiple TV shows
   * Can be under various genres




