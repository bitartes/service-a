# Payment Service

A microservice for payment processing, subscription management, and billing operations.

## Quick Start

```bash
npm install
npm run dev
```

## Documentation

See the `/docs` folder for detailed documentation:
- [Service Overview](./docs/README.md)
- [Service Integrations](./docs/integrations.md)
- [Deployment Guide](./docs/deployment.md)

## Dependencies

This service integrates with:
- User Service (for user validation and tier management)
- Fraud Detection Service (for transaction security)
- Notification Service (for payment confirmations)
- Analytics Service (for revenue tracking)

## Environment Variables

Copy `.env.example` to `.env` and configure:
- `STRIPE_SECRET_KEY`
- `PAYPAL_CLIENT_ID`
- `MONGODB_URI`
- `USER_SERVICE_URL`
- `FRAUD_DETECTION_URL`