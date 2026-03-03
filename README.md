# Vehicle Rental System - Database Project

## Overview
This project is a simplified Vehicle Rental System database designed to manage:

- Users (Admin / Customer)
- Vehicles (Car, Bike, Truck)
- Bookings (Rental transactions)

The project demonstrates:

- Database design with ERD (Entity Relationship Diagram)
- SQL queries using JOIN, EXISTS, WHERE, GROUP BY and HAVING
- Proper use of Primary Keys and Foreign Keys
- Business logic implementation in database constraints

---

## Database Design & ERD

- Users table stores: user role, name, email, password, phone
- Vehicles table stores: vehicle name, type, model, registration number, rental price, availability status
- Bookings table stores: which user booked which vehicle, start & end dates, booking status, total cost

### ERD Relationships

- **One-to-Many:** User → Bookings  
- **Many-to-One:** Bookings → Vehicle  
- **Logical One-to-One:** Each booking connects exactly one user and one vehicle

**Primary Keys (PK) and Foreign Keys (FK) are implemented to maintain data integrity.**

**ERD Link (Lucidchart):** https://lucid.app/lucidspark/a8fa2db6-7f60-4168-84f7-1b93718a39d1/edit?beaconFlowId=FB1B2D1131BB0476&invitationId=inv_142de736-e166-48b8-9365-71a450fc23c5&page=uDe-dIt-NWfS#

---

## SQL Queries Included

1. **JOIN Query**  
   Retrieve booking information along with customer name and vehicle name.

2. **EXISTS Query**  
   Find all vehicles that have never been booked.

3. **WHERE Query**  
   Retrieve all available vehicles of a specific type (e.g., cars).

4. **GROUP BY + HAVING Query**  
   Find total number of bookings for each vehicle and display only vehicles with more than 2 bookings.

All queries are available in the `queries.sql` file.

---

## How to Use

1. Create a new PostgreSQL database.
2. Run the `queries.sql` file to create tables and execute queries.
3. Open Lucidchart ERD link to view the database relationships.
4. You can test sample queries using pgAdmin, Beekeeper Studio, or psql.

---

## Author

**Toukir Ahmed Abid**  
- Email: toukirahmed.th@gmail.com  
- GitHub: [toukir103](https://github.com/toukir103)  

---

## Notes

- All constraints (PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK, DEFAULT) are implemented.
- UUIDs are used for unique identification of records.
- Status fields (vehicle availability & booking status) ensure proper business logic.