# Application structure

Used technology: MEAN stack
* Database: MongoDB
* Back-end: Node.js, Express
* Front-end: Angular 6

## Front-end
1. Components
* **AppComponent** - initiating the application
* **HomeComponent** - displaying signup/login form; redirecting logged in user to the available gameplays' panel
* **SignupComponent** - getting signup data; validation; passing data to the AuthenticationService
* **LoginComponent** - getting login data; passing data to the AuthenticationService
* **DashboardComponent** - displaying available gameplays' list and 'Add a new gameplay' button; passing a new gameplay request to the SocketService; redirecting user to the selected gameplay
* **NewGameComponent** - managing the gameplay view: 1) gameplay preparation view, 2) active gameplay view, 3)
finished gameplay view; adding and removing the player from the waiting players' list or the ready players' list; preparing the new gameplay
* **ChatComponent** - getting user message and passing to the SocketService; displaying the new messages in real-time; displaying a notification about writing a new message in real-time
* **TableComponent** - handling mouse input; calculating the SVG objects' position and passing to the SocketService; displaying SVG updates in real-time

2. Services
* **AuthenticationService** - sending signup/login data to the server; receiving the token and saving it in browser's localStorage
* **AuthGuardService** - checking if localStorage contains the token
* **AuthInterceptorService** - adding the token header to the HTTP requests
* **SocketService** - sending and receiving data via WebSocket protocol

3. Models
* **User**: mail, name (unique username), psw (user password)

## Back-end
1. **server.js** - initiating the server

2. Controllers
* **Signup** - checking if the username is available; hashing and salting the password; inserting user data into the database
* **Login** - finding user data in the database by the login username; hashing the login password and comparing with the hashed password from database; generating and sending the token
* **AuthUser** - returning verified token
* **NewGamePlay** - inserting the new gameplay to the database; creating WebSocket connection for the new gameplay; returning the information about the new gameplay and current gameplays' list
3. Services
* **Jwt** - veryfing the token
* **SocketIo** - creating a WebSocket connection for available gameplays panel and for the individual gameplays
*  **CreateNamespace** - handling the WebSocket connection for the individual gameplay: emitting and updating players' list, SVG objects' position, chat, writing message notification; emitting the guessing word and the active player's username; checking the initial condition (minimum 2 ready players, no waiting players); removing an active gameplay from available gameplays' list and emitting the updated list; checking the end condition (comparing a chat message with the guessing word) and emitting win notification; checking deleting condition (no players), deleting the gameplay from the database and emitting updated gameplays' list
4. Routing
* **Route.js** - handling HTTP requests, running controllers
5. Models
* User
* GamePlay

## Database
1. **Users**
* _id
* mail – e-mail address
* name – unique username
* psw – hashed password
2. **GamePlays**
* _id
* players – waiting and ready players
* active – has gameplay been started
* answer – guessing word
* activePlayer – active player's username nazwa gracza pokazującego hasło
* chat – chat messages with usernames
* cards – SVG objects with current position