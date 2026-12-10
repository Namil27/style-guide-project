# Стайлгайд учебной технической документации

Правила написания README, инструкций и справочных страниц на русском языке.
Сайт построен на MkDocs; исходники и автоматические проверки находятся в этом репозитории.

## Открыть руководство

[Опубликованный стайлгайд](https://namil27.github.io/style-guide-project/).

## Запустить локально

Требуются Python 3.12, Node.js 22 с npm и Git.
Из корня проекта в Linux или macOS выполните:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
npm ci
npm run lint
python -m mkdocs build --strict
python -m mkdocs serve
```

Откройте `http://127.0.0.1:8000/style-guide-project/`; для остановки нажмите Ctrl+C.
Проверки должны завершиться с кодом 0. Вариант для Windows и устранение ошибок
описаны в [инструкции](docs/examples/local-build.md).

## Структура и участие

Страницы находятся в `docs/`, навигация — в `mkdocs.yml`, автоматизация —
в `.github/workflows/docs.yml`. См. [порядок участия](CONTRIBUTING.md).
Линтер и сборка не заменяют проверку достоверности и удобства текста человеком.
