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
          PR[ProtectedRoute Component<br/>- Role-based UI Guard<br/>- Checks allowedRoles<br/>- Client-side only]
          B[UI Components<br/>Pages, Forms, etc.]
          B1 -.wraps.-> B
          PR -.guards.-> B
      end

      subgraph Backend ["Backend (FastAPI + Uvicorn)"]
          API[API Server<br/>Route Handling]

          OAuth[OAuth2PasswordBearer<br/>Extract JWT from<br/>Authorization header]

          SEC[security.py<br/>- get_current_active_user<br/>- verify_password bcrypt<br/>- create_access_token JWT]

          G[Protected Route<br/>/users/me<br/>Returns validated user]
          H[Unprotected Routes<br/>/rooms/*, /boards/*<br/>/load_users, /accept_user<br/>NO JWT required]

          LOGIN[Login Route<br/>/login<br/>Authenticates existing users]
      end

      subgraph MongoDB
          U[(Users Collection)]
          O[(Other Collections<br/>Rooms, Boards, etc.)]
      end

      A <-.stores/retrieves.-> B1

      %% Login Flow
      B1 -->|1. POST /login<br/>email + password| API
      API -->|2. Route to /login| LOGIN
      LOGIN -->|3. Find existing user<br/>by email| U
      U -->|4. User document<br/>with hashed password| LOGIN
      LOGIN -->|5. verify_password| SEC
      SEC -->|6. Password valid| LOGIN
      LOGIN -->|7. create_access_token| SEC
      SEC -->|8. JWT token| LOGIN
      LOGIN -->|9. Return token + user| API
      API -->|10. Response<br/>access_token + user| B1

      %% Protected Route Flow
      B1 -->|11. GET /users/me<br/>Authorization: Bearer token| API
      API -->|12. Route to /users/me| OAuth
      OAuth -->|13. Extract token| SEC
      SEC -->|14. Query user by email| U
      U -->|15. User document| SEC
      SEC -->|16. Validated user| G
      G -->|17. User data| API
      API -->|18. Response<br/>user only| B1

      %% Unprotected Routes Flow
      B -->|fetch without JWT<br/>rooms, boards, energy| API
      API -->|Route request| H
      H <-->|CRUD operations| O
      H -->|Return data| API
      API -->|Response<br/>game data, boards, rooms| B

      style PR fill:#4169e1,stroke:#333,stroke-width:2px,color:#fff
      style B1 fill:#9370db,stroke:#333,stroke-width:2px,color:#fff
      style G fill:#dc143c,stroke:#333,stroke-width:2px,color:#fff
      style H fill:#2e8b57,stroke:#333,stroke-width:2px,color:#fff
      style SEC fill:#ff8c00,stroke:#333,stroke-width:3px,color:#fff
      style OAuth fill:#ff6347,stroke:#333,stroke-width:2px,color:#fff
      style LOGIN fill:#8b008b,stroke:#333,stroke-width:2px,color:#fff
```

After login (steps 1-10 in chart) a JWT token is saved into the localStorage. On app load/refresh localStorage is checked for a token and if found, it is validated with steps 11-18 in chart for session restoration.

Frontend Components:

  - 🔵 Royal Blue (#4169e1) - ProtectedRoute Component (client-side UI guard that checks roles)
  - 🟣 Medium Purple (#9370db) - AuthContext Provider (manages auth state and tokens)

  Backend Routes:

  - 🟣 Dark Magenta (#8b008b) - Login Route /login (authenticates users, creates JWT tokens)
  - 🔴 Crimson (#dc143c) - Protected Route /users/me (requires JWT validation)
  - 🟢 Sea Green (#2e8b57) - Unprotected Routes (no authentication required)

  Backend Auth Components:

  - 🟠 Dark Orange (#ff8c00) - security.py (the auth brain - password verification, JWT operations)
  - 🔴 Tomato (#ff6347) - OAuth2PasswordBearer (extracts JWT from Authorization header)


  Color Logic:
  - Purple shades = State/context management (frontend auth provider, login route)
  - Red shades = Token-based protection (protected routes, OAuth token extractor)
  - Orange = Core security functions
  - Blue = Client-side routing guard
  - Green = No authentication needed


---
## Frontend

### Technologies

- Core: React 19, Vite 7, ES Modules
- Routing: React Router DOM 7
- Testing: Vitest, jsdom, React Testing Library
- Code Quality: ESLint
- Dev Tools: Vite plugin for React with Fast Refresh



### Directories

- `frontend/src` - Main source directory, contains application entry point and configuration
  - `assets` - Image assets
  - `components` - Page-level React components
    - `ui` - Smaller reusable React components
  - `context` - React Context providers for authentication
  - `styles` - Styling files
    - `icons` - Icons used in the user interface
  - `__tests__` - Unit tests for components

### State management

Global state managed with React Context API (AuthContext)
  - Global state stored:
    - user - Current user info (email, role)
    - token - JWT authentication token
    - loading - Loading state during session restore
    - error - Error messages

  - AuthContext also provides:
    - authFetch() - Wrapper for API calls that automatically handles authentication headers and token refresh
    - Session persistence via localStorage


Local components use React useState for:
  - Form inputs
  - UI toggles
  - Component-specific data

### Page navigation

```mermaid
  graph LR
      %% Public Pages
      Home["Home"]
      About["About Us"]
      Login["Login"]
      Lobby["Lobby"]
      Spectate["Spectate Game"]
      Game["Game"]
      Comparison["Game Comparison"]

      %% Protected Pages
      Dashboard["Dashboard"]
      HostGame["Host Game"]
      EditUsers["User Management"]
      Circumstances["Edit Circumstances"]
      GameBoard["Gameboard Editor"]
      SelectCircumstances["Select Circumstances"]
      GamemasterDashboard["Gamemaster Dashboard"]

      %% Navigation from Home
      Home -->|"About Us"| About
      Home -->|"Login"| Login
      Home -->|"Join Game (not started)"| Lobby
      Home -->|"Join Game (started)"| Spectate

      %% About page
      About -->|"Home"| Home

      %% Login Flow
      Login -->|"Success (Admin/Gamemaster)"| Dashboard

      %% Dashboard
      Dashboard -->|"Host Game"| HostGame
      Dashboard -->|"Users (Admin)"| EditUsers
      Dashboard -->|"Circumstances"| Circumstances
      Dashboard -->|"Gameboards"| GameBoard

      %% Host Game Flow
      HostGame -->|"Create Room"| Lobby
      HostGame -->|"Back"| Dashboard

      %% GameBoard Flow
      GameBoard -->|"Circumstances"| SelectCircumstances
      SelectCircumstances -->|"Save"| GameBoard
      SelectCircumstances -->|"Cancel"| GameBoard

      %% Lobby Flow
      Lobby -->|"Game Started"| Game
      Lobby -->|"Begin Game (Admin/Gamemaster)"| GamemasterDashboard

      %% Spectator Flow
      Spectate -->|"Game Not Started"| Lobby
      Spectate -->|"Home"| Home
      Spectate -->|"Watch Team"| Game
      Spectate -->|"Game Ended - Compare"| Comparison

      %% Game Flow
      Game -->|"Compare"| Comparison
      Game -->|"Back to Dashboard (Gamemaster)"| GamemasterDashboard

      %% Gamemaster Dashboard Flow
      GamemasterDashboard -->|"Compare"| Comparison
      GamemasterDashboard -->|"Spectate Team"| Game

      style Home fill:#4CAF50,stroke:#2E7D32,stroke-width:2px,color:#000
      style Login fill:#FFA726,stroke:#E65100,stroke-width:2px,color:#000
      style Dashboard fill:#E91E63,stroke:#880E4F,stroke-width:2px,color:#fff
      style EditUsers fill:#D32F2F,stroke:#B71C1C,stroke-width:2px,color:#fff
      style GameBoard fill:#E91E63,stroke:#880E4F,stroke-width:2px,color:#fff
      style HostGame fill:#E91E63,stroke:#880E4F,stroke-width:2px,color:#fff
      style Circumstances fill:#E91E63,stroke:#880E4F,stroke-width:2px,color:#fff
      style SelectCircumstances fill:#E91E63,stroke:#880E4F,stroke-width:2px,color:#fff
      style GamemasterDashboard fill:#E91E63,stroke:#880E4F,stroke-width:2px,color:#fff
      style Game fill:#2196F3,stroke:#0D47A1,stroke-width:2px,color:#fff
      style Lobby fill:#2196F3,stroke:#0D47A1,stroke-width:2px,color:#fff
      style Spectate fill:#2196F3,stroke:#0D47A1,stroke-width:2px,color:#fff
      style Comparison fill:#2196F3,stroke:#0D47A1,stroke-width:2px,color:#fff
      style About fill:#9E9E9E,stroke:#424242,stroke-width:2px,color:#000
```
Color explanation:
- Green (Home): Public entry point/homepage
- Orange (Login): Authentication page
- Pink (Dashboard, Host Game, Gameboard Editor, Edit Circumstances, Select Circumstances, Gamemaster Dashboard): Admin/Gamemaster protected pages
- Red (User Management): Admin-only page
- Blue (Lobby, Spectate Game, Game, Game Comparison): Public game pages
- Grey (About Us): Informational page

**Note:** All pages (except active game pages) include a global navigation header with:
- Home link - Returns to the home page
- Dashboard link - Returns to the dashboard (visible as user email when logged in)
- Logout button - Logs out and returns to home


### Testing

Testing framework & tools:
- Vitest - Test runner and framework
- React Testing Library - Component rendering and queries (render, screen, waitFor)
- @testing-library/user-event - Simulating user interactions (clicks, typing)
- @testing-library/jest-dom - Custom DOM matchers for assertions
- jsdom - Browser environment simulation
- vi (Vitest) - Mocking utilities

Test location and structure:
- Tests are located in their own directory `frontend/src/__tests__`
- Test files use .test.jsx naming convention

---

## Backend

### Technologies
- Python
- Uvicorn: The ASGI web server that runs FastAPI and handles HTTP requests
- FastAPI: A web framework that routes HTTP requests to handlers, validates request data using Pydantic, and automatically serializes responses to JSON
- Pydantic: Defines data models that provide automatic validation and parsing of request data, and serialization of
  responses for FastAPI
- bcrypt: Provides password hashing for secure credential storage
- python-jose: Handles JWT (JSON Web Token) token generation and verification for session management
- MongoDB: Database, provides persistent storage
- APScheduler: Handles scheduled background tasks (database cleanup every 2 hours)
- Playwright: end to end testing

### Directories

- `backend` - Main directory, contains backend launch file
    - `app` - Contains backend logic and database handling
    - `backend_tests` - Unit tests for backend
    - `e2e_tests` - contains end-to-end tests
    - `manual_tests` - contains manual verification scripts (for scheduler and database clean up) using real database data



### Stored data

- Room and team data embedded into it including team's current energy are stored in the database for persistence during the sessions
- Board configuration templates are saved into the database for long term persistence
- User authentication data is stored in the database for long term persistence

### Tests

Testing framework and tools:
- Pytest for unit and integration testing
- Playwright for end-to-end testing
- TestClient (from FastAPI) simulates HTTP requests without running a real server

Mocking strategy for unit tests:
- MongoDB database mocked using unittest.mock (MagicMock and @patch)
- Global mocking for database connections at test session start
- Per-test mocking for specific database operations with @patch
- Authentication bypassed via dependency overrides for protected endpoints

End-to-End and integration testing:
- Pytest with Playwright for browser automation
- Uses real backend and frontend servers
- Tests full stack integration

Manual testing:
- Manually run scripts for database cleanup verification with real database
- See [Scheduler and DB Cleanup testing](https://github.com/WalkAMileGame/WalkAMileGame/wiki/Scheduler-and-DB-Cleanup-Testing) for detailed testing guide

Test Organization:
- Unit tests in `backend_tests/` with mocked dependencies
- End-to-end tests in `e2e_tests/` with real servers
- Manual tests in `manual_tests/` for cleanup verification with real database