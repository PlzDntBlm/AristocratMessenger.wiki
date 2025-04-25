# Frontend Architecture

The frontend of Aristocrat Messenger is a Single Page Application (SPA) built using **Vanilla JavaScript (ES Modules)**. It dynamically renders the UI and interacts with the backend API without requiring full page reloads after the initial load.

## Core Principles

* **Client-Side Rendering:** The UI is generated and manipulated directly in the browser using JavaScript. The server primarily provides the initial HTML shell and a JSON API.
* **Component-Based:** The UI is broken down into reusable components located in `public/js/components/`. Each component is a JavaScript function that creates and returns a specific part of the UI as a DOM element (e.g., `NavbarComponent`, `LoginPageComponent`). Nesting is handled manually via `appendChild` within parent components or rendering functions.
* **Modular Structure:** Code is organized into distinct ES modules, each with a specific responsibility.
* **State Management:** Shared application state (like login status and current user) is managed centrally in `public/js/state.js`.
* **Reactivity:** A simple Publish/Subscribe system (`public/js/pubsub.js`) is used to decouple state changes from UI updates. Components or UI functions subscribe to events (e.g., `authStateChanged`) and re-render automatically when relevant state changes occur.
* **Client-Side Routing:** Navigation within the application is handled using the browser's History API (`pushState`, `popstate`, `window.location.pathname`), managed primarily within `public/js/app.js`. This provides clean URLs (e.g., `/login`, `/home`) without hashbangs (`#`).

## Key Modules (`public/js/`)

* **`app.js`:**
    * The main application entry point on the client side.
    * Initializes the application after the DOM is loaded.
    * Sets up global event listeners (e.g., for navigation clicks, form submissions) using event delegation.
    * Handles routing logic: determines which component to render based on the current URL path (`window.location.pathname`) or history state.
    * Orchestrates calls to the API layer (`api.js`) for actions like login, logout, register, and initial auth status check.
    * Updates application state via the state module (`state.js`).
    * Uses the UI module (`ui.js`) to render components into the main content area.
    * Listens for `popstate` events to handle browser back/forward navigation.

* **`api.js`:**
    * The dedicated layer for communicating with the backend API.
    * Exports asynchronous functions (`checkAuthStatus`, `loginUser`, `logoutUser`, `registerUser`, etc.) that use `fetch` to make requests to the backend endpoints.
    * Handles sending data (usually as JSON) and parsing JSON responses.
    * Centralizes API call logic and error handling for fetch requests.

* **`state.js`:**
    * Manages the shared client-side application state (e.g., `isLoggedIn`, `currentUser`).
    * Provides functions to get the current state (`getState`) and update the state (`setAuthState`).
    * The `setAuthState` function publishes events via the Pub/Sub system when the state changes.

* **`ui.js`:**
    * Contains generic utility functions for updating the main UI structure.
    * `renderContent(element)`: Clears the main `#content` div and appends the root element of a given component.
    * `renderNavbar()`: Renders the Navbar component into the header. This function is subscribed to the `authStateChanged` event via the Pub/Sub system, allowing the Navbar to update automatically when login state changes.

* **`pubsub.js`:**
    * Implements a simple Publish/Subscribe event bus.
    * Allows different parts of the application to communicate without direct dependencies.
    * Provides `subscribe`, `unsubscribe`, and `publish` functions. Used primarily by `state.js` (to publish state changes) and `ui.js` (to subscribe `renderNavbar` to those changes).

* **`components/` Directory:**
    * Contains individual UI component modules.
    * Each file (e.g., `Navbar.js`, `LoginPage.js`) typically exports a function (e.g., `NavbarComponent()`).
    * These functions are responsible for creating the necessary DOM elements (using `document.createElement`, `innerHTML`, etc.) for that piece of the UI.
    * They return the root DOM element of the component they created.
    * Components can access shared state via `getState()` from `state.js` if needed to determine their content or appearance.

## Routing

1.  User clicks a link (e.g., `<a href="/login" data-route="login">`).
2.  The global click handler in `app.js` prevents the default link behavior.
3.  It reads the `href` attribute (`/login`) and uses `history.pushState()` to update the browser's URL bar without a page reload and add an entry to the session history.
4.  `app.js` then calls its internal `renderRoute('login')` function.
5.  `renderRoute` determines the appropriate component (`LoginPageComponent`) based on the route name.
6.  It calls `LoginPageComponent()`, which returns the login page DOM element.
7.  `renderRoute` passes this element to `ui.js`'s `renderContent` function, which updates the main content area.
8.  When the user uses browser back/forward buttons, the `popstate` event fires, triggering `handlePopstate` in `app.js`, which reads the state associated with the history entry and calls `renderRoute` accordingly.