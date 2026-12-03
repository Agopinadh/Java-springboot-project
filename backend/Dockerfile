FROM maven:3.9.9-amazoncorretto-11 AS builder
WORKDIR /app
COPY . .
RUN mvn -B clean package -DskipTests

FROM amazoncorretto:11-alpine-jdk
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar

EXPOSE 8084
ENTRYPOINT ["java", "-jar", "app.jar"]
