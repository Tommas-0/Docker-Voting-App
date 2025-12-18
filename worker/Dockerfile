# Stage 1: Build the Java application
FROM maven:3.9.6-eclipse-temurin-21-alpine AS builder

WORKDIR /app

# Copy the pom.xml and src directory
COPY pom.xml .
COPY src ./src

# Download dependencies and build the application
RUN mvn dependency:resolve
RUN mvn package

# Stage 2: Create the runtime image
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

# Create a non-root user and group
RUN addgroup --system nonroot && adduser --system --ingroup nonroot nonroot

# Copy the jar file from the builder stage
COPY --from=builder /app/target/worker-jar-with-dependencies.jar .

# Chown the file to the new user
RUN chown nonroot:nonroot worker-jar-with-dependencies.jar

# Switch to the non-root user
USER nonroot

# Run the application
CMD ["java", "-jar", "worker-jar-with-dependencies.jar"]
