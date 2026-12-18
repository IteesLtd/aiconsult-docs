# Потоковый ответ (SSE)

`POST /llm/answer-stream` и `POST /search/objects/answer-stream` возвращают
`text/event-stream`. Каждое событие — строка `event: <тип>`, затем
`data: <json>`, затем пустая строка.

Оба этих эндпойнта — `POST`-запросы с обязательным заголовком
`Authorization`. Браузерный `EventSource` умеет делать только `GET` и не
позволяет задавать произвольные заголовки — поэтому он для них не
подходит. Используйте `fetch` с потоковым чтением тела ответа:

```js
const resp = await fetch('https://rag.itees.ru/api/v1/llm/answer-stream', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer aic_live_abc123def456...',
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({ kb_id: '3f1c9e02-df34-4b8a-8c39-6f1b6a0f2b41', query: 'как настроить почту' }),
});
const reader = resp.body.getReader();
const decoder = new TextDecoder();
let buffer = '';
while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  buffer += decoder.decode(value, { stream: true });
  // разбирайте buffer построчно по блокам "event: ...\ndata: ...\n\n"
}
```

`/llm/answer-stream` отдаёт: `chunks_done` (найденные фрагменты), серия
`token` (куски ответа), `usage` (токены), `done`, `error`.

`/search/objects/answer-stream` отдаёт: `objects` (найденные объекты с
`metadata`, первым событием) → `model_info` (provider+model, если AI
настроен) → серия `token` → `done`. Если LLM не подключён у тенанта — после
`objects` приходит `no_key` + `done` (объекты всё равно отдаются). Если
генерация выключена в настройках — `generation_disabled` + `done`. Heartbeat
между токенами — `ping`. Любая ошибка после открытия потока — `error` (с
`code`, `request_id`).
