# Description

The user accounting and authorizing service issues OAuth 2.0 access tokens and manages user information. It also provides OAuth 2.0 token check endpoints. Other services might be resource servers and use this service to authorize requests.

# Starting the service

Change to the main project directory and execute `gradlew :uaa-service:bootRun`. The gateway service be started and available at [http://localhost:5060](http://localhost:5060). It should be accessed via the Zuul gateway.