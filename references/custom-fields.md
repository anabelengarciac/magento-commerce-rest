# Custom Fields

This file records fields discovered from the live Magento schema or responses.

## ERP Export

Use the order attribute `is_exported_to_sap`.

Important behavior:

- `is_exported_to_sap` is filterable with `searchCriteria`.
- It may not appear in the default order response payload, so use filters for checks/counts.
- Observed counts during validation: `is_exported_to_sap=1` returned 3345 orders, `is_exported_to_sap=0` returned 3759 orders, and null returned 0.
- Complete orders: `is_exported_to_sap=1` returned 182, `is_exported_to_sap=0` returned 28, and null returned 0.

Do not infer ERP status from `exported_to`.

## Fulfillment / Warehouse Export

Live discovery found `extension_attributes.exported_to` on orders. This field identifies fulfillment/logistics destinations, not ERP. Observed values include:

- `support_system`
- `fulfillment_provider`
- `warehouse_provider`
- `direct_mail`
- empty/null

`support_system` is the old shipping/warehouse provider. It is not ERP.

## Fulfillment Provider Export

Use `extension_attributes.exported_to = fulfillment_provider`.

Magento accepts `searchCriteria` filters on `exported_to`, so use direct filters instead of scanning orders:

- `exported_to eq fulfillment_provider`
- `exported_to null`
- `exported_to neq fulfillment_provider`

## Customer Login/Active State

Customer responses expose standard fields and useful extension attributes:

- `extension_attributes.is_active`
- `extension_attributes.is_email_verified`
- `extension_attributes.is_subscribed`
- `extension_attributes.is_test`
- `extension_attributes.public_id`

Failed-login root cause may still require logs or a custom read-only endpoint if lockout/password failure details are not exposed through REST.
