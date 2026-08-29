[← J0UH profile](https://github.com/J0UH)

<p align="center">
  <img src="assets/hero.webp" alt="Two institutional frames share a direct channel and a separate reconciliation loop" width="100%" />
</p>

# Open finance and payments

Payments have been a long-running part of my work, from merchant onboarding and bank authorisation to APIs, webhooks, transaction state, reconciliation, support, and the product surfaces around them. Moving money is only the centre of the diagram. The operating system around it is what makes the product usable.

## The engineering problem

A payment crosses organisations and asynchronous systems that do not share one clock. The product has to remain understandable when consent is abandoned, a webhook is delayed, a bank returns an unexpected state, or an operator needs evidence weeks later.

## Systems and project pages

| Project | What it covers |
| --- | --- |
| [Direct bank payments for merchants](https://github.com/J0UH/open-finance-platform) | Account-to-account checkout for ecommerce, apps, and merchant hardware, with bank authorisation, payment status, and reconciliation. |
| [Wallet and integration SDK](https://github.com/J0UH/wallet-integration-sdk) | Reusable wallet and payment integration surfaces across apps, networks, and providers. |

## How the pieces fit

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

## Principles that carry across the work

- Use one payment-state language across APIs, webhooks, and interfaces.
- Treat idempotency and replay as product guarantees.
- Design credentials for revocation and environment separation.
- Keep support evidence close to the transaction.
- Make the common integration short without hiding real states.

<sub>Public overview only. Source code, customer data, credentials, and private operating details are not included.</sub>

## Talk through a similar problem

Working on something similar? [Tell me about it](mailto:ju@jomena.group?subject=Open%20finance%20and%20payments).
