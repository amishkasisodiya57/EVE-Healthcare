EVE Healthcare – Diagnostic Test Booking & Simulated Payments

EVE Healthcare is a full-stack web application designed to simplify diagnostic test discovery, appointment booking, and simulated payment processing.

The project is organized into two main modules:

- Frontend: React application built with Vite and Tailwind CSS.
- Backend: Node.js and Express REST API using Prisma ORM and PostgreSQL.

Features

- User registration and login with JWT authentication.
- Browse diagnostic centres and available tests.
- Book diagnostic test appointments.
- Simulated payment processing.
- Booking cancellation.
- Price snapshotting to preserve booking prices.
- Idempotent webhook processing.
- API documentation with Swagger.
- Automated backend unit and integration tests.
- Developer tools for webhook testing.

Technology Stack

Layer| Technologies
Frontend| React, Vite, Tailwind CSS
Routing| React Router v6
API Communication| Axios
Backend| Node.js, Express.js
Database| PostgreSQL
ORM| Prisma
Authentication| JWT
Validation| Zod
Logging| Pino
Containerization| Docker, Docker Compose

Project Structure

EVE-Healthcare/
├── backend/
│   ├── prisma/
│   │   ├── migrations/
│   │   ├── schema.prisma
│   │   └── seed.js
│   ├── src/
│   ├── tests/
│   ├── Dockerfile
│   └── package.json
│
├── frontend/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│
├── docker-compose.yml
└── README.md

Getting Started

Prerequisites

- Node.js
- npm
- PostgreSQL
- Git

1. Clone the Repository

git clone https://github.com/amishkasisodiya57/EVE-Healthcare.git
2. Start the Backend

cd backend
npm install

Create a ".env" file inside the backend folder:

PORT=3000
NODE_ENV=development
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/eve_healthcare?schema=public"
JWT_SECRET="replace-with-a-strong-local-secret"
JWT_EXPIRES_IN="1d"
LOG_LEVEL="info"

Configure your PostgreSQL database, then run the required Prisma migrations and seed script.

npm run seed
npm start

Backend API:

"http://localhost:3000"

Swagger documentation:

"http://localhost:3000/api-docs"

3. Start the Frontend

Open a second terminal:

cd frontend
npm install
npm run dev

Frontend application:

"http://localhost:5173"

Main API Endpoints

Method| Endpoint| Description
POST| "/auth/signup"| Register a new user
POST| "/auth/login"| Authenticate a user
GET| "/centres"| Retrieve diagnostic centres
GET| "/tests"| Retrieve available tests
POST| "/bookings"| Create a diagnostic test booking
POST| "/bookings/:id/cancel"| Cancel a booking

For the complete API documentation, refer to "backend/README.md".

Booking Status Lifecycle

Bookings support the following statuses:

- PENDING: Booking created.
- CONFIRMED: Payment successful.
- FAILED: Payment unsuccessful.
- CANCELLED: Booking cancelled.

Important Technical Concepts

- JWT Authentication: Secures protected API endpoints.
- Price Snapshotting: Stores the test price at booking time.
- Idempotent Webhooks: Helps prevent duplicate webhook processing.
- Rate Limiting: Restricts excessive requests to selected endpoints.
- Exponential Backoff: Retries certain transient database errors.
- Pagination: Supports efficient retrieval of large data lists.

Automated Testing

Run backend tests:

cd backend
npm test

The project documentation reports 52 passing unit and integration tests. Run the tests locally to verify the current result.

Future Improvements

- Integrate Redis and BullMQ for asynchronous webhook processing.
- Implement role-based access control.
- Add refresh token rotation and revocation.
- Add end-to-end testing using Playwright or Cypress.
- Improve monitoring and application performance.

Documentation

For more technical information, see:

- "backend/README.md" – Backend architecture and API documentation.
- "backend/prisma/schema.prisma" – Database schema.
- "frontend/src/" – Frontend components and application pages.

Disclaimer

EVE Healthcare is an educational software project. Payment processing is simulated and is not connected to any real payment gateway or healthcare institution.