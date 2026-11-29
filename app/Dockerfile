FROM gradle:8-jdk17 AS build
WORKDIR /app
COPY . .
RUN sed -i 's/\r$//' gradlew && chmod +x gradlew && ./gradlew --no-daemon bootJar

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
RUN addgroup -S shoplite && adduser -S -G shoplite shoplite
COPY --from=build /app/build/libs/shoplite.jar ./shoplite.jar
USER shoplite
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "shoplite.jar"]
