# Architecture Notes

This document describes the current implementation of RestrantAPP. It intentionally distinguishes implemented behavior from future ideas.

## 1. Application layers

The current project is a small console application rather than a strict layered architecture.

| Component | Responsibility |
|---|---|
| `Program.cs` | Displays the menu, coordinates user actions, creates objects, and calls repositories |
| `InputHelper` | Reads input and repeats prompts when parsing or validation fails |
| `ValidationHelper` | Provides reusable validation rules |
| Domain classes | Represent users, meals, and orders |
| Repository classes | Manage in-memory collections for each entity |
| `IRepositry<T>` | Defines shared CRUD-style repository operations |

## 2. User model

`CLSUsers` is an abstract base class inherited by:

- `CLSClint`
- `CLSRestrant`
- `CLSAdmin`

It contains shared fields such as user ID, name, email, password, phone, city, and location. It also defines the abstract `ShowOrder()` operation and a virtual `DisplayInfo()` method.

## 3. Repository pattern

The repository interface provides common operations such as:

- Get all records
- Find a record by ID
- Add a record
- Edit a record
- Delete a record

Concrete repositories handle clients, restaurants, admins, meals, and orders. The current implementation stores records in memory, so data does not survive an application restart.

## 4. Registration flow

```mermaid
sequenceDiagram
    actor User
    participant Program
    participant Input as InputHelper
    participant Validation as ValidationHelper
    participant Model as User model
    participant Repo as User repository

    User->>Program: Select add client
    Program->>Input: Request user details
    Input->>Validation: Validate each value
    Validation-->>Input: Valid / invalid
    Input-->>Program: Return accepted values
    Program->>Model: Construct CLSClint
    Model->>Validation: Validate property values
    Program->>Repo: Add client
    Repo-->>Program: Return operation result
    Program-->>User: Show result
```

## 5. Order creation flow

1. The program asks for an order ID and checks whether it already exists.
2. It reads the client and restaurant IDs.
3. It displays the available meals.
4. It reads the selected meal ID and quantity.
5. It calculates the total using meal price multiplied by quantity.
6. It creates an order with its initial status.

The current flow checks that the selected meal exists. It should be strengthened with checks for positive quantity and valid client/restaurant relationships.

## 6. Authentication: current behavior and gaps

The current `CLSUsers.Login(email, password)` method compares the supplied values directly with the values on the current object.

This is not a complete authentication system:
- There is no repository lookup by email as part of login.
- The console program does not expose a complete login flow.
- Passwords are stored as plain text.
- There are no password hashes, access tokens, refresh tokens, sessions, or authorization policies.

These gaps are documented so the project is not mistaken for a production-ready identity system.

## 7. Suggested evolution

A sensible future direction would be:

1. Introduce persistence behind repository abstractions.
2. Add unit tests for validation and repository behavior.
3. Implement secure password hashing and verification.
4. Add a dedicated authentication service.
5. If the project moves to ASP.NET Core Web API, add authentication middleware and role-based authorization.
6. Add access-token and refresh-token handling only when a real API authentication requirement exists.
