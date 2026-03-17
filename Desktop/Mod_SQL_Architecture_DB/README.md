# Architecture Client Management System — MySQL Database
**Hanna Jade Watson**

## Project Overview
This project models a simple architecture client management system using a relational MySQL database. The system is designed to store client information and track meetings associated with each client.

Two primary entities were identified: **Client** and **Meeting**. Each client represents an individual working with the architecture firm, while meetings represent scheduled discussions related to projects, consultations, or planning sessions.

---

## Entity-Relationship (ER) Design

### Client Entity
The `client_details` table stores information about each client:

| Field | Type | Constraint |
|-------|------|------------|
| id | INT | Primary Key, Auto Increment |
| name | VARCHAR(150) | NOT NULL |
| email | VARCHAR(150) | UNIQUE |
| password | VARCHAR(100) | NOT NULL |

### Meeting Entity
The `meeting_details` table stores information about scheduled meetings:

| Field | Type | Constraint |
|-------|------|------------|
| meeting_id | INT | Primary Key, Auto Increment |
| topic | VARCHAR(100) | NOT NULL |
| details | TEXT | |
| number_attendees | INT | |
| meeting_date | DATE | |
| client_id | INT | Foreign Key → client_details(id) |

### Relationship Between Entities
A **one-to-many** relationship exists between clients and meetings:
- One client can have many meetings
- Each meeting is associated with exactly one client

This relationship is implemented using the `client_id` foreign key in `meeting_details`, which references the `id` field in `client_details`. This design ensures data integrity and allows meetings to be logically linked to the client they belong to.

---

## Database Queries
The SQL file includes the following operations:
- `CREATE DATABASE` and `CREATE TABLE` statements
- `DESCRIBE` to inspect table structure
- `ALTER TABLE` to add a foreign key relationship
- `INSERT INTO` to populate both tables with sample data
- `SELECT` to query all records
- `UPDATE` to modify a client record
- `DELETE` to remove a client record
- `INNER JOIN` to retrieve client names alongside their associated meeting details

### Inner Join Query
```sql
SELECT c.name AS client_name, m.topic, m.meeting_date, m.number_attendees
FROM client_details c
INNER JOIN meeting_details m
ON c.id = m.client_id;
```
This query joins the two tables to display each client's name alongside their meeting topic, date, and number of attendees.

---

## How to Run
1. Open MySQL Workbench or your preferred MySQL client
2. Open `architecture_db.sql`
3. Remove the `--` comment markers from the queries you want to execute
4. Run the queries in order from top to bottom

---

## Technologies Used
- **MySQL** — Relational database management system
- **SQL** — Structured Query Language for data definition and manipulation

---

## Notes
All credentials in this project are sample data for demonstration purposes only and do not represent real users or sensitive information.

## License
MIT License