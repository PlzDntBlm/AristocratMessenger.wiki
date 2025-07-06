## Backend Architecture

The backend for Aristocrat Messenger is built using Node.js and the Express.js framework. It serves as a stateless JSON API for the frontend Single Page Application (SPA), handling data persistence, user authentication, and real-time chat functionality.

### Core Technologies

* **Node.js:** JavaScript runtime environment.
* **Express.js:** Web application framework used for routing, middleware, and handling requests/responses.
* **Sequelize:** A promise-based Node.js ORM (Object-Relational Mapper) for interacting with the MySQL database. It handles connections, model definitions, migrations, and queries.
* **MySQL:** Relational database for storing all persistent data.
* **`jsonwebtoken` (JWT):** Used for creating and verifying stateless authentication tokens. This removes the need for server-side sessions.
* **`bcrypt`:** Library for hashing user passwords securely before storing them in the database.
* **`socket.io`:** Enables real-time, bidirectional communication for the chat feature.
* **`multer`:** Middleware for handling `multipart/form-data`, used primarily for profile picture uploads.
* **`dotenv`:** Module for loading environment variables from a `.env` file.

### Key Components

* **`app.js`:**
    * The main server entry point.
    * Initializes the Express application and the `socket.io` server.
    * Configures and applies middleware (body parsing, static file serving).
    * Mounts the API routers (`/api`, `/auth`, `/api/chat`).
    * Defines the SPA catch-all middleware to serve the main `index.ejs` shell for any non-API route.
    * Sets up error handling.
    * Attaches the `socket.io` server to the HTTP instance and passes it to the chat handler.

* **`routes/` Directory:**
    * Contains Express Router modules to organize API endpoints.
    * **`auth.js`:** Handles authentication endpoints (`/auth/register`, `/auth/login`). Creates and returns JWTs upon successful login.
    * **`api.js`:** Handles general data-related API endpoints for users, messages, and locations. Uses the `isAuthenticated` middleware to protect routes.
    * **`chat.js`:** Handles API endpoints related to chat rooms, such as fetching room details and message history.

* **`models/` Directory:**
    * Contains all Sequelize model definitions, mapping JavaScript classes to database tables (e.g., `User`, `Location`, `Message`, `ChatRoom`, `ChatMessage`).

* **`socket/` Directory:**
    * **`chatHandler.js`:** Manages all server-side `socket.io` logic. It includes its own middleware to authenticate socket connections using the JWT sent from the client. It handles events like `joinRoom`, `leaveRoom`, and `sendMessage`.

* **`middleware/` Directory:**
    * **`authMiddleware.js`:** Provides middleware to protect API routes.
        * `isAuthenticated`: Verifies the JWT from the `Authorization` header. If the token is valid, it attaches the decoded user payload to `req.user`. If not, it returns a `401` or `403` error.
        * `isAdministrator`: Checks if `req.user.isAdmin` is true, providing role-based access control.

### Authentication Flow (Stateless JWT)

1.  A user logs in via the `/auth/login` endpoint.
2.  Upon successful validation, the server generates a JWT containing a payload with the user's ID, username, and admin status.
3.  The JWT is sent to the client, which stores it (typically in Local Storage).
4.  For all subsequent requests to protected API endpoints, the client sends the JWT in the `Authorization: Bearer <token>` header.
5.  The `isAuthenticated` middleware on the server intercepts these requests, verifies the token's signature and expiration, and grants access if valid.
6.  This stateless approach means the server does not need to store session information, making it more scalable.