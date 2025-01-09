The Hotel Room Booking Management System is a Spring Boot-based application designed to facilitate the process of managing hotel room reservations. It aims to provide a streamlined, efficient, and user-friendly way for both hotel staff and guests to handle bookings, cancellations, and room availability, and uses a set of RESTful APIs for clients and rooms, allowing users to perform different actions like:

* Search for available rooms — Users can search for available rooms.
* Book a room — Users can make bookings by providing details such as room type, booking dates, and more.
* Manage bookings — Users can view, update, or cancel their bookings.

**Documentation**

1. [Building the project](.home/Building-the-project)
2. [CI setup](./home/CI-setup)
3. [Database Structure](./home/Database%20Structure)
4. [Project structure](./home/home)
5. [Backend](./home/home/Backend)
6. [Frontend](./home/home/Frontend)
7. [Used Technologies](./home/Used-Technologies)

**Core Functionalities**

1. **Room Management**:
   * Allows hotel staff to add, update, or delete room information.
   * Tracks room types (e.g., Single, Double, Suite) and their respective prices.
   * Manages room availability status to ensure only available rooms can be booked.
2. **Client Management**:
   * Allows users to create, update, and manage their details, including names, contact information, and reservations.
   * Each client can have multiple reservations tied to their profile, making it easier to track their history with the hotel.
3. **Reservation Management**:
   * Enables guests to book available rooms for specified dates by creating reservations.
   * Automatically calculates the total price of the reservation based on the room’s nightly rate and the duration of the stay.
   * Provides functionality for modifying or canceling existing reservations.
   * Offers status updates for reservations (e.g., confirmed, checked-in, canceled).
4. **Search and Filter Functionality**:
   * Allows users to search for available rooms based on criteria like date range, room type, and price.
   * Facilitates finding suitable rooms for different guest requirements, making the booking process faster and more efficient.
5. **Automated Pricing Calculation**:
   * Automatically calculates the total price of a reservation based on the room’s price and the number of nights.
   * Offers flexibility in applying discounts or promotional pricing if needed.
6. **Data Validation and Integrity**:
   * Enforces data integrity by ensuring that reservations can only be created if a valid `Client` and `Room` exist.
   * Before a reservation is made, the system automatically checks if a room is available for the desired date range. This prevents double-booking and ensures that only free rooms are offered to clients.
   * Uses JPA (Java Persistence API) and Liquibase for managing relationships and database schema evolution, ensuring consistency between the application and the database.

**Future Scope and Enhancements Which Could Be Implemented**

* **Payment Integration**: Integrate with payment gateways to allow users to pay for their bookings directly through the system.
* **User Notifications**: Add email or SMS notifications for reservation confirmations, cancellations, and reminders for upcoming stays.
* **User Authentication and Role Management:** Can be extended to include authentication and role management for different types of users (e.g., hotel staff, admin, guests). Allows for secure access to sensitive information and limits certain actions based on user roles.