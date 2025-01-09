This page describes how the Continuous Integration (CI) setup for the hotel room booking project is configured. The CI process is automated using a pipeline with three main stages: **build**, **dockerize**, and **deploy**. The configuration is defined in a CI pipeline file and uses Docker to package the application, making it easy to deploy.

### Stages of the CI Pipeline

1. **Build**
   * **Stage**: `build`
   * **Image**: `gradle:jdk21`
   * **Purpose**: This stage compiles the code and builds the project using Gradle.
   * **Script**:
     * The `./gradlew clean assemble` command is used to clean any previous builds and assemble the new code.
     * Build artifacts, specifically JAR files, are stored for the next stage.
   * **Artifacts**:
     * The JAR file is saved to `build/libs/*.jar` and will be used in the subsequent `dockerize` stage.

   ```yaml
      build:
        stage: build
        image: gradle:jdk21
        script:
          - chmod +x ./gradlew
          - ./gradlew clean assemble
        artifacts:
          paths:
            - build/libs/*.jar
   
   ```
2. **Dockerize**
   * **Stage**: `dockerize`
   * **Image**: `docker:latest`
   * **Services**: `docker:dind` (Docker-in-Docker)
   * **Purpose**: Builds a Docker image from the application and pushes it to the Docker registry.
   * **Variables**:
     * `DOCKER_REGISTRY`: The registry where the Docker image is pushed (e.g., `docker.io`).
     * `DOCKER_IMAGE`: The name of the image (e.g., `jakhor/hotel`).
   * **Script**:
     * Logs in to the Docker registry using credentials.
     * Builds the Docker image, tags it with the current commit SHA, and pushes it to the registry.
     * Also tags and pushes a `latest` version of the image.

   ```yaml
   dockerize:
   stage: dockerize
   image: docker:latest
   services:
     - docker:find
   variables:
     DOCKER_TLS_CERTDIR: ""
   script:
     - |
       echo "DOCKER_REGISTRY: $DOCKER_REGISTRY"
       echo "DOCKER_IMAGE: $DOCKER_IMAGE"
       echo "CI_COMMIT_SHORT_SHA: $CI_COMMIT_SHORT_SHA"
       docker login -u $DOCKER_USERNAME -p $DOCKER_PASSWORD $DOCKER_REGISTRY
       docker build -t $DOCKER_REGISTRY/$DOCKER_IMAGE:$CI_COMMIT_SHORT_SHA .
       docker push $DOCKER_REGISTRY/$DOCKER_IMAGE:$CI_COMMIT_SHORT_SHA
       docker tag $DOCKER_REGISTRY/$DOCKER_IMAGE:$CI_COMMIT_SHORT_SHA $DOCKER_REGISTRY/$DOCKER_IMAGE:latest
       docker push $DOCKER_REGISTRY/$DOCKER_IMAGE:latest
   
   ```
3. **Deploy**
   * **Stage**: `deploy`
   * **Image**: `alpine:latest`
   * **Purpose**: Deploys the Docker image to the server.
   * **Before Script**:
     * Installs `openssh-client` for SSH connections.
     * Uses `ssh-agent` to add SSH keys for secure access to the remote server.
   * **Script**:
     * Connects to the server via SSH and navigates to the deployment directory.
     * Uses `docker compose` commands to stop the existing container and start the new version with the updated image.

   ```yaml
      deploy:
        stage: deploy
        image: alpine:latest
        before_script:
            - apk add --no-cache openssh-client
            - eval $(ssh-agent -s)
            - echo "$SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -
            - mkdir -p ~/.ssh
            - chmod 700 ~/.ssh
          script:
            - ssh -o StrictHostKeyChecking=no ubuntu@193.40.255.16 "
              cd /opt/hotel &&
              docker compose down &&
                docker compose up -d"
   
   ```

### CI/CD Workflow Overview

1. **Build**: The code is compiled, and a JAR file is generated using Gradle.
2. **Dockerize**: The application is containerized into a Docker image and pushed to a Docker registry for easy deployment.
3. **Deploy**: The Docker image is pulled onto the server and deployed using Docker Compose.

### Planned Improvements

* **Testing**: In the future, we plan to add a testing stage before deployment to ensure that new changes do not introduce bugs. This will include unit tests, integration tests, and possibly end-to-end tests for the entire application.

This CI setup ensures that the application is always in a deployable state, with each commit triggering an automatic build, packaging, and deployment process.