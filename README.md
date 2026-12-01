# Teamable-Application-DevOps-Project

Teamable is a full-stack profile management application built as an evolution of the project from the IT Beginners course by TechWorld with Nana. The project combines a Vue.js interface with a Node.js and MongoDB backend, and demonstrates DevOps practices with Docker and GitHub Actions.

> **Project status:** This project is under development. The current features are usable, but new features, improvements, and integrations will be added over time.

## Project progress

### Completed

- Vue.js interface for viewing and editing a user profile
- Node.js and Express REST API for profile operations
- MongoDB persistence for name, email, and interests
- Email and empty-payload validation
- Dockerfile for building the application and frontend
- Docker Compose setup for the application and MongoDB
- Automated tests with Jest and Supertest
- GitHub Actions and GitHub Container Registry integration

### Planned

- Add authentication and role-based access
- Support management of multiple employee profiles
- Improve the responsive interface and accessibility
- Add stronger API validation and error handling
- Expand automated test coverage
- Improve deployment and environment configuration
- Add monitoring and logging

The features planned for development may change during the planning process. 

## Technologies

- HTML and CSS
- JavaScript
- Vue.js
- Node.js
- Express
- MongoDB
- Docker and Docker Compose
- Jest and Supertest
- Git and GitHub Actions
- GitHub Container Registry (GHCR)

## Prerequisites

- Node.js and npm
- Docker and Docker Compose, or a local MongoDB instance

## Run with Docker Compose

The quickest way to run the complete application is Docker Compose:

```bash
docker compose up --build
```

Open [http://localhost:3000](http://localhost:3000) in your browser. MongoDB will be available on port `27017`.

Stop the containers with:

```bash
docker compose down
```

To remove the persisted MongoDB data as well:

```bash
docker compose down -v
```

## Run locally

1. Create a MongoDB database named `company_db`.
2. Create an `employees` collection in that database.
3. Install the dependencies:

```bash
npm install
```

4. Build the Vue.js frontend:

```bash
npm run build
```

5. Start the application in development mode:

```bash
DEV=true npm start
```

On Windows PowerShell, set the environment variable before starting the server:

```powershell
$env:DEV = "true"
npm start
```

The application runs on `http://localhost:3000` by default.

To use a local MongoDB address or another port, use:

```powershell
$env:DEV = "true"
$env:DB_ADDRESS = "127.0.0.1:27017"
$env:PORT = "3000"
npm start
```

## Development commands

Run the Vue.js development server:

```bash
npm run serve
```

Build the production frontend:

```bash
npm run build
```

Run the tests:

```bash
npm test
```

Update dependencies:

```bash
npm update
```
