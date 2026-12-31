# Shipping Service - Security Contract

## 1. Identification

- Service: shipping-service
- Contract version: 1.0.0
- Implementation baseline: 8edb566
- Owner: Mouad Boulatar

## 2. Security architecture

Shipping distinguishes two authentication mechanisms:

1. User JWT authentication issued by Auth Service.
2. Technical Order Service authentication using
   mTLS and a dedicated service JWT.

The two mechanisms use separate signing keys and
different authorization rules.

## 3. User JWT authentication

| Property | Value |
|---|---|
| Issuing service | Auth Service |
| Algorithm | HS256 |
| Token type | Bearer |
| Verification configuration | JWT_SECRET_KEY |
| Required claims | sub, role, iat, exp |
| Authorized role | ADMIN |

Example authorization header:

```http
Authorization: Bearer <user-jwt>
```

Example JWT payload:

```json
{
  "sub": "<user-uuid>",
  "role": "ADMIN",
  "iat": 1798675200,
  "exp": 1798678800
}
```

The timestamps are illustrative.

Shipping validates user JWTs locally.

The JWT_SECRET_KEY value must match the raw signing key
used by Auth Service.

The Shipping Django application secret is separate from
the Auth JWT verification configuration.

## 4. Default authorization

Django REST Framework uses:

- shipments.authentication.JWTAuthentication
- shipments.authentication.IsShippingAdmin

These defaults protect the administrative REST endpoints.

The order lookup endpoint has a dedicated authentication
and authorization path for the technical Order identity.

| Identity | Administrative endpoints | Order lookup |
|---|---|---|
| ADMIN user | Allowed | Full shipment |
| CUSTOMER user | Denied | Denied |
| Authorized Order Service | Denied | Minimal response |
| Unauthenticated caller | Denied | Denied |

Missing, invalid or expired user JWTs return HTTP 401.

Authenticated users without the required role receive
HTTP 403.

## 5. Technical Order Service interface

Endpoint:

GET https://shipping-mtls-service:9443/api/shipments/order/{order_id}

Both of the following are required:

- A valid client certificate accepted by the mTLS proxy.
- A valid technical JWT issued for the Order identity.

A valid certificate alone is insufficient.

A valid technical JWT alone is insufficient.

## 6. Technical JWT header

```json
{
  "alg": "HS256",
  "typ": "service+jwt"
}
```

## 7. Technical JWT payload

```json
{
  "iss": "order-service",
  "sub": "order-service",
  "aud": "shipping-service",
  "scope": "shipping:status:read",
  "iat": 1798675200,
  "exp": 1798675260
}
```

The timestamps are illustrative.

| Claim or property | Requirement |
|---|---|
| alg | HS256 |
| typ | service+jwt |
| iss | order-service |
| sub | order-service |
| aud | shipping-service |
| scope | shipping:status:read |
| iat | Integer timestamp |
| exp | Integer timestamp |
| Lifetime | Positive and no more than 60 seconds |
| Signing configuration | ORDER_SERVICE_JWT_SECRET |

The technical signing key must not reuse the user JWT
signing key.

## 8. mTLS requirements

| Property | Requirement |
|---|---|
| Transport | HTTPS |
| Kubernetes service | shipping-mtls-service |
| Port | 9443 |
| TLS versions | TLS 1.2 and TLS 1.3 |
| Client certificate | Required |
| Trusted issuer | LAB9 trusted CA |
| Authorized client identity | CN=order-service |

The Order client must verify the Shipping server
certificate and hostname.

The NGINX sidecar validates the client certificate and
authorized identity before forwarding requests.

The application trusts the verified identity information
provided by its controlled proxy path.

Externally supplied identity headers must not bypass
the proxy's certificate verification.

## 9. Network isolation

In the Kubernetes deployment:

- Django listens on 127.0.0.1:9192.
- The NGINX HTTP proxy listens on port 9080.
- The NGINX mTLS proxy listens on port 9443.
- The ordinary Kubernetes REST service maps port 9192
  to the NGINX HTTP proxy on port 9080.
- The technical Order interface uses the dedicated
  HTTPS mTLS service.

The application listener is not intended to be directly
accessible from other pods.

## 10. Least privilege

The Order Service technical identity may only retrieve
shipment status by order identifier.

Example response:

```json
{
  "orderId": "ORDER-001",
  "status": "SHIPPED"
}
```

The technical identity cannot:

- List all shipments.
- Create shipments.
- Modify shipment status.
- Cancel shipments.
- Retrieve delivery addresses.
- Retrieve recipient names.

The local cancellation operation currently requires
the administrative authorization path.

A dedicated Saga compensation identity is not part
of the validated technical Order contract.

## 11. Security failures

| Condition | Expected behavior |
|---|---|
| Missing or invalid user JWT | HTTP 401 |
| Valid CUSTOMER JWT on ADMIN endpoint | HTTP 403 |
| Missing or invalid technical JWT | HTTP 401 |
| Invalid technical claims or scope | Access denied |
| Missing or untrusted client certificate | Rejected by TLS proxy |
| Unauthorized certificate identity | HTTP 403 |
| Technical JWT on ordinary HTTP path | Access denied |
| Direct remote access to Django listener | Connection refused or unavailable |

TLS and proxy errors may occur before the application
receives the request.

## 12. Secret management

| Configuration | Purpose |
|---|---|
| DJANGO_SECRET_KEY | Shipping application secret |
| JWT_SECRET_KEY | User JWT verification |
| ORDER_SERVICE_JWT_SECRET | Technical Order JWT verification |
| POSTGRES_PASSWORD | Database authentication |
| RABBITMQ_USER | RabbitMQ authentication |
| RABBITMQ_PASSWORD | RabbitMQ authentication |

Kubernetes references:

| Secret | Purpose |
|---|---|
| shipping-secret | Shipping Django secret |
| auth-secret | Shared user JWT verification key |
| order-shipping-jwt-secret | Technical JWT key |
| postgres-secret | Database password |
| shipping-mtls-server | Server certificate and private key |
| lab9-mtls-ca | Trusted CA material |

Credentials, private keys and live tokens must not be
committed to Git or included in documentation examples.

## 13. Validation evidence

Previous automated tests:

- User JWT: 8/8.
- Technical JWT and mTLS authentication: 20/20.

The LAB9 network validation also exercised certificate
verification, identity restrictions and direct listener
isolation.

The actual Order Service was represented by controlled
test clients during the security validation.

The real Order integration requires separate validation.

## 14. Known limitations

- HS256 requires secure distribution of shared keys.
- The actual Order Service integration is pending.
- Automated certificate rotation is not implemented.
- The technical Order identity cannot perform Saga
  cancellation.
- Ordinary user REST traffic inside the lab uses HTTP.
- Production-grade transport and infrastructure
  hardening remain future improvements.
