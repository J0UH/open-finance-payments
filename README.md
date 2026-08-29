<p align="center">
  <img src="assets/hero.png" alt="Open finance and payments system illustration" width="100%" />
</p>

# Open finance and payments

Payments have been a long-running part of my work, from merchant onboarding and bank authorisation to APIs, webhooks, transaction state, reconciliation, support, and the product surfaces around them. Moving money is only the centre of the diagram. The operating system around it is what makes the product usable.

[Reach out](mailto:ju@jomena.group?subject=Discuss%20Open%20finance%20and%20payments) | [Book a technical call](mailto:ju@jomena.group?subject=Book%20a%20technical%20call%20about%20Open%20finance%20and%20payments)

## The engineering problem

A payment crosses organisations and asynchronous systems that do not share one clock. The product has to remain understandable when consent is abandoned, a webhook is delayed, a bank returns an unexpected state, or an operator needs evidence weeks later.

## Systems and project pages

| Project | What it covers |
| --- | --- |
| [Open finance platform](https://github.com/J0UH/open-finance-platform) | Bank-to-bank payments, merchant onboarding, webhooks, reconciliation, and operator tooling. |
| [Wallet and integration SDK](https://github.com/J0UH/wallet-integration-sdk) | Reusable wallet and payment integration surfaces across apps, networks, and providers. |

## How the pieces fit

```mermaid
flowchart LR
    n0["Merchant"]
    n1["Payment API"]
    n2["Consent and bank"]
    n3["Events"]
    n4["Settlement record"]
    n5["Operations"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
```

## Principles that carry across the work

- Use one payment-state language across APIs, webhooks, and interfaces.
- Treat idempotency and replay as product guarantees.
- Design credentials for revocation and environment separation.
- Keep support evidence close to the transaction.
- Make the common integration short without hiding real states.

<sub>Built under the Aryze umbrella. The underlying source and company IP remain private and owned by Aryze. Delivery involved people across engineering, product, operations, compliance, and design. Open-source foundations retain their original attribution and licences.</sub>

## Talk through a similar problem

[Tell me what you are building](mailto:ju@jomena.group?subject=I%20am%20building%20something%20in%20Open%20finance%20and%20payments) or [book a technical call](mailto:ju@jomena.group?subject=Book%20a%20technical%20call%20about%20Open%20finance%20and%20payments). A fuller portfolio site is in preparation.
