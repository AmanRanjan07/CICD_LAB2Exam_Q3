# Use an official OpenJDK runtime as a parent image
FROM openjdk:17-jdk-slim

# Set the working directory
WORKDIR /app

# Copy the Maven wrapper and pom.xml
COPY mvnw mvnw
COPY mvnw.cmd mvnw.cmd
COPY .mvn .mvn
COPY pom.xml pom.xml

# Copy the source code
COPY src src

# Build the application
RUN ./mvnw clean package -DskipTests

# Use a smaller JRE image for running the app
FROM openjdk:17-jdk-slim
WORKDIR /app

# Copy the built jar from the builder image
COPY --from=0 /app/target/*.jar app.jar

# Expose port 8080
EXPOSE 8080

# Run the application
ENTRYPOINT ["java", "-jar", "app.jar"]

# Metadata
LABEL maintainer="aman33544"