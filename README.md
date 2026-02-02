# Admin Server

## Description
Spring Boot Admin provides centralized monitoring and management
for all microservices including health checks and metrics.

## Tech Stack
- Spring Boot Admin
- Eureka Client

## Port
9090

## How to Run
mvn spring-boot:run

## Dashboard
http://localhost:9090

## application.properties
server.port=9090
spring.application.name=admin-server

eureka.client.service-url.defaultZone=http://localhost:8761/eureka
