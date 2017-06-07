# General notes

How do I run all that? That is a good question and the answer depends on why would you like to run it. We are still not completely sure either :) Currently the PoC is under construction but two ways are considered - using docker compose or running one or more services locally in a development environment. Some of the services need Kafka to operated properly too.

All services (except the registry service) need to resolve the host `registry-service`. When using docker compose this host should be available in the network where the containers are running. In local development environment though this is not the case. Usually the registry service runs on `localhost`. Some services need to resolve the host `kafka`. If you run kafka from the provided docker images (see the /kafka directory) then this host should resolve to your docker IP.

The easiest way is to create a local mapping (e.g. under Windows\Linux - by adding an entry in the `hosts` file). Another way to handle this issue is by passing the following option (valid for the registry service only) to the run configuration of any service (except the registry service, of course): 

`-Deureka.client.serviceUrl.defaultZone=<registry-endpoint-here>`

# Start up order

First start the registry service, then the configuration service and finally some of the remaining services in any order. Kafka should be started too, but the order does not matter.

# Docker

All services may be started with docker compose. 

The Travis CI uploads an image of each service [here](https://hub.docker.com/r/luchob/) after each successful build.

Navigate to the project root and execute:

`docker-compose up`

The startup may take some time, especially if the related docker images are not available locally. To check if the latest images are up-to-date locally, execute:

`docker-compose pull`

After some minutes the services should be up and running and available on the exposed ports. This may not be the case under Windows 7 because docker uses a Linux VM to operate and the services will be exposed on the IP where the VM is available. To find which is this IP execute:

`docker-machine ip`

Depending on the network class and some other environment values this may output `192.168.99.100`, for example. This is the IP where the application will be normally available, e.g:

![image](https://cloud.githubusercontent.com/assets/10339738/26760629/b744adf8-4926-11e7-8226-a74e6ce32c3d.png)



# Running with Eclipse/STS

When the project is imported in Eclipse/STS each service may be run as a normal java application (right click on the main class and run as java application). It is highly recommended to limit the memory consumed by each service because starting all of them with unreasonably high maximums may cause significant loads):

![image](https://cloud.githubusercontent.com/assets/10339738/26760580/88c97cd4-4925-11e7-82d3-5adf91495449.png)

If STS is used the spring dashboard is a really nice tool for starting stopping and restarting of the services.

![image](https://cloud.githubusercontent.com/assets/10339738/26760602/2ba75642-4926-11e7-8b90-0a3294bc25fe.png)
 
# Running with gradle

This is the least recommended way to start the services. It consumes way too much resources (engaging gradle deamons) and passing configurations is tricky. In the project root execute:

`gradlew :<service-name>:bootRun`