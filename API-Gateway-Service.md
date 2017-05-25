# Description

The API gateway service is currently used as a proxy and a load balancer to the remaining microservices. It uses the Zuul gateway part of the [Netflix Spring Cloud](http://cloud.spring.io/spring-cloud-netflix/spring-cloud-netflix.html). The service is meant to be the single entry point to the system used by various client applications. It exposes the REST API and routes to the correct service based on the data in the Eureka registry and the Zuul configuration.

# Startring the service standalone

Change to the main project directory and execute: 

`gradlew :api-gateway-service:bootRun`. 

The gateway should be started and available at [http://localhost:8080](http://localhost:8080). All traffic to the microservices should be routed via this gateway.

Here is a sample request routed to the product service which runs at port 5000:

```
curl -X GET \
  http://localhost:8080/api/products/1 \
  -H 'cache-control: no-cache' \
  -H 'postman-token: d3f6c5be-9b01-5dbe-f10c-434c2b077fb1'
```

This is managed by a similar configuration rule in `application.yml`:

```
zuul:
 routes:
   product:
     path: /api/products/**
     serviceId: PRODUCT-SERVICE
     sensitiveHeaders: Cookie,Set-Cookie
     stripPrefix: false
```