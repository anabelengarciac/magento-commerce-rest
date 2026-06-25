# Environment

Default env file:

`~/.config/magento/.env`

Required variables:

- `MAGENTO_REST_BASE_URL`: Base URL ending at `/rest`, for example `https://host/rest`. `MAGENTO_BASE_URL` is accepted as an alias.
- `MAGENTO_CONSUMER_KEY`
- `MAGENTO_CONSUMER_SECRET`
- `MAGENTO_ACCESS_TOKEN`
- `MAGENTO_ACCESS_TOKEN_SECRET`

Optional variables:

- `MAGENTO_WEBSITE_CODE`: Preferred website code for scoped checks. `MAGENTO_DEFAULT_WEBSITE_CODE` is accepted as an alias.
- `MAGENTO_STORE_CODE`: Store code used in REST URLs. In the Laphroaig stage environment, `all`, `laphroaig_row`, `laphroaig_gb`, and `laphroaig_de` work; `default` and `admin` return HTTP 400 for REST. Use `all` for cross-site diagnostics unless a specific website/store is requested.
- `MAGENTO_TIMEZONE`: Timezone for today/yesterday windows, for example `Europe/Madrid`.
- `MAGENTO_STOCK_ID`: Legacy fallback only. Prefer website stock autodiscovery.
- `MAGENTO_CA_BUNDLE`: Path to a PEM CA bundle when staging uses a private CA.
- `MAGENTO_SSL_VERIFY`: Set to `false` only for explicit staging diagnostics when the local Python trust store cannot validate the host certificate.
- `MAGENTO_AUTO_STORE_CODE_ALL`: Defaults to `true`. When true, `MAGENTO_STORE_CODE=default` or `admin` is normalized to `all` because those scopes return HTTP 400 in this staging environment.

Security rules:

- Do not echo the env file.
- Do not print token values, token secrets, signatures, nonces, or Authorization headers.
- Keep test output to endpoint names, status codes, counts, and sanitized error messages.
- Prefer `MAGENTO_CA_BUNDLE` over disabling SSL verification. If `MAGENTO_SSL_VERIFY=false` is used, mention it in the final report.
