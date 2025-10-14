# Architecture

## Architecture diagram

```mermaid
graph TD
    subgraph Client
        A[Browser]
    end

    subgraph Frontend
        B[Vite + React]
    end

    subgraph Backend
        C[Python + Fast API + Uvicorn]
    end

    subgraph Database
        D[(MongoDB)]
    end

    A <--> B
    B -- fetch() / Uvicorn + Fast API (GET, PUT, DELETE) <--> C
    C -- Pydantic / PyMongo <--> D
```

---
## Frontend

### Technologies

- Node.js
- Vite
- React
- ES Modules

### Directories

- `frontend/src` - Main directory of frontend, contains launching file
  - `assets` - Pictures
  - `components` - React components
  - `styles` - Styling files
  - `__tests__` - Unit tests for the frontend

### Stage management

React components store their state locally, there is no global state management

### Testaus

Project uses Vitest along with React Testing Library for component testing
- Tests are located in their own directory `frontend/src/__tests__`
- Vitest's vi utilities are used for frontend mocking

---

## Backend

### Technologies
- Python
- FastAPI
- Uvicorn
- Pydantic

### Directories

- `backend` - Main directory, contains backend launch file
    - `app` - Contains backend logic and database handling
    - `backend_tests` - Unit tests for backend

### Component roles

- Uvicorn is the backend web server that runs Fast API and handles raw network connections
- Fast API is a framework to define routes HTTP requests to correct handlers and converts responses to JSON for Uvicorn to send HTTP response back to request maker
- Pydantic provides data validation for Fast API requests

### Tests

Backend uses pytest for unit and integration testing
- TestClient simulates HTTP requests
- MongoDB database and database operations are mocked with @patch
- Tests are separated from production code into their own directory `backend/tests`