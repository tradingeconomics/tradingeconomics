---
name: tradingeconomics
description: Use when retrieving data from or building integrations with the Trading Economics REST API. Guides endpoint selection, documentation lookup, authentication, request limits, and data validation.
metadata:
  author: Trading Economics
  version: "0.6.0"
  website: https://tradingeconomics.com
  documentation: https://docs.tradingeconomics.com
---

# Trading Economics REST API

## Select and verify the request

- Use the official documentation as the source of truth for endpoint contracts. Start with the page relevant to the task, not the documentation home page. Verify only the path, parameters and response fields relevant to the task before making a request. Reuse contracts already grounded in the current task; recheck when there is a change, conflict or uncertainty.
- Use model knowledge to guide discovery, not as the sole basis for an unverified request. For topics not covered below, start at [the documentation index](https://docs.tradingeconomics.com/). If a required contract cannot be verified, explain the limitation and do not issue a speculative request. Distinguish an unverified contract from unavailable data; do not invent results.

## Economic indicators

- For a known country and indicator, prefer the direct country/indicator route for [latest values](https://docs.tradingeconomics.com/indicators/snapshot/) (the direct route is listed in the [official OpenAPI specification](https://api.tradingeconomics.com/swagger/v1/swagger.json)) or [historical data](https://docs.tradingeconomics.com/indicators/historical/). Discover a ticker only when needed; reuse `HistoricalDataSymbol` when appropriate. Do not assume equivalent coverage across routes.
- If names are uncertain, use the [country and indicator catalogs](https://docs.tradingeconomics.com/indicators/indicators-countries/) to resolve canonical `Country` and `Category` names. ISO codes can help identify countries. A global catalog does not establish availability for a specific country/indicator pair.
- To discover indicators in a domain for a country, use the relevant `group` filter in the snapshot documentation above. Neither an unfiltered nor a filtered snapshot proves that all available indicators have been returned.
- For a requested historical interval, use explicit dates. A ticker query without a start date can return only a recent window. Use the applicable date parameters from the historical documentation above; prefer the country/indicator route with start and end dates when available. Validate identity, dates, frequency, gaps and coverage against the requested interval; do not assume a fixed default window.

- Distinguish observation or reference dates from publication dates. Do not assume that `LatestValueDate` or `PreviousValueDate` represents when the information became publicly available, particularly for release-driven analysis and backtesting.

- Before comparing indicators, verify their units, frequency, adjustment and measurement basis. Distinguish levels from growth rates, monthly from annual changes, and percentages from percentage points. Preserve missing values rather than interpreting them as zero.

- Interpret historical response fields according to the requested format. Historical JSON responses use `Value`, while CSV and HTML can use `Close` for the corresponding observation. Do not interpret these as different economic measures solely because the field names differ.

- If `HistoricalDataSymbol` is empty, do not invent a ticker. Resolve the series using its country and category where supported. For credit ratings, consult the [dedicated credit ratings API](https://docs.tradingeconomics.com/indicators/credit-rating/). Preserve original identifiers and verify identity when matching records across endpoints.

- For incremental synchronization, consult the [latest updates](https://docs.tradingeconomics.com/indicators/latest_updates/) and historical data documentation. Distinguish series-level updates from observation-level revisions. Recently updated records may contain old reference dates. Do not assume that timestamps are equivalent across endpoints or that polling an updates feed guarantees complete synchronization.

- When combining filters, verify that the returned records satisfy every requested condition. Do not assume that all filters are cumulative. Check missing fields and unexpected results against the relevant endpoint contract before drawing conclusions.

## Authentication and security

- Follow the [authentication documentation](https://docs.tradingeconomics.com/get_started/authentication/). Use credentials from the customer's authorized runtime or secret store. Prefer the `Authorization` header and the documented API-key format (do not prepend `Bearer`); avoid credentials in URLs. Send credentials only to the authorized HTTPS API host, `api.tradingeconomics.com`, never to unapproved hosts or redirects.
- Never ask for credentials in chat. Keep secrets out of chat, prompts, source code, commands containing literal secrets, logs, traces, outputs and commits. Do not read or print secret values merely to check their presence. Environment variables do not isolate secrets from code in the same runtime; prefer approved secret injection or a trusted executor when available.
- If credentials, authorization or network access are missing, report the prerequisite. Do not search for unrelated secrets or bypass access controls. Use mocks for integration development when live calls are unavailable and distinguish mock results from live validation.

## Request limits and response validation

- Check [rate limits](https://docs.tradingeconomics.com/get_started/rate-limits/) and the current plan before large requests. Bound date ranges and batches, and coordinate request rates across workers sharing credentials.
- Follow the [response status documentation](https://docs.tradingeconomics.com/get_started/response-status/). For a throttling response (documented HTTP 409), use bounded retries with backoff. For HTTP 400, check and correct the request against the contract before retrying. For 401, check authorized credential configuration and access; for 403, check quota or access restrictions. Do not automatically retry 401 or 403 without resolving the cause. Do not retry indefinitely.
- HTTP success alone does not establish data quality or completeness. Check the fields and coverage needed for the task, and disclose material gaps or limits on the result.
