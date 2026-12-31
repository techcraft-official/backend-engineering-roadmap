# Backend Interview Scenarios

[Tiếng Việt](README.md)

Answer in 90 seconds before revealing the rubric.

Award one point each for a hypothesis, a measurement and a verification step. Maximum three per answer.

## 01 · p99 looks fine. What would you measure?

<details><summary>Reveal the rubric</summary>

Count slow requests by endpoint. Trace a slow one and separate pool wait from SQL time. Explain how an average can hide the incident.

</details>

[Try the related exercise](https://techcraft-official.github.io/awesome-engineering/repo/devops-exercises/en/?utm_source=github&utm_medium=referral&utm_campaign=backend-interview-scenarios)

## 02 · A payment times out. Retry immediately?

<details><summary>Reveal the rubric</summary>

Distinguish unknown from failed. Reconcile using the same ID, use an idempotency key and reject changed payloads. Test a lost reply after commit.

</details>

[Try the related exercise](https://techcraft-official.github.io/awesome-engineering/repo/system-design-101/en/?utm_source=github&utm_medium=referral&utm_campaign=backend-interview-scenarios)
[Payment System Design · From Checkout to Reconciliation (English)](https://dub.sh/payment-udemy-en)

## 03 · All keys expire together. Add Redis capacity?

<details><summary>Reveal the rubric</summary>

Separate many keys from one hot key. Measure origin calls. Stagger expirations across keys and coalesce fills per key. Include a failing fill.

</details>

[Try the related exercise](https://techcraft-official.github.io/awesome-engineering/repo/awesome-redis/en/?utm_source=github&utm_medium=referral&utm_campaign=backend-interview-scenarios)

## 04 · A queue grows. How many workers?

<details><summary>Reveal the rubric</summary>

Compare arrivals with service per second. Allow excess capacity to drain backlog. Check database limits and oldest-job age before scaling.

</details>

[Try the related exercise](https://techcraft-official.github.io/awesome-engineering/repo/awesome-scalability/en/?utm_source=github&utm_medium=referral&utm_campaign=backend-interview-scenarios)

## 05 · Where does a deploy drop requests?

<details><summary>Reveal the rubric</summary>

Correlate routing removal, SIGTERM, commit and response by request ID. Test a request longer than the shutdown grace period.

</details>

[Try the related exercise](https://techcraft-official.github.io/awesome-engineering/repo/nodebestpractices/en/?utm_source=github&utm_medium=referral&utm_campaign=backend-interview-scenarios)

## 06 · A query slowed overnight. Where do you start?

<details><summary>Reveal the rubric</summary>

Compare parameters, data volume, plans, estimated and actual rows. Check lock waits before proposing an index.

</details>

[Try the related exercise](https://techcraft-official.github.io/awesome-engineering/repo/awesome-mysql/en/?utm_source=github&utm_medium=referral&utm_campaign=backend-interview-scenarios)

---

[Suggest a reproducible example](https://github.com/techcraft-official/backend-engineering-roadmap/issues/new) · [Star the repository to save it](https://github.com/techcraft-official/backend-engineering-roadmap)
