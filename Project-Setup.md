## Project Setup

This page details how to set up and run the Aristocrat Messenger application locally.

### Prerequisites

  * Node.js (v18 or higher recommended)
  * npm (comes with Node.js)
  * MySQL Server
  * Git

### Setup Steps

1.  **Clone Repository:**

    ```bash
    git clone <repository-url>
    cd aristocrat-messenger
    ```

2.  **Install Dependencies:**

    ```bash
    npm install
    ```

3.  **Database Setup:**

      * Ensure your MySQL server is running.
      * Connect to MySQL and create a database for the project:
        ```sql
        CREATE DATABASE aristocrat_messenger_db;
        ```

4.  **Environment Variables:**

      * Create a `.env` file in the project root directory.
      * Copy the following structure into `.env` and replace the placeholder values with your actual configuration:
         ```env
        # General Application Settings
        NODE_ENV=development
        PORT=3000
        JWT_SECRET=a_very_secret_and_long_random_string_for_jwt

        # --- Development Environment (Local Machine) ---
        DB_HOST=your_local_db_host
        DB_PORT=your_local_db_port
        DB_USER=your_local_db_user
        DB_PASSWORD=your_local_db_password
        DB_NAME=aristocrat_messenger_db
        CORS_ORIGIN_DEV=http://localhost:3000

        # --- Production Environment (Hosted Server) ---
        DB_HOST_PROD=your_hosted_db_host
        DB_PORT_PROD=your_hosted_db_port
        DB_USER_PROD=your_hosted_db_user
        DB_PASSWORD_PROD=your_hosted_db_password
        DB_NAME_PROD=your_hosted_db_name
        CORS_ORIGIN_PROD=https://your_production_app_url
        SOCKET_URL_PROD=https://your_production_socket_url:port
        ```

5.  **Database Migration and Seeding:**

      * To set up a fresh database, run the following commands in order. This will clear any existing data, apply all migrations, and run the seeder to populate the database with initial users, locations, and chat rooms.
        ```bash
        npx sequelize-cli db:migrate:undo:all
        npx sequelize-cli db:migrate
        npx sequelize-cli db:seed:all
        ```

6.  **Build CSS (Tailwind):**

      * Generate the `output.css` file required for styling:
        ```bash
        npm run build:css
        ```
      * During active development, you can run the watcher in a separate terminal to automatically rebuild the CSS on changes:
        ```bash
        npm run watch:css
        ```

### Running the Application

1.  **Start the Server:**
      * For development with automatic restarts on file changes (recommended):
        ```bash
        npm run dev
        ```
      * To run directly with Node:
        ```bash
        node app.js
        ```
2.  **Access:** Open your web browser and navigate to `http://localhost:3000`.