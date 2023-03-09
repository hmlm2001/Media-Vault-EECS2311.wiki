### Overview 
For iteration 2, a lot of new features were implemented. The user stories defined in previous iterations were expanded upon and completed with the exception of the promise to implement a page for Books (which will be explained down below).

### Architecture
![](https://raw.githubusercontent.com/hmlm2001/Media-Vault-EECS2311/main/UML/UML%20Diagram.jpg)

#### Database
We created a MySQL database that stores all the necessary information that is required by the Program. There are tables for users (For user information), logins (for login information), mediacollections (for personal vault information), mediarelations (for personal vault information as well, as well as allmovies (which stories movie information. Logins were encrypted so no password or username was stored in their raw form, providing security to the system. Some base data was also inputted:

***

username password
| user1 111
| user2 222
| user3 333
| user4 444
| user5 555
| user6 666
| user7 777
| user8 888
| user9 999
| user10 101010
| user11 111111

***

Around 100 movies were added.

***

Assigned initial values to vaults of user1, user2, user3, and user4. This can be viewed if the program is launched while using the DB

***


#### Backend
Was heavily modified. The first iteration only established the basic functionality of each defined method. In this iteration, they were all connected to both a stub and a DB (changed with the UseStub.setStubFlag(true/false); line). Now a quick overview of each class. The two classes Login.java and Encryption.java are closely related. The user interface calls Login.java, which then, in turn, calls Encryption.java to encrypt inputted login credentials before passing it onto the persistence layer where it verifies and acts on the inputted data.

#### Persistence

#### User Interface
