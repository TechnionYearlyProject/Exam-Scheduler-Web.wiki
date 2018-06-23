# Server architecture
The server architecture is organized following the classic Node.JS app folder repartition. The code is divided this way:
* `database/` folder
* `lib/algorithm/` folder
* `server/` 
  * `models/` folder
  * `controllers/` folder
  * `auth/` folder
  * `routes/` folder
* `app.js` file
* `logging.js` file
The repository also contain files such as `bin/www`, `package.json` etc... that are mandatory in any Node.JS project, so they won't be covered here.
## Overview
The server is defined mainly by the `app.js` file. This file handle the server configuration, makes the call to open database connection, and defines all the routes (or URI) available to the user and how to handle them. The routes are divided in 2 categories:
* Website routes are the routes that reply `HTML` files. Those routes provide the necessary HTML pages to display the website.
* API routes: The server is designed as a RESTful API, that can receive and reply to JSON-formatted requests sent by the client. The routes provided by the API are used in the HTML files to make the web application dynamic.
## database/ folder
There are 2 files in this folder:
### `database.js`
This file contain the code relative to database connection. There are 2 main functions in this code, `open` and `close`, that will handle database connexion according to the environment variable `NODE_ENV`. For example, according to this variable, the app will connect to the production database or the test database, and on close, database will be emptied if we are in test mode. Connection handling can be easily extended by defining new values of `NODE_ENV` or adding new database configurations (see below). In addition, `open` ensure that an Administrator account always exists on the database, as it is required for the whole application to work correctly.
### `database-config.js`
This file, as its indicates, contains the data needed by `Mongoose` to correctly open a connection. Actually there are 2 configurations, one for production and one for testing.
## lib/algorithm/ folder
This folder contain the code relative to the scheduling algorithm. The file `scheduler.js` contains the algorithm itself, while the file `scheduleMaker.js` contains the functions used by the API (see below).
## server/ folder
This folder contains all the files that define the RESTful API of the server. The files are divided into several types: Models which define what types of objects exists in the database and how they behave, Controllers that define functions that handle requests and interacts with models, and Routers, that link routes to Controller functions.
## server/models/ folder
Each file in this folder define a Mongoose Schema. The Schema is used to represent an object in the database and defines the fields of the objects, as well as several functions used to customize functionality of the object. The Schemas are then used by the Mongoose library to create Models usable by the API. Currently, the models defined here are Courses, Study programs, Faculties, Schedules, Semesters and Message lists.
## server/controllers/ folder
Each file contains the controller functions of the model, one file per model. Those functions define all the functionalities available to the users, and how the objects in the database can be manipulated by the users (Creation, update or deletion of objects for example).
## server/auth folder
This folder contain a special controller, not linked to a specific object, that is responsible of authentication and authorization of requests, and provide user management service. The security service will be described more in below section.
## server/routers folder
This folder contains the routers of the server. Our RESTful API actually use only one router, that link each available route to the needed controller function. It is also in this router that we define which routes require login authentication, and which routes admin authorization.
## logging.js file
This file contain a simple logging system, defining 4 levels of logging server-side: `info`, `database`, `warning` and `error`.
# Server security
In order to ensure correct functionality of our app, we defined a user management system: In order to use the app, the user must log in as a known Faculty to use its scheduling services. The authentication system relies on Javascript Web Tokens, and is handled by the `login` function in the `auth` controller:
* The user send a login request with a username and password.
* The server checks that username exists, and that password matches.
* If username and password are valid, the server generate a token and reply it to the user. Else, it will reply an empty token.
* The token is saved in user's cookies.

Then, user must provide token when sending a request to the server. Most of the routes of the server checks that the token is valid with the `verify_token` and `verify_token_front` functions of the `auth` controller: If authentication fails, the API routes will return an empty response with an error message, and the Website routes will redirect the user to the login screen.

Some of the route can't be available to all users, such as Faculty creation, and must be restricted to the Administrator only. To ensure admin authentication, those routes do another check on the token sent by the user in the function `verify_admin` and `verify_admin_front` functions of the `auth` controller: If the name of the username is "Administrator", the user is allowed to perform the request. Else, the server send an empty request with an error message, and the Website routes will redirect to the scheduler screen.