# Commerce API Diagnostics Workflow

> Helps support and operations teams move from "why is this order/SKU failing?" to scoped API evidence without unsafe write actions.

![Status](https://img.shields.io/badge/status-product_workflow-2ea44f)
![Domain](https://img.shields.io/badge/domain-commerce_operations-0969da)
![Stack](https://img.shields.io/badge/stack-python_%7C_commerce_rest_%7C_oauth1-6f42c1)

A read-only operational diagnostics toolkit for commerce REST APIs. It is built for support, operations, and analytics teams that need fast evidence around products, inventory, orders, customers, coupons, carts, and export status.

## Product Impact

Commerce incidents often start with a simple question: "Why can this SKU not be purchased?" or "Was this order exported?" Answering safely requires joining operational context across store views, stock scopes, order attributes, and integration fields. This workflow packages those investigations into repeatable commands.

| Business value | Technical value |
| --- | --- |
| Faster incident triage for commerce operations | Read-only REST clients and diagnostic commands |
| Clear evidence for support and fulfillment teams | Endpoint-level outputs with scoped filters |
| Lower risk of accidental writes | Default read-only posture and explicit command boundaries |
| Better handling of custom integrations | Extension attribute discovery and export-field playbooks |

## What It Can Do

- Test API access and environment configuration.
- Diagnose SKU status, salable inventory, and stock by website.
- Investigate order export status across ERP and fulfillment systems.
- Find recent orders, abandoned carts, refunds, discounts, and invoiced-not-shipped cases.
- Check customer status and coupon validity.
- Run raw read-only REST calls for advanced troubleshooting.

## Functional Flow

```mermaid
flowchart LR
    A["Operational question"] --> B["Identify entity and scope"]
    B --> C["Verify API access"]
    C --> D["Query narrow REST endpoint"]
    D --> E["Inspect custom fields"]
    E --> F["Return evidence and caveats"]
```

## Code And Installation

```text
.
|-- SKILL.md
|-- agents/openai.yaml
|-- references/
|   |-- custom-fields.md
|   |-- environment.md
|   `-- query-playbooks.md
`-- scripts/
    |-- magento_call.py
    |-- magento_client.py
    `-- magento_diag.py
```

## Example Commands

```bash
python3 scripts/magento_diag.py access-test
python3 scripts/magento_diag.py product-status --sku 12345
python3 scripts/magento_diag.py inventory --sku 12345
python3 scripts/magento_diag.py order-export-status --increment-id 100012345 --system erp
python3 scripts/magento_diag.py abandoned-carts --hours 24
python3 scripts/magento_call.py GET /V1/store/websites
```

## Design Principles

- Treat production commerce data as operationally sensitive.
- Keep diagnostics read-only unless a user explicitly asks otherwise.
- Resolve inventory by website stock, not by a single global assumption.
- Use the narrowest endpoint and fields needed for the question.
- Report what the API proves and what requires logs or custom endpoints.

## Skills Demonstrated

`commerce REST`  -  `OAuth 1.0a`  -  `commerce operations`  -  `incident diagnostics`  -  `Python CLI design`  -  `API troubleshooting`  -  `read-only production support`

## Public Scope

This public version contains no base URLs, OAuth credentials, customer data, order data, or proprietary integration values.
