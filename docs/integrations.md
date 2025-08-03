# Payment Service Integrations

## Service Integration Architecture

### Synchronous Integrations

#### User Service Integration
**Direction**: Bidirectional
**Protocol**: HTTP/REST
**Authentication**: JWT tokens

**Outbound Calls (Payment → User):**
- `GET /api/v1/users/{userId}` - Validate user before processing payment
- `PUT /api/v1/users/{userId}/tier` - Update user tier after subscription change

**Inbound Calls (User → Payment):**
- `GET /api/v1/users/{userId}/subscription` - Get current subscription status
- `GET /api/v1/users/{userId}/payment-methods` - List saved payment methods
- `GET /api/v1/users/{userId}/payment-history` - Get payment transaction history

**Error Handling:**
- Timeout: 5 seconds
- Retry: 3 attempts with exponential backoff
- Circuit Breaker: Open after 5 consecutive failures
- Fallback: Use cached user data for non-critical operations

#### Fraud Detection Service Integration
**Direction**: Outbound
**Protocol**: HTTP/REST
**Real-time**: Yes (blocking payment processing)

**API Calls:**
- `POST /api/v1/fraud/analyze` - Analyze transaction for fraud risk
- `GET /api/v1/fraud/user-risk/{userId}` - Get user risk profile

**Integration Flow:**
1. Payment request received
2. Call Fraud Detection Service with transaction details
3. If risk score > threshold, require additional verification
4. If service unavailable, use local rule-based checks

### Asynchronous Integrations

#### Notification Service Integration
**Direction**: Outbound
**Protocol**: RabbitMQ
**Queue**: `payment.notifications`

**Message Types:**
```json
{
  "type": "payment.completed",
  "userId": "user123",
  "paymentId": "pay_456",
  "amount": 29.99,
  "currency": "USD",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

**Events Published:**
- `payment.completed` - Successful payment processed
- `payment.failed` - Payment processing failed
- `subscription.created` - New subscription activated
- `subscription.renewed` - Subscription automatically renewed
- `subscription.cancelled` - Subscription cancelled
- `subscription.expiring` - Subscription expires in 7 days
- `refund.processed` - Refund completed

#### Analytics Service Integration
**Direction**: Outbound
**Protocol**: Apache Kafka
**Topic**: `payment.events`

**Event Schema:**
```json
{
  "eventType": "payment_completed",
  "userId": "user123",
  "paymentId": "pay_456",
  "amount": 29.99,
  "currency": "USD",
  "paymentMethod": "card",
  "subscriptionId": "sub_789",
  "metadata": {
    "source": "web",
    "campaign": "summer_promo"
  },
  "timestamp": "2024-01-15T10:30:00Z"
}
```

#### Order Service Integration
**Direction**: Outbound
**Protocol**: Webhook + Message Queue
**Delivery**: At-least-once guarantee

**Webhook Events:**
- Payment confirmation for order fulfillment
- Subscription activation for digital products
- Refund notifications for order cancellation

**Message Queue Events:**
- Order payment status updates
- Subscription-based product access changes

## External Service Integrations

### Stripe Integration
**Purpose**: Primary payment processing
**API Version**: 2023-10-16
**Webhooks**: Enabled for real-time event processing

**Key Operations:**
- Payment Intent creation and confirmation
- Subscription management
- Customer and payment method storage
- Webhook event processing

**Webhook Events Handled:**
- `payment_intent.succeeded`
- `payment_intent.payment_failed`
- `customer.subscription.created`
- `customer.subscription.updated`
- `customer.subscription.deleted`
- `invoice.payment_succeeded`
- `invoice.payment_failed`

### PayPal Integration
**Purpose**: Alternative payment method
**API**: REST API v2
**Sandbox**: Enabled for testing

**Operations:**
- Order creation and capture
- Subscription billing agreements
- Refund processing

## Data Synchronization

### User Data Consistency
**Challenge**: Keeping user payment data in sync with User Service
**Solution**: Event-driven updates with eventual consistency

**Sync Events:**
1. User profile updates → Update payment customer data
2. User deletion → Archive payment data (compliance)
3. User tier changes → Update subscription features

### Payment State Management
**Challenge**: Maintaining payment state across service boundaries
**Solution**: Saga pattern for distributed transactions

**Payment Processing Saga:**
1. Validate user (User Service)
2. Check fraud risk (Fraud Detection Service)
3. Process payment (Stripe/PayPal)
4. Update user tier (User Service)
5. Send notifications (Notification Service)
6. Record analytics (Analytics Service)

**Compensation Actions:**
- Payment failure → Revert user tier changes
- Service timeout → Retry with idempotency
- Partial failure → Manual reconciliation

## Monitoring and Health Checks

### Dependency Health Monitoring
**Endpoint**: `GET /api/v1/health/dependencies`

**Response:**
```json
{
  "status": "healthy",
  "dependencies": {
    "user-service": {
      "status": "healthy",
      "responseTime": "45ms",
      "lastCheck": "2024-01-15T10:30:00Z"
    },
    "fraud-detection": {
      "status": "degraded",
      "responseTime": "2.1s",
      "lastCheck": "2024-01-15T10:30:00Z",
      "fallback": "rule-based-detection"
    },
    "stripe": {
      "status": "healthy",
      "responseTime": "120ms",
      "lastCheck": "2024-01-15T10:30:00Z"
    }
  }
}
```

### Integration Metrics
- **User Service** call success rate and latency
- **Fraud Detection** response times and accuracy
- **Notification Service** message delivery rates
- **Analytics Service** event publishing success
- External payment provider success rates