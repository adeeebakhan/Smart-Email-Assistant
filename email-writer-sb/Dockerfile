# --------------------
# 1. BUILD STAGE
# This tag is officially maintained on Docker Hub and is the correct name
# for a Maven build environment based on OpenJDK 17.
# --------------------
FROM maven:3.9.6-eclipse-temurin-17 AS build

# Set the working directory inside the container
WORKDIR /app

# Copy the Maven pom file and the wrapper files first to leverage Docker layer caching
COPY pom.xml .
COPY .mvn .mvn
COPY mvnw .

# Download dependencies (only run if pom.xml changes)
RUN mvn dependency:go-offline -B

# Copy the source code
COPY src src

# Package the application.
RUN mvn clean package -DskipTests

# --------------------
# 2. RUNTIME STAGE
# This is the small, official JRE image.
# --------------------
FROM eclipse-temurin:17-jre-alpine

# Set the working directory
WORKDIR /app

# Copy the JAR file from the 'build' stage
COPY --from=build /app/target/email-writer-sb-0.0.1-SNAPSHOT.jar app.jar

# Expose the default port for Spring Boot web applications
EXPOSE 8080

# The command to run the application
ENTRYPOINT ["java", "-jar", "app.jar"]