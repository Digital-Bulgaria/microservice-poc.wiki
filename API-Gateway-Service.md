# Description

The API gateway service is currently used as a proxy and a load balancer to the remaining microservices. It uses Netflix Zuul integrated in Spring Cloud. The service is the single entry point from the point of view of a client. The client applications (native, webapps) are even not aware of the microservice architecture.

# Startring the service

Change to the main project directory and execute `gradlew :api-gateway-service:bootRun`. The gateway should be started and available at [http://localhost:8080](http://localhost:8080). All traffic to the microservices should be routed via the gateway.
