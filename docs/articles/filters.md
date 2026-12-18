# Фильтры object search

`POST /search/objects` принимает массив `filters` в формате generic DSL:
`[{"field": "metadata.status_code", "op": "in", "value": ["2","3"]}]`.
Операторы: `eq`, `in`, `gte`, `lte`. Допустимые поля строго ограничены
per-`kb_type` allowlist'ом — чтобы интегратор не смог запросить
`metadata.access_token` или другое payload-поле вне whitelist'а. Для
`bitrix_tasks` разрешены: `metadata.status_code`, `metadata.group_id`,
`metadata.stage_id`, `metadata.responsible_id`, `metadata.flow_id`,
`metadata.tags`, `metadata.time_spent_seconds`, `metadata.closed_date`,
`metadata.created_date`, `metadata.deadline`, `metadata.updated_date`. Для
дат / времени работают только `eq`/`gte`/`lte`. Запрос вне allowlist'а —
`422 invalid_filter_field` или `invalid_filter_operator`.
