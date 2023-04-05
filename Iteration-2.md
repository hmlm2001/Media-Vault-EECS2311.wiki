## Overview 
For iteration 2, a lot of new features were implemented. The user stories defined in previous iterations were expanded upon and completed with the exception of the promise to implement a page for Books (which will be explained down below).

***

## Architecture
![](https://cdn.discordapp.com/attachments/1062794321797062830/1093215686043635852/UML_Diagram.jpg)

***

### Database
We created a MySQL database that stores all the necessary information that is required by the Program. There are tables for users (For user information), logins (for login information), mediacollections (for personal vault information), mediarelations (for personal vault information as well, as well as allmovies (which stories movie information. Logins were encrypted so no password or username was stored in their raw form, providing security to the system. Some base data was also inputted for testing:

| username  | password |
| --------- | -------- |
| user1  | 111  |
| user2  | 222  |
| user3  | 333  |
| user4  | 444  |
| user5  | 555  |
| user6  | 666  |
| user7  | 777  |
| user8  | 888  |
| user9  | 999  |
| user10  | 101010  |
| user11  | 111111  |

Around 100 movies were added using information from [The Movie Database API](https://developers.themoviedb.org/3/getting-started/introduction), which is an API that has access to information on millions of movies and tv shows.

Assigned initial values to vaults of user1, user2, user3, and user4. This can be viewed if the program is launched while using the real DB.

***

### Backend
Was heavily modified. The first iteration only established the basic functionality of each defined method. In this iteration, they were all connected to both a stub and a DB (changed with the UseStub.setStubFlag(true/false); line). Now a quick overview of each class. 

NOTE: All classes that are DB-dependent use UseStub.java.

The two classes Login.java and Encryption.java are closely related. The user interface calls Login.java, which then, in turn, calls Encryption.java to encrypt inputted login credentials before passing them onto the persistence layer where it verifies and acts on the inputted data.

The two classes Media.java and Movie.java are very closely linked. Movie.java is the subclass of Media.java, so it contains all of its information. Movie.java is a solid class with the purpose of being able to create and store movie objects. It uses MovieDB.java to gather information about the movie stored in the database based on an input id.

The class User.java is used to create objects of users that are gathered using an input username and the UserDB.java class. Within the User.java class, a MediaCollection.java object exists. This is the vault associated with a user.

The class MediaCollection.java is the personal vault that is associated with a user. This stores the user's movies and allows the user to add or remove selected movies from their personal vaults.

The class UseStub.java is used for unit testing. By setting the flag UseStub.setStubFlag(true);, the system switches to stub mode and uses hardcoded stub DBs for all their operations. This makes it so that the program is not persistent.

***

### Persistence
The persistence part of the architecture was heavily modified during this iteration. As the previous version did not connect to the MySQL database, many new classes were created to meet project requirements. The classes are listed below:

The JDBC_Connection.java class ensures that all classes within the persistence layer interact with the MySQL database through it. Its methods are static so that no objects are needed to create it.

LoginDB.java is required by Encryption.java to check and possibly store values related to the logins page in the DB.

MediaCollectionDB.java is required by MediaCollection.java. It uses the DB to store values associated with users and to be able to retrieve them upon the creation/login of the user.

MovieDB.java is used to store and get the movies available in MediaVault, it is required by Movie.java. This class ensures that the right movie is returned when an id is inputted by Movie.java.

UserDB.java is used to store user ids and usernames, it is required by User.java. This class makes sure that the id associated with a username in the database is returned accurately.

AllMoviesDB.java is used by the user interface. It is used to establish the explore page and allow the search bar to function appropriately.

***

### User Interface
The user interface was heavily expanded in this iteration following the creation of the log-in and sign-up pages from iteration 1.

ExploreMoviesUI.java represents the home page after a user successfully signs up/logs in. Users are able to explore all the movies in the database by genre and horizontal scrolling is supported using the buttons next to each genre name.

VaultUI.java represents the media collection for each user and it displays the list of movies a user has added to their vault. Within this class, users are also able to remove existing movies from their vaults.

A navigation bar is included in both ExploreMoviesUI.java and VaultUI.java to allow users to navigate between both pages with ease. A search bar was added to the navbar that allows users to search for movies from the database and add them to their vaults. 
Below the navbar is a temporary prompt on each page welcoming the user based on their username so they know what account is being used at all times. A log-out button was also added to the navbar to allow users to log out of their accounts when they wish to.

MoviePageUI.java is used to display movie information after a specific movie has been clicked. After clicking a movie, this class allows users to see that movie's information such as its title, genre, release date, runtime and overview. A button was added to this class to enable users to add the selected movie to their vault and a validation check is done using the backend MediaCollection class to ensure that duplicate movies can not be added.

#### Swing Subpackage
This subpackage was created in the user interface package to help with the organization/creation of the UI.

MyMouseAdapter.java and MyActionListener.java are used to define what happens in the UI when a button is clicked or a movie is selected. These classes extend the native java MouseAdapter class and implement the ActionLister class respectively and are modified to suit the functionality of this application.

PanelSearch.java, SearchItem.java and EventClick.java are used to create/design the search bar in the application, with the latter being an interface that defines what happens when a movie is selected using the search bar. MyTextField.java extends the native swing JTextField class and is used to create a custom search bar. These 4 classes work together to allow users to search through the MediaVault library for specific movies.

***

## Forgo Book Implementation
In the original planning documents the application “MediaVault” was meant to be an app that was a hub of all media content including Movies and Books and would be able to keep track of your current watch/reads. 

We started off by creating the app based around the movie part and built on top of it. Once it came to the part where we had to acquire a database for the list of movies and all the information about them there was an abundant amount of resources available and different APIs we could use. We decided to go with the TMDB API as it had the best ratings and all the movie titles that anyone would want. We incorporated the API into the database “MovieDB”. 

Just like with the movie section of the application we started to build the books section, there was a separate page meant for books. It was all the same concept as the movies but instead, we had to get a books API to make a database out of it that would show the different titles and be able to add to a watchlist. For books, there were limited resources available online and it was quite expensive. It was $30 USD/month just to have access to the API. The only cost associated with this application was the time spent building the application. This was an unexpected cost and one which we were not ready to make at the time. With this information, we decided as a collective group that it would be better to focus our manpower and resources to make the movies section as good-looking as smoothly operating and packed with features as much as possible. With this, we would put the books section on indefinite suspension until we have a proven business model and the resources available to be able to expand the application features into the book section.

In the future, once a suitable database is found and financial constraints are lifted, MediaVault can implement the books section with a simple update to the app. 
