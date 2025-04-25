# API Endpoints

This page documents the JSON API endpoints provided by the Aristocrat Messenger backend server. All endpoints are relative to the base server URL (e.g., `http://localhost:3000`).

---

## Authentication (`/auth`)

These endpoints handle user registration, login, and logout. They interact with `express-session`.

### 1. Register User

* **Method:** `POST`
* **Path:** `/auth/register`
* **Description:** Creates a new user account.
* **Authentication Required:** No
* **Request Body (JSON):**
    ```json
    {
      "username": "new_user",
      "email": "user@example.com",
      "password": "your_password"
    }
    ```
* **Success Response:**
    * **Code:** `201 Created`
    * **Body (JSON):**
        ```json
        {
          "success": true,
          "message": "User new_user registered successfully!"
        }
        ```
* **Error Responses:**
    * **Code:** `400 Bad Request` (Missing fields)
        * **Body (JSON):** `{ "success": false, "message": "Username, email, and password are required." }`
    * **Code:** `409 Conflict` (Email already exists)
        * **Body (JSON):** `{ "success": false, "message": "Email already in use." }`
    * **Code:** `500 Internal Server Error`
        * **Body (JSON):** `{ "success": false, "message": "An error occurred during registration." }`

### 2. Login User

* **Method:** `POST`
* **Path:** `/auth/login`
* **Description:** Authenticates a user and creates a session.
* **Authentication Required:** No
* **Request Body (JSON):**
    ```json
    {
      "email": "user@example.com",
      "password": "your_password"
    }
    ```
* **Success Response:**
    * **Code:** `200 OK`
    * **Body (JSON):**
        ```json
        {
          "success": true,
          "message": "Login successful for some_user!",
          "user": {
            "id": 123,
            "username": "some_user"
          }
        }
        ```
    * **Headers:** Sets the `connect.sid` session cookie.
* **Error Responses:**
    * **Code:** `400 Bad Request` (Missing fields)
        * **Body (JSON):** `{ "success": false, "message": "Email and password are required." }`
    * **Code:** `401 Unauthorized` (Invalid credentials)
        * **Body (JSON):** `{ "success": false, "message": "Invalid email or password." }`
    * **Code:** `500 Internal Server Error`
        * **Body (JSON):** `{ "success": false, "message": "An error occurred during login." }`

### 3. Logout User

* **Method:** `POST`
* **Path:** `/auth/logout`
* **Description:** Destroys the current user session.
* **Authentication Required:** No (but only effective if a session exists)
* **Request Body:** None
* **Success Response:**
    * **Code:** `200 OK`
    * **Body (JSON):**
        ```json
        {
          "success": true,
          "message": "Logout successful."
        }
        ```
    * **Headers:** Clears the `connect.sid` session cookie.
* **Error Responses:**
    * **Code:** `500 Internal Server Error` (Session destruction error)
        * **Body (JSON):** `{ "success": false, "message": "Logout failed." }`

---

## General API (`/api`)

These endpoints handle general data retrieval and actions.

### 1. Get Authentication Status

* **Method:** `GET`
* **Path:** `/api/auth/status`
* **Description:** Checks the current session status based on the session cookie sent by the browser.
* **Authentication Required:** No (Endpoint determines status based on session presence)
* **Request Body:** None
* **Success Response (Logged In):**
    * **Code:** `200 OK`
    * **Body (JSON):**
        ```json
        {
          "isLoggedIn": true,
          "user": {
            "id": 123,
            "username": "some_user"
          }
        }
        ```
* **Success Response (Logged Out):**
    * **Code:** `200 OK`
    * **Body (JSON):**
        ```json
        {
          "isLoggedIn": false
        }
        ```
* **Error Responses:** None expected for this endpoint under normal operation.

---

*(Note: More endpoints will be added here as features like messages, map data, etc., are implemented).*