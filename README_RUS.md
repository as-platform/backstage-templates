# backstage-templates

[English version](README.md)

Шаблоны Backstage для новых сервисов as-platform. Сервис сразу получает CI/CD и security-проверки.

## Быстрый старт

Выберите шаблон в портале. Локальная проверка шаблонов:

```bash
npm ci
npm test
```

## Возможности

- **Стеки:** Go, FastAPI, React и монорепо.
- **Регистрация:** создаёт репозиторий и добавляет его в каталог.
- **Деплой:** открывает pull request в GitOps-репозиторий.

## Использование

В каждом новом репозитории вручную задайте секреты `ZOT_USER`, `ZOT_PASSWORD`, `COSIGN_PRIVATE_KEY`, `COSIGN_PASSWORD`, `PLATFORM_TOKEN`.

## Структура

```text
.
├── scaffolder
│   ├── back-go/template.yaml        # бэкенд-сервис на Go
│   ├── back-python/template.yaml    # бэкенд-сервис на Python (FastAPI)
│   ├── front-react/template.yaml    # фронтенд на React (Vite, TypeScript)
│   └── monorepo/template.yaml       # API (Go или Python) и фронтенд на React в одном репозитории
├── skeletons
│   ├── back-go/                     # скелет Go-сервиса
│   ├── back-python/                 # скелет Python-сервиса
│   ├── front-react/                 # скелет React и его статический сервер
│   ├── monorepo/                    # корень монорепо: ci.yml, README, каталог
│   ├── _shared/ci/                  # ci.yml и renovate.json, общие для шаблонов сервисов
│   └── _shared/platform-pr/         # values.yaml для PR в k3s
├── scripts                          # render.mjs, check-rendered.sh
└── tests                            # фикстуры и npm test
```

## Лицензия

[MIT](LICENSE)
