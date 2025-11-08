# Multi-stage Dockerfile for TravelSathi backend (Spring Boot)

# Build stage
FROM maven:3.9.4-eclipse-temurin-21 AS build
WORKDIR /workspace
COPY pom.xml ./
COPY src ./src
# Use maven to build the fat/executable jar
RUN mvn -B -DskipTests package

# Run stage
FROM eclipse-temurin:21-jre
WORKDIR /app
# copy jar built by maven (the spring-boot-maven-plugin produces an executable jar in target)
COPY --from=build /workspace/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","/app/app.jar"]
