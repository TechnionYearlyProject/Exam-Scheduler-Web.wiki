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
## `database/` folder
There are 2 files in this folder:
### `database.js`
This file contain the code relative to database connection. There are 2 main functions in this code, `open` and `close`, that will handle database connexion according to the environment variable `NODE_ENV`. For example, according to this variable, the app will connect to the production database or the test database, and on close, database will be emptied if we are in test mode. Connection handling can be easily extended by defining new values of `NODE_ENV` or adding new database configurations (see below). In addition, `open` ensure that an Administrator account always exists on the database, as it is required for the whole application to work correctly.
### `database-config.js`
This file, as its indicates, contains the data needed by `Mongoose` to correctly open a connection. Actually there are 2 configurations, one for production and one for testing.
