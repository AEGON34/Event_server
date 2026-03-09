# Event Hub Server

Backend API for managing event details with Express and MongoDB.

## Live Site
- https://event-hub-puce-iota.vercel.app/

## Functionality
- Connects to MongoDB using credentials from environment variables.
- Enables CORS and JSON request parsing.
- Provides REST endpoints for event details:
  - `GET /details` - fetch all event details.
  - `GET /details/:id` - fetch a single event detail by id.
  - `POST /details` - create a new event detail.
  - `DELETE /details/:id` - delete an event detail by id.
- Health check root route at `/`.

## Tech Stack
- Node.js, Express
- MongoDB (native driver)

## Environment Variables
- `DB_USERNAME`
- `DB_PASSWORD`
