The backend of the Hotel Room Booking Management System is built using Spring Boot and is responsible for handling business logic, managing data access, and serving RESTful APIs to the frontend.

#### Technologies Used

* Java 21
* Spring Boot
* Gradle
* Docker
* PostgreSQL
* JPA
* Lombok
* Liquibase

#### Functionality

The backend provides a set of RESTful APIs that allow users to:

* **Manage Clients**: Create, read, update, and delete client information.
* **Manage Rooms**: Add, view, update, and remove room details.
* **Manage Reservations**: Create, view, update, and cancel reservations, ensuring that each reservation is associated with a valid client and room.

The backend interacts with the PostgreSQL database through the use of JPA for object-relational mapping and Liquibase for managing database migrations.