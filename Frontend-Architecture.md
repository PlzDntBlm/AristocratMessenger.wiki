## Frontend Architecture

The frontend of Aristocrat Messenger is a **Single Page Application (SPA)** built using **Vanilla JavaScript (ES Modules)**. It dynamically renders the UI and interacts with the backend API without requiring full page reloads after the initial load.

### Core Principles

* **Client-Side Rendering**: The UI is generated and manipulated directly in the browser using JavaScript. The server primarily provides the initial HTML shell and a JSON API.
* **Component-Based**: The UI is broken down into reusable components located in `public/js/components/`. Each component is a JavaScript function that creates and returns a specific part of the UI as a DOM element (e.g., `NavbarComponent`, `LoginPageComponent`).
* **Modular Structure**: Code is organized into distinct ES modules, each with a specific responsibility.
* **State Management**: Shared application state (like login status and current user) is managed centrally in `public/js/state.js`.
* **Reactivity**: A simple Publish/Subscribe system (`public/js/pubsub.js`) is used to decouple state changes from UI updates. Components or UI functions subscribe to events (e.g., `authStateChanged`) and re-render automatically when relevant state changes occur.
* **Client-Side Routing**: Navigation within the application is handled using the browser's History API (`pushState`, `popstate`, `window.location.pathname`), managed primarily within `public/js/app.js`. This provides clean URLs (e.g., `/login`, `/home`) without hashbangs (`#`).

### Key Modules (`public/js/`)

* **`app.js`**:
    * The main application entry point on the client side.
    * Initializes the application, sets up global event listeners, and handles routing logic.
    * Orchestrates calls to the API layer (`api.js`) for actions like login, logout, and initial auth status check.
    * Listens for `popstate` events to handle browser back/forward navigation.

* **`api.js`**:
    * The dedicated layer for communicating with the backend API.
    * Exports asynchronous functions (`getMyProfile`, `loginUser`, `logoutUser`, etc.) that use `fetch` to make requests to the backend endpoints.
    * Automatically attaches the JWT for authenticated requests.

* **`state.js`**:
    * Manages the shared client-side application state (e.g., `isLoggedIn`, `currentUser`).
    * Provides functions to get the current state (`getState`) and update the state (`setAuthState`, `setProfilePaneState`, etc.).
    * The state-setting functions publish events via the Pub/Sub system when the state changes.

* **`ui.js`**:
    * Contains generic utility functions for updating the main UI structure.
    * `renderContent(element)`: Clears the main `#content` div and appends the root element of a given component.
    * `renderNavbar()`: Renders the Navbar component into the header. It's subscribed to the `authStateChanged` event, allowing the Navbar to update automatically when login state changes.

* **`pubsub.js`**:
    * Implements a simple Publish/Subscribe event bus.
    * Allows different parts of the application to communicate without direct dependencies.
    * Provides `subscribe`, `unsubscribe`, and `publish` functions.

* **`socketService.js`**:
    * A singleton that manages the client-side `socket.io` connection.
    * Handles connecting with the JWT, joining/leaving rooms, and sending messages over the WebSocket.
    * Listens for incoming socket events (like `newMessage`) and publishes them to the client-side Pub/Sub system for other components to use.

* **`components/` Directory**:
    * Contains individual UI component modules.
    * Each file exports a function that is responsible for creating the DOM elements for that piece of the UI.
    * Components can access shared state via `getState()` to determine their content and appearance.

### Routing

1.  A user clicks a link (e.g., `<a href="/cabinet" data-route="cabinet">`).
2.  The global click handler in `app.js` prevents the default link behavior.
3.  It reads the `href` attribute and uses `history.pushState()` to update the browser's URL bar without a page reload.
4.  `app.js` then calls its internal `renderRouteByPath` function.
5.  `renderRouteByPath` determines the appropriate component (e.g., `CabinetComponent`) based on the route name.
6.  It calls `CabinetComponent()`, which returns the cabinet page DOM element.
7.  `renderRouteByPath` passes this element to `ui.js`'s `renderContent` function, which updates the main content area.
8.  When the user uses browser back/forward buttons, the `popstate` event fires, triggering `handlePopstate` in `app.js`, which reads the state and calls `renderRouteByPath` accordingly.