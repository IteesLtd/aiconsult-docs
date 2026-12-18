# Ошибки

Единый формат: `{"error":{"code":"...","message":"..."}}`. Частые коды:
`unauthorized` (401), `insufficient_scope` (403), `forbidden_kb` (403),
`kb_not_found` (404), `not_found` (404 — ресурс не найден, либо object
search выключен для тенанта), `llm_not_configured` (409),
`unsupported_media_type` (415 — Content-Type не application/json),
`kb_type_mismatch` / `validation_failed` (422),
`invalid_filter_field` / `invalid_filter_operator` (422),
`quota_exceeded` (402), `too_many_requests` (429), `search_failed` (502).
