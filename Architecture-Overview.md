Of course. Here is the updated **Architecture Overview** documentation.

---

## Architecture Overview

Aristocrat Messenger is structured as a **Single Page Application (SPA)** with distinct backend and frontend responsibilities, designed for a seamless, interactive user experience without full page reloads.

### Core Concepts

* **Backend (Node.js/Express):**
    * Serves as a **JSON API provider** for all data and authentication.
    * Handles business logic, database interactions (MySQL via **Sequelize**), user authentication (**JWT**), and real-time communication (**Socket.IO**).
    * Serves the initial HTML shell (`index.ejs`) and static assets (CSS, JS, images).
    * Includes a catch-all middleware to serve `index.ejs` for any client-side route, enabling direct URL access and page refreshes.

* **Frontend (Vanilla JavaScript):**
    * Runs entirely in the user's browser after the initial page load.
    * Manages the user interface, routing, and all client-side state.
    * Built using a custom **component-based architecture**, where each component is a function that returns a DOM element.
    * Handles navigation using the browser's **History API**.
    * Communicates with the backend exclusively via `fetch` calls to the JSON API.
    * Uses a **Publish/Subscribe pattern** for reactive UI updates, decoupling state changes from the components that render them.

### Technology Stack

* **Backend:** Node.js, Express.js, Sequelize (ORM), MySQL, `jsonwebtoken` (JWT), `bcrypt`, `socket.io`, `multer`
* **Frontend:** Vanilla JavaScript (ES Modules), History API, Fetch API
* **Styling:** Tailwind CSS v4
* **Templating:** EJS (minimal usage for the main `index.ejs` shell only)
* **Development:** `nodemon`, `sequelize-cli`

### Key Directories

* `./`: Main server (`app.js`), config (`package.json`, `.env`).
* `config/`: Sequelize database configuration.
* `models/`: Sequelize data models (User, Location, Message, etc.).
* `migrations/`: Sequelize database migrations.
* `seeders/`: Database seed files.
* `routes/`: Express API route definitions (`api.js`, `auth.js`, `chat.js`).
* `middleware/`: Custom Express middleware (`authMiddleware.js`).
* `socket/`: Server-side `socket.io` event handlers.
* `views/`: Server-side templates (`index.ejs` shell).
* `uploads/`: Directory for user-uploaded files.
* `public/`: Static assets served to the client.
    * `css/`: Compiled CSS.
    * `js/`: Client-side JavaScript modules.
        * `components/`: UI component functions.
        * `api.js`: API communication layer.
        * `app.js`: Main client application controller/router.
        * `state.js`: State management.
        * `ui.js`: DOM rendering utilities.
        * `pubsub.js`: Pub/Sub event bus.
        * `socketService.js`: Client-side `socket.io` manager.

### Data Flow (Example: Login)

1.  A user submits credentials in the `LoginPageComponent`.
2.  `public/js/app.js` captures the event and calls the `loginUser` function in `public/js/api.js`.
3.  `api.js` sends a `POST` request with credentials to the `/auth/login` endpoint.
4.  The Express server (`routes/auth.js`) validates the credentials against the database.
5.  Upon success, the server creates a **JSON Web Token (JWT)** containing the user's ID, username, and admin status.
6.  The server responds with JSON containing the JWT and the full user object.
7.  The client's `api.js` module saves the JWT to Local Storage.
8.  `app.js` calls `setAuthState` in `public/js/state.js` with the user data.
9.  `state.js` updates the application state and `publishes` an `authStateChanged` event.
10. The `Navbar` component, subscribed to this event, re-renders to show the logged-in view.
11. `app.js` uses the History API to change the URL to `/home` and renders the `HomePageComponent`.