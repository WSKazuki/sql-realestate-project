# Real Estate Database Project (MySQL)

This project is a **real estate management database** developed in **MySQL** for the *Base di Dati* university course.  
It includes the database schema, sample data, example queries, and documentation.

## Repository Contents
- RealEstate.sql → SQL script that creates the database, tables, views, procedures, and inserts sample data.
- Agenti.txt → Sample data file for real estate agents.
- Utenti.txt → Sample data file for users/clients.
- relazione.pdf → Project report with design, ER diagram, and explanations.
  
## Database Structure
The schema models a **real estate system** with the following entities:

- **Utente** → users/clients (ID, name, email, phone)  
- **Proprieta** → properties (address, price, type, owner, size, rooms)  
- **Agenti** → real estate agents (contact details)  
- **Pagamenti** → payments (amount, method, status)  
- **Transazione** → transactions (links users, agents, payments)  
- **Recensioni** → property reviews from users  
- **Appuntamenti** → appointments between clients and agents  
- **Preferiti** → user favorites  
- **Aspetti** → property characteristics (pool, garden, garage, etc.)  
- **Agenzia** → agencies that employ agents  

The project also includes **views, queries, procedures, and functions**.

---

## How to Run
1. Open MySQL Workbench (or another MySQL client).
2. Run the SQL script:
   ```sql
   SOURCE RealEstate.sql;
