### How does LATE work?

## First: Web Stack
Websites are built with two parts interacting with each other: the frontend and the backend.

### Frontend
The part of the website the user sees and interacts with. For this project, the frontend consists of templates written in the Pug templating language. These templates are read by the server, filled out by the server, and converted into HTML which is then sent to the user. The backend passes certain data to the templates that the frontend people have to decide how to display.

The frontend team works in these directories:
* `/views/`
* `/client/`

### Backend
The part of the website that creates the web pages and interacts with the database to make stuff actually happen. This consists of the web server which is a program that runs and waits for users to connect to the website. Web servers handle *requests* which are when users go to specific pages. The server routes requests and runs specific code for each *route* e.g. `/home` or `/assignments/1` that can include reading data from a database or any other general code. The page is then generated from templates and sent to the user. Often the server puts information into the template so it can show dynamic information.

This server uses NodeJS which is Javascript but running on the backend. The main file is `/server/index.js`. It sets up most of the functionality of the server. The routes are in `/server/routes/`. Routes map urls to their specific functions like `/assignments/list` -> `getListOfAssignments()` which are called *controllers*. These are found in `/server/controllers/`.

The backend team works in these directories:
* `/server/`
* `/db/`