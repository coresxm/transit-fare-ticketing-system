# Transit Fare & Fleet Ticketing System (Python)

A modular command-line ticketing application supporting role-based customer and administrator workflows, persistent CSV storage, and automated sales reporting.

> **Note:** Source code and supplied data files are kept private because this project was developed as assessed university coursework. Happy to walk through the design and implementation details during an interview.

## Key Features
- Role-based CLI menus separating customer booking flows from admin controls
- Persistent transaction and fleet record handling via CSV storage
- Input validation and structured error handling across user flows
- Automated revenue and sales summary reporting

## Architecture
```mermaid
flowchart TD
    A["CLI Entry Point"] --> B{"Role Menu"}
    B -->|Customer| C["Booking & Fare Logic"]
    B -->|Admin| D["Fleet & Route Controls"]
    B -->|Admin| E["Sales Summary Reporting"]
    C --> F["CSV Persistence Layer"]
    D --> F
    F --> E
```

## Design Trade-offs
- **Layered modules vs. single script:** Splitting menu prompts, fare calculation, and CSV read/write helpers keeps validation and reporting logic isolated from file parsing, making future changes easier to maintain without breaking customer flows.
- **CSV persistence:** Lightweight and human-readable for a small CLI tool, avoiding database setup while still demonstrating structured read/write persistence.

## Tech Stack
- **Language:** Python
- **Concepts:** Object-Oriented Programming, Modular CLI Architecture, File Persistence, Reporting Logic
