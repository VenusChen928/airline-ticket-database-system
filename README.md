# Air Ticket Reservation System

A Flask and MySQL database project for an airline ticket reservation platform. The
system supports public flight search, customer ticket purchases, booking-agent sales,
and airline-staff operations such as flight management, permission control, and sales
analytics.

This repository contains the full web application, database schema, seed data, and the
original project report:

- `new_app.py` - Flask backend, routes, session handling, permission checks, SQL logic.
- `TestData.sql` - MySQL schema, constraints, and sample records.
- `templates/` - Jinja2 HTML templates for public, customer, agent, and staff pages.
- `yw6945_yc7009_db_proj_report.pdf` - project report describing SQL queries and UI pages.

## Authors

- Yueyao Chen (`yc7009@nyu.edu`)
- Yufei Wu (`yw6945@nyu.edu`)

## Tech Stack

- Python 3.10
- Flask
- MySQL
- `mysql-connector-python`
- Jinja2 templates
- HTML forms and server-rendered pages

## Core Features

### Public Users

- Search flights by airport code, city, or supported city alias.
- Check flight status by airline name and flight number.
- Register as a customer, booking agent, or airline staff member.
- Log in through role-specific authentication.

### Customers

- Search available flights and purchase tickets.
- Re-enter account password before final purchase confirmation.
- Prevent duplicate purchases for the same flight.
- View purchased flights with filters for date range, source, destination, and flight time.
- Track total spending and monthly spending over a selected time window.

### Booking Agents

- Purchase tickets on behalf of customers.
- Re-enter agent password before final purchase confirmation.
- Sell only for airlines the agent is authorized to work with.
- View flights sold by the current agent.
- Review commission totals, average commission per ticket, and ticket counts.
- View top customers by ticket count and commission generated.

### Airline Staff

- View flights operated by the staff member's airline.
- View customers booked on a selected flight.
- Create new flights.
- Add airplanes and airports.
- Add booking agents to an airline.
- Grant `Admin` or `Operator` permissions to staff in the same airline.
- Update flight status with operator permission.
- View frequent customers, monthly sales reports, delay vs. on-time statistics, top
  destinations, and top booking agents.

## Database Overview

The MySQL schema models airlines, airports, flights, users, tickets, purchases, and
role-based staff permissions.

Main tables:

- `airline` - airline names.
- `airline_staff` - staff accounts and airline affiliation.
- `airplane` - airplanes identified by airline and airplane ID.
- `airport` - airport code/name and city.
- `city_airport_map` - city aliases mapped to one or more airport codes.
- `booking_agent` - booking-agent accounts.
- `booking_agent_work_for` - many-to-many relationship between agents and airlines.
- `customer` - customer accounts and passport/contact details.
- `flight` - flight schedule, route, price, status, and airplane assignment.
- `permission` - staff permission records such as `Admin` and `Operator`.
- `ticket` - tickets linked to flights.
- `purchases` - customer purchases, optionally associated with a booking agent.

Important relationships:

- `airline_staff.airline_name` references `airline.airline_name`.
- `airplane.airline_name` references `airline.airline_name`.
- `booking_agent_work_for.email` references `booking_agent.email`.
- `booking_agent_work_for.airline_name` references `airline.airline_name`.
- `flight` references `airplane`, departure airport, and arrival airport.
- `permission.username` references `airline_staff.username`.
- `ticket` references a flight.
- `purchases` references both `ticket` and `customer`.

## Route and Template Map

| Area | Route | Template / Purpose |
| --- | --- | --- |
| Public | `/` | `index.html` landing page |
| Public | `/login` | `login.html` role-based login form |
| Public | `/register` | `register.html` role-specific registration |
| Public | `/search_flights` | `search_flights.html` public and logged-in flight search |
| Public | `/check_flight_status` | `check_flight_status.html` flight status lookup |
| Customer | `/customer_home` | `customer_home.html` customer dashboard |
| Customer | `/purchase_authorization_customer` | purchase confirmation page |
| Customer | `/purchase_ticket` | completes customer ticket purchase |
| Customer | `/view_customer_flights` | `view_customer_flights.html` customer flight history |
| Customer | `/customer_spending` | `customer_spending.html` spending report |
| Agent | `/agent_home` | `agent_home.html` booking-agent dashboard |
| Agent | `/purchase_authorization_agent` | agent purchase confirmation page |
| Agent | `/purchase_ticket_agent` | completes agent-assisted purchase |
| Agent | `/view_agent_flights` | `view_agent_flights.html` flights sold by agent |
| Agent | `/agent_commission` | `agent_commission.html` commission analytics |
| Agent | `/view_top_customers` | `agent_top_customers.html` top customer analytics |
| Staff | `/staff_home` | `staff_home.html` staff dashboard |
| Staff | `/staff_view_flights` | `staff_view_flights.html` airline flight search |
| Staff | `/staff_view_customers` | `staff_view_customers.html` passengers on a flight |
| Staff | `/staff_create_flight` | `staff_create_flight.html` create flights |
| Staff | `/staff_add_airplane` | `staff_add_airplane.html` add airplanes |
| Staff | `/staff_add_airport` | `staff_add_airport.html` add airports |
| Staff | `/staff_add_agent` | `staff_add_agent.html` authorize booking agents |
| Staff | `/staff_change_status` | `staff_change_status.html` update flight status |
| Staff | `/staff_view_agents` | `staff_view_agents.html` top booking agents |
| Staff | `/staff_frequent_customers` | `staff_frequent_customers.html` frequent customers |
| Staff | `/staff_reports` | `staff_reports.html` ticket sales reports |
| Staff | `/staff_delay_vs_ontime` | `staff_delay_vs_ontime.html` punctuality analytics |
| Staff | `/staff_top_destinations` | `staff_top_destinations.html` popular destinations |
| Staff | `/staff_grant_permission` | `staff_grant_permission.html` staff permissions |
| Session | `/logout` | clears the current session |

## Setup

### 1. Create a Python environment

```bash
conda create -n airsystem python=3.10 -y
conda activate airsystem
pip install flask mysql-connector-python
```

### 2. Start MySQL

On macOS with Homebrew:

```bash
brew services start mysql
```

### 3. Create and seed the database

```bash
mysql -u root -p
```

Inside the MySQL shell:

```sql
CREATE DATABASE AirTicketReservationSystem;
USE AirTicketReservationSystem;
EXIT;
```

Import the schema and sample data:

```bash
mysql -u root -p AirTicketReservationSystem < TestData.sql
```

### 4. Configure the database connection

`new_app.py` currently connects to a local MySQL database:

```python
conn = mysql.connector.connect(
    host='localhost',
    user='root',
    password='',
    database='AirTicketReservationSystem'
)
```

If your local MySQL root account has a password, update the `password` value before
running the app.

### 5. Run the Flask app

```bash
export FLASK_APP=new_app.py
flask run
```

Then open:

```text
http://127.0.0.1:5000
```

## Sample Data Notes

`TestData.sql` includes seed records for multiple airlines, airports, city aliases,
airplanes, customers, booking agents, staff users, flights, tickets, purchases, and staff
permissions.

The sample data includes:

- Airlines such as `CEAir`, `Lufthansa`, `AirChina`, `Delta`, `United`,
  `AmericanAirlines`, `BritishAirways`, and `Emirates`.
- Airport and city-alias mappings for cities such as Shanghai, Beijing, Berlin,
  Frankfurt, Munich, Chicago, New York, and Chengdu.
- Staff users with `Admin` and/or `Operator` permissions.
- Booking agents authorized to work for selected airlines.
- Customer purchases connected to tickets and flights for analytics queries.

## Implementation Notes

- Passwords are stored as MD5 hashes in this course project implementation.
- SQL statements use parameterized queries for user inputs in the Flask backend.
- Staff dashboards rely on session-stored permission lists loaded at login.
- Purchase flows revalidate the current user's password before inserting ticket and
  purchase records.
- Seat availability is checked by comparing airplane capacity with existing ticket count.
- City and airport search inputs are resolved through `city_airport_map` and `airport`.

## Project Report

For a detailed explanation of the SQL queries and template behavior, see
`yw6945_yc7009_db_proj_report.pdf`.
