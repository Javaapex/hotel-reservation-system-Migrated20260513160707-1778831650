FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

COPY target/notification-service-1.0.0-SNAPSHOT.jar app.jar

EXPOSE 8085

ENV JAVA_OPTS="-Xms256m -Xmx512m"

ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
