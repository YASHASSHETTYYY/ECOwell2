# PsychCare - Digital Psychological Intervention System

This is a prototype full-stack web application for a mental wellness hub tailored to college students. It's built with Node.js, Express.js, and SQLite3.

## Features

-   **Student Intake:** Anonymous-friendly form to collect student wellness data.
-   **Duplicate Prevention:** Server-side checks to prevent duplicate submissions.
-   **Peer Support:** Randomly assign a volunteer peer support buddy.
-   **Booking System:** Simple appointment booking with on-campus counsellors.
-   **Peer Forum:** A basic, moderated forum for peer-to-peer support.
-   **Admin Dashboard:** View analytics like submission counts, PHQ-9 score distributions, and more.

## Setup Instructions

1.  **Navigate to the project directory:**
    Open your terminal and navigate to the folder where you saved these files.

    ```bash
    cd Desktop/psychcare-website
    ```

2.  **Initialize the project and install dependencies:**
    This will create a `package.json` file and install Express, SQLite3, and body-parser.

    ```bash
    npm init -y
    npm install express sqlite3 body-parser
    ```

## How to Run the Server

1.  **Start the server:**
    From the project's root directory (`psychcare-website`), run the following command:

    ```bash
    node server.js
    ```

2.  **Access the application:**
    Open your web browser and go to `http://localhost:3000`.

## Admin Access

The admin-only API endpoints are protected by a simple token. To access them, you must include a specific HTTP header in your request.

-   **Header Name:** `X-Admin-Token`
-   **Header Value:** `SECRET-ADMIN-TOKEN`

You can use browser developer tools or API clients like Postman to interact with these endpoints. The provided front-end includes a simple prompt to enter this token for accessing the admin dashboard.