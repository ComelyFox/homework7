# ---------- BUILD ----------
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /project
COPY . .
RUN mvn clean package -DskipTests

# ---------- RUN ----------
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=builder /project/target/*.jar app.jar
EXPOSE 8761
ENTRYPOINT ["java","-jar","app.jar"]