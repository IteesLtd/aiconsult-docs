# OpenAI-совместимый Chat Completions

`POST /kb/{kbId}/chat/completions` — альтернативный вход в RAG поверх того
же поиска, что и `/llm/answer`, но в форме, совместимой с OpenAI Chat
Completions API. Предназначен для готовых OpenAI SDK (`openai` для
Python/Node, LangChain и т.п.) — их достаточно переключить на этот
`base_url`, не переписывая код вызова.

**Совместимость с OpenAI-клиентами.** Стандартный OpenAI SDK всегда шлёт
запрос на `{base_url}/chat/completions` — поэтому `base_url` клиента
указывайте с уже подставленным `kb_id`:
- `base_url` = `https://rag.itees.ru/api/v1/kb/<kb_id>`;
- `api_key` = ваш `aic_live_…` ключ (клиент сам добавит `Authorization: Bearer`).

Поле `model` в теле запроса не выбирает базу знаний (это делает путь) —
оно необязательное и сейчас ни на что не влияет, кроме эха в ответе (см.
ниже). Поле `stream` в теле принимается валидацией, но **пока не
реализовано** — ответ всегда обычный JSON `chat.completion` независимо от
значения `stream` (потоковый вариант в разработке).

В отличие от остальных v1 эндпойнтов этот **специально не переиспользует**
общий формат ошибок (`{"error":{"code","message",...}}`) — вместо этого
отдаёт ошибки в конверте OpenAI (`{"error":{"message","type","param","code"}}`),
чтобы `try/except openai.APIError` в клиентском коде продолжал работать
без изменений.

Поддерживаются только базы знаний с `kb_type` ∈ {`knowledge_base`,
`bitrix_disk_folder`} (документные корпуса). `bitrix_tasks` /
`bitrix_smart_process` — `422 unsupported_kb_type` (для них есть отдельный
`/search/objects/answer`).

## Тело запроса

- `messages` (обязательно) — массив `{role, content}`, 1…50 элементов.
  `role` ∈ `system`/`user`/`assistant`; `content` — непустая строка до
  16000 символов. Системные сообщения (`role: system`) склеиваются и
  используются как персона бота (дополнение к системному промпту базы
  знаний); сообщения `assistant`/`user` формируют историю диалога для
  переформулировки поискового запроса. **Обязательно** хотя бы одно
  сообщение с `role: user` — это и есть текущий вопрос (последнее по
  порядку `user`-сообщение).
- `model` (опционально, строка ≤128 символов) — зарезервировано под
  будущий выбор модели, сейчас ни на что не влияет; эхо этого значения (или
  публичный алиас — см. ниже) возвращается в поле `model` ответа.
- `temperature`, `max_tokens`, `top_k`, `profile_id` — те же
  override-параметры профиля генерации, что и у `/llm/answer` (см. раздел
  «Профили генерации»); `temperature` здесь имеет диапазон `0…2`
  (OpenAI-конвенция), внутри клэмпится к диапазону провайдера.
- `generation_window` (int, 1…25) — глубина истории в ходах пользователя
  для контекста генерации; по умолчанию 10.

## Ответ — `chat.completion`

Стандартная OpenAI-структура `{id, object, created, model, choices, usage}`
плюс два расширения:

- **`x_state`** — сигнализирует, чем на самом деле является
  `choices[0].message.content`:
  | `x_state` | Значение |
  |---|---|
  | `answered` | Настоящий ответ модели по найденным фрагментам. |
  | `generation_disabled` | Генерация выключена в настройках тенанта — `content` собран из фрагментов, LLM не вызывался. |
  | `search_only` | LLM-провайдер не подключён у тенанта — `content` собран из фрагментов. |
  | `generation_failed` | Провайдер вызывался, но упал или вернул пустой текст — `content` собран из фрагментов. |
  | `no_results` | Поиск не нашёл ничего — `content` — заглушка, `sources` пуст. |

  Для всех значений, кроме `answered`, поле `model` в ответе — публичный
  алиас `aiconsult-rag-search-only` (никогда не внутреннее имя вендора/модели).
- **`sources`** — найденные фрагменты. Санитизация — аналогичная
  `/llm/answer` (`V1Chunk`), но набор полей **не идентичен**: здесь `rank`,
  `id`, `score`, `text`, `source_type`, `source_id`, отфильтрованный
  `system_metadata`, опциональный `document_filename`, опциональный
  `citation` — но **без** `custom_metadata` (default-deny). Точная схема —
  `V1ChatSource`.

## Ошибки

Гейты контроллера (403/404/422/503) отдают OpenAI-конверт
`{"error":{"message","type","param","code"}}`:
- `403 insufficient_scope` — у ключа нет разрешения `query`.
- `403 forbidden_kb` — база знаний вне whitelist'а ключа.
- `404 unknown_kb` — база знаний не найдена (или `kb_id` не uuid).
- `422 invalid_request` — не прошла валидация тела (пустой `content`, нет
  ни одного `user`-сообщения и т.п.).
- `422 unsupported_kb_type` — `kb_type` базы знаний не поддерживает чат
  (только `knowledge_base`/`bitrix_disk_folder`).
- `422 unsupported_value` — использовано неподдерживаемое OpenAI-поле
  (`n>1`, `response_format.type=json_object`, `tool_choice=required`).
- `503 search_failed` (тип `server_error`) — поисковый бэкенд недоступен.

**Важное исключение:** `429` (тарифная квота) отрабатывает раньше
контроллера, в общей `PlatformQuotaMiddleware` — как и у остальных v1
эндпойнтов, это **обычный** конверт `{"error":{"code":"quota_exceeded",
"message","limit","current","cycle_ends_at"}}` (НЕ OpenAI-форма), плюс
заголовки `X-Quota-Limit`/`X-Quota-Remaining`. Клиентам на OpenAI SDK,
которые парсят `error.type`, стоит иметь это в виду отдельно.
