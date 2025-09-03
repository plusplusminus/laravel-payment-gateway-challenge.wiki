# Laravel Payment Gateway Integration Challenge

## Overview

Welcome to the PlusPlusMinus technical challenge! 
This challenge is designed to assess your ability to design and implement a payment gateway integration system using Laravel.

### What We're Looking For
- Clean, maintainable code
- Thoughtful architecture decisions
- Effective problem-solving approaches
- Clear documentation
- Testing strategy
- Communication skills

### After Submission
1. Send your code repository link to admin@plusplusminus.co.za + melissa@plusplusminus.co.za
2. We'll review your submission
3. You'll be invited to a 45-minute discussion where you'll:
   - Walk us through your solution
   - Explain your technical decisions
   - Discuss potential improvements
   - Share your experience with the challenge

### Important Notes
- Feel free to use any additional libraries or tools you're comfortable with
- Focus on quality over quantity
- Don't hesitate to make practical compromises, but document your decisions
- Reach out if you have any questions at admin@plusplusminus.co.za + melissa@plusplusminus.co.za

### Submission Timeline
- You can choose how much time you (can/want to) spend on this challenge - we understand that you have an existing position and other commitments also
- Please communicate the expected timeline as soon as you are ready
- Let us know if you need any accommodations or have scheduling constraints

## Code Challenge

You will be building a mini payment gateway integration that handles payment processing through an external provider. We've provided mock responses to simulate the gateway behaviour, allowing you to focus on the integration architecture and business logic.

Your task is to create a Laravel application that provides a payment processing service with the following capabilities:

### Core Requirements

#### 1. Payment Provider Adapter Interface
Design and implement an adapter pattern for payment gateway integration:
- Create an abstract interface defining payment operations (authorise, capture, void, refund)
- Implement a concrete adapter for the mock payment gateway
- Ensure the design allows for easy addition of new payment providers

#### 2. Mock Payment Gateway Integration
Integrate with our mock payment gateway by implementing mock responses within your adapter (no separate service required):
- Process payment authorisation requests
- Capture authorised payments
- Handle void and refund operations
- Parse and handle gateway responses appropriately
- Return the appropriate JSON responses based on amount patterns within your adapter code

#### 3. Webhook Processing
Implement webhook endpoints to receive payment status updates:
- Verify webhook signatures for security
- Process status updates (payment completed, failed, refunded)
- Handle out-of-order webhook delivery gracefully
- Update payment records based on webhook data

#### 4. Payment State Management
Implement robust payment state management (document your approach and reasoning)"
- Track states: pending, authorised, captured, partially_refunded, voided, refunded, failed
- Validate state transitions (e.g., cannot capture a voided payment)
- Store state history for audit purposes
- Handle partial refunds (multiple partial refunds allowed until fully refunded)

#### 5. Retry Logic
Implement an intelligent retry mechanism for failed requests:
- Intelligent backoff strategy (document your chosen approach)
- Maximum retry limits
- Different retry strategies for different failure types
- Store retry attempts for debugging

#### 6. Idempotency
Ensure payment operations are idempotent:
- Implement idempotency keys for payment requests
- Prevent duplicate charges
- Handle concurrent requests safely
- Return consistent responses for repeated requests

### API Endpoints to Implement

```
POST   /api/payments                 - Create a new payment (authorise)
POST   /api/payments/{id}/capture    - Capture an authorized payment
POST   /api/payments/{id}/void       - Void an authorized payment
POST   /api/payments/{id}/refund     - Refund a captured payment
GET    /api/payments/{id}            - Get payment details and history
POST   /api/webhooks/payment-status  - Receive webhook notifications
```

### Technical Requirements

1. **Laravel Version**: Use Laravel 10.x or 11.x
2. **Database**: Choose your preferred database system and document your choice with reasoning in your README
3. **Testing**: Implement comprehensive testing strategy (document your approach and coverage decisions)
4. **Validation**: Implement proper request validation
5. **Error Handling**: Implement comprehensive error handling with appropriate HTTP status codes
6. **Security**: Never store sensitive card data; use tokens only

### Mock Gateway Responses

We've provided mock gateway responses in the `/mock-gateway` directory:
- `authorise-success.json`
- `authorise-failure.json`
- `capture-success.json`
- `webhook-payload.json`
- etc.

Your adapter should simulate these responses based on the payment amount:
- Amounts ending in .99 should return authorise-failure.json
- Amounts ending in .77 should simulate a timeout exception (for retry logic testing)
- All other amounts should return authorise-success.json
- Apply similar logic for capture/void/refund operations

### Database Schema Considerations

Your database should track:
- Payments (id, amount, currency, state, gateway_reference, idempotency_key)
- Payment state transitions
- Webhook events received
- Retry attempts
- Any other data you deem necessary

## Evaluation Criteria

Your submission will be evaluated on:

1. **Code Quality**
   - Clean, readable, and maintainable code
   - Proper use of Laravel conventions
   - SOLID principles application

2. **Architecture**
   - Adapter pattern implementation
   - Service layer design
   - Separation of concerns

3. **Business Logic**
   - Correct state management
   - Proper retry implementation
   - Idempotency handling

4. **Testing**
   - Test coverage of critical paths
   - Edge case handling
   - Mock usage for external dependencies

5. **Error Handling**
   - Graceful failure handling
   - Meaningful error messages
   - Proper logging

6. **Security**
   - Webhook signature verification
   - No sensitive data storage
   - SQL injection prevention

## Bonus Points

If you have extra time, consider adding:
- API documentation (OpenAPI/Swagger)
- Rate limiting
- Distributed locking for idempotency
- Metrics/monitoring hooks
- Docker setup
- Event sourcing for payment history
- Advanced webhook retry queue

## Getting Started
1. Create a new private repository
2. Build your solution (mock JSON response files will be provided separately)"
3. Add a comprehensive README
4. Share repository access with [GitHub username/email]

## For Candidates: Frequently Asked Questions

**Q: Can I use additional libraries or tools not mentioned?**
A: Yes, feel free to use any tools you're comfortable with. Just document your choices.

**Q: What if I don't complete all features?**
A: Focus on quality over quantity. It's better to have fewer well-implemented features than many incomplete ones.

**Q: Can I reach out for clarification?**
A: Absolutely! Email admin@plusplusminus.co.za with any questions.

**Q: What if I need more time?**
A: Let us know if you need accommodations or have scheduling constraints. We're flexible.

## Mock Gateway Documentation

### Authorisation Request
```json
POST /gateway/authorise
{
  "amount": 100.00,
  "currency": "USD",
  "token": "tok_xxxxx"
}
```

### Authorisation Response (Success)
```json
{
  "status": "success",
  "transaction_id": "txn_abc123",
  "authorization_code": "auth_xyz789",
  "state": "authorised"
}
```

### Webhook Payload Example
```json
{
  "event": "payment.captured",
  "transaction_id": "txn_abc123",
  "amount": 100.00,
  "timestamp": "2025-09-01T10:00:00Z",
  "signature": "sha256_signature_here"
}
```

```Calculate signature using HMAC-SHA256:
- Secret: 'test-webhook-secret'
- Payload: raw JSON body
- Header format: 'sha256=' + hex-encoded hash
- Example: 'sha256=a8b7c6d5e4f3...'
```

If you have any further questions about the challenge, please don't hesitate to reach out. We're looking forward to seeing your solution!

Good luck!