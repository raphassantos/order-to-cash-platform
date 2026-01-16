# Stage 1 Builder
FROM eclipse-temurin:21 AS builder
WORKDIR /app
COPY pom.xml mvnw ./
COPY .mvn/ .mvn/
COPY src/ src/
RUN ["chmod", "+x", "mvnw"]
RUN ["./mvnw", "-DskipTests", "dependency:go-offline"]
COPY src ./src
RUN ["./mvnw", "-DskipTests", "package"]

# Stage 2 runtime
FROM eclipse-temurin:21-jre AS runtime
WORKDIR /workspace
COPY --from=builder /app/target/orders-0.0.1-SNAPSHOT.jar .

# Metadata que vem no build
ARG VERSION=""
LABEL org.opencontainers.image.version=$VERSION

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "orders-0.0.1-SNAPSHOT.jar"]