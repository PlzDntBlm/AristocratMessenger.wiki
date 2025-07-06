This page documents the JSON API endpoints provided by the Aristocrat Messenger backend server. All endpoints are relative to the base server URL (e.g., `http://localhost:3000`).

## Authentication

Authentication is handled via JSON Web Tokens (JWT). A successful login provides a token that must be sent with subsequent authenticated requests in the `Authorization` header as a `Bearer` token.

-----

## Auth Endpoints (`/auth`)

These endpoints handle user registration and login.

### 1\. Register User

  * **Method:** `POST`
  * **Path:** `/auth/register`
  * **Description:** Creates a new user account, their initial location, and a chat room for that location in a single transaction.
  * **Authentication Required:** No
  * **Request Body (JSON):**
    ```json
    {
      "username": "new_user",
      "email": "user@example.com",
      "password": "your_password",
      "locationName": "Castle Black",
      "x": 50,
      "y": 50
    }
    ```
  * **Success Response:**
      * **Code:** `201 Created`
      * **Body (JSON):**
        ```json
        {
          "success": true,
          "message": "Lord new_user has established their seat at Castle Black! You may now log in."
        }
        ```
  * **Error Responses:**
      * **Code:** `400 Bad Request` (Missing fields)
      * **Code:** `409 Conflict` (Email, location name, or coordinates are already in use or too close to another location)

### 2\. Login User

  * **Method:** `POST`
  * **Path:** `/auth/login`
  * **Description:** Authenticates a user and returns a JWT and the user's profile.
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
          "token": "a.very.long.jwt.string",
          "user": {
            "id": 123,
            "username": "some_user",
            "email": "user@example.com",
            "createdAt": "2025-07-07T10:00:00.000Z",
            "location": {
              "name": "Castle Black",
              "x": 50,
              "y": 50,
              "type": "settlement",
              "description": "The home of some_user."
            },
            "isAdmin": false,
            "profilePictureUrl": "/uploads/some-uuid.jpg"
          }
        }
        ```
  * **Error Responses:**
      * **Code:** `400 Bad Request` (Missing fields)
      * **Code:** `401 Unauthorized` (Invalid credentials)

### 3\. Logout User

  * **Method:** `POST`
  * **Path:** `/auth/logout`
  * **Description:** This is a placeholder endpoint. Logout is handled client-side by deleting the JWT.
  * **Authentication Required:** No
  * **Success Response:**
      * **Code:** `200 OK`
      * **Body (JSON):** `{ "success": true, "message": "Logout successful." }`

-----

## General API Endpoints (`/api`)

These endpoints handle data for authenticated users.

### User Endpoints

#### 1\. Get Current User's Profile

  * **Method:** `GET`
  * **Path:** `/api/users/me`
  * **Description:** Fetches the full profile for the currently authenticated user.
  * **Authentication Required:** Yes
  * **Success Response:**
      * **Code:** `200 OK`
      * **Body (JSON):** `{ "success": true, "user": { ... } }` (User object is the same format as the login response)

#### 2\. Get All Users (for Contacts)

  * **Method:** `GET`
  * **Path:** `/api/users`
  * **Description:** Fetches a list of all users, excluding the current user. Used for populating contact lists.
  * **Authentication Required:** Yes
  * **Success Response:**
      * **Code:** `200 OK`
      * **Body (JSON):** `{ "success": true, "data": [{ "id": 1, "username": "some_user" }, ...] }`

#### 3\. Update User Profile

  * **Method:** `PUT`
  * **Path:** `/api/users/profile`
  * **Description:** Allows a user to update their own username and email.
  * **Authentication Required:** Yes
  * **Request Body (JSON):** `{ "username": "new_name", "email": "new@email.com" }`
  * **Success Response:**
      * **Code:** `200 OK`
      * **Body (JSON):** `{ "success": true, "message": "Profile updated successfully!", "user": { ... } }`

#### 4\. Update Profile Picture

  * **Method:** `PUT`
  * **Path:** `/api/users/profile/picture`
  * **Description:** Allows a user to upload or update their profile picture.
  * **Authentication Required:** Yes
  * **Request Body:** `multipart/form-data` with a single file field named `profilePicture`.
  * **Success Response:**
      * **Code:** `200 OK`
      * **Body (JSON):** `{ "success": true, "message": "Profile picture updated successfully!", "filePath": "/uploads/new-uuid.jpg" }`

#### 5\. Delete User Account (Soft Delete)

  * **Method:** `DELETE`
  * **Path:** `/api/users/profile`
  * **Description:** Allows a user to soft-delete their own account.
  * **Authentication Required:** Yes
  * **Success Response:**
      * **Code:** `200 OK`
      * **Body (JSON):** `{ "success": true, "message": "Your account has been successfully deleted." }`

### Message Endpoints

#### 1\. Send Message

  * **Method:** `POST`
  * **Path:** `/api/messages`
  * **Description:** Sends a new private message (letter) to another user.
  * **Authentication Required:** Yes
  * **Request Body (JSON):** `{ "recipientId": 2, "subject": "Greetings", "body": "Your grace..." }`
  * **Success Response:**
      * **Code:** `201 Created`
      * **Body (JSON):** `{ "success": true, "message": "Message sent successfully!", "data": { ... } }`

#### 2\. Get Inbox/Outbox

  * **Method:** `GET`
  * **Path:** `/api/messages/inbox` or `/api/messages/outbox`
  * **Description:** Fetches all messages received or sent by the user.
  * **Authentication Required:** Yes
  * **Success Response:**
      * **Code:** `200 OK`
      * **Body (JSON):** `{ "success": true, "data": [{ ... }] }`

### Location Endpoints

#### 1\. Get All Locations

  * **Method:** `GET`
  * **Path:** `/api/locations`
  * **Description:** Fetches all locations for map display. Publicly accessible.
  * **Authentication Required:** No
  * **Success Response:**
      * **Code:** `200 OK`
      * **Body (JSON):** `{ "success": true, "data": [{ ... }] }`

-----

## Chat API Endpoints (`/api/chat`)

### 1\. Get All Chat Rooms

  * **Method:** `GET`
  * **Path:** `/api/chat/rooms`
  * **Description:** Fetches a list of all available chat rooms.
  * **Authentication Required:** Yes
  * **Success Response:**
      * **Code:** `200 OK`
      * **Body (JSON):** `{ "success": true, "data": [{ "id": 1, "name": "The Great Hall", ... }] }`

### 2\. Get Room Details

  * **Method:** `GET`
  * **Path:** `/api/chat/rooms/:roomId`
  * **Description:** Fetches details for a single chat room.
  * **Authentication Required:** Yes
  * **Success Response:**
      * **Code:** `200 OK`
      * **Body (JSON):** `{ "success": true, "data": { ... } }`

### 3\. Get Room Messages

  * **Method:** `GET`
  * **Path:** `/api/chat/rooms/:roomId/messages`
  * **Description:** Fetches the message history for a specific chat room.
  * **Authentication Required:** Yes
  * **Success Response:**
      * **Code:** `200 OK`
      * **Body (JSON):** `{ "success": true, "data": [{ ... }] }`

-----

## Admin API Endpoints (`/api/admin`)

All admin routes require an authenticated user with the `isAdmin` flag set to `true`.

### 1\. Get All Users

  * **Method:** `GET`
  * **Path:** `/api/admin/users`
  * **Description:** Fetches a complete list of all users in the system.
  * **Authentication Required:** Yes (Admin)
  * **Success Response:**
      * **Code:** `200 OK`
      * **Body (JSON):** `{ "success": true, "data": [{ ... }] }`

### 2\. Update User Role

  * **Method:** `PUT`
  * **Path:** `/api/admin/users/:id/role`
  * **Description:** Toggles the `isAdmin` status for a specific user.
  * **Authentication Required:** Yes (Admin)
  * **Request Body (JSON):** `{ "isAdmin": true }`
  * **Success Response:**
      * **Code:** `200 OK`
      * **Body (JSON):** `{ "success": true, "message": "User role updated successfully." }`

### 3\. Delete User (Hard Delete)

  * **Method:** `DELETE`
  * **Path:** `/api/admin/users/:id`
  * **Description:** Permanently deletes a user from the database.
  * **Authentication Required:** Yes (Admin)
  * **Success Response:**
      * **Code:** `200 OK`
      * **Body (JSON):** `{ "success": true, "message": "User 'some_user' has been deleted successfully." }`