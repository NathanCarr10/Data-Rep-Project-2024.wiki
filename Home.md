**## Welcome to the Data-Rep-Project-2024 wiki!**

This is an React CRUD application that I designed as part of my winter project for the Data Representation & Querying module in my 3rd year of studying Computing and Software Development in ATU Galway.

The prerequisites for using this app are Node.js and npm, Git and MongoDB

To run this app from the Backend: npm run server.js , Frontend: npm start

This app runs on http://localhost:3000

****Features****
MyVideoGamesApp provides several key features to help you track and discover video games you love. This page offers a high-level overview and instructions for each feature.

![image](https://github.com/user-attachments/assets/fc33e4c4-6851-4dae-b71a-8ada439bb7f0)


**1. Wishlist**
What It Does:
The wishlist feature lets you add games you’re interested in playing. These games are stored until you either complete them or remove them.

Key Actions:

Add to Wishlist: Go to the "Add Game" page, enter the game details, and select "Wishlist" as the status.
View Wishlist: Navigate to the Wishlist page to see all games you’ve marked as "Wishlist."
_Why It’s Useful:_
Keep track of future games you want to play and never forget that title recommended by a friend.

![image](https://github.com/user-attachments/assets/5b88ec85-3b0d-4f58-b7ec-1c7895d9b02e)


**2. Completed Games**
What It Does:
Once you finish a game, you can mark it as "Completed." The Completed Games page lists all games you've fully played.

Key Actions:

Mark as Completed: Either add a new game as completed directly from the "Add Game" page or edit an existing wishlist item to change its status to "Completed."
View Completed: Visit the Completed Games page to reminisce, review, or recommend completed titles.
_Why It’s Useful:_
See your gaming accomplishments at a glance and remember what you’ve played over time.

![image](https://github.com/user-attachments/assets/868f255a-1e56-489a-845a-89f6161b5127)


**3. Top Rated Games**
What It Does:
This section displays a curated list of top-rated video games, sourced from a reputable game API or predetermined list. Use it to discover highly regarded titles you might want to add to your wishlist.

Key Actions:

Browse Top Rated: Just click the Top Rated Games link to view the list.
Add to Wishlist: If you see something you like, add it to your wishlist from the "Add Game" page.
_Why It’s Useful:_
Find new gaming experiences and expand your collection based on trusted rankings.

![image](https://github.com/user-attachments/assets/225e9241-fd58-459e-a0be-a7bd0aa0038b)


**4. Add a New Game**
What It Does:
The "Add Game" page lets you insert a new game into your database and categorize it as wishlist or completed.

Key Actions:

Input Game Details: Enter the title, release year, cover URL, and choose a status.
Submit: Once submitted, the game is stored in MongoDB and appears in the corresponding list.
_Why It’s Useful:_
Quickly grow your personal game database. Helps you organize your gaming backlog and record what you’ve finished.

**Additional Features**
Edit Game Information: Update a game's details or status via the Edit page. This is useful if you made a mistake adding a game or recently completed a wishlist title.
Delete Game: Remove games you no longer want to track. Useful for cleaning up your lists.

![image](https://github.com/user-attachments/assets/7fa3756c-12c3-4b40-ad77-950f7206e23f)




****High Level Overview****

Flow:

The frontend (React) requests data (e.g., wishlist games) from the backend via RESTful APIs.
The backend (Express.js) uses Mongoose to interact with MongoDB.
Responses are returned to the frontend, which updates the UI accordingly.

**Frontend (React) Structure**
**Key Files/Directories:**

src/components/: Individual UI components (e.g., Wishlist.js, AddGames.js, Content.js).
src/App.js: Main entry point of your React app, defines routes and top-level layout.

**Routing:**

Uses React Router to navigate between pages (e.g., /wishlist, /completed, /top-rated, /edit/:id).
State Management:
Uses React Hooks (useState, useEffect) for local state in components.

**Backend (Express.js & Node.js)**
**Key Files/Directories:**

server.js: The main server file. Sets up Express, connects to MongoDB via Mongoose, and defines routes.
models/: Defines Mongoose schemas and models (e.g., gameModel for video-games collection).

**API Endpoints:**

GET /api/games/status/wishlist: Returns all wishlist games.
GET /api/games/status/completed: Returns completed games.
POST /api/games: Adds a new game to the database.
PUT /api/games/:id: Updates existing game details.
DELETE /api/games/:id: Deletes a game by ID.

**Error Handling & Logs:**

Basic try/catch blocks and console.error() in routes.

**Database (MongoDB)**
**Collections:**

video-games: Stores documents for each game (title, releaseYear, coverURL, status).

**Model (Mongoose):**

gameSchema: Defines the shape of a game document.
Interactions: find, findById, findByIdAndUpdate, findByIdAndDelete methods used in Express routes.

**Data Flow Example:**
User visits /wishlist.
React’s Wishlist.js uses useEffect to fetch('http://localhost:4000/api/games/status/wishlist').
Express route /api/games/status/wishlist queries MongoDB for {status: 'wishlist'} games.
JSON response returned to the frontend and set in component state.
Component renders the list of games.

