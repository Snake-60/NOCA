<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme/noca-dark.svg">
    <img src="docs/readme/noca-light.svg" width="820" alt="NVIDIA-Labs Open Computer Agent (NOCA)">
  </picture>
</p>

<h3 align="center">Запускайте ИИ-агентов на нескольких рабочих столах из одного терминала.</h3>

<p align="center">
  <a href="https://github.com/NVIDIA"><img src="docs/readme/nvidia.svg" alt="NVIDIA"></a>
  <picture><img src="docs/readme/arxiv.svg" alt="Скоро на arXiv"></picture>
  <a href="https://github.com/NVIDIA/NOCA/blob/main/whitepaper/noca-whitepaper-preview.pdf"><img src="docs/readme/paper.svg" alt="Статья на GitHub (предварительная версия PDF)"></a>
  <a href="https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope"><img src="docs/readme/blog.svg" alt="Блог NVIDIA"></a>
  <a href="LICENSE"><img src="docs/readme/license.svg" alt="Лицензия: Apache 2.0"></a>
</p>

<p align="center">
  <strong>
  <a href="https://nvidia-noca.docs.buildwithfern.com/noca/docs/overview">Документация</a> &nbsp;·&nbsp;
  <a href="https://nvidia-noca.docs.buildwithfern.com/noca/docs/quickstart">Быстрый старт</a> &nbsp;·&nbsp;
  <a href="docs/cli/README.md">Справочник CLI</a> &nbsp;·&nbsp;
  <a href="examples/demos/README.md">Примеры</a> &nbsp;·&nbsp;
  <a href="https://github.com/NVIDIA/NOCA/blob/main/whitepaper/noca-whitepaper-preview.pdf">Статья</a> &nbsp;·&nbsp;
  <a href="https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope">Блог</a> &nbsp;·&nbsp;
  <a href="SECURITY.md">Безопасность</a>
  </strong>
</p>

**NOCA** — экспериментальный набор инструментов для исследователей, изучающих безопасную работу ИИ-агентов с настольными приложениями, браузерами и терминалами. С его помощью можно запускать задачи на изолированной целевой машине, менять модели планирования и выполнения, а также анализировать согласования использования инструментов, записанные действия и результаты.

NOCA предоставляет агента и инструменты для настройки, запуска и анализа экспериментов. [NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell) предоставляет изолированную среду (песочницу), в которой работает агент, с контролем доступа к файловой системе и сети во время выполнения. Целевая машина отделена от песочницы агента; её контроллеры действуют в сеансе целевого пользователя.

https://github.com/user-attachments/assets/e2138b01-bcf1-4cb4-9120-080ea8edf0b7

<p align="center">
  <sub>Пример эксперимента с восемью виртуальными машинами, восемью песочницами и восемью параллельными задачами, запускаемыми скриптом из одного терминала.</sub>
</p>

Начните с [краткого руководства](hosted_docs/docs/quickstart/index.mdx), чтобы настроить NOCA, запустить первую задачу и изучить ответ и записанные действия. Затем выберите задачу из [воспроизводимых примеров](examples/demos/README.md).

## Направления исследований

- **Механизмы безопасности:** изучайте, как политики песочницы, разделение учётных данных и согласования использования инструментов ограничивают доступ и действия агента.
- **Планирование и выполнение:** исследуйте, как агенты преобразуют цели на естественном языке в действия в графических приложениях, браузерах и командных оболочках.
- **Конфигурации моделей:** сравнивайте модели, используемые для планирования, выполнения и оценки.
- **Анализ задач:** изучайте записанные действия, промежуточные состояния и результаты, чтобы исследовать поведение агента и случаи сбоев.

Код, руководства по настройке и примеры запусков предназначены для проведения экспериментов и оценки результатов.

## Содержимое репозитория

| Компонент | Назначение | С чего начать |
| --- | --- | --- |
| **CLI** (Go) | Создаёт виртуальные машины и песочницы агентов и управляет ими, маршрутизирует запросы к моделям, запускает задачи и отслеживает их выполнение. | [Документация CLI](docs/cli/README.md) |
| **Агент** (Python) | Экспериментальное планирование, выполнение действий через инструменты и оценка результатов с использованием инструментов компьютера, браузера и терминала. Работает в песочнице [OpenShell](https://github.com/NVIDIA/OpenShell). | [`agent/`](agent/) и [документация агента](agent/docs/README.md) |
| **Сервисы виртуальной машины** | HTTPS-сервисы на целевой машине, позволяющие агенту управлять её экраном, браузером и терминалом. Публикуются в виде архивов релизов GitHub и устанавливаются через CLI. | [Использование виртуальных машин](docs/cli/README.md#vm-usage) |
| **Сайт документации** | Руководства по настройке, описание архитектуры и справочник CLI, собираемые с помощью Fern из `hosted_docs/`. | [`hosted_docs/`](hosted_docs/README.md) |

## Как это работает

![Архитектура NOCA: оператор управляет CLI, который создаёт песочницу OpenShell с агентом; агент управляет целевой виртуальной машиной через HTTPS-сервисы инструментов](docs/architecture.svg)

1. Вы или ваша система автоматизации выполняете команды CLI. CLI подготавливает целевую виртуальную машину (Multipass или вашу собственную машину по SSH) и запускает на ней сервисы компьютера, браузера и терминала.
2. CLI создаёт песочницу OpenShell из образа агента и связывает её с виртуальной машиной.
3. Агент в песочнице вызывает сервисы виртуальной машины по HTTPS и обращается к настроенной вами конечной точке модели, чтобы определить следующее действие. Маршрутизатор CLI не передаёт учётные данные провайдера в песочницу.
4. Состояние задачи и события выполнения сохраняются для последующего анализа. Через CLI можно читать журналы, отвечать на запросы ввода, проверять согласования использования инструментов и управлять выполнением задачи.

Подробности см. в [обзоре архитектуры](docs/architecture.md) и [описании архитектуры агента](agent/docs/architecture.md).

## Запуск эксперимента

Следуйте [краткому руководству](hosted_docs/docs/quickstart/index.mdx), чтобы настроить NOCA, запустить задачу наблюдения за рабочим столом и изучить ответ и журнал событий.

Затем выберите задачу из [воспроизводимых примеров](examples/demos/README.md). На главной странице примеров описано назначение каждого из них и приведены ссылки на формулировку задачи, входные файлы, инструкции по настройке, параметры моделей и ожидаемый результат.

Например, задача цветокоррекции фотографии переносит стиль эталонной пары «оригинал / обработанное изображение» на другое изображение.

## Агент

Агент — это пакет Python в каталоге [`agent/`](agent/), построенный на [Pydantic AI](https://ai.pydantic.dev). Он публикуется как контейнерный образ `ghcr.io/nvidia/noca`, который CLI скачивает и проверяет при создании песочницы.

- **Роли агентов:** планировщик предлагает шаги, исполнители действуют через инструменты компьютера, браузера или терминала, а оценщик проверяет результаты на соответствие требованиям задачи.
- **Согласования и обратная связь:** настраиваемые согласования использования инструментов и запросы ввода позволяют исследователю проверять действия и давать обратную связь во время выполнения.
- **Конфигурация моделей:** роли планирования и выполнения могут использовать разные конечные точки, совместимые с OpenAI. Оценщик использует конфигурацию модели планировщика. Веса моделей в комплект не входят.
- **Доступ к инструментам:** подключайте инструменты с [MCP-серверов](agent/docs/guides/mcp.md) или отправляйте прямые запросы контроллерам без модели в [режиме Lite](agent/docs/guides/lite.md).

Чтобы запустить агента отдельно, следуйте инструкциям в [README агента](agent/README.md).

## Примеры экспериментов

### Анализ записанного запуска

Реальный запуск той же задачи цветокоррекции в OSWorld 2.1 доступен в [наборе данных трассировок NOCA](https://huggingface.co/datasets/ssam12345/OSWorld-NOCA-Traces). Задача `061` в запуске `weekly-2.1-full-20261119T234636Z-c15bb5c` выполнялась с ревизией агента `c15bb5c`. Это запись запуска бенчмарка, а не результат краткого руководства или запуска текущего релиза. Доступ к набору данных в настоящее время ограничен.

На шаге предсказания 7 в [траектории](https://huggingface.co/datasets/ssam12345/OSWorld-NOCA-Traces/blob/main/osworld-v2/weekly-2.1-full-20261119T234636Z-c15bb5c/runs-a1/061-a1/20261120T090812549453Z/tasks/061/runs/20261120T090812801659Z/tasks/061/traj.jsonl) записано действие в терминале, которое сохраняет обработанную фотографию и проверяет файл. Фрагмент вывода этого действия, завершившегося с кодом `0`:

```text
-rw-r--r-- 1 user user 8640099 Nov 20 17:14 IMG_7318_edited.jpg
JPEG (6048, 8064) RGB 596
```

Некоторые поля из [сводки](https://huggingface.co/datasets/ssam12345/OSWorld-NOCA-Traces/blob/main/osworld-v2/weekly-2.1-full-20261119T234636Z-c15bb5c/runs-a1/061-a1/20261120T090812549453Z/tasks/061/runs/20261120T090812801659Z/tasks/061/summary.json) того же запуска:

```json
{
  "score": 1.0,
  "predictions": 25,
  "agent_status": "succeeded",
  "terminal_commands": 7,
  "used_requests": 27
}
```

Сводка сообщает о завершении задачи и оценке бенчмарка. В этом запуске использовались как операции в терминале, так и взаимодействие с рабочим столом. Для собственных запусков изучайте [события задачи](agent/docs/guides/budgets-and-audit.md#audit-traces), результат и сохранённые артефакты.

Каждая запись показывает отдельный запуск NOCA, ускоренный примерно до трёх минут, с подписями шагов на экране. Результаты зависят от настроенной модели, задачи и целевой среды.

### Определение места съёмки фотографии

По одной уличной фотографии агент читает вывески, находит соответствующее место в Google Street View и возвращает координаты.

https://github.com/user-attachments/assets/2f68761d-dc42-4a77-93a1-262c21661948

### Бронирование поездки на поезде для двоих

Агент планирует железнодорожный маршрут с несколькими участками на сайте бронирования, соблюдая ограничения путешественника по датам, пересадкам и стоимости.

https://github.com/user-attachments/assets/d3928f07-ad0a-4bce-8e09-d0762ca12348

### Воссоздание 3D-детали по видео

Агент смотрит эталонное видео работы в САПР, затем воспроизводит деталь в SolveSpace и сохраняет её.

https://github.com/user-attachments/assets/f2dd43c8-aed5-406a-ad79-3860633a15aa

### Обработка комментариев соавторов в Overleaf

Агент обрабатывает замечания рецензентов в общем проекте LaTeX, пока другие авторы продолжают его редактировать.

https://github.com/user-attachments/assets/ab6fc91f-66b4-477d-a40b-54a517683398

### Исправление печатной платы пульсометра

В KiCad агент добавляет недостающую микросхему аналогового входного каскада, подключает её на принципиальной схеме и трассирует проводники на плате.

https://github.com/user-attachments/assets/038f621f-9bc9-4807-9cf4-c246461f04a9

## Документация

| Тема | Где найти |
| --- | --- |
| Команды CLI, конфигурация, песочницы и виртуальные машины | [Документация CLI](docs/cli/README.md) |
| Установка, конфигурация и архитектура агента | [Документация агента](agent/docs/README.md) |
| Архитектура CLI и протокол задач | [Архитектура](docs/architecture.md), [протокол CLI](docs/cli-protocol-spec.md) |
| MCP-серверы в песочницах | [Поддержка MCP](docs/mcp-support.md) |
| Подписанные образы агента | [Подписанный агент](docs/signed-agent.md) |
| Хранение учётных данных, SSH и передача файлов | [Хранение учётных данных](docs/credential-storage.md), [транспорт SSH](docs/ssh-transport.md), [передача файлов виртуальной машины](docs/vm-transfer.md) |
| Контейнер разработки и локальный CI | [Контейнер разработки](docs/dev-container.md), [локальные GitHub Actions](docs/local-github-actions.md) |

## Сообщество

- **Ошибки и предложения по улучшению:** [GitHub Issues](https://github.com/NVIDIA/NOCA/issues). О том, с чем мы можем помочь, см. [SUPPORT.md](SUPPORT.md).
- **Уязвимости безопасности:** следуйте инструкциям в [SECURITY.md](SECURITY.md). Не создавайте публичное обсуждение проблемы.
- **Участие в разработке, правила поведения и управление:** [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), [GOVERNANCE.md](GOVERNANCE.md) и [MAINTAINERS.md](MAINTAINERS.md).

## Лицензия

Авторское право (c) 2026 NVIDIA CORPORATION & AFFILIATES. Все права защищены.

Код проекта, созданный NVIDIA, распространяется по лицензии Apache License 2.0; см. [LICENSE](LICENSE). Для сторонних компонентов действуют их собственные лицензионные условия.

| Исходный код или набор компонентов | Компонент | Лицензионные условия | Файлы лицензий и уведомлений |
| --- | --- | --- | --- |
| [`agent/`](agent/) | Исходный код Python-агента NOCA | Apache-2.0 для кода NVIDIA; для зависимостей действуют их собственные условия | [`agent/LICENSE`](agent/LICENSE), [`agent/NOTICE`](agent/NOTICE) и [перечень зависимостей агента](THIRD_PARTY_NOTICES.md#agent-source) |
| [`3p_agents/codex/`](3p_agents/codex/README.md) | Локальная обвязка Codex и сборка образа | Apache-2.0 для обвязки и OpenAI Codex CLI; для включённых компонентов сохраняются их условия | [Уведомления о сторонних компонентах Codex](3p_agents/codex/THIRD_PARTY_NOTICES.md), сохранённые исходные LICENSE и NOTICE |
| [`internal/vmdashboard/assets/vendor/novnc/`](internal/vmdashboard/assets/vendor/novnc/) | noVNC 1.6.0 и включённый код DES | MPL-2.0, BSD-2-Clause и BSD-3-Clause | [`LICENSE.txt`](internal/vmdashboard/assets/vendor/novnc/LICENSE.txt), [`LICENSE.MPL-2.0`](internal/vmdashboard/assets/vendor/novnc/docs/LICENSE.MPL-2.0), [`LICENSE.BSD-2-Clause`](internal/vmdashboard/assets/vendor/novnc/docs/LICENSE.BSD-2-Clause), [`LICENSE.BSD-3-Clause`](internal/vmdashboard/assets/vendor/novnc/docs/LICENSE.BSD-3-Clause) и сохранённые копии в [`third_party/licenses/vendor/noVNC/`](third_party/licenses/vendor/noVNC/) |
| [`internal/vmdashboard/assets/vendor/novnc/lib/vendor/pako/`](internal/vmdashboard/assets/vendor/novnc/lib/vendor/pako/) | pako | MIT | [`internal/vmdashboard/assets/vendor/novnc/lib/vendor/pako/LICENSE`](internal/vmdashboard/assets/vendor/novnc/lib/vendor/pako/LICENSE) и сохранённая копия [`third_party/licenses/vendor/noVNC/LICENSE.pako-MIT`](third_party/licenses/vendor/noVNC/LICENSE.pako-MIT) |
| Сгенерированный пакет noVNC | Вспомогательные функции Babel | MIT | [`internal/vmdashboard/assets/vendor/novnc/licenses/babel/LICENSE`](internal/vmdashboard/assets/vendor/novnc/licenses/babel/LICENSE) и сохранённая копия [`third_party/licenses/vendor/babel/LICENSE`](third_party/licenses/vendor/babel/LICENSE) |
| Сгенерированный пакет noVNC | regenerator-runtime | MIT | [`internal/vmdashboard/assets/vendor/novnc/licenses/regenerator-runtime/LICENSE`](internal/vmdashboard/assets/vendor/novnc/licenses/regenerator-runtime/LICENSE) и сохранённая копия [`third_party/licenses/vendor/regenerator-runtime/LICENSE`](third_party/licenses/vendor/regenerator-runtime/LICENSE) |
| [`third_party/licenses/go-stdlib/go1.26.12/`](third_party/licenses/go-stdlib/go1.26.12/) | Среда выполнения и стандартная библиотека Go 1.26.12 | BSD-3-Clause и дополнительные уведомления с разрешительными условиями | [`LICENSE`](third_party/licenses/go-stdlib/go1.26.12/LICENSE), [`PATENTS`](third_party/licenses/go-stdlib/go1.26.12/PATENTS) и [`THIRD_PARTY_NOTICES`](third_party/licenses/go-stdlib/go1.26.12/THIRD_PARTY_NOTICES) |
| [`third_party/licenses/go/`](third_party/licenses/go/) | Версионированные модулы Go, перечисленные в [`THIRD_PARTY_DEPENDENCIES.csv`](THIRD_PARTY_DEPENDENCIES.csv) | В зависимости от компонента: MIT, BSD-2-Clause, BSD-3-Clause или Apache-2.0 | Сохранённые файлы `LICENSE`, `LICENSE.txt`, `NOTICE`, `PATENTS` и `README.md` с лицензионными декларациями в каталогах версий модулей |
| [`third_party/licenses/npm/`](third_party/licenses/npm/) | `eval`, `format`, `khroma`, `require-like`, minimatch и его зависимости для сопоставления шаблонов и раскрытия фигурных скобок | MIT и BlueOak-1.0.0, в зависимости от компонента | Сохранённые исходные файлы лицензий или декларации README в каталоге каждой версии пакета |
| [Общие лицензии пакетов](third_party/licenses/README.md) | Уведомления о пакетах Python, Rust, нативных пакетах и пакетах Ubuntu, используемых контроллерами и образом агента | Условия отдельных компонентов, включая GPL/LGPL, исключения для сред выполнения и условия сред выполнения Microsoft | [Общая сводка](third_party/licenses/SUMMARY.csv), сохранённые уведомления, сгруппированные по пакетам и версиям, и сведения о происхождении исходного кода |
| [Перечни артефактов](third_party/inventories/README.md) | Проверенные архивы контроллеров и дополнения к образу агента на Ubuntu 24.04 | Для каждого артефакта указан охват компонентов и платформ | Идентификаторы архивов и образов, исходные источники и пути файлов внутри архивов, записи о предоставлении исходного кода и открытые вопросы проверки |

Сведения об авторстве и составе распространяемых компонентов см. в [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), указатель сохранённых лицензий — в [third_party/licenses/README.md](third_party/licenses/README.md), а полный перечень зависимостей документации — в [THIRD_PARTY_NPM_DEPENDENCIES.csv](THIRD_PARTY_NPM_DEPENDENCIES.csv). Подготовка к публичному релизу отслеживается в [OPEN_SOURCE_CHECKLIST.md](OPEN_SOURCE_CHECKLIST.md).

## Внешние материалы

УВЕДОМЛЕНИЕ И ОТКАЗ ОТ ОТВЕТСТВЕННОСТИ: Это программное обеспечение автоматически получает внешние материалы, обращается к ним или взаимодействует с ними. Полученные материалы не распространяются вместе с этим программным обеспечением и регулируются исключительно отдельными положениями, условиями и лицензиями. Вы несёте единоличную ответственность за поиск, изучение и соблюдение всех применимых положений, условий и лицензий, а также за проверку безопасности, целостности и пригодности любых полученных материалов для вашего конкретного случая использования. Это программное обеспечение предоставляется «КАК ЕСТЬ», без каких-либо гарантий. Автор не делает никаких заявлений и не предоставляет гарантий в отношении полученных материалов и не несёт ответственности за любые потери, ущерб, обязательства или правовые последствия, возникающие в результате использования или невозможности использования этого программного обеспечения либо любых полученных материалов. Вы используете это программное обеспечение и полученные материалы на свой страх и риск.

Автоматически получаемые материалы NVIDIA включают [релизы OpenShell](https://github.com/NVIDIA/OpenShell/releases),
[образы агента NOCA](https://github.com/NVIDIA/NOCA/pkgs/container/noca)
и [архивы релизов сервисов NOCA](https://github.com/NVIDIA/NOCA/releases).
При сборке образа агента используется `nvcr.io/nvidia/base/ubuntu:24.04` из реестра NVIDIA.
Для настроенных провайдеров моделей, MCP-серверов и удалённых сервисов действуют их собственные
условия. Сведения о базовом образе, предоставлении исходного кода и расположении уведомлений об авторстве
см. в [документации по публикации контейнера агента](agent/docs/container-publishing.md).
