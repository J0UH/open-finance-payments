[← J0UH profile](https://github.com/J0UH)

# Open finance and payments

The work around a direct bank payment: onboarding, authorisation, delivery, reconciliation, and the people who need to understand it.

<img src="assets/hero-v2.webp" alt="Open finance and payments illustrated as a crafted architectural model, with exposed sketch and structural framing" width="100%" />

The customer sees a payment. The merchant sees an order that needs a result. The bank has its own states and timing, and support may need to reconstruct what happened much later.

Payments have been a continuing part of my work because those perspectives all have to meet. A good integration makes the common journey short while still giving people an honest account of a delay or failure.

## The part after authorisation

A customer may leave the bank journey unfinished. A callback may arrive late. A merchant may need an event delivered again. These are ordinary parts of the operating problem.

I focus on a shared language for payment state across the API, merchant events, and interface. The transaction should carry enough evidence for an operator to help without searching through unrelated logs.

Credentials, revocation, and separate test environments belong in the product design too. They shape whether someone can integrate, operate, and eventually change the service with confidence. The merchant-payment and wallet pages describe those parts in more detail.

<details>
<summary>A closer look at the technical flow</summary>

```mermaid
flowchart TD
accTitle: Open finance and payments
accDescr: Merchant intent passes through bank consent into a durable payment event. Webhook delivery and settlement remain separate, and disagreements move to operator reconciliation.
    merchant["Merchant intent"] --> api["Payment API"]
    api --> consent{"Bank consent succeeds?"}
    consent -->|No| status["Explicit pending or failed state"]
    consent -->|Yes| event["Durable payment event"]
    event --> delivery["Merchant webhook delivery"]
    delivery --> reconcile{"Payment state agrees?"}
    reconcile -->|No| operations["Operator reconciliation"]
    reconcile -->|Yes| settled["Settlement record"]
    operations --> event
```

</details>

## Explore the projects

- [Direct bank payments for merchants](https://github.com/J0UH/open-finance-platform): Account-to-account checkout for ecommerce, apps, and merchant hardware, with bank authorisation, payment status, and reconciliation.
- [Wallet and integration SDK](https://github.com/J0UH/wallet-integration-sdk): Reusable wallet and payment integration surfaces across apps, networks, and providers.

Working on a similar problem? [Tell me what you are building](mailto:ju@jomena.group?subject=Open%20finance%20and%20payments).

*This is a public account of the work. Source code and private operating details are not included in this repository.*
