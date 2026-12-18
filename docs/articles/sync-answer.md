# Обычный JSON-ответ (sync)

`POST /llm/answer` и `POST /search/objects/answer` — это блокирующие вызовы:
клиент шлёт запрос, ждёт пока модель закончит генерацию, получает один
JSON с готовым ответом, найденными фрагментами/объектами, метаданными
модели и расходом токенов.

Структура успешного ответа:
```json
{"data": {
  "state": "ok",
  "answer": "По задаче [#4271] интеграция выполнена.",
  "chunks": [...]
  "model": {"provider":"yandex","provider_label":"Yandex GPT","model":"yandexgpt-lite"},
  "usage": {"prompt_tokens": 120, "completion_tokens": 40}
}}
```
(в ответе `/search/objects/answer` вместо `chunks` — `objects` +
`total_found` + `took_ms`).

Поле `state` сигнализирует особые ситуации без HTTP-ошибки:
- `ok` — есть AI-ответ.
- `generation_disabled` — генерация выключена в настройках тенанта;
  `answer = ""`, но `chunks` / `objects` всё равно возвращаются.

Тенанты без подключённого LLM-провайдера получают `409 llm_not_configured`.
