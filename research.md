[Программа](program.md) · [Календарь](index.html) · [Указатель источников](sources.md)

# Исследование материалов и решения для версии 4.0

Срез на 16 декабря 2026 года. Отдельно рассматривались учебные методики, авторские условия, тестовые файлы, учебники и справочники. Русский — основной язык. Для английского используются текст, примеры, исходные файлы и данные. Оплата курса, API и облачной инфраструктуры исключена из обязательных условий. Бесплатная регистрация и собственная среда иногда необходимы.

## Как выбирались материалы

Приоритет у официальных документов, открытых спецификаций, упражнений с проверяемым результатом и предметных кейсов. При отсутствии упражнения сохраняется точный пробел. Если материал предполагает собственноручное решение, его не заменяют отправкой GPT. Локальная переработка условий и критерия защиты — редакционное решение. По каждому набору применимы правила первоисточника.

## Что известно о делегировании

Shen и Tamkin исследовали освоение незнакомой асинхронной библиотеки. В эксперименте группа с ИИ хуже справилась с частью заданий на понимание и диагностику. Этот результат нельзя напрямую переносить на три года обучения подростков или на любой стек. В программу включены собственный прогноз, самостоятельное чтение и защита без чата.

[Shen, Tamkin · How AI Impacts Skill Formation · EN](https://arxiv.org/abs/2601.20245)

## Что предлагают учебные программы

В курсе CMU P3 и P4 реализацию передают ИИ после подготовки требований, макетов и модульного решения. P5 вводит отдельное проектирование проверок. Язык оригинала и инфраструктура курса не предписывают Rust, TypeScript или облако нашему маршруту. Используется метод.

[CMU 17-316/616 · работа с ИИ и личная рефлексия · EN](https://ai-developer-tools.github.io/syllabus/) · [CMU · требования и подтверждение спроса · EN](https://ai-developer-tools.github.io/project/p1/) · [CMU · спецификации и зависимости · EN](https://ai-developer-tools.github.io/project/p2/) · [CMU · макеты и генерация клиента · EN](https://ai-developer-tools.github.io/project/p3/) · [CMU · модель модулей и генерация сервера · EN](https://ai-developer-tools.github.io/project/p4/) · [CMU · спецификация тестов и контроль ИИ · EN](https://ai-developer-tools.github.io/project/p5/) · [CMU · демонстрация и разбор · EN](https://ai-developer-tools.github.io/project/p7/)

## Где есть упражнение на работу с агентом

В русскоязычной «Переговорке» есть условия для приёмочных примеров, анализа ослабленного теста, планирования и реализации с агентом. Отделены задания с текстовым ответом, кодом и ограничением на собственноручное выполнение. Локальный формат не предусматривает автозачёт всей программы Stepik.

[Stepik 309465 · «Переговорка» · RU](https://stepik.org/course/309465/promo) · [309465 · таблица примеров для book · RU](https://stepik.org/lesson/2761791/step/14?unit=2802608) · [309465 · какая правка в тестах ослабляет проверку · RU](https://stepik.org/lesson/2761795/step/11?unit=2802612) · [309465 · ревью book от агента · RU](https://stepik.org/lesson/2761795/step/12?unit=2802612) · [309465 · реализация reschedule · RU](https://stepik.org/lesson/2761796/step/11?unit=2802613) · [309465 · тесты для free_slots · RU](https://stepik.org/lesson/2761794/step/11?unit=2802611)

## Как учить контролю качества

MIT Missing Semester 2026 предлагает упражнения по форматированию, линтерам, покрытию, CI и агентной работе. Упражнения 1 и 3 Code Quality подходят для локального переноса. В упражнении 2 оставлена проверка предложений агента, исключён ручной этап. В Agentic Coding для маршрута интересны упражнения 3 и 4. Сравнение с ручным набором кода пропускается.

[MIT · Code Quality, упражнения 1–3 · EN](https://missing.csail.mit.edu/2026/code-quality/) · [MIT · Agentic Coding, упражнения 3–4 · EN](https://missing.csail.mit.edu/2026/agentic-coding/)

## Как формулировать задачу для GPT

Официальные рекомендации OpenAI дают структуру цели, контекста, ограничений и проверки. Отдельно рассмотрены правила проекта, журнал действий, контроль разрешений и построчное ревью. Платная среда и конкретная версия интерфейса не нужны для чтения.

[OpenAI · цель, контекст, проверка и ревью · EN](https://learn.chatgpt.com/guides/best-practices) · [Codex · локальное ревью изменений · EN](https://learn.chatgpt.com/docs/code-review?surface=app) · [OpenAI · среда разработки с агентами · RU](https://openai.com/ru-RU/index/harness-engineering/) · [Codex · разрешения · EN](https://developers.openai.com/codex/agent-approvals-security/) · [OpenAI · доступ к Codex по тарифу ChatGPT · RU](https://help.openai.com/ru-ru/articles/11369540-using-codex-with-your-chatgpt-plan) · [OpenAI · возраст и участие взрослого · RU](https://help.openai.com/ru-ru/articles/8313401-is-chatgpt-safe-for-all-ages)

## Откуда берутся решения по архитектуре

Microsoft Learn и карта системного дизайна дают русскую теорию. DDD Crew, C4, ADR и UML задают формы записи. Для самостоятельного проектирования служит Architectural Katas с описанными этапами и примерами защиты. Шаблон диаграммы сам по себе практикой не считается.

[Microsoft · анализ домена · RU](https://learn.microsoft.com/ru-ru/azure/architecture/microservices/model/domain-analysis) · [Microsoft Learn · архитектурные принципы · RU](https://learn.microsoft.com/ru-ru/dotnet/architecture/modern-web-apps-azure/architectural-principles) · [System Design · монолит, модульный монолит и микросервисы · RU](https://butyavk.github.io/system-design/ru/architecture/monolith-and-microservices/) · [DDD Crew · границы контекста · EN](https://github.com/ddd-crew/bounded-context-canvas) · [C4 · уровни представления системы · EN](https://c4model.com/diagrams) · [ADR · контекст, решение, последствия · RU](https://architecture-decision-record.github.io/ru-001/) · [Architecture Kata Toolkit · этапы 1–5 · EN](https://github.com/thomshaa/architecture-kata-toolkit) · [The Kata Log · защита решений финалистов · EN](https://github.com/TheKataLog)

## Почему выбрана одна структура и четыре набора

Общий источник Exercism задаёт смысл буфера. Различия языковых файлов дают материал для ревью владения, исключений и тестов. Сравнение 26 структур шире фактического покрытия опубликованными проверками.

[Exercism · условия Circular Buffer · EN](https://github.com/exercism/rust/blob/9ec3e70e4e6dcce1ce9153a964a663fee58e4022/exercises/practice/circular-buffer/.docs/instructions.md) · [Exercism · общие сценарии · кольцевой буфер · EN](https://github.com/exercism/problem-specifications/blob/81954f93026566a011560c8ae3a9a58f18c6b0fd/exercises/circular-buffer/canonical-data.json) · [Exercism · Rust · кольцевой буфер · EN](https://github.com/exercism/rust/blob/9ec3e70e4e6dcce1ce9153a964a663fee58e4022/exercises/practice/circular-buffer/tests/circular_buffer.rs) · [Exercism · TypeScript · кольцевой буфер · EN](https://github.com/exercism/typescript/blob/73ab2c1b210431092f5a45683a96e2d3fb3012d1/exercises/practice/circular-buffer/circular-buffer.test.ts) · [Exercism · Java · кольцевой буфер · EN](https://github.com/exercism/java/blob/15f60b96562b37647d9b174fc787acbefda450a2/exercises/practice/circular-buffer/src/test/java/CircularBufferTest.java) · [Exercism · Python · кольцевой буфер · EN](https://github.com/exercism/python/blob/d7173aa802eb07e9632c067df95422edd060bb3c/exercises/practice/circular-buffer/circular_buffer_test.py)

## Почему RealWorld

Контракт, шаблоны, независимые HTTP-сценарии и тесты интерфейса позволяют защищать систему по частям. Реализация на Axum и клиент React с TS выбраны в программе. Старый пример Rust полезен для чтения устройства, критерием приёмки служит выбранная спецификация.

[RealWorld · Conduit · EN](https://github.com/realworld-apps/realworld) · [LaunchBadge · пример на Rust, Axum и SQLx · EN](https://github.com/launchbadge/realworld-axum-sqlx) · [Conduit · OpenAPI · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/openapi.yml) · [Conduit · контракт селекторов · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/SELECTORS.md) · [Conduit · запуск набора Hurl · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/run-api-tests-hurl.sh) · [Conduit · режимы запуска · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/helpers/config.ts)

## Как изучать ИИ без затрат на вызовы

У Zoomcamp опубликованы корпус, эталоны и ответы. Для воспроизводимости взята часть задания с текстовым поиском и двумя мерами сходства. Результат расчёта не подменяет оценку фактов или поведения новой модели.

[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · документы с идентификаторами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/documents-with-ids.json) · [Zoomcamp · эталон поиска · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/ground-truth-data.csv) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv)

## Что нашлось при дополнительном поиске

Для x86 есть опубликованное задание с ключом об итоговом значении регистра. Для вывода модели и MCP нашлись вопросы с самопроверкой. Они покрывают часть механизма. Пошаговая трасса, сравнительные измерения и откат вызова остаются открытыми темами.

[CSci 2021 · регистры x86-64 · вопрос 4 с ключом · EN](https://classpages.cselabs.umn.edu/Spring-2020/csci2021/exams/midterm1-spring2020-soln.pdf#page=5) · [METANIT · x86-64, флаги и переходы · RU](https://metanit.com/assembler/tutorial/2.5.php) · [AIML Rounds · память и квантование, вопросы 1, 2 и 4 · EN](https://aimlrounds.com/quiz/inference-and-serving/) · [Hugging Face · выбор способа квантования · EN](https://huggingface.co/docs/transformers/en/quantization/selecting) · [Hugging Face · проверка понимания MCP · EN](https://huggingface.co/learn/context-course/unit2/quiz1)

## Что удалось проверить

Проверка охватывает доступность страниц, типы шагов Stepik, наличие условий и устройство выбранных наборов. Для Stepik 309465 просмотрена структура 128 шагов и выделены 16 полей с текстовым ответом или кодом. Для четырёх исходных курсов сохранена карта уроков. В 1547 обнаружены только заголовки. Для GitHub при ограничении просмотра страниц проверялись исходные файлы. У RealWorld учтено расхождение префикса /api. У Zoomcamp проверены актуальные пути внутри cohorts/2025. Подробные ссылки и оговорки есть в [описании работ](projects.md).

| Статус источника | Записей |
| --- | --- |
| Страница ответила | 461 |
| Stepik · video · тип шага подтверждён | 26 |
| Stepik · text · тип шага подтверждён | 117 |
| Stepik · string · условие доступно | 8 |
| Stepik · code · условие доступно | 8 |
| Stepik · code · тип шага подтверждён | 50 |
| Проверен текст или условие | 5 |
| Курс и условия проверены | 1 |
| Текст открыт при повторной проверке | 44 |
| Получен исходный файл | 23 |
| Тема из карты Stepik | 4 |
| Подтверждён только заголовок | 11 |
| PDF доступен | 17 |
| Stepik · choice · тип шага подтверждён | 11 |
| Stepik · sql · тип шага подтверждён | 25 |
| Ссылка на курс, шаг не подтверждён | 4 |
| Страница найдена поиском | 1 |

В реестре 816 записей. Один курс может содержать несколько записей для разных шагов. Получение страницы, PDF или исходника не подтверждает работоспособность сервиса, автозачёт, доступность в каждом регионе или пожизненную бесплатность. Внешние проекты и упражнения целиком в рамках исследования не выполнялись.

## Покрытие содержанием

| Режим | Блоков | Граница вывода |
| --- | --- | --- |
| Самостоятельный разбор | 63 | Сначала самостоятельно разобрать исходный вопрос, наблюдение, трассу или шаблон. GPT можно подключить к критике вывода после своей попытки. |
| Задача с разрешённым ИИ | 1 | В указанном шаге автор предусматривает участие агента. Остальные шаги этого же курса имеют собственные правила. |
| Локальная адаптация с GPT | 79 | Опубликованное условие перенесено в локальный формат. GPT готовит реализацию или изменение, ученик сохраняет исходный эталон и проверяет результат. |
| Частично | 88 | Доступна только часть цели. Разобрать найденный фрагмент. Любая программная часть здесь является локальной адаптацией с GPT. |
| По инструкции | 9 | Повторить или прочитать пример автора, проследить результат. Самостоятельная проверка навыка остаётся открытой. |

Подробности по каждой неделе приведены в [реестре практики](practice.md). В [реестре пробелов](gaps.md) отдельно отмечены слабые места тематических блоков и инструментов. При обновлении ссылки нужно заново проверить вид материала, условие и критерий приёмки, сохранив исходную ревизию для сравнения.
