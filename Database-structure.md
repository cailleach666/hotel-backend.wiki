The initial version of the database for the Hotel Room Booking Management System consists of three main entities: **Client**, **Room**, and **Reservation**. Each entity corresponds to a table in the PostgreSQL database and has specific fields that capture the required information. Additional supporting entities are **Payment**, which manages transaction details for reservations, and **Administrator**, which handles system administration and user management. Below is a detailed description of each entity and its attributes.

#### 1\. **Client Table**

The `Client` table stores information about the users who can make reservations.

| Column Name | Type | Constraints |
|-------------|------|-------------|
| id | BIGINT | Primary Key, Auto Increment |
| first_name | VARCHAR(50) | Not Null |
| last_name | VARCHAR(50) | Not Null |
| email | VARCHAR(100) | Not Null, Unique |
| phone | VARCHAR(15) | Nullable |

#### 2\. **Room Table**

The `Room` table contains details about the available rooms in the hotel.

| Column Name | Type | Constraints |
|-------------|------|-------------|
| id | BIGINT | Primary Key, Auto Increment |
| room_number | VARCHAR(50) | Not Null, Unique |
| price | DECIMAL(10, 2) | Not Null |
| available | BOOLEAN | Not Null |
| type | VARCHAR(20) | Not Null |
| description | VARCHAR(255) | Nullable |

#### 3\. **Reservation Table**

The `Reservation` table records the bookings made by clients.

| Column Name | Type | Constraints |
|-------------|------|-------------|
| id | BIGINT | Primary Key, Auto Increment |
| check_in_date | DATE | Not Null |
| check_out_date | DATE | Not Null |
| number_of_guests | BIGINT | Not Null |
| total_price | DECIMAL(10, 2) | Nullable |
| status | VARCHAR(20) | Nullable |
| client_id | BIGINT | Not Null, Foreign Key (References Client(id)) |
| room_id | BIGINT | Not Null, Foreign Key (References Room(id)) |

### Database Relationships

* **Client** to **Reservation**: One-to-Many relationship. A single client can have multiple reservations.
* **Room** to **Reservation**: One-to-Many relationship. A single room can be reserved multiple times, but not simultaneously.
* Amenities and Room Many-to-Many relationship. Multiple amenities can be assigned to a room.

Here is a database diagram with all tables, including database changelog.


![database](https://github.com/user-attachments/assets/953c1839-5189-4573-89b6-2db9987b3fc6)

