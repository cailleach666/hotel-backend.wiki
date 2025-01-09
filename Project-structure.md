The project is divided into two main parts: [**Backend**](Backend) and [**Frontend**](Frontend). Both components work together to create a complete hotel room booking management system.

### Backend

* **Technology**: Spring Boot (Java 21)
* **Purpose**: Handles business logic, manages data, and provides RESTful APIs for the frontend to interact with.
* **Key Components**:
  * **Controllers**: Manage incoming requests and responses.
  * **Services**: Contain business logic.
  * **Repositories**: Interact with the database (PostgreSQL).
  * **Models**: Define data structures (Client, Room, Reservation).
  * **Mappers**: Transform data between entities and DTOs.

### Frontend

* **Technology**: Angular 18
* **Purpose**: Provides the user interface for booking management, allowing users to search, book, and manage reservations.
* **Key Components**:
  * **Components**: UI elements representing different parts of the application.
  * **Services**: Handle HTTP requests to the backend.
  * **Routing**: Manages navigation between views.
  * **Styles**: Utilizes Bootstrap and Font Awesome for responsive design and icons.

### Integration

Both the backend and frontend are designed to work together seamlessly, with the frontend consuming APIs exposed by the backend to provide a smooth user experience.

**Component diagram**

The component diagram below illustrates the key components of our system and how they interact with one another. It provides a view of the system's architecture and shows the dependencies between the various components that make up the application.

![Component diagram](https://github.com/user-attachments/assets/0bbf2d88-1bfe-4be9-a8ef-0e9e8c22cca2)
