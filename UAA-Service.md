# Description

The user accounting and authorizing service issues OAuth 2.0 access tokens and manages user information. It also provides OAuth 2.0 token check endpoints. Other services might be resource servers and use this service to authorize requests. Tokens are issued with the OAuth password grant flow.

# Starting the service

Change to the main project directory and execute `gradlew :uaa-service:bootRun`. The gateway service be started and available at [http://localhost:5060](http://localhost:5060). It should be accessed via the Zuul gateway. Here is a sample request for token routed through the gateway:

```
curl -X POST \
  http://localhost:8080/oauth/token \
  -H 'authorization: Basic Zm9vOg==' \
  -H 'cache-control: no-cache' \
  -H 'content-type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW' \
  -H 'postman-token: 524dc1ef-0df7-3a9d-44c9-45b3e0d34894' \
  -F grant_type=password \
  -F username=admin \
  -F password=password
```

A sample JSON response is (JWT tokens are not supported now):

```
{
  "access_token": "786e2ff4-e2c8-49ae-acfd-f4f92bc77549",
  "token_type": "bearer",
  "refresh_token": "79ea9cea-df09-41ae-b806-a4bb98ae683d",
  "expires_in": 1799,
  "scope": "oauth"
}
```
