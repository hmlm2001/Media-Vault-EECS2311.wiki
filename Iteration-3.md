## Overview 
In Iteration 3, we were able to implement all our remaining user stories, fix all bugs and minimize code smells. 

We split up our last original user story "Personalization and User Stats" into two separate ones, "Personalization" and "User Statistics", as we realized that they are two different stories, with each requiring its own specific timeline and library. By focusing on each user story independently, we were able to create more effective plans to implement each one and ultimately complete the project. 

***

## Architecture
![](https://github.com/hmlm2001/Media-Vault-EECS2311/blob/main/UML/UML%20Diagram.jpg)

***

### Database
In SETUP.sql, we created a review table with sample reviews in the "mediavault" database to store review information that can be accessed by users through the application. In addition, we implemented user icons in the database by incorporating them with each of the stub users (user1 to user11). Finally, we implemented statuses by adding statuses for each of the movies that were previously in the vaults of the stub users.

We created RESET.sql to reset local DBs by deleting the "mediavault" database and the "mediavaultadmin" user. This was done for ease of testing new features and rerunning the SETUP.sql script.  

***

### Backend
Recommendations.java to get recommendations from RecommendationsDB.java based on the user's vault.

Reviews.java to set up review objects for use in the application.

***

### Persistence
ActiveConnection.java to control SQL database connections.

RecommendationsDB.java for getting recommendations from the DB.

ReviewsDB.java for getting reviews from/adding reviews to the DB.

***

### User Interface
The user interface was heavily expanded in this iteration following...

Added statuses to VaultUI.java and buttons for easier scrolling.

Added recommendations to ExploreMoviesUI.java and refactored genre sections by removing hard-coded sizes.

Created ViewReviewsUI.java and AddReviewUI.java for reviews.

Created ProfileUI.java for user icon personalization and user stats.

#### Swing Subpackage
Created SearchbarLogoSetup.java for refactoring searchbar/reducing code smells.

Deleted MyActionListener.java and MyMouseAdapter.java

***

## Final User Stories Implemented

1. Account Creation
2. Movies Information
3. Watch List
4. Searchbar
5. Wishlist
6. Recommendations
7. Reviews
8. Personalization
9. User Statistics
