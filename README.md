# Wyvern

Shared LLM gateway and provider adapters for Exocortex.

**Exocortex status** · Production core

[Documentation](docs/README.md) · [Releases](https://github.com/psewdon1m-exocortex/wyvern/releases)

Wyvern — общий LLM gateway хоста Exocortex. Сервисы с LLM-функциями устанавливают его через Servitor или подключаются к совместимому установленному экземпляру. Основная сущность — настроенный Adapter, который сервис выбирает в Settings.

Реализация 0.0.7 и интеграции с Kernel, Volt, Servitor, Mastermind и Laboratory завершены в рабочем пространстве. Проверка на реальном хосте выполняется отдельно. Общий Wyvern устанавливается, проверяется и обновляется через `sudo servitor tui` без выбора сервиса. На хостах со старым именем CLI доступна совместимая команда `sudo servitor tui`. Действие **Link registered service** подключает scoped-клиента. Adapter и его ключи администрируются в TUI. Settings потребителя выбирают уже разрешённый Adapter без дополнительной проверки релиза или provider probe. Реализованы Google text/JSON/SSE и медиа. [Установка и эксплуатация](docs/operations.md), [результаты проверок и порядок выпуска](docs/IMPLEMENTATION.md), [API](docs/api.md), [принятые решения](docs/decisions.md).

- [План интеграции v0.2](wyvern-integration-plan-v0.2.md) фиксирует решения и исходный backlog от 19 сентября 2026 года; текущий порядок эксплуатации приведён в этом README и [operations](docs/operations.md).
- [Исходная спецификация v0.1](wyvern-spec-v0.1.md) сохраняет исходные требования и примеры; её модель Route-first и интеграционные разделы подлежат переработке по плану v0.2.

Общие контракты Exocortex определены в [Part 00](https://github.com/psewdon1m-exocortex/general/blob/main/PART_00_SYSTEM_UNIFICATION_SPECIFICATION.md). Реализованный профиль Wyvern описан в Parts 09–10; правила подписи и приёмки релизов сохраняются.

Быстрая проверка: `npm ci`, затем `npm run check`. Полный gate перед push на Linux/WSL: `python3 scripts/pre-push.py`; для незакоммиченных изменений — с `--working-tree`. Он проверяет семь областей применимости, закреплённый каталог Part 12, Linux runtime, упаковку, журналы и безопасность исходников/образа. Отчёт сохраняется в `artifacts/pre-push.json`. Это локальная проверка, не разрешение на выпуск.

Подписанный выпуск требует отдельного отчёта для точного коммита: [контракт приёмки и выпуск](docs/releasing.md).
