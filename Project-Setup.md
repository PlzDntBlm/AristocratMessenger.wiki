# Project Setup

This page details how to set up and run the Aristocrat Messenger application locally.

## Prerequisites

* Node.js (Check `package.json` for engine specifics if added, otherwise >= v18 recommended)
* npm (usually comes with Node.js)
* MySQL Server (Running locally or accessible)
* Git

## Setup Steps

1.  **Clone Repository:**
    ```bash
    git clone <repository-url>
    cd aristocratmessenger
    ```

2.  **Install Dependencies:**
    ```bash
    npm install
    ```

3.  **Database Setup:**
    * Ensure your MySQL server is running.
    * Connect to MySQL and create a database for the project, e.g., `aristocrat_messenger_db`.
        ```sql
        CREATE DATABASE aristocrat_messenger_db;
        ```
    * *(Optional)* Create a dedicated MySQL user and grant privileges if desired.

4.  **Environment Variables:**
    * Create a `.env` file in the project root directory.
    * Copy the following structure into `.env` and replace the placeholder values with your actual configuration:
        ```env
        SESSION_SECRET=replace_this_with_a_very_long_random_secure_string
        DB_HOST=localhost
        DB_PORT=3306 # Or your MySQL port
        DB_USER=your_db_user # e.g., root or a dedicated user
        DB_PASSWORD=your_db_password
        DB_NAME=aristocrat_messenger_db # The database you created
        NODE_ENV=development
        ```
    * **Important:** Add `.env` to your `.gitignore` file to avoid committing secrets.

5.  **Database Migrations (Sequelize):**
    * Run the migrations to create the necessary tables (like the `Users` table) in your database:
        ```bash
        npx sequelize-cli db:migrate
        ```
    * *(Optional)* To undo the last migration: `npx sequelize-cli db:migrate:undo`
    * *(Optional)* To undo all migrations: `npx sequelize-cli db:migrate:undo:all`

6.  **Build CSS (Tailwind):**
    * Generate the `output.css` file required for styling:
        ```bash
        npm run build:css
        ```
    * During active development, you can run the watcher in a separate terminal:
        ```bash
        npm run watch:css
        ```

## Running the Application

1.  **Start the Server:**
    * For development with automatic restarts on file changes (recommended):
        ```bash
        npm run dev
        ```
    * To run directly with Node:
        ```bash
        node app.js
        ```
2.  **Access:** Open your web browser and navigate to `http://localhost:3000` (or the port configured if different).