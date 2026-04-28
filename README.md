# Lab 3: Express.js Server Mastery

This project is a complete Event Management Server built with Express.js, following the MVC (Model-View-Controller) architecture.

## Features
- ✅ RESTful API for Event Management (CRUD operations)
- ✅ MVC Code Structure
- ✅ Custom Middleware (Logging, Validation, Performance Timing)
- ✅ Error Handling
- ✅ Standardized API Responses

## Prerequisites
- Node.js (v18+)
- npm

## Installation
```bash
npm install
```

## Running the Server
To start the server:
```bash
npm start
```

For development mode (with auto-reload):
```bash
npm run dev
```

The server will be running at `http://localhost:3000`.

## API Endpoints
- `GET /` - API Information
- `GET /api/events` - List all events
- `GET /api/events/:id` - Get single event by ID
- `POST /api/events` - Create a new event
- `PUT /api/events/:id` - Update an event
- `DELETE /api/events/:id` - Delete an event
- `GET /health` - Health check

## Running Tests
To run the automated API tests, make sure the server is running in another terminal, then run:
```bash
node test-api.js
```

## Folder Structure
```
lab-3/
├── src/
│   ├── controllers/    # Business logic
│   ├── models/         # Data operations
│   ├── routes/          # Route definitions
│   ├── utils/          # Helper functions
│   └── middleware.js   # Custom middlewares
├── server.js           # Main application entry
├── test-api.js         # API tests
└── package.json        # Dependencies and scripts
```

## Author
[Your Name]
