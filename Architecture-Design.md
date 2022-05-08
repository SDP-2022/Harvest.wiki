Welcome to the Harvest wiki!

Herein is a description of the Harvest app's high-level architecture design!

# REST Architecture 

The architecture designed conforms to **REST** i.e. it uses **client-server architecture**, is **stateless**, a **layered** and **cacheable** and has code and demand and a uniform interface. The client requests their log data to view and will add to it too with their particular harvests. Using HTTP methods, the server retrieves that user's log data - through **GET** requests -  and updates it where specified - through **POST** requests - in a **JSON** format; making it a RESTful API.

# Frontend Design

[Auth0](https://auth0.com/) is used for registration and login. It provides authorisation and authentication as a service, and is used as a solution for the Harvest app to enable users to register to the app's services and subsequently login to their account to view their unique log information. User will be able to use this service to login either using any email address and password or login using a Google account. This platform allows for seamless and secure integration with the application.

[React Native](https://reactnative.dev/) is an open-source UI software framework and is used for the Harvest App's frontend design and functionality. The UI for viewing the log was designed using React Native's services and the ability for a user to input a food, along with its weight, into text boxes has been added. Beyond that, the ability to filter foods by categories and log by time periods will be selectable.  The Food Atlas will be able display information relating to various food items including name, description, images, calories, etc. React Native handles adding these elements and running them through an emulator for testing.

React Native's functionality was extended by [React Navigation](https://reactnavigation.org/) - a library that enables navigation functionality in a React Native application. It was used to implement a navigation bar to switch between screens. In the Harvest app's case, this including switching between the Log, Add to Log, and Food Atlas tabs to display their respective views.

# Backend Design

The StalkOverflow API is run on a [Node.js](https://nodejs.org/) server using the [Express](https://expressjs.com/) framework to listen for HTTP GET/POST requests. These requests are then first authenticated using the [Auth0](https://auth0.com/) server middleware. Successfully authenticated requests are then parsed to determine their type, their contents and the format of their contents. If anything in the request is failed to be interpreted or does not match the structure of specific API request, an appropriate error message is generated and returned as a response. The API then runs the appropriate method with parameters on the communicator.js object to access the database. It then handles the response from the database and sends the data in JSON format to that who requested it.

The [Node.js](https://nodejs.org/) file Communicator.js allows communication between the API and the [PostgreSQL](https://www.postgresql.org/) database, using the [Postgres library](https://node-postgres.com/) to query the database. SQL statements were written to write to the database and fetch from the database.

[PostgreSQL](https://www.postgresql.org/) is an open-source relational database management system powering the Harvest app's backend database. It enabled the creation of the Harvest database containing tables for accounts, log, food, types, and subtypes, and the respective attributes therein. Food, types, and subtypes are complete tables detailing information about the food items that may be harvested and their categorisations. Accounts and log will be updated was new accounts are registered and new harvests are added to the log. The frontend and backend interface with the database to retrieve and update pertinent information across all user accounts.

> The entire backend is hosted and automatically deployed as a [Heroku](https://www.heroku.com/) WebApp at https://harvest-stalkoverflow.herokuapp.com/