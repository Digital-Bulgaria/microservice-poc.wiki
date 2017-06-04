# General notes

How do I run all that? That is a good question and the answer depends on why would you like to run it. Currently the PoC is under construction but two ways are considered - using docker compose or running one or more services locally in a development environment. 

All services (except the registry service) need to resolve the host `registry-service`. When using docker compose this host should be available in the network where the containers are running. In local development environment though this is not the case. Usually the registry service runs on `localhost`.

The easiest way is to create a local mapping (e.g. under Windows - by adding an entry in the `hosts` file). Another way to handle this issue is by passing the following option to the run configuration of any service (except the registry service): 

`-Deureka.client.serviceUrl.defaultZone=<registry-endpoint-here>`

# Docker

All services may be started with docker compose. Navigate to the project root and execute:

`docker-compose up`

To check if the latest images are stale locally, execute:

`docker-compose pull`

After some minutes the services should be up and running and available on the exposed ports. This may not be the case under Windows 7 because docker uses a Linux VM to operate and the services will be exposed on the IP where the VM is available. To find which is this IP execute:

`docker-machine ip`

Depending on the network class and some other environment values this may output `192.168.99.100`, for example. This is the IP where the application will be normally available.


Running with Eclipse/STS

TODO

Running with gradle

TODO: