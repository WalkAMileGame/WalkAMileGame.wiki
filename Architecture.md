# Architecture

## Architecture diagram

```mermaid
  graph TD
      subgraph Client
          A[Browser]
      end

      subgraph Frontend
          B[Vite + React]
          R[React Router]
          C[AuthContext Provider]

          B --> R
          B --> C
      end

      subgraph Backend
          D[FastAPI + Uvicorn]
      end

      subgraph Database
          E[(MongoDB)]
      end

      A <--> B
      B -- "fetch()<br/>(GET, POST, PUT, DELETE)" --> D
      D -- "Pydantic / PyMongo" --> E
```

### Authorization/Authentication
```mermaid
graph TD
    subgraph Client ["Client (Browser)"]
        A[localStorage<br/>JWT Token Storage]
    end

    subgraph Frontend ["Frontend (React SPA)"]
        B1[AuthContext Provider<br/>- Token State Management<br/>- login/logout methods<br/>- Session Restoration]
        B[UI Components<br/>Pages, Forms, etc.]
        B1 -.wraps.-> B
    end

    subgraph Backend
        C[API Server<br/>FastAPI + Uvicorn]
        E[security.py<br/>- create_access_token JWT<br/>- verify_password bcrypt<br/>- get_password_hash bcrypt<br/>-
get_current_active_user]
        F[OAuth2PasswordBearer<br/>Token Extraction]
        G[Protected Routes<br/>/users/me]
        H[Other Routes<br/>/rooms/*, /boards/*, etc.]
    end

    subgraph MongoDB
        U[(Users Collection)]
        O[(Other Collections<br/>Points, Boards, Rooms, Instructions)]
    end

    A <-.-> B1
    B1 -->|POST /login<br/>email + password| C
    C --> E
    E -->|Query/Authenticate| U
    E -->|JWT Access Token| B1
    B1 -->|GET /users/me<br/>Authorization: Bearer token| F
    F -->|Extract & Validate| E
    E -->|Authorized User| G
    G -->|User Data| B1
    B -->|Other Requests| H
    H -->|Game Data| O
```

---
## Frontend

### Technologies

- React
- Vite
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