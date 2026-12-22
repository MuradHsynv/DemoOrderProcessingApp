# Order processing service

A Spring Boot service that accepts orders over REST, stores them in MongoDB and processes them asynchronously through RabbitMQ.

## Stack
Java 21 · Spring Boot · RabbitMQ · MongoDB · Maven · Docker Compose

## How it works
1. `POST /api/orders` saves the order and publishes it to a RabbitMQ queue.
2. A listener picks it up and moves it to `PROCESSING`, then `SHIPPED`.

## Run
```bash
cp .env.example .env        # set MONGO_PASSWORD and RABBITMQ_PASSWORD
docker compose up -d
set -a; . ./.env; set +a
./mvnw spring-boot:run
```

## API
| Method | Path | Purpose |
|---|---|---|
| POST | `/api/orders` | Create an order |
| GET | `/api/orders` | List orders |
| GET | `/api/orders/{id}` | Get one order |
| GET | `/api/orders/customer/{customerId}` | Orders for a customer |
| PUT | `/api/orders/{id}/status` | Change status |

```bash
curl -X POST http://localhost:8080/api/orders -H "Content-Type: application/json" \
  -d '{"customerId":"customer-123","items":[{"productId":"prod-1","productName":"Laptop","quantity":1,"price":999.99}],"totalAmount":999.99}'
```
