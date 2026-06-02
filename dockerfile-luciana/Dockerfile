FROM maven:3.9.9-eclipse-temurin-17 AS builder

WORKDIR /app

# Copiar pom primero para aprovechar la caché
COPY pom.xml .

# Descargar dependencias antes de copiar el código
RUN mvn dependency:go-offline -B

# Copiar código fuente
COPY src ./src

# Compilar
RUN mvn clean package -DskipTests -B

# Imagen final
FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

COPY --from=builder /app/target/*.jar app.jar

EXPOSE 8086

ENTRYPOINT ["java", "-jar", "app.jar"]