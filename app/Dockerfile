FROM gradle:8-jdk17 AS build
WORKDIR /app
COPY . .
RUN sed -i 's/\r$//' gradlew && chmod +x gradlew && ./gradlew --no-daemon bootJar

FROM bellsoft/liberica-runtime-container:jre-17-slim-musl
WORKDIR /app
COPY --from=build /app/build/libs/shoplite.jar ./shoplite.jar
USER 10001:10001
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "shoplite.jar"]
