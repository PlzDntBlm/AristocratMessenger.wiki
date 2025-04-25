# Architecture Overview

Aristocrat Messenger is structured as a Single Page Application (SPA) with distinct backend and frontend responsibilities.

## Core Concepts

* **Backend (Node.js/Express):**
    * Serves as a JSON API provider.
    * Handles business logic, database interactions (MySQL via Sequelize), and user authentication/sessions (`express-session`).
    * Serves the initial HTML shell (`index.ejs`) and static assets (CSS, JS).
    * Includes a catch-all middleware to serve `index.ejs` for client-side routes, enabling direct URL access and refresh.
* **Frontend (Vanilla JavaScript):**
    * Runs entirely in the user's browser after the initial page load.
    * Manages the user interface, routing, and state.
    * Built using a custom component-based architecture.
    * Handles navigation using the browser's History API.
    * Communicates with the backend via `fetch` calls to the JSON API.
    * Uses a Publish/Subscribe pattern for reactive UI updates decoupled from state changes.

## Technology Stack

* **Backend:** Node.js, Express.js, Sequelize (ORM), MySQL, `express-session`, `bcrypt`
* **Frontend:** Vanilla JavaScript (ES Modules), History API, Fetch API
* **Styling:** TailwindCSS
* **Templating:** EJS (minimal usage for the main `index.ejs` shell only)
* **Development:** `nodemon`, `sequelize-cli`

## Key Directories

* `./`: Main server (`app.js`), config (`package.json`, `.env`).
* `config/`: Sequelize database configuration.
* `models/`: Sequelize data models.
* `migrations/`: Sequelize database migrations.
* `routes/`: Express API route definitions (`api.js`, `auth.js`).
* `middleware/`: Custom Express middleware (`authMiddleware.js`).
* `views/`: Server-side templates (`index.ejs` shell).
* `public/`: Static assets served to the client.
    * `css/`: Compiled CSS.
    * `js/`: Client-side JavaScript modules.
        * `components/`: UI component functions.
        * `api.js`: API communication layer.
        * `app.js`: Main client application controller/router.
        * `state.js`: State management.
        * `ui.js`: DOM rendering utilities.
        * `pubsub.js`: Pub/Sub event bus.
* `src/`: Source files (e.g., `input.css` for Tailwind).

## Data Flow (Example: Login)**

1.  User enters credentials in the `LoginPage` component and submits the form.
2.  `public/js/app.js` captures the submit event.
3.  `app.js` calls the `loginUser` function in `public/js/api.js`.
4.  `api.js` sends a `POST` request with credentials (JSON) to the `/auth/login` endpoint on the Express server.
5.  The Express server (`routes/auth.js`) receives the request, validates credentials against the database via Sequelize (`models/user.js`), and creates a session using `express-session`.
6.  The server responds with JSON indicating success/failure and user data (if successful).
7.  `api.js` receives the JSON response.
8.  `app.js` receives the result from `api.js`.
9.  If successful, `app.js` calls `setAuthState` in `public/js/state.js`.
10. `state.js` updates the application state and publishes an `authStateChanged` event via `public/js/pubsub.js`.
11. `public/js/ui.js` (specifically `renderNavbar` subscribed via `pubsub.js`) receives the event and re-renders the Navbar component to reflect the logged-in state.
12. `app.js` uses the History API to change the URL to `/home` and calls `renderRoute('home')`.
13. `renderRoute` calls the `HomePageComponent` which generates the home page DOM.
14. `public/js/ui.js` (`renderContent`) clears the main content area and appends the new home page element.