# Build da aplicação Spring Boot em JVM (sem compilação nativa GraalVM)
FROM maven:3.9.9-eclipse-temurin-21 AS build

WORKDIR /workspace

COPY pom.xml ./pom.xml
COPY domain/pom.xml ./domain/pom.xml
COPY spring/pom.xml ./spring/pom.xml

COPY domain/src ./domain/src
COPY spring/src ./spring/src

RUN mvn -B -pl spring -am -DskipTests package

# Runtime leve com Java 21
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=build /workspace/spring/target/*.jar /app/app.jar

EXPOSE 8081

USER 10001

ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75.0", "-jar", "/app/app.jar"]
