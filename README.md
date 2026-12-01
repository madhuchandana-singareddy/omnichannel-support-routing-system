
# Omnichannel Customer Support Ticket Routing & SLA Management System
## Project Overview

The Omnichannel Customer Support Ticket Routing & SLA Management System is a Python-based application designed to manage and simulate customer support ticket assignments.

It routes tickets based on predefined intent-to-skill mapping, priority, customer language, agent skills, and agent capacity. When no eligible agent is available, tickets are maintained in an overflow queue for later processing.

The application uses SQLite for data storage and Streamlit, Pandas, and Plotly to provide dashboards for monitoring ticket routing, agent workload, overflow queues, SLA events, and performance metrics.

## Problem Statement

Customer support teams receive tickets through multiple channels such as email, chat, and phone. Manually assigning tickets can cause delays, incorrect routing, agent overload, and SLA violations.

## Proposed Solution

This project provides a structured ticket routing and monitoring system that:

- Categorizes customer support tickets by intent.
- Considers ticket priority and language.
- Matches tickets with agents based on skills.
- Checks agent workload and capacity.
- Places tickets in an overflow queue when suitable agents are unavailable.
- Tracks SLA events and ticket resolutions.
- Displays operational insights through dashboards.

## Key Features
- Customer support ticket and customer data management
- Multi-channel ticket records (Email, Chat, and Phone)
- Rule-based ticket intent and priority handling
- Agent skill and language-based matching
- Agent workload and capacity validation
- Automated ticket routing simulation
- Overflow queue management for unassigned tickets
- SLA event tracking and monitoring
- Ticket status and priority analytics
- Agent workload and performance dashboards
- Database validation and duplicate assignment checks
-
## Technology Stack

- **Programming:** Python
- **Frontend / Dashboard:** Streamlit
- **Database:** SQLite
- **Data Processing:** Pandas
- **Visualization:** Plotly
- **Version Control:** Git and GitHub

## Project Structure

## Project Structure

omnichannel-support-routing-system/
│
├── app.py
├── simulation_router.py
├── generate_tickets.py
├── generate_messages.py
├── generate_assignments.py
├── generate_sla_events.py
├── validate_database.py
├── requirements.txt
├── README.md
│
├── database/
│   ├── support_system.db
│   └── schema.sql
│
├── data/
│   ├── csv/
│   └── json/
│
├── dashboards/
│   └── routing_dashboard.py
│
├── documentation/
│
├── src/
│   ├── init_db.py
│   └── ticket_router.py
│
└── tests/

## Database

The project uses SQLite and includes structured tables for:

- Customers
- Agents
- Tickets
- Messages
- Channels
- Languages
- Skills
- Queues
- Assignment events
- SLA events
- Resolutions
- Overflow queue
- Simulation assignments

## Routing Logic

The routing simulation follows these steps:

1. Read tickets waiting for assignment.
2. Identify ticket intent and required skill.
3. Check the ticket language.
4. Find active agents with matching skills and languages.
5. Check agent workload and available capacity.
6. Assign the ticket to an eligible agent with available capacity.
7. Keep tickets in the waiting queue when no suitable agent is available.

## Sample Simulation Results

## Sample Simulation Results

The current generated dataset contains:

| Metric | Result |
|---|---:|
| Total Tickets | 5,000 |
| Total Messages | 20,000 |
| Total Agents | 100 |
| Active Simulation Assignments | 185 |
| Completed Simulation Assignments | 1 |
| Simulated Overflow Tickets | 186 |
| Waiting Overflow Tickets | 17 |

### Validation Results

- Agent capacity validation: PASS
- Duplicate simulation assignment check: PASS
- Database foreign key validation: PASS
- Database consistency validation: PASS

The simulation results are based on the generated dataset and local SQLite database. They do not represent live production activity.

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/madhu12345677/omnichannel-support-routing-system.git
```

### 2. Open the project folder

```bash
cd omnichannel-support-routing-system
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit application

```bash
python -m streamlit run app.py
```

## Validation

The project includes scripts for checking:

- Database tables and relationships
- Primary and foreign keys
- Ticket and assignment schemas
- Agent capacity
- Overflow queue
- SLA events
- Database consistency

Run the database validation script:

```bash
python validate_database.py
```

## Future Enhancements

- AI/LLM-based ticket intent classification
- Advanced priority prediction
- Real-time email, chat, and phone integrations
- Dynamic agent workload balancing
- Improved SLA breach prediction
- Agent performance analytics
- Automated ticket resolution suggestions

## Author

**Madhu Chandana Singareddy**

GitHub: https://github.com/madhu12345677