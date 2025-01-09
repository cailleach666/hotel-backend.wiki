## Prerequisites / Requirements

Before building or running the project, ensure the following prerequisites are met:

1. **Java 21**:\
   Make sure the latest version of Java is installed on your system.
2. **Gradle**:\
   Gradle is used as the build automation tool.

   [Download gradle](https://gradle.org/install/)
3. **Docker**:\
   Docker is required to build and run the containers for both the backend and frontend.\
   [Download Docker](https://www.docker.com/get-started/)
4. **PostgreSQL**:\
   An instance of PostgreSQL is required to run the application locally if not using Docker for the database.\
   [Download PostgreSQL](https://www.postgresql.org/download/)
5. **Node.js and npm (For Frontend)**:\
   The frontend is built using npm. Make sure Node.js and npm are installed.\
   [Download Node.js](https://nodejs.org/)

## How to Build the Project

1. **Clone the Repository**:\
   Clone the Git repository from GitLab.

   `git clone https://github.com/cailleach666/hotel-backend.git`
2. **Build the Backend**:\
   Use Gradle to build the backend application.

   `./gradlew build`

   Before building the backend application you need to have a database running (go to README.md to see how you can start it).
3. **Build the Frontend**:

   `git clone https://github.com/cailleach666/hotel-frontend.git`

   Use npm to build frontend:

   `cd <path to the project>`

   `npm install`

   `npm run build --prod`

## How to Build and Run Docker Containers

### 1\. **Backend Docker Container**

1. **Build the Docker image for the backend**:

   `docker build -t DOCKER_REGISTRY/DOCKER_IMAGE:backend .`
2. **Push the image to Docker Hub**:

   `docker push DOCKER_REGISTRY/DOCKER_IMAGE:backend`
3. **Pull the container**:

   `docker pull DOCKER_REGISTRY/DOCKER_IMAGE:backend`

### 2\. **Frontend Docker Container**

1. **Build the Docker image for the frontend**:

   `docker build -t DOCKER_REGISTRY/DOCKER_IMAGE:frontend .`
2. **Push the image to Docker Hub**:

   `docker push DOCKER_REGISTRY/DOCKER_IMAGE:frontend`
3. **Pull the container**:

   `docker pull DOCKER_REGISTRY/DOCKER_IMAGE:frontend`

## Running the Application on the Server

1. **Modify if needed docker-compose.yml:**

   ```
   services:
     postgres:
       image: postgres
       environment:
         POSTGRES_USER: <your user name>
         POSTGRES_PASSWORD: <your password>
         POSTGRES_DB: <name of DB>
       ports:
         - "5432:5432"
       volumes:
         - ./postgres_data:/var/lib/postgresql/data
   
     backend:
       image: $DOCKER_REGISTRY/$DOCKER_IMAGE:backend
       ports:
         - "8080:8080"
       volumes:
         - /opt/hotel/application.properties:/app/application.properties
       depends_on:
         - postgres
   
     frontend:
       image: $DOCKER_REGISTRY/$DOCKER_IMAGE:frontend
       ports:
         - "3000:80"
       restart: unless-stopped
   ```
2. **Run the containers:**

   `docker compose up`

You should have 3 containers running.

## Database Migration with Liquibase

Liquibase is used to manage and apply database schema changes.

1. Check the Liquibase configuration in the `src/main/resources/db/changelog` directory.
2. The database changes will be automatically applied when the application starts.Prerequisites / RequirementsBefore building or running the project, ensure the following prerequisites are met:Java 21:Make sure the latest version of Java is installed on your system.Gradle:Gradle is used as the build automation tool.[Download gradle](https://gradle.org/install/)Docker:Docker is required to build and run the containers for both the backend and frontend.[Download Docker](https://www.docker.com/get-started/)PostgreSQL:An instance of PostgreSQL is required to run the application locally if not using Docker for the database.[Download PostgreSQL](https://www.postgresql.org/download/)Node.js and npm (For Frontend):The frontend is built using npm. Make sure Node.js and npm are installed.[Download Node.js](https://nodejs.org/)How to Build the ProjectClone the Repository:Clone the Git repository from GitLab.git clone https://gitlab.com/arhrul/iti0302-2024-backend.gitBuild the Backend:Use Gradle to build the backend application../gradlew buildBefore building the backend application you need to have a database running (go to README.md to see how you can start it).Build the Frontend:git clone https://gitlab.com/arhrul/iti0302-2024-frontend.gitUse npm to build frontend:cd <path to the project>npm installnpm run build --prodHow to Build and Run Docker Containers1. Backend Docker ContainerBuild the Docker image for the backend:docker build -t DOCKER_REGISTRY/DOCKER_IMAGE:backend .Push the image to Docker Hub:docker push DOCKER_REGISTRY/DOCKER_IMAGE:backendPull the container:docker pull DOCKER_REGISTRY/DOCKER_IMAGE:backend2. Frontend Docker ContainerBuild the Docker image for the frontend:docker build -t DOCKER_REGISTRY/DOCKER_IMAGE:frontend .Push the image to Docker Hub:docker push DOCKER_REGISTRY/DOCKER_IMAGE:frontendPull the container:docker pull DOCKER_REGISTRY/DOCKER_IMAGE:frontendRunning the Application on the ServerModify if needed docker-compose.yml:services:
  postgres:
    image: postgres
    environment:
      POSTGRES_USER: <your user name>
      POSTGRES_PASSWORD: <your password>
      POSTGRES_DB: <name of DB>
    ports:
      - "5432:5432"
    volumes:
      - ./postgres_data:/var/lib/postgresql/data

  backend:
    image: $DOCKER_REGISTRY/$DOCKER_IMAGE:backend
    ports:
      - "8080:8080"
    volumes:
      - /opt/hotel/application.properties:/app/application.properties
    depends_on:
      - postgres

  frontend:
    image: $DOCKER_REGISTRY/$DOCKER_IMAGE:frontend
    ports:
      - "3000:80"
    restart: unless-stoppedRun the containers:docker compose upYou should have 3 containers running.Database Migration with LiquibaseLiquibase is used to manage and apply database schema changes.Check the Liquibase configuration in the src/main/resources/db/changelog directory.The database changes will be automatically applied when the application starts.