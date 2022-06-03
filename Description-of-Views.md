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

![deployment drawio](https://user-images.githubusercontent.com/101534815/169728059-1124b253-5038-4c5c-a75a-944c1a5d03cc.png)

# Process View

At runtime, the page for registering or logging is displayed. If the user chooses to register; username, email and password are requested, then are entered, then added to the database of users to be authenticated for future reference. However, if the username or email are already taken, the page prompts entry of a new email/username that is not taken. The user is registered to the system, then subsequently automatically logged in and taken to the landing page (i.e. the log view).

When logging in subsequently, the user’s email and password are filled in, then validated. If the wrong email or password is entered, the user is prompted to re-enter valid details. When valid details are submitted and authenicated, the user is switched to the landing page.

When interfacing with the app’s log and add system, the app requests a food name along with details such as weight, which is then logged to the database, then displayed on the log in chronological order.

When filtering the log system, the filter specification (e.g date or category) options are displayed and then requested, the food items for that person’s logs are checked and matches food items per filter specification, then displays the log with just desired items.

The graph display systems allow users to select their preferred display, receives their filter specifications (if any), calculates yield proportions, sums, and amounts, draws either a pie chart or bar graph, then displays the graph to the user.

**Activity Diagrams:**

![](https://cdn.discordapp.com/attachments/973999854508453998/977243730182537296/processView.png)
![log creation act diagram drawio](https://user-images.githubusercontent.com/101534815/171812759-58e42ffe-81c1-49cc-aca0-76be3c5a932f.png)

**Sequence Diagrams:**

![login seq](https://user-images.githubusercontent.com/101534815/169725707-5a833a0e-08c5-4fb9-b783-8f482068df79.png)
![registration seq drawio](https://user-images.githubusercontent.com/101534815/169725712-2c1be4a9-3949-4b15-9dae-9d9932999b29.png)
![log seq drawio](https://user-images.githubusercontent.com/101534815/169726234-f0dfa71c-84cf-4f9f-bc4f-dc62f54bb117.png)
![atlas seq drawio](https://user-images.githubusercontent.com/101534815/169726870-c443b14c-cb3d-475a-84b0-0920769b6cc5.png)
![log creation seq drawio](https://user-images.githubusercontent.com/101534815/171810836-0cca19f9-3839-4371-8979-07eb9fc496de.png)


# Scenario View

The End-User actor is able to create an account or login to an existing account. Both of these processes are authenticated using the Auth0 service actor.
The End-User actor is able to view their harvest log, add to their harvest log, view analytics as both a bar graph and pie chart and view a food atlas/wiki. These processes interact with the App Server actor, which is able to process and communicate the appropriate data.

![Scenario View Diagram](https://cdn.discordapp.com/attachments/956147682890637375/972946335483445258/SD_-_Scenarios.png)

# Development View

The registration UI submits user registration through auth0 to the database.
The database stores information and send feedback to the user and give them access to the log page

The login UI through auth0 verifies the user credentials in the database.
After successful verification, the user is given access to the app navigation page

The add-to-log UI submits plant name and weight credentials to the database.
The database searches for the required credentials and sends back a response to the Harvest log UI on the Garden page. 
The garden Page will then display the Harvest log after refresh.

The Hamburger menu makes it possible to switch from the log screen to the new two screens that show bar chart and pie chart respectively.
Inside the Bar chart page or Pie Chart, there is a filter UI that submits the  plant credentials to the database that are required to draw the  graphs on their respective screens.

![](https://cdn.discordapp.com/attachments/973999854508453998/977243730455175168/developmentView.png)

# Logical View

The logical view is concerned with the functionality provided to the users, it consists of two diagrams the class diagrams and the state diagram. 
The Class diagram has 8 classes which are the User, AddItem, Register, Log, Login, ViewBarGraph, ViewPieChart and FoodAtlas. 
The relationships between the classes are as follows,  User has a one-to-one relationship with Register as a user can only register once with their credentials. 
User has a one-to-many relationship with Login as a User can login in many times. 
User has a one-to-one relationship with Log because the User can only have one log in their profile.
Log has a one-to-many relationship with AddItem as a user can add many items to one log entry.
Log has two children which are ViewBarGraph and ViewPieChart and Log has a one-to-many relationship with these two children as they can be many different graphs for one log entry. 
User has a one to one relationship with the FoodAtlas as each user has only one FoodAtlas. 

![login_state_diagram](https://user-images.githubusercontent.com/92527445/167318613-a91a8e0b-9243-4679-b46b-e600df03b2c8.jpg)

![add_item_state_diagram(jpg)](https://user-images.githubusercontent.com/92527445/167318633-e53f285b-9742-46e8-a8ce-638babc747eb.jpg)

![log creation state diagram drawio](https://user-images.githubusercontent.com/101534815/171809116-19040de3-3191-417c-bb19-97191e7c7dda.png)

<img width="460" alt="Screenshot 2022-05-23 at 04 18 02" src="https://user-images.githubusercontent.com/101534815/169731422-e89585ca-cc0b-4316-8068-51051ce9ad29.png">
<img width="539" alt="Screenshot 2022-05-23 at 04 16 27" src="https://user-images.githubusercontent.com/101534815/169731427-71452632-6d6b-4216-bc32-cf03a5d97bd4.png">




