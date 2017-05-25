# Description

The product service currently exposes a REST API for managing products. Basically these are simple CRUD operations.

# Startring the service

Change to the main project directory and execute `gradlew :product-service:bootRun`. The product service should be started and available at [http://localhost:5000](http://localhost:5000). It should be accessed via the Zuul gateway normally. Protected endpoints are authenticated with OAuth 2.0. Example:

```
curl -X POST \
  http://localhost:8080/api/products \
  -H 'authorization: Bearer e4d1640f-371f-47b3-ba6c-5d2d20ff9156' \
  -H 'cache-control: no-cache' \
  -H 'content-type: application/json' \
  -H 'postman-token: fcdbad19-ecb0-2cb0-e746-c0b0031adf91' \
  -d '{
  "sku": "KAM3",
  "name": "Beer Kamentiza"
}'
```

Tokens can be retrieved via the `uaa-service`.

