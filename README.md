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

## Demo

Main Menu:

<img width="472" height="199" alt="Screenshot 2026-12-24 at 06 51 40" src="https://github.com/user-attachments/assets/7e84186b-071b-4518-9ca7-ab3f64d94450" />
  
   
Ticket Buying Experience (Code Data Handling):

<img width="470" height="464" alt="Screenshot 2026-12-24 at 06 52 49" src="https://github.com/user-attachments/assets/e1932d71-6014-47b8-9827-9f7d89646e90" />

<img width="472" height="314" alt="Screenshot 2026-12-24 at 06 53 57" src="https://github.com/user-attachments/assets/9d52be01-05a7-4db5-9b53-05678274869a" />
  
  
Admin Access (Data Changing & private access ability with Password Security):

<img width="478" height="235" alt="Screenshot 2026-12-24 at 06 56 37" src="https://github.com/user-attachments/assets/1ec9b6c0-cc9c-4794-819d-492bbc440981" />
  
  
Automated Receipt Generation (Save to source file & generate txt file):

<img width="181" height="116" alt="Screenshot 2026-12-24 at 06 54 16" src="https://github.com/user-attachments/assets/4dccc771-f3ca-483f-8016-4e3fbbd9ba4b" />

<img width="608" height="207" alt="Screenshot 2026-12-24 at 06 57 26" src="https://github.com/user-attachments/assets/ccdb1c50-7aab-4d73-bf9a-174fa4e5fdff" />
  
  
  
## Tech Stack
- **Language:** Python
- **Concepts:** Object-Oriented Programming, Modular CLI Architecture, File Persistence, Reporting Logic
