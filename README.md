# Shipping Service

Independent Shipping microservice developed as part of a distributed
e-commerce architecture for the Microservices course.

**Author:** Mouad Boulatar
**Release:** 1.0.0
**Application port:** 9192

## 1. Overview

Shipping Service manages shipment creation, tracking, delivery status
and cancellation operations.

It provides a secured REST API and supports event-driven communication
with other microservices through RabbitMQ and Apache Kafka.

This repository contains the independent Shipping codebase extracted
from the original semester project, preserving its relevant Git history.

## 2. Technology Stack

| Component | Technology |
|---|---|
| Language | Python 3.12 |
| Framework | Django 6.1.3 |
| REST API | Django REST Framework |
| Local database | SQLite |
| Distributed database | PostgreSQL |
| Event streaming | Apache Kafka |
| Message broker | RabbitMQ |
| Authentication | JWT / HS256 |
| Internal security | Mutual TLS and service JWT |
| Reverse proxy | NGINX |
| Containerization | Docker |
| Orchestration | Kubernetes |
| Autoscaling | Horizontal Pod Autoscaler |
| Testing | Django automated tests |

## 3. Main Features

- Shipment creation and tracking.
- Shipment lookup by order identifier.
- Controlled shipment status transitions.
- Duplicate shipment prevention.
- Idempotent payment event processing.
- Cancellation and Saga compensation.
- Kafka event publication after database commit.
- RabbitMQ payment event consumption.
- Dead Letter Queue for invalid payment events.
- JWT authentication and role-based authorization.
- Restricted Order Service identity.
- Mutual TLS for internal service communication.
- Kubernetes deployment and CPU-based autoscaling.

## 4. Architecture

```mermaid
flowchart TD
    Client --> Gateway[API Gateway]
    Gateway --> Proxy[NGINX HTTP Proxy]
    Order[Order Service] -->|mTLS and service JWT| TLS[NGINX mTLS Proxy]
    Proxy --> API[Shipping REST API]
    TLS --> API
    Payment[Payment Service] --> RabbitMQ
    RabbitMQ --> Consumer[Shipping Payment Consumer]
    API --> DB[(PostgreSQL or SQLite)]
    Consumer --> DB
    API --> Kafka
    Consumer --> Kafka
```

The REST API and payment consumer belong to the same Shipping
microservice and can run as separate processes using the same image.

The gateway, Order Service, Payment Service, brokers and database
are external dependencies and are not embedded in the Shipping image.

## 5. REST API

| Method | Endpoint | Authorization |
|---|---|---|
| GET | /api/shipments | ADMIN |
| POST | /api/shipments | ADMIN |
| GET | /api/shipments/order/{order_id} | ADMIN or authorized Order Service |
| PATCH | /api/shipments/{shipment_id}/status | ADMIN |

User requests require a valid JWT issued by Auth Service.

The internal Order Service endpoint returns only the order identifier
and shipment status when accessed using the authorized service identity.

CUSTOMER users cannot access administrative shipment operations.

## 6. Shipment Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PREPARING
    PREPARING --> SHIPPED
    PREPARING --> CANCELLED
    SHIPPED --> IN_TRANSIT
    IN_TRANSIT --> DELIVERED
    DELIVERED --> [*]
    CANCELLED --> [*]
```

Invalid transitions are rejected.

Repeated cancellation requests are idempotent.

## 7. Event-Driven Communication

### RabbitMQ

The payment consumer processes PaymentCompleted events from:

- Main queue: shipping.payment_completed
- Dead Letter Queue: shipping.payment_completed.dlq

A shipment is created only for a valid successful payment.

Duplicate order identifiers do not create duplicate shipments.
Messages are acknowledged after successful database processing.

Invalid messages are sent to the Dead Letter Queue.

### Apache Kafka

Default topic: shipping-events

Published event types:

- ShipmentCreated
- ShipmentUpdated

Events are scheduled after successful database transactions.
Personal delivery addresses are excluded from Kafka event snapshots.

Kafka publication is disabled when bootstrap servers are not configured.

## 8. Security

### User Authentication

- JWT signature verification.
- Token expiration validation.
- Required claim validation.
- ADMIN role authorization.
- Rejection of invalid or unauthorized requests.

### Internal Service Authentication

Order Service uses a dedicated technical JWT with:

- Issuer: order-service
- Subject: order-service
- Audience: shipping-service
- Scope: shipping:status:read
- Maximum token lifetime: 60 seconds

The technical signing key must be different from the user JWT key.

### Mutual TLS

NGINX verifies the client certificate against a trusted private CA.

The internal endpoint requires the authorized Order Service certificate
identity and a valid technical JWT.

The Kubernetes application process listens on the loopback interface
behind the NGINX sidecar.

Certificate generation and Kubernetes secret provisioning scripts are
provided under scripts/lab9/.

Private keys and actual credentials must never be committed.

## 9. Repository Structure

```text
Shipping-Service/
|-- config/
|-- shipments/
|   |-- management/
|   |   `-- commands/
|   |       `-- consume_payments.py
|   |-- migrations/
|   |-- authentication.py
|   |-- kafka_producer.py
|   |-- models.py
|   |-- serializers.py
|   |-- views.py
|   |-- tests.py
|   |-- test_security.py
|   `-- test_service_security.py
|-- kubernetes/
|   |-- shipping/
|   `-- lab8/
|-- scripts/
|   `-- lab9/
|-- docs/
|-- .env.example
|-- .gitignore
|-- .dockerignore
|-- Dockerfile
|-- manage.py
|-- requirements.txt
`-- README.md
```

## 10. Local Development

Requirements:

- Python 3.12 or compatible newer version.
- pip.
- A configured environment file.

Create and activate a virtual environment on Windows:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Edit .env and replace the placeholder secrets with appropriate values.

Leave POSTGRES_HOST empty to use SQLite locally.

Initialize and start the application:

```powershell
python manage.py migrate
python manage.py check
python manage.py runserver 0.0.0.0:9192 --noreload
```

The local application is available at http://localhost:9192.

Protected API operations require an appropriate JWT.

To start the payment consumer, configure RabbitMQ credentials and run:

```powershell
python manage.py consume_payments
```

A reachable RabbitMQ broker is required for this consumer.

## 11. Docker

Build the independent Shipping image:

```powershell
docker build -t mouadboulatar/dsbd-shipping:1.0.0 .
```

Create a local .env file from .env.example and configure its values.

Run the application with local SQLite:

```powershell
docker run --rm --name shipping-service `
    --env-file .env `
    -p 127.0.0.1:9192:9192 `
    mouadboulatar/dsbd-shipping:1.0.0 `
    sh -c "python manage.py migrate --noinput && python manage.py runserver 0.0.0.0:9192 --noreload"
```

The SQLite database in this example is temporary unless persistent
storage is explicitly mounted.

Run the payment consumer using the same image:

```powershell
docker run --rm `
    --env-file .env `
    mouadboulatar/dsbd-shipping:1.0.0 `
    python manage.py consume_payments
```

For distributed operation, the API and consumer must use the same
external PostgreSQL database and reachable broker endpoints.

The release image is intended for Docker Hub publication under:

https://hub.docker.com/r/mouadboulatar/dsbd-shipping

## 12. Automated Tests

The test suite contains 40 automated tests.

| Test category | Tests |
|---|---:|
| Business logic, Kafka and Saga | 12 |
| User JWT security | 8 |
| Internal service security | 20 |
| Total | 40 |

Run the complete suite:

```powershell
python manage.py test shipments.tests shipments.test_security shipments.test_service_security --verbosity=2
```

Or run the suite using Docker:

```powershell
docker run --rm `
    --env-file .env `
    -e POSTGRES_HOST= `
    -e KAFKA_BOOTSTRAP_SERVERS= `
    mouadboulatar/dsbd-shipping:1.0.0 `
    python manage.py test shipments.tests shipments.test_security shipments.test_service_security --verbosity=2
```

All 40 tests passed during the initial independent Docker validation.

The isolated suite uses SQLite and tests application behavior.
It does not replace live broker or certificate-level integration tests.

## 13. Kubernetes Deployment

The repository includes:

- Shipping Deployment.
- Internal HTTP Service.
- Dedicated mTLS Service.
- NGINX mTLS ConfigMap.
- Horizontal Pod Autoscaler.
- PostgreSQL migration Job.
- Historical data import Pod.

The HPA uses a CPU utilization target of 70 percent, with a minimum
of one replica and a maximum of six replicas.

Deployment requires external infrastructure and configuration:

- Kubernetes cluster with metrics-server.
- PostgreSQL Service and shipping_db database.
- Kafka Service and shipping-events topic.
- Shipping application secret.
- Auth JWT signing secret.
- Dedicated Order Service JWT secret.
- Trusted CA and Shipping server TLS secrets.

Apply the migration Job after provisioning the database and secrets.

```powershell
kubectl apply -f kubernetes/lab8/shipping-migrate-job.yaml
kubectl wait --for=condition=complete job/shipping-migrate-lab8 --timeout=180s
```

Apply the Shipping manifests:

```powershell
kubectl apply -f kubernetes/shipping/mtls/configmap.yaml
kubectl apply -f kubernetes/shipping/mtls/service.yaml
kubectl apply -f kubernetes/shipping/service.yaml
kubectl apply -f kubernetes/shipping/deployment.yaml
kubectl apply -f kubernetes/shipping/hpa.yaml
```

Verify deployment status:

```powershell
kubectl rollout status deployment/shipping-deployment
kubectl get pods
kubectl get services
kubectl get hpa
```

These manifests assume that the shared infrastructure has already
been provisioned. They are not a complete standalone cluster installer.

The historical import Pod requires a separately supplied data fixture.
No real database backups or personal delivery data are included.

## 14. Semester Documentation

- [Shipping event contracts](docs/EVENTS.md)
- [LAB8 Auth and Shipping integration](docs/LAB8_AUTH_SHIPPING.md)
- [LAB9 HPA validation](docs/LAB9_HPA_VALIDATION.md)
- [LAB9 JWT validation](docs/LAB9_JWT_VALIDATION.md)
- [LAB9 mTLS validation](docs/LAB9_MTLS_VALIDATION.md)

Historical documents describe the original collective architecture.
Some commands, image tags and repository paths in these documents
refer to the environment used during the semester.

The release commands in this README supersede those historical paths
for independent Shipping Service operation.

## 15. Limitations and Future Improvements

This is an academic microservice implementation.

Potential production improvements include:

- Replace Django runserver with a production application server.
- Implement a Transactional Outbox for reliable event delivery.
- Introduce centralized secret management.
- Automate certificate renewal and rotation.
- Add CI/CD and container vulnerability scanning.
- Introduce distributed tracing and application monitoring.
- Extend end-to-end testing with actual Order and Payment services.
- Provide a dedicated deployment configuration for the payment consumer.

The independent repository does not include the source code of
other business microservices or shared infrastructure components.

---

Developed by Mouad Boulatar as part of the semester Microservices project.

## Integration Contracts

The following documents define the service interfaces
and integration requirements:

| Contract | Description |
|---|---|
| [REST API](docs/API_CONTRACT.md) | Endpoints and shipment lifecycle |
| [Security](docs/SECURITY_CONTRACT.md) | User JWT, technical JWT and mTLS |
| [RabbitMQ](docs/RABBITMQ_CONTRACT.md) | PaymentCompleted, ACK, DLQ and idempotence |
| [Kafka Events](docs/EVENTS.md) | Event schemas and publication behavior |

The actual Order and Payment integrations remain
subject to collective validation.
