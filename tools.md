[Программа](program.md) · [Календарь](index.html) · [Указатель источников](sources.md)

# Как проверять код и решения GPT

41 учебная карточка. Читайте в контексте недели. Для текущей задачи нужны только применимые проверки. Не устанавливайте весь список. Используйте согласованные версии проекта. Команды здесь — ориентиры чтения вывода. Любые изменения конфигурации, тестов и скриптов делает GPT в контролируемой среде.

## Как читать результат

До запуска установить, какой риск должен проявиться и как узнать, что нужный файл попал в проверку. После запуска записать команду, версию, вход, фактический исход, пропуски и первое расхождение. Любое отключение правила или изменение ожиданий рассматривать как отдельное изменение требований.

| Слой | Что проверяем | Чем дополнить |
| --- | --- | --- |
| Объём | Непредусмотренные файлы, новые зависимости и изменение тестов | Прочитать diff, сравнить с разрешённым планом и исходным условием. |
| Стиль и типы | Единый формат, подозрительные конструкции, совместимость и ошибки владения | Ни один из этих шагов не знает ожидания пользователя. Проверить декодирование внешнего ввода. |
| Поведение | Граничные случаи и реакции на отказ в тестах и контракте API | Нужны независимые ожидания. Проверить число тестов и смысл утверждений. |
| Интеграция | Проходит ли действие через интерфейс, сервер и реальные данные | Отметить, какие зависимости заменены и что проверено реальным браузером. |
| Готовность | Самостоятельный повтор, доступность, права, нагрузка, наблюдаемость и возврат | Измерять на своём стенде. Отделить достигнутый результат от расчётной способности системы. |

## Рабочие наборы

| Ситуация | Порядок чтения |
| --- | --- |
| Изменение TS | [Git, diff и история](tools.md#t-git) · [Prettier](tools.md#t-fmt) · [ESLint](tools.md#t-lint) · [typescript-eslint](tools.md#t-typed) · [TypeScript, strict и tsc](tools.md#t-ts) · [Jest](tools.md#t-jest) · [Покрытие тестами](tools.md#t-cov) · [Ограничения импортов и пакетов](tools.md#t-boundary) |
| Изменение Rust | [Git, diff и история](tools.md#t-git) · [rustfmt](tools.md#t-rf) · [rustc и cargo check](tools.md#t-rust) · [Clippy](tools.md#t-cl) · [cargo test](tools.md#t-ct) · [Cargo tree и workspace](tools.md#t-tree) |
| Четыре реализации | [cargo test](tools.md#t-ct) · [Jest](tools.md#t-jest) · [JUnit и Gradle](tools.md#t-java) · [pytest и unittest](tools.md#t-py) · [fast-check и proptest](tools.md#t-prop) · [StrykerJS и cargo-mutants](tools.md#t-mut) |
| Контракт и БД | [OpenAPI](tools.md#t-api) · [PostgreSQL и EXPLAIN](tools.md#t-sql) · [SQLx и миграции](tools.md#t-db) · [Hurl и Bruno](tools.md#t-http) |
| Интерфейс | [Прототип и компоненты Figma](tools.md#t-fig) · [DevTools, Network и Performance](tools.md#t-dev) · [Playwright](tools.md#t-pw) · [axe и доступность](tools.md#t-axe) · [Lighthouse](tools.md#t-light) |
| Выпуск | [Docker и Compose](tools.md#t-docker) · [pre-commit](tools.md#t-hook) · [GitHub Actions и непрерывная интеграция](tools.md#t-ci) · [RustSec и Dependabot](tools.md#t-deps) · [Поиск секретов и разрешения](tools.md#t-secrets) · [OpenTelemetry](tools.md#t-otel) · [Prometheus и Grafana](tools.md#t-prom) · [k6 и пороги](tools.md#t-k6) |
| Проверка вывода модели | [GPT и контекст задачи](tools.md#t-gpt) · [Codex, AGENTS.md и разрешения](tools.md#t-agent) · [NumPy, pandas и PyTorch](tools.md#t-ml) · [Minsearch, TF-IDF, SVD и ROUGE](tools.md#t-eval) |

## Что делать после первой ошибки

Проверить последнюю рабочую версию и среду. Выбрать первую релевантную диагностику, сверить её с нарушенной гарантией и локализовать минимальную причину. Попросить GPT предложить точечное исправление. Повторить исходный случай и связанные проверки. Когда два запуска расходятся, сохранить оба и выяснить причину. Пропуски и нестабильные повторы отражать отдельно.

<a id="t-gpt"></a>

## GPT и контекст задачи

Недели [1](level-01.md#w1) · [10](level-02.md#w10) · [15](level-02.md#w15) · [41](level-05.md#w41) · [89](level-08.md#w89) · [92](level-08.md#w92) · [93](level-09.md#w93) · [94](level-09.md#w94) · [95](level-09.md#w95) · [101](level-09.md#w101) · [102](level-09.md#w102) · [107](level-09.md#w107) · [108](level-09.md#w108) · [109](level-10.md#w109) · [110](level-10.md#w110) · [111](level-10.md#w111) · [113](level-10.md#w113) · [116](level-10.md#w116) · [117](level-10.md#w117)

Преобразует описание и видимый контекст в предложение. Уточнения снижают риск молчаливого изменения требований.

**Как применять**　Дать обезличенные выдержки, версии и запреты. Сначала запросить неизвестные и план без изменений. Проверить предпосылки по файлам.

**Что может ускользнуть**　Модель может уверенно описать несуществующий запуск. Запрашивать видимый результат и воспроизводить вывод.

**Разобраться в инструменте**　[OpenAI · цель, контекст, проверка и ревью · EN](https://learn.chatgpt.com/guides/best-practices) · [Яндекс · промпты · RU](https://alice.yandex.ru/support/ru/assistant/chat/how-write-prompts) · [OpenAI · возраст и участие взрослого · RU](https://help.openai.com/ru-ru/articles/8313401-is-chatgpt-safe-for-all-ages)

**Практика**　Частично. Вопросы к черновику и план. Саму способность GPT задавать вопросы платформа не оценивает.

[309465 · настоящие пробелы черновика · RU](https://stepik.org/lesson/2761792/step/13?unit=2802609) · [309465 · план фичи «Перенос брони» · RU](https://stepik.org/lesson/2761793/step/13?unit=2802610)

<a id="t-agent"></a>

## Codex, AGENTS.md и разрешения

Недели [9](level-02.md#w9) · [18](level-02.md#w18) · [70](level-07.md#w70) · [91](level-08.md#w91)

Агент читает рабочую копию и может изменять файлы или вызывать команды в пределах доступа.

**Как применять**　Сначала обзор и план без записи. Проверить действующие инструкции, согласовать пути и действия. После изменения отдельно открыть diff и журнал команд.

**Что может ускользнуть**　AGENTS.md направляет модель, но не заменяет права ОС. Доступность агента зависит от аккаунта. В чате применяют предложенный патч в изолированной копии.

**Разобраться в инструменте**　[OpenAI · цель, контекст, проверка и ревью · EN](https://learn.chatgpt.com/guides/best-practices) · [Codex · локальное ревью изменений · EN](https://learn.chatgpt.com/docs/code-review?surface=app) · [Codex · разрешения · EN](https://developers.openai.com/codex/agent-approvals-security/) · [OpenAI · доступ к Codex по тарифу ChatGPT · RU](https://help.openai.com/ru-ru/articles/11369540-using-codex-with-your-chatgpt-plan)

**Практика**　Адаптация. MIT Agentic Coding, часть об инструкциях, и раздел 8 Stepik. Подагенты и снятие ограничений не требуются.

[MIT · Agentic Coding, упражнения 3–4 · EN](https://missing.csail.mit.edu/2026/agentic-coding/) · [309465 · AGENTS.md, спецификация или никуда · RU](https://stepik.org/lesson/2761937/step/13?unit=2802754) · [309465 · AGENTS.md для «Переговорки» · RU](https://stepik.org/lesson/2761937/step/14?unit=2802754)

<a id="t-sim"></a>

## Hardware Simulator

Недели [3](level-01.md#w3) · [4](level-01.md#w4) · [8](level-01.md#w8)

Вычисляет выходы описанной схемы на заданных входах.

**Как применять**　Загрузить исходный .tst для чипа. При несовпадении сравнить первое различие .out и .cmp, затем значения входов.

**Что может ускользнуть**　Пройденные примеры покрывают конкретные комбинации. Физические задержки не проверяются.

**Разобраться в инструменте**　[Nand2Tetris · инструменты и файлы проекта · EN](https://www.nand2tetris.org/software) · [Nand2Tetris 02 · ALU · EN](https://www.nand2tetris.org/project02)

**Практика**　Адаптация проекта 02. GPT меняет HDL, исходные файлы сравнения неизменны.

[Nand2Tetris 02 · ALU · EN](https://www.nand2tetris.org/project02)

<a id="t-git"></a>

## Git, diff и история

Недели [9](level-02.md#w9) · [17](level-02.md#w17) · [18](level-02.md#w18) · [66](level-06.md#w66) · [106](level-09.md#w106) · [120](level-10.md#w120)

Разделяет рабочую папку, индекс и снимок. Позволяет увидеть, что поменялось вне запроса.

**Как применять**　git status --short, git diff и git diff --cached. Сопоставить новые файлы, зависимости, тесты и изменения ожиданий. Вернуться к известной версии в отдельной копии.

**Что может ускользнуть**　Неотслеживаемый файл может отсутствовать в diff. Чистая рабочая копия ничего не говорит о корректности поведения.

**Разобраться в инструменте**　[Pro Git · главы 1–3, 5, 7 · RU](https://git-scm.com/book/ru/v2) · [MIT · Git · EN](https://missing.csail.mit.edu/2020/version-control/) · [GitHub Skills · ревью · EN](https://github.com/skills/review-pull-requests)

**Практика**　Самостоятельно. Граф веток в тренажёре и построчный разбор book в 6.12.

[Learn Git Branching · уровни · RU](https://learngitbranching.js.org/?locale=ru) · [GitHub Skills · конфликты · EN](https://github.com/skills/resolve-merge-conflicts) · [309465 · ревью book от агента · RU](https://stepik.org/lesson/2761795/step/12?unit=2802612)

<a id="t-debug"></a>

## Отладчик и профилировщик

Недели [2](level-01.md#w2) · [5](level-01.md#w5) · [6](level-01.md#w6) · [7](level-01.md#w7) · [19](level-03.md#w19) · [28](level-03.md#w28) · [69](level-07.md#w69)

Стек показывает цепочку вызовов, профиль — где расходуется измеряемый ресурс.

**Как применять**　Начать с первой отличающейся величины, сопоставить стек и вход. В профиле различать собственное время и суммарное с вызовами.

**Что может ускользнуть**　Один запуск зависит от прогрева и данных. Пауза отладчика меняет порядок событий.

**Разобраться в инструменте**　[MIT · отладка и профиль · EN](https://missing.csail.mit.edu/2020/debugging-profiling/)

**Практика**　Частично. Раздел Exercises к лекции MIT. Самостоятельный профиль для каждого языка не задан.

[MIT · отладка и профиль · EN](https://missing.csail.mit.edu/2020/debugging-profiling/)

<a id="t-py"></a>

## pytest и unittest

Недели [11](level-02.md#w11) · [18](level-02.md#w18) · [27](level-03.md#w27) · [32](level-03.md#w32)

Собирают тесты, создают окружение и сравнивают ожидаемый исход с фактом.

**Как применять**　python -m unittest discover -p "*_test.py" для файлов с суффиксом _test.py либо python -m pytest -ra для проекта pytest. Читать имя случая, expected, actual, пропуски и число собранных тестов.

**Что может ускользнуть**　При обычном discover шаблон test*.py может не захватить circular_buffer_test.py. Сначала убедиться, что все методы из исходного файла обнаружены.

**Разобраться в инструменте**　[pytest · начало · EN](https://docs.pytest.org/en/stable/getting-started.html) · [Python · unittest · EN](https://docs.python.org/3/library/unittest.html)

**Практика**　Адаптация Python Circular Buffer. Основной набор использует unittest. Отдельного задания на конфигурацию pytest нет.

[Exercism · Python · кольцевой буфер · EN](https://github.com/exercism/python/blob/d7173aa802eb07e9632c067df95422edd060bb3c/exercises/practice/circular-buffer/circular_buffer_test.py)

<a id="t-fmt"></a>

## Prettier

Недели [12](level-02.md#w12) · [47](level-05.md#w47)

Приводит представление текста к согласованному формату. Убирает шум при ревью.

**Как применять**　В установленном окружении prettier --check . сообщает о несовпадениях. Если нужно, GPT форматирует ограниченный набор файлов отдельной правкой.

**Что может ускользнуть**　Смена версии или конца строки создаёт большой diff. Принимать форматирование отдельно от логики.

**Разобраться в инструменте**　[Prettier · проверка оформления · EN](https://prettier.io/docs/cli)

**Практика**　Адаптация упражнения 1 MIT. Выбор форматтера зависит от языка.

[MIT · Code Quality, упражнения 1–3 · EN](https://missing.csail.mit.edu/2026/code-quality/)

<a id="t-lint"></a>

## ESLint

Недели [12](level-02.md#w12) · [48](level-05.md#w48)

Применяет настроенные правила к синтаксическому дереву JS и TS.

**Как применять**　eslint . с конфигурацией проекта. Прочитать идентификатор, путь, уровень, диапазон и комментарии отключения. Проверить, какие файлы исключены.

**Что может ускользнуть**　Предупреждение может быть осознанным исключением. Массовое отключение правила скрывает новые ошибки.

**Разобраться в инструменте**　[ESLint · правила и исключения · EN](https://eslint.org/docs/latest/use/configure/rules) · [Дока · статический анализ кода · RU](https://doka.guide/tools/static-analysis/)

**Практика**　Адаптация MIT 1. Конкретную конфигурацию проекта генерирует GPT.

[MIT · Code Quality, упражнения 1–3 · EN](https://missing.csail.mit.edu/2026/code-quality/)

<a id="t-typed"></a>

## typescript-eslint

Недели [13](level-02.md#w13) · [48](level-05.md#w48)

Правила с информацией о типах видят Promise, который может завершиться ошибкой без обработки.

**Как применять**　Проверить подключение проекта TS и правило no-floating-promises. Для замечания объяснить, кто ожидает результат и кто обрабатывает отказ.

**Что может ускользнуть**　void может удовлетворить правилу и оставить отказ необработанным. Потребовать путь ошибки в UI или сервисе.

**Разобраться в инструменте**　[typescript-eslint · информация о типах · EN](https://typescript-eslint.io/linting/typed-linting/) · [typescript-eslint · потерянный Promise · EN](https://typescript-eslint.io/rules/no-floating-promises/)

**Практика**　По инструкции. Примеры правильных и неправильных выражений. Чужой тест на ослабление не проверяет настройку правила.

[typescript-eslint · потерянный Promise · EN](https://typescript-eslint.io/rules/no-floating-promises/) · [309465 · какая правка в тестах ослабляет проверку · RU](https://stepik.org/lesson/2761795/step/11?unit=2802612)

<a id="t-ts"></a>

## TypeScript, strict и tsc

Недели [13](level-02.md#w13) · [23](level-03.md#w23) · [47](level-05.md#w47) · [49](level-05.md#w49) · [83](level-08.md#w83) · [98](level-09.md#w98)

Статически сравнивает типы аргументов, результата, вариантов и возможных пустых значений.

**Как применять**　tsc -p tsconfig.json --noEmit при strict. Прочитать первую диагностику и место определения типа. Проверить, что файл входит в проект.

**Что может ускользнуть**　any, приведение as и подавление могут скрыть ошибку. Внешний JSON требует проверки во время исполнения.

**Разобраться в инструменте**　[TypeScript · строгий режим · EN](https://www.typescriptlang.org/tsconfig/strict.html) · [TypeScript · проверка типов без вывода JS · EN](https://www.typescriptlang.org/tsconfig/noEmit.html) · [TypeScript · сужение · EN](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)

**Практика**　Адаптация TypeScript Exercises 1–5 и Pick, Readonly в Type Challenges.

[TypeScript Exercises · EN](https://typescript-exercises.github.io/) · [Type Challenges · Easy · EN](https://github.com/type-challenges/type-challenges)

<a id="t-jest"></a>

## Jest

Недели [21](level-03.md#w21) · [24](level-03.md#w24) · [32](level-03.md#w32) · [51](level-05.md#w51)

Находит примеры и сообщает, на каком утверждении расходятся результат и ожидание.

**Как применять**　В согласованной версии проекта jest --runInBand или штатный сценарий. Проверить passed, skipped, only и xit. Сверить число случаев с исходным набором.

**Что может ускользнуть**　Зелёный снимок после перезаписи ожиданий не подтверждает правильность поведения. Проверить ожидания в diff.

**Разобраться в инструменте**　[Jest · запуск тестов · RU](https://jestjs.io/ru/docs/getting-started) · [Jest · фильтры, отчёты, покрытие · EN](https://jestjs.io/docs/cli)

**Практика**　Адаптация Circular Buffer, файл TypeScript и исходные ожидаемые исключения.

[Exercism · TypeScript · кольцевой буфер · EN](https://github.com/exercism/typescript/blob/73ab2c1b210431092f5a45683a96e2d3fb3012d1/exercises/practice/circular-buffer/circular-buffer.test.ts)

<a id="t-java"></a>

## JUnit и Gradle

Недели [14](level-02.md#w14) · [25](level-03.md#w25) · [26](level-03.md#w26) · [32](level-03.md#w32)

JUnit задаёт жизненный цикл теста, Gradle запускает выбранную задачу в определённом окружении JVM.

**Как применять**　Штатная задача test через wrapper проекта, в Windows gradlew.bat test. Открыть отчёт и число skipped, сверить @Disabled и источник данных.

**Что может ускользнуть**　Кэш сборки и отключённые методы объясняют отсутствие новых результатов. Уточнить версию JDK и фактическое выполнение.

**Разобраться в инструменте**　[JUnit · руководство по проверкам · EN](https://docs.junit.org/current/user-guide/) · [Gradle · тестирование Java · EN](https://docs.gradle.org/current/userguide/java_testing.html)

**Практика**　Адаптация Java Circular Buffer. Ревью включения отключённых случаев отдельно от реализации.

[Exercism · Java · кольцевой буфер · EN](https://github.com/exercism/java/blob/15f60b96562b37647d9b174fc787acbefda450a2/exercises/practice/circular-buffer/src/test/java/CircularBufferTest.java)

<a id="t-rust"></a>

## rustc и cargo check

Недели [16](level-02.md#w16) · [20](level-03.md#w20) · [53](level-06.md#w53) · [59](level-06.md#w59) · [81](level-08.md#w81)

Проверяют типы, перемещение, срок жизни и допустимость ссылок до полного построения исполняемого файла.

**Как применять**　cargo check --all-targets. Найти первое перемещение или заимствование и место последующего использования. Уточнить требуемые features.

**Что может ускользнуть**　Автоматический clone может изменить стоимость и смысл владения. Проверка типов не запускает тесты и не завершает линковку.

**Разобраться в инструменте**　[Cargo · проверка компиляции · EN](https://doc.rust-lang.org/cargo/commands/cargo-check.html) · [Rust · ссылки и заимствование · RU](https://doc.rust-lang.ru/book/ch04-02-references-and-borrowing.html)

**Практика**　Адаптация Rustlings, move_semantics и lifetimes.

[Rustlings · перечень упражнений · EN](https://github.com/rust-lang/rustlings/tree/main/exercises)

<a id="t-rf"></a>

## rustfmt

Недели [16](level-02.md#w16)

Стандартизует оформление Rust с учётом версии языка и настроек проекта.

**Как применять**　cargo fmt --all -- --check. Отделить изменения отступов и переноса выражений от изменений поведения.

**Что может ускользнуть**　Разные toolchain или конфигурация дают разные результаты. Нужна одна версия локально и в CI.

**Разобраться в инструменте**　[Cargo · rustfmt · EN](https://doc.rust-lang.org/cargo/commands/cargo-fmt.html)

**Практика**　Адаптация MIT 1 к Cargo. Нет отдельного задания авторов на rustfmt.

[MIT · Code Quality, упражнения 1–3 · EN](https://missing.csail.mit.edu/2026/code-quality/)

<a id="t-cl"></a>

## Clippy

Недели [17](level-02.md#w17) · [66](level-06.md#w66) · [82](level-08.md#w82)

Ищет подозрительные конструкции, лишнюю работу и неидиоматичное использование Rust.

**Как применять**　cargo clippy --all-targets. Прочитать название lint и предлагаемую правку. Строгость предупреждений определяет проект. Проверить изменённые #[allow].

**Что может ускользнуть**　Подсказка не знает правил продукта. При изменении владения или ошибки сравнить поведение и тесты повторно.

**Разобраться в инструменте**　[Clippy · режимы запуска · EN](https://doc.rust-lang.org/stable/clippy/usage.html) · [Rustlings · 22_clippy, начальный пример · EN](https://github.com/rust-lang/rustlings/blob/main/exercises/22_clippy/clippy1.rs)

**Практика**　Адаптация Rustlings, каталог 22_clippy, первый опубликованный пример.

[Rustlings · 22_clippy, начальный пример · EN](https://github.com/rust-lang/rustlings/blob/main/exercises/22_clippy/clippy1.rs)

<a id="t-ct"></a>

## cargo test

Недели [17](level-02.md#w17) · [21](level-03.md#w21) · [32](level-03.md#w32) · [61](level-06.md#w61) · [81](level-08.md#w81)

Запускает тестовые цели Rust. Модульные тесты и внешний контракт библиотеки наблюдают разные уровни.

**Как применять**　cargo test, затем для проверки состава cargo test -- --list. Отдельно разобрать ignored. Для полного набора поддерживаемый раннер допускает --include-ignored после разделителя.

**Что может ускользнуть**　Фильтр, feature или отсутствующий модуль могут исключить часть проверок. Успех компиляции не является прогоном.

**Разобраться в инструменте**　[Cargo · запуск и отбор тестов · EN](https://doc.rust-lang.org/cargo/commands/cargo-test.html) · [Corrode · тесты в Rust · EN](https://github.com/corrode/write-yourself-some-tests)

**Практика**　Адаптация. Тесты Circular Buffer и локальная часть главы 7 Corrode.

[Exercism · Rust · кольцевой буфер · EN](https://github.com/exercism/rust/blob/9ec3e70e4e6dcce1ce9153a964a663fee58e4022/exercises/practice/circular-buffer/tests/circular_buffer.rs) · [Corrode · тесты в Rust · EN](https://github.com/corrode/write-yourself-some-tests)

<a id="t-tree"></a>

## Cargo tree и workspace

Недели [53](level-06.md#w53) · [68](level-07.md#w68) · [78](level-07.md#w78)

Раскрывает прямые и транзитивные зависимости, версии и границы пакетов.

**Как применять**　cargo tree -d показывает версии-дубликаты, cargo tree -i с именем пакета выводит обратные связи. Сопоставить с manifest и изменениями lock-файла.

**Что может ускользнуть**　Дублирование версий бывает необходимым. Факт зависимости не показывает фактическую частоту вызовов.

**Разобраться в инструменте**　[Cargo · дерево зависимостей · EN](https://doc.rust-lang.org/cargo/commands/cargo-tree.html) · [Rust · Cargo.toml и Cargo.lock · EN](https://doc.rust-lang.org/cargo/guide/cargo-toml-vs-cargo-lock.html) · [Cargo · границы пакетов · EN](https://doc.rust-lang.org/cargo/reference/workspaces.html)

**Практика**　Только пример справочника. Независимая задача на лишнюю зависимость не найдена.

[Cargo · дерево зависимостей · EN](https://doc.rust-lang.org/cargo/commands/cargo-tree.html)

<a id="t-prop"></a>

## fast-check и proptest

Недели [22](level-03.md#w22) · [29](level-03.md#w29) · [61](level-06.md#w61)

Многократно проверяют сформулированное свойство на сгенерированных входах и уменьшают найденный контрпример.

**Как применять**　Прочитать диапазон генератора, предусловия и проверяемое свойство. Сохранить seed или минимальный пример и повторить на исходной версии.

**Что может ускользнуть**　Тождественная проверка либо слишком узкий генератор пропустят дефект. Сначала вывести свойство из контракта.

**Разобраться в инструменте**　[fast-check · проверка свойств · EN](https://fast-check.dev/docs/tutorials/quick-start/) · [proptest · генерация случаев и сокращение · EN](https://github.com/proptest-rs/proptest)

**Практика**　По инструкции. Примеры двух библиотек. canonical-data даёт эталоны, задания на генератор для этого буфера нет.

[fast-check · проверка свойств · EN](https://fast-check.dev/docs/tutorials/quick-start/) · [proptest · генерация случаев и сокращение · EN](https://github.com/proptest-rs/proptest) · [Exercism · общие сценарии · кольцевой буфер · EN](https://github.com/exercism/problem-specifications/blob/81954f93026566a011560c8ae3a9a58f18c6b0fd/exercises/circular-buffer/canonical-data.json)

<a id="t-cov"></a>

## Покрытие тестами

Недели [30](level-03.md#w30) · [51](level-05.md#w51)

Считает исполненные строки, функции и ветви. Помогает обнаружить непосещённую развилку.

**Как применять**　Для готового Jest использовать --coverage, открыть отчёт по ветвям и сравнить с таблицей сценариев. Уточнить, какие файлы входят в знаменатель.

**Что может ускользнуть**　Исполненная ветвь могла ничего не проверять. Отчёт изучается вместе с assert и отрицательными случаями.

**Разобраться в инструменте**　[Jest · фильтры, отчёты, покрытие · EN](https://jestjs.io/docs/cli) · [MIT · Code Quality, упражнения 1–3 · EN](https://missing.csail.mit.edu/2026/code-quality/)

**Практика**　Частично. MIT 2, чтение отчёта и оценка тестов агента. Ручное дописывание исключено.

[MIT · Code Quality, упражнения 1–3 · EN](https://missing.csail.mit.edu/2026/code-quality/) · [309465 · какая правка в тестах ослабляет проверку · RU](https://stepik.org/lesson/2761795/step/11?unit=2802612)

<a id="t-mut"></a>

## StrykerJS и cargo-mutants

Недели [31](level-03.md#w31) · [67](level-07.md#w67)

Временно меняют выражения и наблюдают, упадут ли тесты. Это проверка чувствительности тестов.

**Как применять**　Только на копии и ограниченном модуле. В отчёте отдельно изучить выжившие изменения, эквивалентность, тайм-ауты и отсутствие покрытия.

**Что может ускользнуть**　Тесты могут не отличать равносильную замену. Не назначать процент самоцелью, оценивать риск наблюдаемого изменения.

**Разобраться в инструменте**　[StrykerJS · мутационное тестирование · EN](https://stryker-mutator.io/docs/stryker-js/introduction/) · [cargo-mutants · проверка силы тестов · EN](https://mutants.rs/)

**Практика**　По инструкции. Есть руководства и примеры, готового задания на обоих языках не найдено.

[StrykerJS · мутационное тестирование · EN](https://stryker-mutator.io/docs/stryker-js/introduction/) · [cargo-mutants · проверка силы тестов · EN](https://mutants.rs/)

<a id="t-boundary"></a>

## Ограничения импортов и пакетов

Недели [50](level-05.md#w50) · [67](level-07.md#w67) · [68](level-07.md#w68) · [97](level-09.md#w97) · [114](level-10.md#w114)

Превращают решение о направлении зависимостей в проверяемое ограничение.

**Как применять**　Разобрать no-restricted-imports, путь импорта и разрешённый публичный вход. Для Rust сопоставить модули, pub и граф пакетов с разрешёнными связями.

**Что может ускользнуть**　Проверка пути может пропустить реэкспорт, alias или связь через общую БД. Уточнить фактический граф.

**Разобраться в инструменте**　[ESLint · границы импортов · EN](https://eslint.org/docs/latest/rules/no-restricted-imports) · [Cargo · границы пакетов · EN](https://doc.rust-lang.org/cargo/reference/workspaces.html) · [DDD Crew · границы контекста · EN](https://github.com/ddd-crew/bounded-context-canvas)

**Практика**　Частично. В кате есть архитектурное решение. Упражнения на автоматическую проверку импортов к этой кате нет.

[ESLint · границы импортов · EN](https://eslint.org/docs/latest/rules/no-restricted-imports) · [Architecture Kata Toolkit · этапы 1–5 · EN](https://github.com/thomshaa/architecture-kata-toolkit)

<a id="t-wire"></a>

## Wireshark

Недели [33](level-04.md#w33) · [34](level-04.md#w34) · [35](level-04.md#w35) · [36](level-04.md#w36) · [37](level-04.md#w37) · [38](level-04.md#w38) · [39](level-04.md#w39) · [40](level-04.md#w40)

Показывает поля сетевых сообщений и порядок обмена в готовой записи.

**Как применять**　Открыть авторский файл HTTP, использовать фильтр отображения http, затем сверить номера кадров и TCP-сегменты без фильтра.

**Что может ускользнуть**　Отсутствие пакета в отфильтрованном списке не означает, что его нет в записи. Серверная логика по заголовкам не восстанавливается.

**Разобраться в инструменте**　[Kurose и Ross · HTTP v9.0, разделы 1–4 · EN](https://www-net.cs.umass.edu/wireshark-labs/Wireshark_HTTP_v9.0.pdf) · [Kurose и Ross · учебные трассы · EN](https://gaia.cs.umass.edu/kurose_ross/wireshark.php)

**Практика**　Самостоятельно. Лабораторная HTTP v9.0, части 1–4, только готовые трассы.

[Kurose и Ross · HTTP v9.0, разделы 1–4 · EN](https://www-net.cs.umass.edu/wireshark-labs/Wireshark_HTTP_v9.0.pdf)

<a id="t-fig"></a>

## Прототип и компоненты Figma

Недели [42](level-05.md#w42) · [43](level-05.md#w43) · [52](level-05.md#w52) · [96](level-09.md#w96)

Связывают структуру, переиспользуемые элементы, ограничения размеров и переходы.

**Как применять**　В упражнениях проверить изменение подписи экземпляра, изменение ширины, порядок переходов и возврат. Сохранить видимое состояние.

**Что может ускользнуть**　Кликабельный прототип не моделирует реальную скорость, клавиатуру и ошибки сервера. Для разбора пути допустим бумажный вариант.

**Разобраться в инструменте**　[М. Нищаков · Auto Layout, самостоятельная практика · RU](https://nischakov.ru/kurs-figma/auto-layout/) · [М. Нищаков · компоненты и экземпляры · RU](https://nischakov.ru/kurs-figma/components/) · [М. Нищаков · проверка прототипа · RU](https://nischakov.ru/kurs-figma/prototype/)

**Практика**　Частично. Разделы с заданием и самопроверкой. При отсутствии редактора остаётся пробел в Auto layout.

[М. Нищаков · Auto Layout, самостоятельная практика · RU](https://nischakov.ru/kurs-figma/auto-layout/) · [М. Нищаков · компоненты и экземпляры · RU](https://nischakov.ru/kurs-figma/components/)

<a id="t-dev"></a>

## DevTools, Network и Performance

Недели [39](level-04.md#w39) · [40](level-04.md#w40) · [45](level-05.md#w45) · [46](level-05.md#w46) · [62](level-06.md#w62) · [72](level-07.md#w72)

Показывают запросы браузера, инициатор и время работы на главном потоке.

**Как применять**　На своём клиенте выбрать событие, сопоставить запрос и ответ, затем интервал записи Performance с layout и paint. Убрать личные данные из отчёта.

**Что может ускользнуть**　Медленный интерфейс не всегда вызван сетью. Расширения и режимы имитации влияют на результат.

**Разобраться в инструменте**　[Chrome DevTools · Сеть · RU](https://developer.chrome.com/docs/devtools/network?hl=ru) · [Chrome DevTools · Performance · RU](https://developer.chrome.com/docs/devtools/performance?hl=ru)

**Практика**　По инструкции. Профиль Chrome и отдельно упражнение о кеше. Перенос на свой UI не имеет авторского эталона.

[Chrome DevTools · Performance · RU](https://developer.chrome.com/docs/devtools/performance?hl=ru) · [Kurose и Ross · интерактивные задачи · EN](https://gaia.cs.umass.edu/kurose_ross/interactive/)

<a id="t-light"></a>

## Lighthouse

Недели [46](level-05.md#w46) · [52](level-05.md#w52)

Лабораторно оценивает загрузку страницы и ряд автоматизируемых свойств интерфейса.

**Как применять**　Проверить режим и ограничения запуска. Открыть отдельную метрику и связанный элемент, повторить несколько раз в одинаковой среде.

**Что может ускользнуть**　Изменение оценки за один запуск не гарантирует улучшение опыта пользователя. Сравнивать реальные пути и условия.

**Разобраться в инструменте**　[Chrome · аудит Lighthouse · RU](https://developer.chrome.com/docs/lighthouse/overview?hl=ru) · [web.dev · метрики загрузки · RU](https://web.dev/articles/vitals?hl=ru)

**Практика**　По инструкции. Запуск аудита. Самостоятельного упражнения для Conduit нет.

[Chrome · аудит Lighthouse · RU](https://developer.chrome.com/docs/lighthouse/overview?hl=ru)

<a id="t-axe"></a>

## axe и доступность

Недели [44](level-05.md#w44) · [49](level-05.md#w49) · [51](level-05.md#w51)

Проверяют формализуемые правила по фактическому DOM в конкретном состоянии страницы.

**Как применять**　Для найденного нарушения прочитать правило, узел и состояние. После исправления GPT повторить проверку и пройти путь клавиатурой.

**Что может ускользнуть**　Автоматизация не определит, понятен ли текст ошибки, удобно ли исправление и виден ли фокус в каждом состоянии.

**Разобраться в инструменте**　[Playwright · axe и доступность · EN](https://playwright.dev/docs/accessibility-testing) · [WAI · модальный диалог · EN](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)

**Практика**　Частично. Интеграция по примеру и самостоятельная проверка кнопки по USWDS.

[Playwright · axe и доступность · EN](https://playwright.dev/docs/accessibility-testing) · [USWDS · тесты кнопки · EN](https://designsystem.digital.gov/components/button/accessibility-tests/)

<a id="t-pw"></a>

## Playwright

Недели [80](level-07.md#w80) · [83](level-08.md#w83) · [106](level-09.md#w106)

Проверяет действия пользователя в браузере и наблюдаемый результат с ожиданиями.

**Как применять**　Уточнить baseURL и TEST_MODE. Запустить согласованные сценарии из playtests локально. При падении открыть первый шаг trace, проверить локатор и реакцию интерфейса.

**Что может ускользнуть**　Повторный успех может скрыть нестабильность. Разделять пропуски режима, внешние подмены, провалы и успешные повторы.

**Разобраться в инструменте**　[Playwright · устойчивые тесты · EN](https://playwright.dev/docs/best-practices) · [Conduit · параметры Playwright · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/playwright.base.ts) · [Conduit · режимы запуска · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/helpers/config.ts)

**Практика**　Адаптация RealWorld. Режим fullstack для собственной связки. Сверить поддерживаемые операции.

[Conduit · Playwright · auth · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/auth.spec.ts) · [Conduit · Playwright · articles · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/articles.spec.ts) · [Conduit · Playwright · comments · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/comments.spec.ts)

<a id="t-api"></a>

## OpenAPI

Недели [54](level-06.md#w54) · [62](level-06.md#w62) · [63](level-06.md#w63) · [64](level-06.md#w64) · [91](level-08.md#w91) · [115](level-10.md#w115)

Описывает пути, методы, схемы тел и коды ответов на границе клиента и сервера.

**Как применять**　Сопоставить операцию и обязательные поля со значением в Hurl и типами клиента. Зафиксировать несовместимое изменение в контракте.

**Что может ускользнуть**　Схема не выражает все ограничения прав и последовательности операций. При расхождении зафиксировать обе версии.

**Разобраться в инструменте**　[OpenAPI · спецификация · EN](https://spec.openapis.org/oas/latest.html) · [Conduit · OpenAPI · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/openapi.yml)

**Практика**　Самостоятельный разбор опубликованного контракта и регистрационного примера.

[Conduit · OpenAPI · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/openapi.yml) · [Conduit · Hurl · auth · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/auth.hurl)

<a id="t-http"></a>

## Hurl и Bruno

Недели [54](level-06.md#w54) · [60](level-06.md#w60) · [61](level-06.md#w61) · [64](level-06.md#w64) · [65](level-06.md#w65) · [66](level-06.md#w66) · [80](level-07.md#w80) · [115](level-10.md#w115)

Выполняют последовательности запросов и проверок. Hurl — исходный набор RealWorld, Bruno — производная коллекция для просмотра.

**Как применять**　Проверить адрес локального стенда, переменные host и uid, выбранную группу запросов. Сопоставить первое несовпадение статуса, JSON или заголовка.

**Что может ускользнуть**　Два клиента на одной коллекции не дают двух независимых доказательств. Состояние прошлой сессии влияет на повтор.

**Разобраться в инструменте**　[Hurl · первое условие HTTP · EN](https://hurl.dev/docs/tutorial/your-first-hurl-file.html) · [Bruno · локальные коллекции · EN](https://docs.usebruno.com/) · [Conduit · инструкции для Hurl и Bruno · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/README.md) · [Conduit · запуск набора Hurl · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/run-api-tests-hurl.sh)

**Практика**　Адаптация трёх опубликованных наборов. Bruno удобен для отдельного шага.

[Conduit · Hurl · auth · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/auth.hurl) · [Conduit · Hurl · articles · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/articles.hurl) · [Conduit · Hurl · comments · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/comments.hurl) · [Conduit · Bruno · коллекции · EN](https://github.com/realworld-apps/realworld/tree/4248dbe042138a357578c15a655a38c12abba353/specs/api/bruno)

<a id="t-sql"></a>

## PostgreSQL и EXPLAIN

Недели [55](level-06.md#w55) · [56](level-06.md#w56) · [57](level-06.md#w57) · [58](level-06.md#w58) · [99](level-09.md#w99) · [103](level-09.md#w103) · [104](level-09.md#w104)

Планировщик оценивает стоимость и объём данных, выбирает соединения и способ доступа к таблице.

**Как применять**　Прочитать узлы от источника строк вверх, сравнить оценку и реальные строки с учётом loops. EXPLAIN ANALYZE исполняет запрос. Для занятий только чтение в учебной базе.

**Что может ускользнуть**　Малая таблица оправдывает последовательный просмотр. Стоимость плана не равна миллисекундам.

**Разобраться в инструменте**　[Postgres Pro · EXPLAIN · RU](https://postgrespro.ru/docs/postgresql/current/using-explain) · [Моргунов · SQL, контрольные задания · RU](https://edu.postgrespro.ru/sql_primer.pdf) · [Postgres Pro · индексы · RU](https://postgrespro.ru/docs/postgresql/current/indexes-types)

**Практика**　Адаптация контрольных заданий глав 8 и 10. SQL генерирует GPT.

[Моргунов · SQL, контрольные задания · RU](https://edu.postgrespro.ru/sql_primer.pdf)

<a id="t-db"></a>

## SQLx и миграции

Недели [57](level-06.md#w57) · [59](level-06.md#w59) · [65](level-06.md#w65) · [77](level-07.md#w77) · [82](level-08.md#w82) · [98](level-09.md#w98) · [118](level-10.md#w118)

Связывают Rust и схему БД. Проверка макроса зависит от схемы и версии метаданных.

**Как применять**　Проверить базу для сборки, соответствие null полям Option, порядок миграций и результаты на чистой и существующей учебной схеме. Для offline-проверки сверить метаданные.

**Что может ускользнуть**　Корректный тип запроса не гарантирует сохранности данных и права записи. Откат бинарного файла может не вернуть прежнюю схему.

**Разобраться в инструменте**　[SQLx · проверка запроса и схема · EN](https://docs.rs/sqlx/latest/sqlx/macro.query.html) · [SQLx · API · EN](https://docs.rs/sqlx/latest/sqlx/) · [Postgres Pro · ограничения · RU](https://postgrespro.ru/docs/postgresql/current/ddl-constraints)

**Практика**　Частично. Локальные упражнения Corrode, главы 3–4 и 7. Совместимость двух релизов не задана.

[Corrode · практикум Axum и SQLx · EN](https://github.com/corrode/write-yourself-a-web-app) · [Corrode · тесты в Rust · EN](https://github.com/corrode/write-yourself-some-tests)

<a id="t-docker"></a>

## Docker и Compose

Недели [71](level-07.md#w71) · [72](level-07.md#w72) · [74](level-07.md#w74) · [77](level-07.md#w77)

Воспроизводят окружение, связывают процессы в сети и отделяют данные от контейнера.

**Как применять**　docker compose config, ps и logs на учебной конфигурации. Перед публикацией вывода удалить секреты. Сверить имя сервиса, порт, состояние и том.

**Что может ускользнуть**　Статус running не доказывает готовность приложения или сохранность БД. Не удалять том ради успешного запуска.

**Разобраться в инструменте**　[Docker · workshop · EN](https://docs.docker.com/get-started/workshop/) · [Compose · пример · EN](https://docs.docker.com/compose/gettingstarted/) · [Хельсинки · Docker networking · EN](https://courses.mooc.fi/org/uh-cs/courses/devops-with-docker/chapter-3/docker-networking) · [Хельсинки · тома и прокси · EN](https://courses.mooc.fi/org/uh-cs/courses/devops-with-docker/chapter-3/volumes-in-action)

**Практика**　Адаптация упражнений DevOps with Docker о сети и томах.

[DevOps Exercises · containers · EN](https://github.com/bregman-arie/devops-exercises/blob/master/topics/containers/README.md) · [Хельсинки · Docker networking · EN](https://courses.mooc.fi/org/uh-cs/courses/devops-with-docker/chapter-3/docker-networking) · [Хельсинки · тома и прокси · EN](https://courses.mooc.fi/org/uh-cs/courses/devops-with-docker/chapter-3/volumes-in-action)

<a id="t-hook"></a>

## pre-commit

Недели [73](level-07.md#w73)

Запускает выбранные проверки до фиксации изменений.

**Как применять**　В готовом окружении pre-commit run --all-files. Различать отказ проверки и автоматическое изменение содержимого. Просмотреть новый diff.

**Что может ускользнуть**　Локальный хук можно пропустить. Нужны соответствующие проверки на чистой копии в CI.

**Разобраться в инструменте**　[pre-commit · хуки и режимы запуска · EN](https://pre-commit.com/)

**Практика**　По инструкции. Есть руководство по настройке, отдельного проверяемого задания не найдено.

[pre-commit · хуки и режимы запуска · EN](https://pre-commit.com/)

<a id="t-ci"></a>

## GitHub Actions и непрерывная интеграция

Недели [73](level-07.md#w73) · [74](level-07.md#w74) · [80](level-07.md#w80) · [100](level-09.md#w100)

Воспроизводит проверки на событиях репозитория с заданными правами, средой и зависимостями.

**Как применять**　Определить событие, нужные задания, версии среды и права. Сопоставить локальные команды с действиями на чистой копии. Найти первый отказ, проверить skipped и continue-on-error.

**Что может ускользнуть**　Зелёная отметка при пропуске нужной ветки бесполезна. Для бесплатного пути разбирать YAML и локальные команды без публикации. Удалённая проверка тогда остаётся открытой.

**Разобраться в инструменте**　[GitHub Actions · как устроена автоматизация · RU](https://docs.github.com/ru/actions/get-started/understand-github-actions) · [GitHub Actions · EN](https://docs.github.com/en/actions/get-started/understand-github-actions)

**Практика**　Адаптация MIT 3 и Test with Actions. Удалённый запуск только при доступном бесплатном окружении и разрешении.

[MIT · Code Quality, упражнения 1–3 · EN](https://missing.csail.mit.edu/2026/code-quality/) · [GitHub Skills · Test with Actions · EN](https://github.com/skills/test-with-actions)

<a id="t-deps"></a>

## RustSec и Dependabot

Недели [78](level-07.md#w78) · [119](level-10.md#w119)

Сопоставляют известные проблемы с графом версий в зависимостях.

**Как применять**　Из сообщения выделить пакет, путь включения, диапазон и исправленную версию. Проверить lock-файл, совместимость и повторный прогон после предлагаемого обновления.

**Что может ускользнуть**　Совпадение версии требует анализа достижимости. Пустой отчёт не исключает неизвестные дефекты. Облачные уведомления зависят от настроек.

**Разобраться в инструменте**　[RustSec · проверка зависимостей · EN](https://rustsec.org/) · [Dependabot · оповещения о зависимостях · RU](https://docs.github.com/ru/code-security/tutorials/secure-your-dependencies/dependabot-quickstart)

**Практика**　Только документация. Готовой общей лабораторной для Rust и TS не найдено.

[RustSec · проверка зависимостей · EN](https://rustsec.org/) · [Dependabot · оповещения о зависимостях · RU](https://docs.github.com/ru/code-security/tutorials/secure-your-dependencies/dependabot-quickstart)

<a id="t-secrets"></a>

## Поиск секретов и разрешения

Недели [60](level-06.md#w60) · [70](level-07.md#w70) · [78](level-07.md#w78) · [112](level-10.md#w112)

Отмечает похожие на учётные данные строки. Права задания определяют доступ процесса к ресурсам.

**Как применять**　В учебных примерах читать только тип сигнала и путь. Реальный ключ не передавать GPT. При инциденте остановить использование и передать владельцу для отзыва и замены.

**Что может ускользнуть**　Сканер пропускает неизвестные форматы, а учебные значения могут вызвать ложный сигнал. Удаление строки не отзывает ключ.

**Разобраться в инструменте**　[GitHub · уведомления об утечках секретов · RU](https://docs.github.com/ru/code-security/concepts/secret-security/secret-scanning) · [GitHub Actions · как устроена автоматизация · RU](https://docs.github.com/ru/actions/get-started/understand-github-actions) · [Codex · разрешения · EN](https://developers.openai.com/codex/agent-approvals-security/)

**Практика**　Частично. Профиль риска NIST и справка. Независимого задания на конфигурацию сканера нет.

[GitHub · уведомления об утечках секретов · RU](https://docs.github.com/ru/code-security/concepts/secret-security/secret-scanning) · [NIST · профили CSF · EN](https://www.nist.gov/cyberframework/profiles)

<a id="t-otel"></a>

## OpenTelemetry

Недели [75](level-07.md#w75) · [79](level-07.md#w79)

Связывает участки распределённого запроса через идентификатор трассы и родительские связи.

**Как применять**　В готовом Demo открыть запрос, найти критический путь, сравнить интервалы и ошибки участков. Сопоставить с пользовательским симптомом.

**Что может ускользнуть**　Сумма длительностей параллельных участков завышает задержку. Пропуск выборки делает трассу неполной.

**Разобраться в инструменте**　[OpenTelemetry Demo · EN](https://opentelemetry.io/docs/demo/) · [OpenTelemetry Demo · сценарии сбоев · EN](https://opentelemetry.io/docs/demo/feature-flags/)

**Практика**　Частично. Сценарий Demo и учебная практика по трассам, перенос на Conduit отдельно.

[OpenTelemetry Demo · сценарии сбоев · EN](https://opentelemetry.io/docs/demo/feature-flags/) · [k6 · связь нагрузки, журналов и трасс · RU](https://potapov.me/ru/education/courses/k6-load-testing/11-analysis-observability)

<a id="t-prom"></a>

## Prometheus и Grafana

Недели [75](level-07.md#w75) · [76](level-07.md#w76) · [79](level-07.md#w79) · [100](level-09.md#w100) · [118](level-10.md#w118)

Первый хранит и запрашивает временные ряды, вторая показывает результат с заданными фильтрами.

**Как применять**　Уточнить тип метрики, единицу, метки, запрос и диапазон времени. Проверить числитель, знаменатель и наличие данных перед выводом о сбое.

**Что может ускользнуть**　Пустой график не равен нулю событий. Исключить идентификаторы пользователей из меток и чрезмерное число рядов.

**Разобраться в инструменте**　[Prometheus · метрики · EN](https://prometheus.io/docs/prometheus/latest/getting_started/) · [Grafana · работа с панелями · EN](https://grafana.com/tutorials/grafana-fundamentals/)

**Практика**　Частично. Практика по метрикам и порогам. Готового задания на весь путь до панели Conduit нет.

[k6 · связь нагрузки, журналов и трасс · RU](https://potapov.me/ru/education/courses/k6-load-testing/11-analysis-observability) · [k6 · метрики и пороги по цели сервиса · RU](https://potapov.me/ru/education/courses/k6-load-testing/09-metrics-checks-thresholds)

<a id="t-k6"></a>

## k6 и пороги

Недели [76](level-07.md#w76)

Применяет профиль нагрузки и сравнивает измерения с порогами успешности.

**Как применять**　Только на локальном учебном стенде. До запуска проверить пределы нагрузки и адрес. В отчёте сопоставить p95, частоту ошибок и объём выборки с условиями.

**Что может ускользнуть**　Небольшой локальный прогон не предсказывает промышленную мощность. Быстрый ошибочный ответ искажает оценку скорости.

**Разобраться в инструменте**　[k6 · критерии успешности прогона · EN](https://grafana.com/docs/k6/latest/using-k6/thresholds/) · [k6 · запуск в локальной среде · EN](https://grafana.com/docs/k6/latest/get-started/running-k6/)

**Практика**　Частично. Практический раздел о порогах и локальные примеры QuickPizza.

[k6 · метрики и пороги по цели сервиса · RU](https://potapov.me/ru/education/courses/k6-load-testing/09-metrics-checks-thresholds) · [Grafana · локальный стенд QuickPizza · EN](https://github.com/grafana/quickpizza)

<a id="t-eval"></a>

## Minsearch, TF-IDF, SVD и ROUGE

Недели [85](level-08.md#w85) · [87](level-08.md#w87) · [90](level-08.md#w90) · [92](level-08.md#w92)

Измеряют попадание нужного документа и два разных вида сходства ответа. TF-IDF учитывает частоту слов, SVD уменьшает размерность.

**Как применять**　Сначала проверить ID и соответствие строк. Для Q1 считать попадание среди найденных, Q5 — среднее косинусов, Q6 — среднее ROUGE-1 F1 по парам.

**Что может ускользнуть**　Одинаковые слова не гарантируют одинаковый смысл. Корпус и способ подготовки существенно влияют на результат.

**Разобраться в инструменте**　[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [D2L · сходство слов · EN](https://d2l.ai/chapter_natural-language-processing-pretraining/similarity-analogy.html)

**Практика**　Адаптация Zoomcamp Q1, Q5 и Q6. Выходы модели уже опубликованы.

[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv) · [Zoomcamp · эталон поиска · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/ground-truth-data.csv) · [Zoomcamp · документы с идентификаторами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/documents-with-ids.json)

<a id="t-ml"></a>

## NumPy, pandas и PyTorch

Недели [84](level-08.md#w84) · [85](level-08.md#w85) · [86](level-08.md#w86) · [88](level-08.md#w88) · [99](level-09.md#w99) · [103](level-09.md#w103) · [105](level-09.md#w105)

Представляют массивы, таблицы и тензоры. Операция по оси определяет, какие наблюдения объединяются.

**Как применять**　Проверить форму, тип, пропуски, размер до и после группировки и направление умножения. В PyTorch проследить вход, выход и зависимость потерь от параметра.

**Что может ускользнуть**　Допустимое автоматическое расширение размерностей может дать бессмысленный результат. Сверять оси с таблицей и единицами.

**Разобраться в инструменте**　[300174 · Суммы по осям · RU](https://stepik.org/lesson/2601779/step/7?unit=2641257) · [300174 · pandas · выручка по городам · RU](https://stepik.org/lesson/2601785/step/6?unit=2641263) · [PyTorch · тензоры · EN](https://docs.pytorch.org/tutorials/beginner/basics/tensorqs_tutorial.html)

**Практика**　Адаптация PyTorch Fundamentals 00, задания 2–3, и упражнений по массивам.

[PyTorch · тетрадь 00, упражнения · EN](https://github.com/mrdbourke/pytorch-deep-learning/blob/main/extras/exercises/00_pytorch_fundamentals_exercises.ipynb) · [NumPy 100 · задачи без ответов · EN](https://github.com/rougier/numpy-100/blob/master/100_Numpy_exercises.md) · [300174 · pandas · выручка по городам · RU](https://stepik.org/lesson/2601785/step/6?unit=2641263)
