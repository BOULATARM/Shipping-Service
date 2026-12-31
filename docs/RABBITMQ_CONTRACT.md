# Shipping Service - RabbitMQ Integration Contract

## 1. Identification

- Consumer: shipping-service
- Expected producer: payments-service
- Contract version: 1.0.0
- Implementation baseline: 8edb566
- Owner: Mouad Boulatar
- Status: consumer implemented and previously tested
  with simulated Payment messages

The actual Payment Service producer must be validated
by its responsible developer.

## 2. Integration purpose

Shipping creates a shipment asynchronously after
receiving a successful payment notification.

The integration uses RabbitMQ rather than a synchronous
shipment creation request from Payment.

## 3. Queue configuration

| Property | Value |
|---|---|
| Main queue | shipping.payment_completed |
| Dead letter queue | shipping.payment_completed.dlq |
| Queue type | Quorum |
| Durable queues | Yes |
| Consumer prefetch | 1 |
| Automatic acknowledgements | Disabled |

The producer and consumer must use compatible queue
declaration properties.

The consumer implementation is the reference for the
current queue declaration and error handling behavior.

## 4. PaymentCompleted message

Example JSON payload:

```json
{
  "event_type": "PaymentCompleted",
  "status": "SUCCESS",
  "order_id": "ORDER-001",
  "address": {
    "name": "Example Customer",
    "address": "Example Street",
    "city": "Casablanca"
  }
}
```

| Field | Expected meaning |
|---|---|
| event_type | PaymentCompleted |
| status | SUCCESS |
| order_id | Unique business order identifier |
| address | Delivery address object |

The address must satisfy the Shipping implementation's
validation rules.

The message uses snake_case field names for event_type
and order_id.

The REST API uses orderId instead.

All example values are synthetic.

## 5. Consumer startup

The consumer runs as a separate process:

```bash
python manage.py consume_payments
```

The same Shipping application image can be used for
the REST process and the consumer process.

Running the REST API alone does not start the
RabbitMQ consumer.

Database migrations must be completed before the
consumer starts.

## 6. Runtime configuration

| Environment variable | Purpose |
|---|---|
| RABBITMQ_HOST | RabbitMQ server |
| RABBITMQ_PORT | RabbitMQ port |
| RABBITMQ_USER | RabbitMQ username |
| RABBITMQ_PASSWORD | RabbitMQ password |

The standard RabbitMQ port is 5672.

Real credentials must be provided through environment
configuration or an appropriate secret manager.

## 7. Message processing

```mermaid
flowchart TD
    A[PaymentCompleted message] --> B[Validate payload]
    B --> C{Valid successful payment?}
    C -->|Yes| D[Atomic shipment get or create]
    D --> E{Shipment already exists?}
    E -->|No| F[Create PREPARING shipment]
    E -->|Yes| G[Keep existing shipment]
    F --> H[Commit transaction]
    G --> H
    H --> I[ACK message]
    C -->|No| J[Publish invalid message to DLQ]
    J --> K[ACK original after successful DLQ handling]
```

Technical failures must not result in acknowledging
an unsuccessfully processed message.

## 8. Idempotence

The order identifier is unique in the Shipping database.

The consumer uses an atomic get_or_create operation.

Repeated successful payment messages for the same
order do not create duplicate shipments.

An existing shipment is preserved rather than reset
to its initial status.

A duplicate message must not produce an additional
ShipmentCreated event.

## 9. Acknowledgement policy

| Processing result | Consumer behavior |
|---|---|
| New shipment committed | ACK |
| Existing shipment detected | ACK |
| Invalid message | DLQ handling before ACK |
| Technical processing failure | No successful ACK |
| DLQ publication failure | No successful ACK |

An unacknowledged message may be redelivered by
RabbitMQ when its channel or connection closes.

The integration must tolerate repeated delivery.

## 10. Kafka side effects

A newly created shipment schedules ShipmentCreated
after the database transaction commits.

The event is published to shipping-events.

Duplicate PaymentCompleted messages do not create
additional shipment creation events.

Kafka publication remains best effort.

Successful RabbitMQ processing does not guarantee
successful Kafka publication.

See [EVENTS.md](EVENTS.md).

## 11. Saga integration

Successful payment notification can initiate the
Shipping step of the proposed distributed Saga.

Shipping supports local compensation through the
PREPARING to CANCELLED transition.

The current technical Order JWT only permits
shipment status retrieval.

The complete Saga compensation protocol, coordinator
and cross-service failure handling remain to be
agreed and validated collectively.

## 12. Data protection

PaymentCompleted contains delivery address information.

The queue must be restricted to authorized producers
and consumers.

Message payloads must not contain:

- Payment card details.
- User passwords.
- OAuth2 client secrets.
- JWT signing keys.
- Unnecessary personal information.

Production deployments should define retention,
access controls and secure transport for both the
main queue and the dead letter queue.

## 13. Integration acceptance criteria

The final Payment-to-Shipping integration must verify:

1. A successful payment creates one shipment.
2. The initial shipment status is PREPARING.
3. Duplicate delivery does not create duplicates.
4. Invalid messages follow the DLQ policy.
5. Technical failures do not acknowledge lost work.
6. ShipmentCreated is scheduled after commit.
7. Payment and Shipping use compatible queue properties.
8. The actual Payment producer sends the agreed schema.
9. The consumer is deployed as a separate running process.

These are collective acceptance criteria, not a claim
that the actual Payment Service has passed them.

## 14. Validation status

The Shipping consumer and local business behavior
were covered by previous automated regression tests.

Controlled Payment messages were used for integration
validation.

The actual Payment producer, final RabbitMQ deployment
and complete distributed Saga require further
collective validation.

## 15. Known limitations

- Exactly-once message delivery is not guaranteed.
- Idempotence is enforced at shipment creation level.
- Transactional Outbox is not implemented.
- End-to-end Payment integration remains pending.
- A complete distributed compensation protocol
  is not implemented.
- The final collective Kubernetes deployment must
  explicitly include the RabbitMQ consumer process.
