# Cedar Crown Hotel – MongoDB Hospitality Management Database

## Project Overview
This project focuses on designing and developing a MongoDB-based database system for a fictional hospitality business named **Cedar Crown Hotel**. The objective is to demonstrate how NoSQL databases can be used to manage hotel operations, maintain structured information, and support business-related queries.

The database contains five interconnected collections: **Guests, Rooms, Reservations, Service Requests, and Payments**. Each collection stores information related to hotel operations, while references between collections help maintain relationships between guests, their bookings, room allocations, services, and payments.

## Project Objectives
- Design a practical MongoDB database for the hospitality industry.
- Create and manage multiple collections and documents.
- Establish relationships between collections using reference IDs.
- Perform CRUD operations and business-oriented queries.
- Identify and correct data-quality issues such as duplicate records, missing values, inconsistent data types, invalid dates, and broken references.
- Validate the cleaned dataset and generate meaningful business insights.

## Database Structure

| Collection | Purpose |
|---|---|
| Guests | Stores guest information and contact details. |
| Rooms | Maintains room numbers, categories, capacities, and prices. |
| Reservations | Records guest bookings, stay dates, and reservation status. |
| Service Requests | Tracks housekeeping, room service, laundry, and maintenance requests. |
| Payments | Stores payment amounts, methods, and payment status. |

## Data Cleaning and Validation
The project includes a synthetic dataset containing intentionally introduced data-quality issues. These include duplicate guest and reservation records, inconsistent capitalization, incorrect data types, invalid booking dates, negative payment amounts, and broken references.

Cleaning and validation operations are demonstrated to improve the reliability and consistency of the database.

## MongoDB Operations
The project demonstrates:
- Database and collection creation.
- Document insertion.
- Filtering and projection.
- Sorting and counting records.
- Data validation and cleaning.
- Aggregation pipelines and `$lookup` operations to connect related collections.

## Tools and Technologies
- MongoDB Atlas
- MongoDB Query Language (MQL)
- JSON
- GitHub

## Dataset Note
All hotel, guest, reservation, service-request, and payment records used in this project are synthetic and created exclusively for academic purposes. No real customer or hotel information is included.

**Prepared by:** Manjeet Kumar  
**Roll Number:** 075031
