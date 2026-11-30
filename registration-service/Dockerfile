# ---------- Stage 1 : build du jar avec Maven ----------
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
# Les dependances d'abord : cette couche reste en cache tant que le pom ne change pas
COPY pom.xml .
RUN mvn -q -B dependency:go-offline
COPY src ./src
RUN mvn -q -B -DskipTests package

# ---------- Stage 2 : image d'execution legere (JRE seulement) ----------
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8082
ENTRYPOINT ["java", "-jar", "app.jar"]
