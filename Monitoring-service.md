# Description

The monitoring service uses the [Hystrix Dashboard](https://github.com/Netflix/Hystrix/tree/master/hystrix-dashboard) and [Turbine](https://github.com/Netflix/Turbine). Turbine is able to aggregate multiple Hystrix streams while the Hystrix Dashboard is able to show the aggregated stream. Each service which is monitored (e.g. the product service) exposes a Hystrix stream. Turbine is integrated with Eureka and is able to find out where are the hystrix streams that should be monitored. When the service is started it exposes the following endpoint - [http://localhost:5088/hystrix](http://localhost:5088/hystrix). This is an entry point for the service. The monitoring URL which could be added in the URL bar there is: [http://localhost:5088/turbine.stream](http://localhost:5088/turbine.stream).

Then, for example when successfully creating a new product with an OAuth 2.0 token the product to auth service communication is monitored. It looks as cool as the next screenshot:

![image](https://cloud.githubusercontent.com/assets/10339738/26521908/e34ef6cc-42fc-11e7-8f3f-0eb4f6786aa5.png)

There is a [limitation](https://github.com/Netflix/Hystrix/pull/776) (or simply regression?) which does not allow to see invalid token requests. The communication may be short-circuited in case of failure of the uaa service.

