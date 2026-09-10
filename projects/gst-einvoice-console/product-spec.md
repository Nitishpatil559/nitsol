# Product Specification — GST e-Invoice Console

## Problem
B2B invoice operations require reliable taxpayer verification, accurate tax values, IRN creation, and controlled cancellation. Users need clear validation states and traceability rather than opaque API responses.

## Primary users
- Accounts / billing executive
- Finance manager
- GST / compliance operator

## Workflow
1. Enter buyer GSTIN.
2. Validate GSTIN through the configured verification service.
3. On success, populate taxpayer identity details and unlock invoice submission.
4. Prepare B2B invoice and calculate taxable value, CGST, SGST/IGST, discount, other charges, round-off, and total.
5. Submit to IRN service.
6. Store IRN, acknowledgement number/date, and response status.
7. If cancellation is required, capture reason and transition IRN to Cancelled.
8. Write an audit event for each lifecycle action.

## Business rules
- GSTIN must be 15 characters and pass format validation.
- A failed GSTIN verification blocks IRN generation.
- Only a Generated IRN can be cancelled.
- A Cancelled IRN cannot be cancelled again.
- Cancellation requires a reason.
- Every verification, generation, and cancellation should be auditable.

## API contracts
- `POST /_api/verify-gstin`
- `POST /_api/create-irn`
- `POST /_api/cancel-irn`

## Product KPIs
- GSTIN verification success rate
- IRN generation success rate
- Cancellation rate
- API response latency
- Invoice value processed
- Validation error rate

## Edge cases
- Invalid GSTIN
- API timeout / service failure
- Duplicate invoice number
- IRN generation attempted before verification
- IRN not found during cancellation
- Duplicate cancellation
- Invalid cancellation reason
