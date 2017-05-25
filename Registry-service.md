# Description

The registry service runs the an Eureka registry server. All microservices register in Eureka and this is the place where all service lookups are addressed.

# Startring the service 

Change to the main project directory and execute gradlew :registry-service:bootRun. The registry service should be started and available at [http://localhost:5051](http://localhost:5051). It is not necessary for the outside world, but the Zuul gateway needs it so that the services can be routed accordingly.

![image](https://cloud.githubusercontent.com/assets/10339738/26451609/745b27ce-4165-11e7-925c-50de527c4eef.png)
