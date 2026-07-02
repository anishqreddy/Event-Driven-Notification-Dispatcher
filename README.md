This project implements a lightweight asynchronous notification system using **Node.js**, **Express.js**, and **SQLite**.

The application exposes an API endpoint that accepts business events. When an event is received, the application:

- Validates the request
- Stores the event in the SQLite `events` table
- Creates a notification record in the `notifications` table with status `pending`
- Pushes the notification into an in-memory queue
- Immediately returns a **202 Accepted** response
- Processes the notification asynchronously in the background
- Updates the notification status to `completed` or `failed`

# Tech Used
  Node.js
- Express.js
- SQLite
- sqlite3
- Native JavaScript In-Memory Queue
- Nodemon
# Install the required packages
- bash:
- npm install
A SQLite database file named **notifications.db** is automatically created.
- The SQL script in **schema.sql** creates the required tables if they do not already exist.
- The database is initialized automatically by `database.js`.
# Running the application
- npm run dev
- It run on http://localhost:3000
POST /api/v1/events
- Accepts a business event and queues a notification for asynchronous processing.

# How the Asynchronous Queue Works

1. The client sends a POST request to `/api/v1/events`.
2. The request is validated.
3. The event is stored in the `events` table.
4. A notification record is created in the `notifications` table with status **pending**.
5. The notification task is pushed into an in-memory queue.
6. The API immediately returns **202 Accepted** without waiting for processing.
7. A background worker continuously checks the queue.
8. The worker waits for a random delay between **500 ms and 1000 ms**.
9. Notification sending is simulated with a **10% failure rate**.
10. The notification status is updated to either:
    - `completed`
    - `failed`
11. If processing fails, the `retry_count` is incremented.

# Sample Request Body

```json
{
  "event_type": "placed",
  "recipient": "mark@yahoo.com",
  "data": {
    "order_id": 108
  }
}





