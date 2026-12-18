# Быстрый старт

1. **Получите ключ.** В приложении AIConsult откройте «Ключи API» и создайте
   ключ. Скопируйте показанное один раз значение вида `aic_live_abc123def456...`.
2. **Заголовки.** В каждом запросе обязательны два заголовка:
   - `Authorization: Bearer aic_live_abc123def456...` — ваш ключ. Префикс
     `Bearer ` с пробелом обязателен, без него — `401 unauthorized`.
   - `Content-Type: application/json` — для всех `POST`-эндпойнтов с
     телом. Любой другой Content-Type (или его отсутствие при наличии
     тела) — `415 unsupported_media_type`. Это строгое соблюдение
     RFC 9110: API ожидает JSON и явно отказывает остальному.
3. **Первый запрос** — список доступных баз знаний:
   ```bash
   curl -H "Authorization: Bearer aic_live_abc123def456..." \
     https://rag.itees.ru/api/v1/knowledge-bases
   ```
4. **Сценарий бота (поиск по тексту).** Получить `kb_id` из `/knowledge-bases` →
   искать фрагменты `POST /search/chunks` → сгенерировать ответ
   `POST /llm/answer` (обычный JSON одним ответом).
5. **Сценарий бота (поиск по объектам Битрикса).** Для баз знаний типа
   `bitrix_tasks` / `bitrix_smart_process` доступен объектный поиск:
   `POST /search/objects` возвращает структурированные объекты (задачи /
   элементы SP) с их `metadata`, а `POST /search/objects/answer` отдаёт те
   же объекты вместе с AI-резюме одной JSON-структурой.

Стриминговые варианты для интеграций, которым важен живой вывод —
`POST /llm/answer-stream` и `POST /search/objects/answer-stream` (см. ниже).
