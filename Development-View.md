The registration UI submits user registration through auth0 to the database.
The database stores information and send feedback to the user and give them access to the log page
The login UI through auth0 verifies the user credentials in the database.
After successful verification, the user is given access to the app navigation page

The add-to-log UI submits plant name and weight credentials to the database.
The database searches for the required credentials and send back a response to the Harvest log UI on the Garden page 
Garden Page will then display the Harvest log after refresh.

The Hamburger menu makes it possible to switch from the log screen to the new two screens that show bar chart and pie chart respectively.
Inside the Bar chart page or Pie Chart, there is a filter UI that submits the plant credentials to the database that are required to draw the graphs on their respective screens.

