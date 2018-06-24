Here is the list of the main libraries and API we used to build the server and the RESTful API provided by it.
### Node.JS and Express.JS
Those libraries are the platform used to configure and run our app. Node.JS is the main Javascript core that run the server and handle the low-level details, and Express.JS is a higher-level API that helps to define easily routes and the functions handling the requests.
### Mongoose and Azure CosmosDB
The database of the application runs on a separate server hosted by the Microsoft Azure CosmosDB, which is an implementation of MongoDB architecture. We used the Mongoose Javascript library to handle the database connection, define the structure of the database and to manipulate it conveniently from the app server itself.
### bcryptjs and jsonwebtoken
Those libraries are used to ensure secure connection to the app in the form of user authentication and admin authorization (more on that in the [[Back end Description]].