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

# Logical View

Process View

At runtime, the display for registering or logging in is display. If the user chooses to register, username, email and password are requested, then are entered, then added to the database of users to be authenticated for future reference. However, if the username or email is already taken, the page prompts entry of a new email/username that is not taken. The user is registered to the system, then subsequently automatically logged in and taken to the landing page (i.e. the log view).

When logging in subsequently, the user’s email and password are filled in, then validated. If the wrong email or password is entered, the user must re-enter the right details. When valid details are submitted and authenicated, the user’s log will and other app interfaces are displayed.

When interfacing with the app’s log and add system, the app requests a food name along with details such as weight, which is then logged to the database, then displayed on the log in chronological order.

When filtering the log system, the filter specification (e.g date or category) options are displayed and then requested, the food items for that person’s logs are checked and matches food items per filter specification, then displays the log with just desired items.

The graph display systems allow users to select their preferred display, receives their filter specifications (if any), calculates yield proportions, sums, and amounts, draws either a pie chart or bar graph, then displays the graph to the user.
