## Overview 
In Iteration 3, we were able to implement all our remaining user stories, fix all bugs and minimize code smells. 

We split up our last original user story "Personalization and User Stats" into two separate ones, "Personalization" and "User Statistics", as we realized that they are two different stories, with each requiring its own specific timeline and library. By focusing on each user story independently, we were able to create more effective plans to implement each one and ultimately complete the project. 

***

## Architecture
![](https://github.com/hmlm2001/Media-Vault-EECS2311/blob/main/UML/UML%20Diagram.jpg)

***

### Database
In SETUP.sql, we created a review table with sample reviews in the "mediavault" database to store review information that can be accessed by users through the application. In addition, we implemented user icons in the database by incorporating them with each of the stub users (user1 to user11). Finally, we implemented statuses by adding statuses for each of the movies that were previously in the vaults of the stub users.

We created RESET.sql to reset local DBs by deleting the "mediavault" database and the "mediavaultadmin" user. This was done to ease testing new features and rerunning the SETUP.sql script.  

***

### Backend
The backend was expanded to support needed functionality in Iteration 3. New classes Recommendations.java and Review.java were added. Media.java, Movie.java, MediaCollection.java also underwent changes to accommodate new classes.

NOTE: All classes that are DB-dependent use UseStub.java.

The two classes Login.java and Encryption.java are closely related. The user interface calls Login.java, which then, in turn, calls Encryption.java to encrypt inputted login credentials before passing them onto the persistence layer where it verifies and acts on the inputted data.

The two classes Media.java and Movie.java are very closely linked. Movie.java is the subclass of Media.java, so it contains all of its information. Movie.java is a solid class with the purpose of being able to create and store movie objects. It uses MovieDB.java to gather information about the movie stored in the database based on an input id. Movie.java and Media.java have both been modified by adding functionality such as status and moving some attributes such as genre and runtime to the Media.java class from the Movie.java class.

The class User.java is used to create objects of users that are gathered using an input username and the UserDB.java class. Within the User.java class, a MediaCollection.java object exists. This is the vault associated with a user.

The class MediaCollection.java is the personal vault that is associated with a user. This stores the user's movies and allows them to add or remove selected movies from their personal vaults. It has been further expanded to meet the needs of Iteration 3. Additional methods were added to gather statistics such as genre and status distribution.

The class UseStub.java is used for unit testing. By setting the flag UseStub.setStubFlag(true);, the system switches to stub mode and uses hardcoded stub DBs for all their operations. This makes it so that the program is not persistent.

The class Recommendations.java is used to provide the User Interface with a list of recommendations based on the users' preferences. Uses the database to get the list of recommendations.

The class Review.java is used to gather reviews for a specific movie, both providing the username of who wrote it, as well as the review itself. It's a class that uses the database to gather the reviews associated with a specified movie.

***

### Persistence
The persistence layer was modified to accommodate new features that were added. The classes ActiveConnection.java, RecommendationsDB.java and  ReviewsDB.java. Some features were also changed to support new functionality.

ActiveConnection.java to control the SQL database connections as used by JDBC_Connection.java and prevent an excessive number of active connections to the same database.

RecommendationsDB.java for getting recommendations from the DB based on the contents of a user's vault. It uses JDBC_Connection.java and ActiveConnection.java to get the relevant data from the SQL database.

ReviewsDB.java for getting reviews from and adding new reviews to the DB with help from Reviews.java.

The JDBC_Connection.java class ensures that all classes within the persistence layer interact with the MySQL database through it. Its methods are static so that no objects are needed to create it.

LoginDB.java is required by Encryption.java to check and possibly store values related to the logins page in the DB.

MediaCollectionDB.java is required by MediaCollection.java. It uses the DB to store values associated with users and to be able to retrieve them upon the creation/login of the user.

MovieDB.java is used to store and get the movies available in MediaVault, it is required by Movie.java. This class ensures that the right movie is returned when an id is inputted by Movie.java.

UserDB.java is used to store user ids and usernames, it is required by User.java. This class makes sure that the id associated with a username in the database is returned accurately.

AllMoviesDB.java is used by the user interface. It is used to establish the explore page and allow the search bar to function appropriately.


***

### User Interface
The user interface was heavily expanded in this iteration following...

Added statuses to VaultUI.java and buttons for easier scrolling.

Added recommendations to ExploreMoviesUI.java and refactored genre sections by removing hard-coded sizes. Recommendations come from Recommendations.java

Created ViewReviewsUI.java and AddReviewUI.java for viewing current reviews and allowing users to add their own reviews respectively. Both classes uses Reviews.java to retrieve current reviews and add new ones.

Created ProfileUI.java for user icon personalization and displaying user stats. User stats are based on the current contents of the user's vault.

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
