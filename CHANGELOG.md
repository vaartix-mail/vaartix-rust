# Changelog

## Unreleased

- `emails().list_with(&ListEmailsQuery)`: filter the email list by `tag`, `domain_id`, `since` and `until`,
  plus `status`, `search`, `days` and `api_key_id`. `list(limit, before)` is unchanged.

## 0.1.0

- First release: send (with idempotency keys, scheduling, tags, attachments and open/click tracking),
  batch send, get, list and cancel emails, update domain tracking defaults, manage webhook
  endpoints and deliveries, and `verify_webhook` (Standard Webhooks, constant-time comparison),
  including the receiving server's reply (`diagnosticCode`) for delays and bounces.
