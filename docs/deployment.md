# Payment Service Deployment Guide

## Deployment Architecture

### Production Environment
The Payment Service is deployed in a highly available configuration across multiple availability zones.

```
┌─────────────────┐    ┌─────────────────┐
│   Load Balancer │    │   API Gateway   │
└─────────────────┘    └─────────────────┘
         │                       │
┌─────────────────┐    ┌─────────────────┐
│ Payment Service │    │ Payment Service │
│   Instance 1    │    │   Instance 2    │
└─────────────────┘    └─────────────────┘
         │                       │
┌─────────────────┐    ┌─────────────────┐
│    MongoDB      │    │     Redis       │
│   Replica Set   │    │    Cluster      │
└─────────────────┘    └─────────────────┘
```

## Service Dependencies in Production

### Critical Dependencies (Must be available)
1. **User Service**
   - Health Check: `GET https://user-service.internal/health`
   - Timeout: 5 seconds
   - Retry: 3 attempts
   - Circuit Breaker: Enabled

2. **MongoDB**
   - Connection Pool: 10-50 connections
   - Read Preference: Primary Preferred
   - Write Concern: Majority

3. **Redis**
   - Connection Pool: 5-20 connections
   - Failover: Automatic to replica nodes
   - TTL: Session data (1 hour), Rate limits (5 minutes)

### High Priority Dependencies
1. **Fraud Detection Service**
   - Health Check: `GET https://fraud-detection.internal/health`
   - Fallback: Local rule-based fraud detection
   - SLA: 99.5% availability

2. **Stripe API**
   - Webhook Endpoint: `https://payment-service.com/webhooks/stripe`
   - Retry Policy: Exponential backoff (1s, 2s, 4s, 8s)
   - Rate Limiting: 100 requests/second

### Medium Priority Dependencies
1. **Notification Service**
   - Message Queue: RabbitMQ cluster
   - Dead Letter Queue: Enabled for failed messages
   - Retry: 3 attempts over 24 hours

2. **Analytics Service**
   - Event Streaming: Kafka cluster
   - Partition Strategy: By user ID
   - Retention: 7 days

## Environment Configuration

### Production Environment Variables
```bash
# Service Configuration
NODE_ENV=production
PORT=3000
SERVICE_NAME=payment-service
VERSION=1.2.3

# Database Configuration
MONGODB_URI=mongodb://payment-mongo-cluster:27017/payments
REDIS_URI=redis://payment-redis-cluster:6379

# External Services
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...
PAYPAL_CLIENT_ID=...
PAYPAL_CLIENT_SECRET=...

# Service Dependencies
USER_SERVICE_URL=https://user-service.internal
FRAUD_DETECTION_URL=https://fraud-detection.internal
NOTIFICATION_QUEUE_URL=amqp://rabbitmq-cluster:5672
ANALYTICS_KAFKA_BROKERS=kafka-1:9092,kafka-2:9092,kafka-3:9092

# Security
JWT_SECRET=...
ENCRYPTION_KEY=...

# Monitoring
DATADOG_API_KEY=...
SENTRY_DSN=...
```

### Staging Environment
```bash
# Service Configuration
NODE_ENV=staging
PORT=3000

# Use staging versions of dependencies
USER_SERVICE_URL=https://user-service.staging.internal
FRAUD_DETECTION_URL=https://fraud-detection.staging.internal

# Use Stripe test mode
STRIPE_SECRET_KEY=sk_test_...
```

## Deployment Process

### Pre-deployment Checks
1. **Dependency Health Verification**
   ```bash
   # Check User Service availability
   curl -f https://user-service.internal/health
   
   # Check Fraud Detection Service
   curl -f https://fraud-detection.internal/health
   
   # Verify database connectivity
   npm run db:check
   
   # Test external payment providers
   npm run payment:test
   ```

2. **Integration Tests**
   ```bash
   # Run integration tests against staging
   npm run test:integration:staging
   
   # Test cross-service communication
   npm run test:services
   ```

### Deployment Steps
1. **Blue-Green Deployment**
   - Deploy to green environment
   - Run health checks including dependency verification
   - Switch traffic gradually (10%, 50%, 100%)
   - Monitor error rates and dependency response times

2. **Database Migrations**
   ```bash
   # Run migrations (if any)
   npm run migrate:up
   
   # Verify data integrity
   npm run db:verify
   ```

3. **Service Registration**
   - Register with service discovery
   - Update load balancer configuration
   - Verify service mesh connectivity

### Post-deployment Verification
1. **Health Check Verification**
   ```bash
   # Service health
   curl https://payment-service.com/health
   
   # Dependency health
   curl https://payment-service.com/health/dependencies
   ```

2. **Integration Verification**
   ```bash
   # Test User Service integration
   curl -H "Authorization: Bearer $TEST_TOKEN" \
        https://payment-service.com/api/v1/users/test123/subscription
   
   # Test payment processing
   npm run test:payment:live
   ```

## Monitoring and Alerting

### Service Metrics
- Request rate and response times
- Error rates by endpoint
- **User Service** integration metrics
- **Fraud Detection** response times
- Payment provider success rates

### Dependency Monitoring
```yaml
alerts:
  - name: UserServiceDown
    condition: user_service_health == 0
    severity: critical
    action: page_oncall
    
  - name: FraudDetectionSlow
    condition: fraud_detection_response_time > 2s
    severity: warning
    action: enable_fallback
    
  - name: PaymentProviderErrors
    condition: stripe_error_rate > 5%
    severity: high
    action: switch_to_backup_provider
```

### Dashboard Metrics
- Service dependency map with health status
- **User Service** call success rate and latency
- **Fraud Detection Service** performance metrics
- Payment processing funnel with drop-off points
- Cross-service transaction traces

## Disaster Recovery

### Service Failure Scenarios

1. **User Service Unavailable**
   - Impact: Cannot validate users for new payments
   - Mitigation: Use cached user data for existing customers
   - Recovery: Automatic retry with circuit breaker

2. **Fraud Detection Service Down**
   - Impact: Reduced fraud protection
   - Mitigation: Activate rule-based fraud detection
   - Recovery: Manual review of flagged transactions

3. **Payment Provider Outage**
   - Impact: Cannot process new payments
   - Mitigation: Switch to backup payment provider
   - Recovery: Process queued payments when service recovers

### Data Recovery
- MongoDB replica set with automatic failover
- Redis cluster with data persistence
- Payment transaction logs backed up to S3
- Cross-service transaction correlation for audit trails