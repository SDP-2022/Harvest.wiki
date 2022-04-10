Welcome to the Harvest wiki!

Herein is a description of the Harvest app's high-level architecture design!

The architecture designed conforms to REST i.e. it uses client-server architecture, is stateless, a layered and cacheable and has code and demand and a uniform interface. The client requests their log data to view and will add to it too with their particular harvests. Using HTTP methods, the server retrieves that user's log data - through GET requests -  and updates it where specified - through POST requests - in a JSON format.

**Frontend Design**

_Auth0_ is used for registration and login. It provides authorisation and authentication as a service, and is used as a solution for the Harvest app to enable users to register to the app's services and subsequently login to their account to view their unique log information. User will be able to use this service to login either using any email address and password or login using a Google account. This platform allows for seamless and secure integration with the application.

_React Native_ is an open-source UI software framework and is used for the Harvest App's frontend design and functionality. The UI for viewing the log was designed using React Native's services and the ability for a user to input a food, along with its weight, into text boxes has been added. Beyond that, the ability to filter foods by categories and log by time periods will be selectable.  The Food Atlas will be able display information relating to various food items including name, description, images, calories, etc. React Native handles adding these elements and running them through an emulator for testing.

React Native's functionality was extended by _React Navigation_ - a library that enables navigation functionality in a React Native application. It was used to implement a navigation bar to switch between screens. In the Harvest app's case, this including switching between the Log, Add to Log, and Food Atlas tabs to display their respective views.

**Backend Design**

The _Node.js_ file Communicator.js allows communication between the api and the postgres database, using the Postgres library(https://node-postgres.com/) to query the database. SQL statements were written to write to the database and fetch from the database.

_PostgreSQL_ is an open-source relational database management system powering the Harvest app's backend database. It enabled the creation of the Harvest database containing tables for accounts, log, food, types, and subtypes, and the respective attributes therein. Food, types, and subtypes are complete tables detailing information about the food items that may be harvested and their categorisations. Accounts and log will be updated was new accounts are registered and new harvests are added to the log. The frontend and backend interface with the database to retrieve and update pertinent information across all user accounts.

API was written using _Express_ to listen for http post and get requests and handle them, interprets the requests and then runs the appropriate functions in the Communicator.js file to interface with the database.