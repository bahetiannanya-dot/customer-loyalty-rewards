# ARCHITECTURE.md

## Stack
Frontend: HTML, CSS, JavaScript. Backend: FastAPI. Database: SQLite. Password hashing: PBKDF2. Box code generation: Python secrets. Code storage: SHA-256 hash. Tests: pytest.

## Diagram
```mermaid
flowchart TD
 C[Customer browser] --> API[FastAPI application]
 O[Factory owner browser] --> API
 API --> AUTH[Customer / owner authentication]
 API --> CODE[Unique box code validation]
 API --> PTS[Points and reward processing]
 AUTH --> DB[(SQLite database)]
 CODE --> DB
 PTS --> DB
 DB --> REPORT[Owner monitoring dashboard]
 REPORT --> O
```

## Code claim flow
1. Owner creates a product and sets points.
2. Owner generates unique random box codes.
3. Raw codes are displayed once for printing; only their hashes are saved.
4. Customer enters a code after login.
5. Server hashes the code and checks it exists and is unused.
6. Server marks it claimed and adds product points.
7. Repeated use is rejected.

## Redemption
Server checks the current balance, deducts the reward cost, and records a transaction. Insufficient balance is rejected.
