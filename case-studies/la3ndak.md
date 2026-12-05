# La3ndak: from an order form to a delivery workflow

[Back to portfolio](../README.md)

**Role:** Founder and full-stack product developer  
**Stack:** Next.js, SQLite  
**Launch:** 150 orders received in 14 days

A customer should be able to order water from a phone. The people fulfilling that order need a different view: administrators need to see what is queued, and delivery staff need to know what to deliver and what has been completed. I built the three interfaces around the same order workflow.

## What I built

- **Customer:** Submit an order through a mobile web interface.
- **Administration:** Review incoming orders and organize them for delivery.
- **Delivery:** See assigned work and record delivery outcomes.

```mermaid
flowchart LR
    C[Customer interface] -->|Submit order| O[Shared order workflow]
    A[Admin interface] <-->|Review and schedule| O
    D[Delivery interface] <-->|Assigned work and outcome| O
    O <-->|Persist state| S[(SQLite)]
```

The diagram shows how the roles relate, not production infrastructure. Using a shared order record avoids having to reconstruct the status from separate interfaces.

## How I tested it

The project had **41 automated tests and 4 end-to-end scenarios**. The most useful check was whether a new order could make it from the customer interface to the people responsible for fulfilling it, with the right status along the way.

For the housing delivery workflow, I also checked the acceptance flow against an anonymized copy of production data. This exercised realistic order states without using customer details in the test material.

The **150-order figure** refers to orders received in the first 14 days. It does not represent revenue or completed deliveries. Product code, customer information, and raw operational records are not public.
