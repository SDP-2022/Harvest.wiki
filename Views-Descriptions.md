blahblahblah

# Physical View

The project is made up of 3 components:

•	The user client,

•	The web server, and

•	The SQL server.

The client is the app that the user uses and through use it requires data from the database in order to perform certain functions. It gets this data by sending http requests to the web server and processing the data that is returned. The headers of the http request contain all the information for what data to add to or retrieve from the database.

The web server is comprised of two main components:

•	The main.js is where the client sends the http requests to. It breaks down the requests to determine if the client wants to get information or to post to the database. Once it has determined this it will call the corresponding function in the communicator.js, which will return the relevant data or query results. It then returns these results to the client.

•	The communicator.js acts as middleman between the main.js and the SQL database. It receives the variables through its functions and adds them to the relevant sql statements, and then connects to the database with a client and sends the queries. Once the database returns the relevant data it closes the client and returns the data back to main.js.


The SQL server stores all the project’s data. It receives sql statements from the web server, executes them and returns them to the communicator, and in turn back to the client to continue with its functions.
