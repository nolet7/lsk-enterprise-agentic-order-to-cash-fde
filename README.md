# LSK Enterprise Agentic Order-to-Cash FDE

## Release evidence

Review the [runtime source](https://github.com/nolet7/lsk-enterprise-agentic-order-to-cash-fde/tree/production) and [validation entry point](https://github.com/nolet7/lsk-enterprise-agentic-order-to-cash-fde/blob/production/.github/workflows/ci.yml).

Seven local API tests passed. The PostgreSQL concurrency test was skipped in the local run. The existing CI defines a PostgreSQL job.

Verify concurrent approvals and idempotent writes against PostgreSQL, validate GKE inputs and image provenance, and rehearse restore and rollback with synthetic ERP fixtures.

Synthetic wholesale distributor; no manufacturing or real customer data.
Branches: main charter; poc working legacy-first service + AI; pilot security/evaluation additions; production GKE infrastructure templates, not deployed.
See docs/SETUP.md. No model may invent price, inventory, invoice state or confirmed order. Server policies gate tool use and writes.