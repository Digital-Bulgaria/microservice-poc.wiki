The endpoints are normally registered into the Eureka server. Anyways the table below gives information about the default location of important and interesting endpoints (the host may differ depending on how do you start the application):

| Endpoint  | Description  |
|---|---|
| [http://localhost:5051](http://localhost:5051)  | Exposed by the registry service. This is the UI of the Eureka server.  |
| [http://localhost:8080](http://localhost:8080)  | The endpoint where the Zuul gateway runs. Entry point for the REST API.  |
| [http://localhost:5070](http://localhost:5070)  | The configuration service. Vital service, used to configure the other services.  |
| [http://localhost:5088/hystrix](http://localhost:5088/hystrix) | The endpoint of the Hystrix dashboard (monitoring service). This is used to aggregate Hystrix streams using Turbine.  |
| [http://localhost:5000](http://localhost:5000) | The product service. Exposes REST API for product manipulation. |
| [http://localhost:5060](http://localhost:5060) | The UAA service - user auth and accounting services. Issues OAuth2.0 tokens and user information.  |

This information is normally needed during development time.