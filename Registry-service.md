# Description

The registry service contains an embedded [Netflix Eureka](https://github.com/Netflix/eureka/wiki/Eureka-at-a-glance) server. All microservices register in Eureka and this is the place where all service lookups are routed. 

The registry service should be started and available at [http://localhost:5051](http://localhost:5051). It is invisible for the outside world, but the Zuul gateway needs it so that calls to the services can be routed accordingly.

![image](https://cloud.githubusercontent.com/assets/10339738/26451609/745b27ce-4165-11e7-925c-50de527c4eef.png)
