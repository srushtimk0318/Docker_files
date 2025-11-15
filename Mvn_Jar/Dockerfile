FROM openjdk:17-jdk-slim
WORKDIR /app
COPY - -
RUN ./mvnw package
CMD ["java","-jar","target/Hello-DevOps-Spring.jar"]