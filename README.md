# Документация AIConsult API

Исходники документации REST API платформы AIConsult. Подход «документация как код», как у [Битрикс24](https://github.com/bitrix24/b24restdocs): статьи — Markdown, сборка — [Diplodoc](https://diplodoc.com/), сайт — статика на нашем домене.

## Структура

- `docs/articles/` — статьи-руководства, по файлу на тему.
- `docs/api/openapi.yaml` — спецификация API; из неё собирается «Справочник методов».
- `docs/toc.yaml` — оглавление. Новая статья = файл в `articles/` + строка здесь.

## Сборка

```bash
npm ci
npm run build   # результат в _site/
```

## Правки

Нашли ошибку или хотите дополнить — откройте issue или pull request.

## Публикация

Пуш в `main` → GitHub Actions (`.github/workflows/build.yml`) собирает сайт и кладёт статику в ветку `site`. Сервер раз в 5 минут подтягивает `site` (systemd-таймер `aiconsult-docs-pull`) — через несколько минут правка видна на https://alpha.rag.itees.ru/docs/.
