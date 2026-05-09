# CRM System — ABB Robotics

> PHP · MySQL · HTML · CSS · JavaScript · XAMPP

A full-stack web-based Customer Relationship Management (CRM) platform built for a fictional ABB Robotics sales team. Developed as a group project for COMP1044: Database and Interfaces at the University of Nottingham Malaysia (2024).

---

## Features

- **Session-based authentication** — login/logout with role-based access control
- **Two user roles** — Admin and Sales Rep with separate permission levels
- **Customer management** — full CRUD (create, read, update, delete) with company and contact details
- **Lead tracking** — sales pipeline with statuses: New → Contacted → In Progress → Closed
- **Follow-up reminders** — date-based follow-up scheduling per lead
- **Interaction history** — log calls, emails, meetings, and other interactions per customer
- **CSV export** — Admin-only data export for customers and leads
- **Real-time profile updates** — dynamic backend handling of customer and lead records
- **Schema normalised to 3NF** — clean relational design with foreign key constraints and referential integrity
- **SQL injection prevention** — parameterised queries throughout backend logic

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP (procedural) |
| Database | MySQL |
| Frontend | HTML, CSS, JavaScript |
| Server | Apache via XAMPP |

---

## Database Schema

Four relational tables with foreign key constraints:

- `users` — stores credentials and roles (Admin / SalesRep)
- `customers` — customer records linked to the creating user via `created_by_user_id`
- `leads` — pipeline entries with follow-up dates, status tracking, and notes
- `interaction_history` — interaction log tied to customers via `customer_id` (CASCADE delete)

```
users ──< customers ──< interaction_history
users ──< leads
```

Full schema in [`COMP1044_Database.sql`](COMP1044_Database.sql)

---

## Running Locally

**Requirements:** [XAMPP](https://www.apachefriends.org/) (Apache + MySQL)

1. Clone into your XAMPP `htdocs` folder:
   ```bash
   git clone https://github.com/belalalkafoury/crm-system.git
   ```

2. Start **Apache** and **MySQL** in the XAMPP Control Panel

3. Open [phpMyAdmin](http://localhost/phpmyadmin), create a database named `crm_system`, and import `COMP1044_Database.sql`

4. Visit:
   ```
   http://localhost/crm-system/COMP1044_CRM/login.php
   ```

5. Login with demo credentials:

| Role | Username | Password |
|---|---|---|
| Admin | adminuser | admin123 |
| Sales Rep | salesrep1 | rep123 |

---

## Project Structure

```
COMP1044_CRM/
├── img/                        # Images and assets
├── db.php                      # Database configuration
├── db_connect.php              # Database connection handler
├── login.php                   # Authentication
├── logout.php                  # Session termination
├── dashboard.php               # Main dashboard
├── add_customer.php            # Add new customer
├── edit_customer.php           # Edit customer details
├── delete_customer.php         # Delete customer
├── view_customers.php          # Customer list view
├── add_lead.php                # Add new lead
├── edit_lead.php               # Edit lead details
├── delete_lead.php             # Delete lead
├── view_leads.php              # Lead pipeline view
├── add_interaction.php         # Log interaction
├── view_interactions.php       # Interaction history view
├── export_customers.php        # CSV export (Admin only)
└── export_leads.php            # CSV export (Admin only)
COMP1044_Database.sql           # Full database schema with sample data
```

---

*COMP1044: Database and Interfaces — University of Nottingham Malaysia, 2024*
