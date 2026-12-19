[Программа](program.md) · [Календарь](index.html) · [Указатель источников](sources.md)

# 8. Нейросети, поиск и качество ответов GPT

Год 3 · недели 81–92 · 180 часов · [Работа 8](projects.md#p8)

**Главный вопрос**　Что можно узнать о качестве поиска и ответа без доверия к генератору?

**На входе**　Python для чтения данных, векторы, статистика. Повторение встроено в недели 84–86.

**Среда**　Python, CPU, открытые файлы Zoomcamp. Зависимости из условия Q1, Q5, Q6. API-ключ, GPU и отдельный векторный сервер не нужны.

**Что защищаем**　Одна локальная репликация Q1, Q5 и Q6 на исходных FAQ, эталонах поиска и готовых ответах GPT.

**Критерий перехода**　Получены hit rate, средний косинус и средний ROUGE-1 F1 по правилам авторов. Отдельно объяснены различия поиска, текстового сходства и фактической верности.

**Траектория GPT**　Потери, градиент, трансформер, обучение и вывод, RAG, оценка поиска и ответов, вызовы инструментов. Указано, что измеряет каждый показатель и для какого решения его недостаточно.

[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · эталон поиска · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/ground-truth-data.csv) · [Zoomcamp · документы с идентификаторами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/documents-with-ids.json) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv)

[Проектирование](architecture.md) · [Ревью](reading.md) · [Проверки](tools.md) · [Порядок работы с GPT](ai.md) · [Ограничения](gaps.md)

Каждая неделя включает два блока по пять часов и пять часов работы над решением и его защитой. Вопросы и порядок разбора составлены редакцией. Условия берутся из указанных источников. Во всех программных частях реализацию, тесты и конфигурацию поручают GPT. На чтении и самостоятельном разборе сначала зафиксируйте собственный вывод. Выберите одно подходящее упражнение или фрагмент из альтернатив, остальные ссылки служат опорой.

| Неделя | Тема | Блок А | Блок Б |
| --- | --- | --- | --- |
| [81](level-08.md#w81) | Конкурентный Rust | [81а](practice.md#b81a) Send, Sync, потоки и разделяемое состояние | [81б](practice.md#b81b) Future, runtime и точки приостановки |
| [82](level-08.md#w82) | Границы фоновой работы и жизненный цикл данных | [82а](practice.md#b82a) Router, extractor, State и ответы Axum | [82б](practice.md#b82b) Пул подключений, миграции и типы SQLx |
| [83](level-08.md#w83) | Изменение контракта между Rust и TypeScript | [83а](practice.md#b83a) Совместимость типов и версий | [83б](practice.md#b83b) Многоплатформенность и стоимость замены |
| [84](level-08.md#w84) | До нейросетей. Массивы, таблицы и тензоры | [84а](practice.md#b84a) NumPy и pandas, форма массива и таблицы | [84б](practice.md#b84b) PyTorch, тип, форма, транспонирование |
| [85](level-08.md#w85) | От данных к модели | [85а](practice.md#b85a) Вектор, матрица, скалярное произведение и вероятность | [85б](practice.md#b85b) Линейная и логистическая модели, функция потерь |
| [86](level-08.md#w86) | Как учится нейронная сеть | [86а](practice.md#b86a) Нейрон, вход, вес, смещение и активация | [86б](practice.md#b86b) Обратное распространение ошибки и цепное правило |
| [87](level-08.md#w87) | Токены и представления | [87а](practice.md#b87a) Корпус, словарь, токен, BPE и длина контекста | [87б](practice.md#b87b) Векторное представление, семантика и близость |
| [88](level-08.md#w88) | Трансформер и генерация | [88а](practice.md#b88a) Внимание, запросы, ключи и значения | [88б](practice.md#b88b) Предобучение, дообучение и согласование с предпочтениями |
| [89](level-08.md#w89) | Мультимодальность и локальный запуск | [89а](practice.md#b89a) Изображения, латентное представление и условие | [89б](practice.md#b89b) Память модели, квантизация, локальный и удалённый вывод |
| [90](level-08.md#w90) | Поиск по документам | [90а](practice.md#b90a) Подготовка корпуса, разбиение и индекс | [90б](practice.md#b90b) Сборка контекста, ссылка и ответ при нехватке данных |
| [91](level-08.md#w91) | Инструменты и агенты | [91а](practice.md#b91a) Вызов инструмента, аргументы и наблюдение | [91б](practice.md#b91b) MCP, клиент, сервер, ресурсы и инструменты |
| [92](level-08.md#w92) | Качество ИИ и контроль со стороны человека | [92а](practice.md#b92a) Правило, модель, ручная альтернатива и ожидания пользователя | [92б](practice.md#b92b) Исправление, отказ от предложения и контроль действия |

<a id="w81"></a>

## Неделя 81. Конкурентный Rust

[Открыть календарь](index.html#w81) · Rust · 15 часов

**Опора**　Владение в Rust, потоки ОС, обработка ошибок и асинхронные операции.

**Инструменты**　[rustc и cargo check](tools.md#t-rust) · [cargo test](tools.md#t-ct)

**Как ограничить запрос GPT**　Открой параметры расчёта, источник данных и знаменатель. Отдели измеренное от ожидаемого, укажи, чего метрика не доказывает. В пределах текущей задачи используйте только применимые подсказки из [карты языков](ai.md#langs).

### [81а](practice.md#b81a) · Send, Sync, потоки и разделяемое состояние

**Локальная адаптация с GPT**　EN · Версию и зависимости сверить с источником. Только локально, без отправки.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Arc, Mutex, каналы и порядок захвата. В фокусе — rustc и cargo check. Проверяют типы, перемещение, срок жизни и допустимость ссылок до полного построения исполняемого файла. |
| 90 | Проектирование | Какой владелец допускает перенос задачи между потоками? Зафиксировать решение по теме «Модель владения сервиса». |
| 75 | Локальная адаптация с GPT | Раздел threads в Rustlings. Поручить GPT локальную реализацию по условию. Сверить патч с исходными примерами без отправки. |
| 75 | Ревью и проверка | Результаты rustlings threads и правила передачи данных. Обоснован способ передачи состояния между потоками. |

**Материалы**　[Rust Book · оригинал · EN](https://doc.rust-lang.org/book/) · [Асинхронный Rust · EN](https://rust-lang.github.io/async-book/) · [Rust · ссылки и заимствование · RU](https://doc.rust-lang.ru/book/ch04-02-references-and-borrowing.html)

**Условие или пример автора**　[Rustlings · перечень упражнений · EN](https://github.com/rust-lang/rustlings/tree/main/exercises)

### [81б](practice.md#b81b) · Future, runtime и точки приостановки

**Локальная адаптация с GPT**　EN · Только локально, без отправки.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Задачи, ожидание, отмена и ограничение параллелизма. В фокусе — cargo test. Запускает тестовые цели Rust. Модульные тесты и внешний контракт библиотеки наблюдают разные уровни. |
| 90 | Проектирование | Какой ресурс остаётся занят в точке await? Зафиксировать решение по теме «Границы параллельной обработки». |
| 75 | Локальная адаптация с GPT | Условие Dining Philosophers в разделе Async Exercises. Поручить GPT локальную реализацию по условию. Сверить патч с исходными примерами без отправки. |
| 75 | Ревью и проверка | Проверка по разделу Solution упражнения Dining Philosophers. Объяснены завершение и возможная взаимная блокировка. |

**Материалы**　[Tokio · учебник · EN](https://tokio.rs/tokio/tutorial) · [Comprehensive Rust · конкуренция · EN](https://google.github.io/comprehensive-rust/concurrency/async-exercises/dining-philosophers.html) · [MIT 18.01SC · производная, письменная часть · EN](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/pages/1.-differentiation/part-a-definition-and-basic-rules/session-1-introduction-to-derivatives/)

**Условие или пример автора**　[Comprehensive Rust · конкуренция · EN](https://google.github.io/comprehensive-rust/concurrency/async-exercises/dining-philosophers.html)

### Решение и защита

| Минуты | Часть | Ориентир |
| --- | --- | --- |
| 60 | Проектирование · решение по данным | Модель владения сервиса. Для этапа «Граница данных Zoomcamp. Структура входных документов и связь question, course и document. Ревью типов на знакомом API отдельно» отделить известные ограничения от допущений. Что можно узнать о качестве поиска и ответа без доверия к генератору? |
| 60 | Проектирование · представление и метрика | Границы параллельной обработки. Сопоставить выбранный вариант с ближайшей альтернативой. Указать, что может измениться при другом входе, масштабе или ограничении. |
| 90 | Итоговая работа · этап 1 из 12 | Граница данных Zoomcamp. Структура входных документов и связь question, course и document. Ревью типов на знакомом API отдельно. Сохранить только подтверждённую часть результата и отметить, что ещё не проверено. |
| 90 | Разбор без подсказки | Проверка кода ассистента на блокировку через await. Ссылка на состояние может пережить точку ожидания. Границу владения объясняют код и сообщение компилятора. Решение ученика — принять, вернуть на доработку или отложить до появления данных. |

**Источники этапа**　[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · документы с идентификаторами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/documents-with-ids.json) · [Zoomcamp · эталон поиска · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/ground-truth-data.csv)

**Метод**　[Hugging Face · трансформеры · RU](https://huggingface.co/learn/llm-course/ru/chapter1/4) · [Transformer Explainer · GPT-2 · EN](https://poloclub.github.io/transformer-explainer/) · [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Atlassian · премортем · EN](https://www.atlassian.com/team-playbook/plays/pre-mortem)

[Предыдущая неделя](level-07.md#w80) · [Работа 8](projects.md#p8) · [Следующая неделя](level-08.md#w82)

<a id="w82"></a>

## Неделя 82. Границы фоновой работы и жизненный цикл данных

[Открыть календарь](index.html#w82) · Rust, SQL · 15 часов

**Опора**　Cargo, HTTP, типы Rust и SQL.

**Инструменты**　[SQLx и миграции](tools.md#t-db) · [Clippy](tools.md#t-cl)

**Как ограничить запрос GPT**　Открой параметры расчёта, источник данных и знаменатель. Отдели измеренное от ожидаемого, укажи, чего метрика не доказывает. В пределах текущей задачи используйте только применимые подсказки из [карты языков](ai.md#langs).

### [82а](practice.md#b82a) · Router, extractor, State и ответы Axum

**Локальная адаптация с GPT**　EN · Версию и зависимости сверить с источником. Только локально, без отправки.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Обработка ошибок, тайм-аут и граница обработчика. В фокусе — SQLx и миграции. Связывают Rust и схему БД. Проверка макроса зависит от схемы и версии метаданных. |
| 90 | Проектирование | Какая зависимость принадлежит запросу, а какая всему сервису? Зафиксировать решение по теме «Обработчик HTTP». |
| 75 | Локальная адаптация с GPT | Corrode, блок 1 и относящиеся к нему тесты из блока 7. Пример Axum для сверки устройства сервера. Поручить GPT локальную реализацию по условию. Сверить патч с исходными примерами без отправки. |
| 75 | Ревью и проверка | Ответ локального API и проверки из блока 7 практикума. Ответ локального обработчика подтверждён запросом или тестом. |

**Материалы**　[Axum · обработчики · EN](https://docs.rs/axum/latest/axum/) · [Tokio · учебник · EN](https://tokio.rs/tokio/tutorial) · [Axum · пример SQLx · EN](https://github.com/tokio-rs/axum/blob/main/examples/sqlx-postgres/src/main.rs) · [Corrode · практикум Axum и SQLx · EN](https://github.com/corrode/write-yourself-a-web-app)

**Условие или пример автора**　[Corrode · практикум Axum и SQLx · EN](https://github.com/corrode/write-yourself-a-web-app) · [Axum · пример SQLx · EN](https://github.com/tokio-rs/axum/blob/main/examples/sqlx-postgres/src/main.rs)

### [82б](practice.md#b82b) · Пул подключений, миграции и типы SQLx

**Частично**　EN + RU · Версию и зависимости сверить с источником. Условия и ограничения указаны в источнике.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Транзакция, откат и жизненный цикл соединения. В фокусе — Clippy. Ищет подозрительные конструкции, лишнюю работу и неидиоматичное использование Rust. |
| 90 | Проектирование | Как меняется обработка ошибки при исчерпании пула? Зафиксировать решение по теме «Граница между запросом и слоем хранения». |
| 75 | Частично | Corrode, блоки 3–4 и 7. Работа с таблицей доступна локально. Погодный сервис из блока 2 требует отдельной проверки доступа. Выделить доступную часть. GPT может разобрать ограничение или подготовить разрешённое локальное изменение. |
| 75 | Ревью и проверка | Содержимое таблицы и ошибки из блоков 3–4. Выполнены запросы к PostgreSQL, известны границы обработки отказа. |

**Материалы**　[SQLx · API · EN](https://docs.rs/sqlx/latest/sqlx/) · [Axum · пример SQLx · EN](https://github.com/tokio-rs/axum/blob/main/examples/sqlx-postgres/src/main.rs) · [Postgres Pro · изоляция · RU](https://postgrespro.ru/docs/postgresql/current/transaction-iso) · [Corrode · практикум Axum и SQLx · EN](https://github.com/corrode/write-yourself-a-web-app) · [Яндекс · частные производные и градиент · RU](https://education.yandex.ru/handbook/math/article/chastnie-proizvodnie-i-gradient)

**Условие или пример автора**　[Corrode · практикум Axum и SQLx · EN](https://github.com/corrode/write-yourself-a-web-app) · [Axum · пример SQLx · EN](https://github.com/tokio-rs/axum/blob/main/examples/sqlx-postgres/src/main.rs) · [Моргунов · SQL, контрольные задания · RU](https://edu.postgrespro.ru/sql_primer.pdf)

**Открытый вопрос**　Совместная проверка внешнего источника, кэша и транзакционного отката

### Решение и защита

| Минуты | Часть | Ориентир |
| --- | --- | --- |
| 60 | Проектирование · решение по данным | Обработчик HTTP. Для этапа «Граница данных Zoomcamp. Структура входных документов и связь question, course и document. Ревью типов на знакомом API отдельно» отделить известные ограничения от допущений. Что можно узнать о качестве поиска и ответа без доверия к генератору? |
| 60 | Проектирование · представление и метрика | Граница между запросом и слоем хранения. Сгруппировать причины изменения. Направление импорта и допустимые зависимости видны в публичных границах. Проверить, можно ли заменить адаптер без переписывания правила. |
| 90 | Итоговая работа · этап 2 из 12 | Граница данных Zoomcamp. Структура входных документов и связь question, course и document. Ревью типов на знакомом API отдельно. Сохранить только подтверждённую часть результата и отметить, что ещё не проверено. |
| 90 | Разбор без подсказки | Проверка соответствия преобразования данных схеме PostgreSQL. Сопоставление типов SQL и Rust выявляет пропущенные NULL и случаи обработки ошибок. Доступность API проверяется отдельно. Решение ученика — принять, вернуть на доработку или отложить до появления данных. |

**Источники этапа**　[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · документы с идентификаторами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/documents-with-ids.json) · [Zoomcamp · эталон поиска · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/ground-truth-data.csv)

**Метод**　[Hugging Face · трансформеры · RU](https://huggingface.co/learn/llm-course/ru/chapter1/4) · [Transformer Explainer · GPT-2 · EN](https://poloclub.github.io/transformer-explainer/) · [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Atlassian · премортем · EN](https://www.atlassian.com/team-playbook/plays/pre-mortem)

[Предыдущая неделя](level-08.md#w81) · [Работа 8](projects.md#p8) · [Следующая неделя](level-08.md#w83)

<a id="w83"></a>

## Неделя 83. Изменение контракта между Rust и TypeScript

[Открыть календарь](index.html#w83) · Rust, TypeScript и JavaScript · 15 часов

**Опора**　Обработчик, форма, API и ошибка соединения.

**Инструменты**　[TypeScript, strict и tsc](tools.md#t-ts) · [Playwright](tools.md#t-pw)

**Как ограничить запрос GPT**　Открой параметры расчёта, источник данных и знаменатель. Отдели измеренное от ожидаемого, укажи, чего метрика не доказывает. В пределах текущей задачи используйте только применимые подсказки из [карты языков](ai.md#langs).

### [83а](practice.md#b83a) · Совместимость типов и версий

**Локальная адаптация с GPT**　EN · Версию и зависимости сверить с источником. Только локально, без отправки.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Сериализация Rust, типы DTO, проверка неизвестных значений на входе в TypeScript. В фокусе — TypeScript, strict и tsc. Статически сравнивает типы аргументов, результата, вариантов и возможных пустых значений. |
| 90 | Проектирование | Где различаются отсутствие поля, null и ошибка формата? Зафиксировать решение по теме «Совместимость запросов и ответов». |
| 75 | Локальная адаптация с GPT | Два опубликованных представления статьи, HTTP и E2E. Повторно использовать работающую версию уровня 7. Поручить GPT локальную реализацию по условию. Сверить патч с исходными примерами без отправки. |
| 75 | Ревью и проверка | Поле JSON сопоставлено с ответом Rust и состоянием TS, повторный прогон теста на том же состоянии. Прослеживает Optional, null, отсутствие поля и ошибку декодирования. |

**Материалы**　[TypeScript · сужение · EN](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) · [Axum · пример SQLx · EN](https://github.com/tokio-rs/axum/blob/main/examples/sqlx-postgres/src/main.rs) · [Conduit · OpenAPI · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/openapi.yml) · [TypeScript · строгий режим · EN](https://www.typescriptlang.org/tsconfig/strict.html)

**Условие или пример автора**　[Conduit · Hurl · articles · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/articles.hurl) · [Conduit · Playwright · articles · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/articles.spec.ts) · [Conduit · OpenAPI · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/openapi.yml)

### [83б](practice.md#b83b) · Многоплатформенность и стоимость замены

**Частично**　EN · Версию и зависимости сверить с источником. Условия и ограничения указаны в источнике.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Сеть, размещение состояния и обратная совместимость для веба и десктопа. В фокусе — Playwright. Проверяет действия пользователя в браузере и наблюдаемый результат с ожиданиями. |
| 90 | Проектирование | Что теряется при переносе состояния на другую платформу? Зафиксировать решение по теме «Цена изменения границ клиента». |
| 75 | Частично | Изменение требований в выбранной архитектурной кате. Для сравнения прочитать устройство клиента Leptos или Dioxus. Выделить доступную часть. GPT может разобрать ограничение или подготовить разрешённое локальное изменение. |
| 75 | Ревью и проверка | Изменение границы, владельца состояния и личных данных показано на диаграмме. Объясняет цену переноса состояния и условия сохранения веб-клиента. |

**Материалы**　[Leptos · начало · RU](https://book-ru.leptos.dev/getting_started/) · [Leptos · первый компонент · EN](https://book.leptos.dev/view/01_basic_component.html) · [Dioxus · tutorial · EN](https://dioxuslabs.com/learn/0.7/tutorial/) · [Dioxus · Desktop · EN](https://dioxuslabs.com/learn/0.7/guides/platforms/desktop/) · [ADR · контекст, решение, последствия · RU](https://architecture-decision-record.github.io/ru-001/) · [System Design · теорема cap и pacelc · RU](https://butyavk.github.io/system-design/ru/fundamentals/cap-theorem/) · [System Design · модели согласованности · RU](https://butyavk.github.io/system-design/ru/fundamentals/consistency-patterns/) · [System Design · паттерны устойчивости · RU](https://butyavk.github.io/system-design/ru/reliability/resilience-patterns/)

**Условие или пример автора**　[Architectural Katas · EN](https://www.architecturalkatas.com/) · [Architecture Kata Toolkit · этапы 1–5 · EN](https://github.com/thomshaa/architecture-kata-toolkit)

**Открытый вопрос**　Практики переноса одного клиента между двумя платформами нет

### Решение и защита

| Минуты | Часть | Ориентир |
| --- | --- | --- |
| 60 | Проектирование · решение по данным | Совместимость запросов и ответов. Для этапа «Граница данных Zoomcamp. Структура входных документов и связь question, course и document. Ревью типов на знакомом API отдельно» отделить известные ограничения от допущений. Что можно узнать о качестве поиска и ответа без доверия к генератору? |
| 60 | Проектирование · представление и метрика | Цена изменения границ клиента. Короткая ADR хранит контекст, статус, варианты, решение и последствия. Обратимость, стоимость владения и проверяемое условие пересмотра важнее числа технологий. |
| 90 | Итоговая работа · этап 3 из 12 | Граница данных Zoomcamp. Структура входных документов и связь question, course и document. Ревью типов на знакомом API отдельно. Сохранить только подтверждённую часть результата и отметить, что ещё не проверено. |
| 90 | Разбор без подсказки | Можно ли перенести вывод об одном клиенте на другой? Способ ввода и хранение локального состояния зависят от платформы. Из браузерного примера нельзя вывести поведение после потери связи. Решение ученика — принять, вернуть на доработку или отложить до появления данных. |

**Источники этапа**　[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · документы с идентификаторами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/documents-with-ids.json) · [Zoomcamp · эталон поиска · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/ground-truth-data.csv)

**Метод**　[Hugging Face · трансформеры · RU](https://huggingface.co/learn/llm-course/ru/chapter1/4) · [Transformer Explainer · GPT-2 · EN](https://poloclub.github.io/transformer-explainer/) · [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Atlassian · премортем · EN](https://www.atlassian.com/team-playbook/plays/pre-mortem)

[Предыдущая неделя](level-08.md#w82) · [Работа 8](projects.md#p8) · [Следующая неделя](level-08.md#w84)

<a id="w84"></a>

## Неделя 84. До нейросетей. Массивы, таблицы и тензоры

[Открыть календарь](index.html#w84) · Python · 15 часов

**Опора**　Python, матрица, вектор и группировка данных.

**Инструменты**　[NumPy, pandas и PyTorch](tools.md#t-ml)

**Как ограничить запрос GPT**　Открой параметры расчёта, источник данных и знаменатель. Отдели измеренное от ожидаемого, укажи, чего метрика не доказывает. В пределах текущей задачи используйте только применимые подсказки из [карты языков](ai.md#langs).

### [84а](practice.md#b84a) · NumPy и pandas, форма массива и таблицы

**Локальная адаптация с GPT**　RU · Stepik может требовать вход. Только локально, без отправки.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | reshape, агрегация по осям и группировка записей. Предварительные знания закрепляются на неделях 27, 32 и 56. В фокусе — NumPy, pandas и PyTorch. Представляют массивы, таблицы и тензоры. Операция по оси определяет, какие наблюдения объединяются. |
| 90 | Проектирование | Какая ось соответствует наблюдению? Зафиксировать решение по теме «Признаки и оси в NumPy и pandas». |
| 75 | Локальная адаптация с GPT | В курсе 300174 — форма массива, суммы по осям и выручка по городам. Начать с недостающего навыка после вводных шагов. Поручить GPT локальную реализацию по условию. Сверить патч с исходными примерами без отправки. |
| 75 | Ревью и проверка | Результаты по примерам авторов для формы, осей и группировки чисел. Размерность соответствует порядку строк и столбцов, итог сверяется с тестами. |

**Материалы**　[Яндекс · math и NumPy · RU](https://education.yandex.ru/handbook/python/article/moduli-math-i-numpy) · [Google · математическая подготовка и блокноты · RU](https://developers.google.com/machine-learning/crash-course/prereqs-and-prework?hl=ru) · [pandas · упражнения и данные · EN](https://github.com/guipsamora/pandas_exercises) · [Stepik 300174 · анализ данных на Python · RU](https://stepik.org/course/300174/promo)

**Условие или пример автора**　[300174 · NumPy · форма массива · RU](https://stepik.org/lesson/2601776/step/11?unit=2641254) · [300174 · Суммы по осям · RU](https://stepik.org/lesson/2601779/step/7?unit=2641257) · [300174 · pandas · выручка по городам · RU](https://stepik.org/lesson/2601785/step/6?unit=2641263)

### [84б](practice.md#b84b) · PyTorch, тип, форма, транспонирование

**Локальная адаптация с GPT**　EN · Версию и зависимости сверить с источником. Только локально, без отправки.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Матрицы признаков, допустимые размерности, умножение и оси результата. Проверить форму, тип, пропуски, размер до и после группировки и направление умножения. В PyTorch проследить вход, выход и зависимость потерь от параметра. |
| 90 | Проектирование | Как изменится смысл после транспонирования? Зафиксировать решение по теме «Формы тензоров и матричное произведение». |
| 75 | Локальная адаптация с GPT | В тетради 00 PyTorch Fundamentals — упражнения 2–3 на CPU. Для предварительного закрепления — NumPy 100, №24. Поручить GPT локальную реализацию по условию. Сверить патч с исходными примерами без отправки. |
| 75 | Ревью и проверка | Размеры и результат произведения из упражнений 2–3 на CPU. Значения и форма результата совпадают с проверкой в тетради. |

**Материалы**　[Яндекс · матрицы · RU](https://education.yandex.ru/handbook/math/article/matritsi) · [PyTorch · тензоры · EN](https://docs.pytorch.org/tutorials/beginner/basics/tensorqs_tutorial.html) · [PyTorch Fundamentals · раздел Exercises · EN](https://www.learnpytorch.io/00_pytorch_fundamentals/)

**Условие или пример автора**　[PyTorch · тетрадь 00, упражнения · EN](https://github.com/mrdbourke/pytorch-deep-learning/blob/main/extras/exercises/00_pytorch_fundamentals_exercises.ipynb) · [NumPy 100 · задачи без ответов · EN](https://github.com/rougier/numpy-100/blob/master/100_Numpy_exercises.md)

### Решение и защита

| Минуты | Часть | Ориентир |
| --- | --- | --- |
| 60 | Проектирование · решение по данным | Признаки и оси в NumPy и pandas. Для этапа «Evaluation data и Q1. Признаки, индексы, ограничения выборки и эталонные идентификаторы» отделить известные ограничения от допущений. Что можно узнать о качестве поиска и ответа без доверия к генератору? |
| 60 | Проектирование · представление и метрика | Формы тензоров и матричное произведение. Сопоставить выбранный вариант с ближайшей альтернативой. Указать, что может измениться при другом входе, масштабе или ограничении. |
| 90 | Итоговая работа · этап 4 из 12 | Evaluation data и Q1. Признаки, индексы, ограничения выборки и эталонные идентификаторы. Сохранить только подтверждённую часть результата и отметить, что ещё не проверено. |
| 90 | Разбор без подсказки | Почему совпадение числа элементов не гарантирует правильный порядок осей? Умножение матриц зависит от порядка осей. Форма результата и численный ответ проверяются в тетради на CPU. Решение ученика — принять, вернуть на доработку или отложить до появления данных. |

**Источники этапа**　[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · документы с идентификаторами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/documents-with-ids.json) · [Zoomcamp · эталон поиска · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/ground-truth-data.csv)

**Метод**　[Hugging Face · трансформеры · RU](https://huggingface.co/learn/llm-course/ru/chapter1/4) · [Transformer Explainer · GPT-2 · EN](https://poloclub.github.io/transformer-explainer/) · [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Atlassian · премортем · EN](https://www.atlassian.com/team-playbook/plays/pre-mortem)

[Предыдущая неделя](level-08.md#w83) · [Работа 8](projects.md#p8) · [Следующая неделя](level-08.md#w85)

<a id="w85"></a>

## Неделя 85. От данных к модели

[Открыть календарь](index.html#w85) · Python · 15 часов

**Опора**　Оси массива, метка, выборка и наклон графика.

**Инструменты**　[NumPy, pandas и PyTorch](tools.md#t-ml) · [Minsearch, TF-IDF, SVD и ROUGE](tools.md#t-eval)

**Как ограничить запрос GPT**　Открой параметры расчёта, источник данных и знаменатель. Отдели измеренное от ожидаемого, укажи, чего метрика не доказывает. В пределах текущей задачи используйте только применимые подсказки из [карты языков](ai.md#langs).

### [85а](practice.md#b85a) · Вектор, матрица, скалярное произведение и вероятность

**Частично**　EN + RU · Stepik может требовать вход. Условия и ограничения указаны в источнике.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Признаки, метки, выборка и смещение данных. В фокусе — NumPy, pandas и PyTorch. Представляют массивы, таблицы и тензоры. Операция по оси определяет, какие наблюдения объединяются. |
| 90 | Проектирование | Какие признаки будут известны в момент ответа? Зафиксировать решение по теме «Состав признаков и данные». |
| 75 | Частично | «Паспорт выгрузки» и блокнот Working with numerical data либо доступный аналог в Google MLCC. Выделить доступную часть. GPT может разобрать ограничение или подготовить разрешённое локальное изменение. |
| 75 | Ревью и проверка | Параметры выгрузки и происхождение целевой метки. Объяснены размерности входа и происхождение метки. |

**Материалы**　[Interactive Linear Algebra · EN](https://textbooks.math.gatech.edu/ila/) · [MIT 6.042J · подборки задач · EN](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/pages/assignments/) · [Google · обучение с учителем · RU](https://developers.google.com/machine-learning/intro-to-ml/supervised?hl=ru) · [Stepik 76 · основы статистики · RU](https://stepik.org/course/76/promo) · [Яндекс · вероятность и независимость · RU](https://education.yandex.ru/handbook/math/article/uslovnaia-veroiatnost-i-nezavisimost-sobitii) · [MIT 18.01SC · производная, письменная часть · EN](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/pages/1.-differentiation/part-a-definition-and-basic-rules/session-1-introduction-to-derivatives/)

**Условие или пример автора**　[300174 · Паспорт выгрузки · RU](https://stepik.org/lesson/2601794/step/6?unit=2641272) · [Google · практические блокноты · EN](https://developers.google.com/machine-learning/crash-course/exercises)

**Открытый вопрос**　Независимая оценка смещения выборки и происхождения меток

### [85б](practice.md#b85b) · Линейная и логистическая модели, функция потерь

**Локальная адаптация с GPT**　EN · Только локально, без отправки.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Производная, градиент, шаг, обучение и проверка. В фокусе — Minsearch, TF-IDF, SVD и ROUGE. Измеряют попадание нужного документа и два разных вида сходства ответа. TF-IDF учитывает частоту слов, SVD уменьшает размерность. |
| 90 | Проектирование | Почему выбранная функция потерь соответствует цели? Зафиксировать решение по теме «Исходный метод сравнения». |
| 75 | Локальная адаптация с GPT | Линейная регрессия и задания в блокноте по классификации. Поручить GPT локальную реализацию по условию. Сверить патч с исходными примерами без отправки. |
| 75 | Ревью и проверка | Кривая потерь и ответы блокнотов Google MLCC. Изменение функции потерь связано с обновлением параметров. |

**Материалы**　[Google · обучение с учителем · RU](https://developers.google.com/machine-learning/intro-to-ml/supervised?hl=ru) · [Google · градиентный спуск · RU](https://developers.google.com/machine-learning/crash-course/linear-regression/gradient-descent-exercise?hl=ru) · [Google · практические блокноты · EN](https://developers.google.com/machine-learning/crash-course/exercises) · [Яндекс · частные производные и градиент · RU](https://education.yandex.ru/handbook/math/article/chastnie-proizvodnie-i-gradient) · [MIT 18.01SC · производная, письменная часть · EN](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/pages/1.-differentiation/part-a-definition-and-basic-rules/session-1-introduction-to-derivatives/)

**Условие или пример автора**　[Google · практические блокноты · EN](https://developers.google.com/machine-learning/crash-course/exercises)

### Решение и защита

| Минуты | Часть | Ориентир |
| --- | --- | --- |
| 60 | Проектирование · решение по данным | Состав признаков и данные. Для этапа «Evaluation data и Q1. Признаки, индексы, ограничения выборки и эталонные идентификаторы» отделить известные ограничения от допущений. Что можно узнать о качестве поиска и ответа без доверия к генератору? |
| 60 | Проектирование · представление и метрика | Исходный метод сравнения. Сопоставить выбранный вариант с ближайшей альтернативой. Указать, что может измениться при другом входе, масштабе или ограничении. |
| 90 | Итоговая работа · этап 5 из 12 | Evaluation data и Q1. Признаки, индексы, ограничения выборки и эталонные идентификаторы. Сохранить только подтверждённую часть результата и отметить, что ещё не проверено. |
| 90 | Разбор без подсказки | Проверка размерностей и вычисления ошибки независимо от модели. Решение должно различать данные настройки и независимой проверки. Высокое качество на тренировочных данных ещё не говорит о переносе. Решение ученика — принять, вернуть на доработку или отложить до появления данных. |

**Источники этапа**　[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · документы с идентификаторами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/documents-with-ids.json) · [Zoomcamp · эталон поиска · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/ground-truth-data.csv)

**Метод**　[Hugging Face · трансформеры · RU](https://huggingface.co/learn/llm-course/ru/chapter1/4) · [Transformer Explainer · GPT-2 · EN](https://poloclub.github.io/transformer-explainer/) · [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Atlassian · премортем · EN](https://www.atlassian.com/team-playbook/plays/pre-mortem)

[Предыдущая неделя](level-08.md#w84) · [Работа 8](projects.md#p8) · [Следующая неделя](level-08.md#w86)

<a id="w86"></a>

## Неделя 86. Как учится нейронная сеть

[Открыть календарь](index.html#w86) · Python · 15 часов

**Опора**　Градиент, функция потерь и линейная модель.

**Инструменты**　[NumPy, pandas и PyTorch](tools.md#t-ml)

**Как ограничить запрос GPT**　Открой параметры расчёта, источник данных и знаменатель. Отдели измеренное от ожидаемого, укажи, чего метрика не доказывает. В пределах текущей задачи используйте только применимые подсказки из [карты языков](ai.md#langs).

### [86а](practice.md#b86a) · Нейрон, вход, вес, смещение и активация

**Самостоятельный разбор**　RU · Условия и ограничения указаны в источнике.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Скрытые слои, нелинейность и прямой проход. В фокусе — NumPy, pandas и PyTorch. Представляют массивы, таблицы и тензоры. Операция по оси определяет, какие наблюдения объединяются. |
| 90 | Проектирование | Как нелинейность меняет возможности сети? Зафиксировать решение по теме «Схема вычисления ответа». |
| 75 | Самостоятельный разбор | Интерактивные упражнения 1 и 2, изменение архитектуры. Свой разбор до консультации. Затем попросить GPT проверить обоснование, не подменяя наблюдения. |
| 75 | Ревью и проверка | Вопросы интерактивного опыта с числом слоёв. Показано, как скрытый слой меняет границу решений. |

**Материалы**　[Google · узлы и слои · RU](https://developers.google.com/machine-learning/crash-course/neural-networks/nodes-hidden-layers?hl=ru) · [Google · сеть, упражнения 1 и 2 · RU](https://developers.google.com/machine-learning/crash-course/neural-networks/interactive-exercises?hl=ru)

**Условие или пример автора**　[Google · сеть, упражнения 1 и 2 · RU](https://developers.google.com/machine-learning/crash-course/neural-networks/interactive-exercises?hl=ru)

### [86б](practice.md#b86b) · Обратное распространение ошибки и цепное правило

**Частично**　EN + RU · Условия и ограничения указаны в источнике.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Пакет, эпоха, переобучение и регуляризация. Проверить форму, тип, пропуски, размер до и после группировки и направление умножения. В PyTorch проследить вход, выход и зависимость потерь от параметра. |
| 90 | Проектирование | Откуда каждый вес получает направление изменения? Зафиксировать решение по теме «Протокол измерения качества». |
| 75 | Частично | Блокнот Neural Networks, полного ручного обратного прохода нет. Выделить доступную часть. GPT может разобрать ограничение или подготовить разрешённое локальное изменение. |
| 75 | Ревью и проверка | Проверка на данных вне тренировки по блокноту курса. Разделены ошибка обучения и качество на невидимых данных. |

**Материалы**　[Google · обучение сети · RU](https://developers.google.com/machine-learning/crash-course/neural-networks/backpropagation?hl=ru) · [D2L · обратный проход · EN](https://d2l.ai/chapter_multilayer-perceptrons/backprop.html) · [Google · градиентный спуск · RU](https://developers.google.com/machine-learning/crash-course/linear-regression/gradient-descent-exercise?hl=ru) · [Google · практические блокноты · EN](https://developers.google.com/machine-learning/crash-course/exercises) · [Яндекс · обратное распространение ошибки · RU](https://education.yandex.ru/handbook/ml/article/metod-obratnogo-rasprostraneniya-oshibki)

**Условие или пример автора**　[Google · практические блокноты · EN](https://developers.google.com/machine-learning/crash-course/exercises) · [Google · обучение сети · RU](https://developers.google.com/machine-learning/crash-course/neural-networks/backpropagation?hl=ru)

**Открытый вопрос**　Ручная проверка цепного правила на малой сети

### Решение и защита

| Минуты | Часть | Ориентир |
| --- | --- | --- |
| 60 | Проектирование · решение по данным | Схема вычисления ответа. Для этапа «Q5, построение представлений и вычисление косинуса. Отделить свойства векторов от фактической точности» отделить известные ограничения от допущений. Что можно узнать о качестве поиска и ответа без доверия к генератору? |
| 60 | Проектирование · представление и метрика | Протокол измерения качества. Сопоставить выбранный вариант с ближайшей альтернативой. Указать, что может измениться при другом входе, масштабе или ограничении. |
| 90 | Итоговая работа · этап 6 из 12 | Q5, построение представлений и вычисление косинуса. Отделить свойства векторов от фактической точности. Сохранить только подтверждённую часть результата и отметить, что ещё не проверено. |
| 90 | Разбор без подсказки | Сверка объяснения обучения с фактической кривой потерь. Кривая потерь на проверочной выборке может разойтись с обучающей. Различие важно для решения о продолжении обучения. Решение ученика — принять, вернуть на доработку или отложить до появления данных. |

**Источники этапа**　[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv)

**Метод**　[Hugging Face · трансформеры · RU](https://huggingface.co/learn/llm-course/ru/chapter1/4) · [Transformer Explainer · GPT-2 · EN](https://poloclub.github.io/transformer-explainer/) · [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Atlassian · премортем · EN](https://www.atlassian.com/team-playbook/plays/pre-mortem)

[Предыдущая неделя](level-08.md#w85) · [Работа 8](projects.md#p8) · [Следующая неделя](level-08.md#w87)

<a id="w87"></a>

## Неделя 87. Токены и представления

[Открыть календарь](index.html#w87) · Python · 15 часов

**Опора**　Кодировка, вероятности, матрица весов и векторы.

**Инструменты**　[Minsearch, TF-IDF, SVD и ROUGE](tools.md#t-eval)

**Как ограничить запрос GPT**　Открой параметры расчёта, источник данных и знаменатель. Отдели измеренное от ожидаемого, укажи, чего метрика не доказывает. В пределах текущей задачи используйте только применимые подсказки из [карты языков](ai.md#langs).

### [87а](practice.md#b87a) · Корпус, словарь, токен, BPE и длина контекста

**Частично**　EN · Версию и зависимости сверить с источником. Условия и ограничения указаны в источнике.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Слияния, незнакомые слова и стоимость длинного ввода. В фокусе — Minsearch, TF-IDF, SVD и ROUGE. Измеряют попадание нужного документа и два разных вида сходства ответа. TF-IDF учитывает частоту слов, SVD уменьшает размерность. |
| 90 | Проектирование | Что отсекается при исчерпании окна контекста? Зафиксировать решение по теме «Границы контекста». |
| 75 | Частично | Вопросы главы Hugging Face. CS336, train_bpe и соответствующие тесты только как пример сопоставления интерфейса и ожиданий. Выделить доступную часть. GPT может разобрать ограничение или подготовить разрешённое локальное изменение. |
| 75 | Ревью и проверка | Ответы по механизму слияний и смысл исходного test_train_bpe. Прослежена связь текста, токенов и идентификаторов. |

**Материалы**　[Hugging Face · BPE · RU](https://huggingface.co/learn/llm-course/ru/chapter6/5) · [Hugging Face · трансформеры · RU](https://huggingface.co/learn/llm-course/ru/chapter1/4) · [Stanford CS336 · требования и структура · EN](https://stanford-cs336.github.io/spring2025/)

**Условие или пример автора**　[HF · вопросы о токенизации · EN](https://huggingface.co/learn/llm-course/en/chapter6/10) · [Stanford CS336 · Basics · EN](https://github.com/stanford-cs336/assignment1-basics) · [Stanford · тесты BPE · EN](https://github.com/stanford-cs336/assignment1-basics/blob/main/tests/test_train_bpe.py)

**Открытый вопрос**　Самостоятельное построение полноценного токенизатора в пределах основного времени

### [87б](practice.md#b87b) · Векторное представление, семантика и близость

**Частично**　EN · Версию и зависимости сверить с источником. Условия и ограничения указаны в источнике.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Матрица эмбеддингов и позиционная информация. Сначала проверить ID и соответствие строк. Для Q1 считать попадание среди найденных, Q5 — среднее косинусов, Q6 — среднее ROUGE-1 F1 по парам. |
| 90 | Проектирование | Когда близость векторов не означает совпадения фактов? Зафиксировать решение по теме «Представление данных для поиска». |
| 75 | Частично | Zoomcamp Q5. Косинус на представлениях TF-IDF и SVD. Для сравнения прочитать про обучаемые эмбеддинги. Выделить доступную часть. GPT может разобрать ограничение или подготовить разрешённое локальное изменение. |
| 75 | Ревью и проверка | Сверка размерности и среднего с вариантами Q5. Различимы номер токена, его вектор и контекст. |

**Материалы**　[Google · векторные представления · RU](https://developers.google.com/machine-learning/crash-course/embeddings/interactive-exercises?hl=ru) · [Hugging Face · трансформеры · RU](https://huggingface.co/learn/llm-course/ru/chapter1/4)

**Условие или пример автора**　[D2L · сходство слов · EN](https://d2l.ai/chapter_natural-language-processing-pretraining/similarity-analogy.html) · [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv)

**Открытый вопрос**　Это не проверка обучения представлений и позиционного кодирования

### Решение и защита

| Минуты | Часть | Ориентир |
| --- | --- | --- |
| 60 | Проектирование · решение по данным | Границы контекста. Для этапа «Q5, построение представлений и вычисление косинуса. Отделить свойства векторов от фактической точности» отделить известные ограничения от допущений. Что можно узнать о качестве поиска и ответа без доверия к генератору? |
| 60 | Проектирование · представление и метрика | Представление данных для поиска. Сопоставить выбранный вариант с ближайшей альтернативой. Указать, что может измениться при другом входе, масштабе или ограничении. |
| 90 | Итоговая работа · этап 7 из 12 | Q5, построение представлений и вычисление косинуса. Отделить свойства векторов от фактической точности. Сохранить только подтверждённую часть результата и отметить, что ещё не проверено. |
| 90 | Разбор без подсказки | Откуда в текстовом ответе берутся пропуски и искажения? Идентификатор токена зависит от словаря. Сходство векторов не гарантирует истинность утверждения. Решение ученика — принять, вернуть на доработку или отложить до появления данных. |

**Источники этапа**　[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv)

**Метод**　[Hugging Face · трансформеры · RU](https://huggingface.co/learn/llm-course/ru/chapter1/4) · [Transformer Explainer · GPT-2 · EN](https://poloclub.github.io/transformer-explainer/) · [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Atlassian · премортем · EN](https://www.atlassian.com/team-playbook/plays/pre-mortem)

[Предыдущая неделя](level-08.md#w86) · [Работа 8](projects.md#p8) · [Следующая неделя](level-08.md#w88)

<a id="w88"></a>

## Неделя 88. Трансформер и генерация

[Открыть календарь](index.html#w88) · Python · 15 часов

**Опора**　Токенизация, позиции, матричное произведение и PyTorch.

**Инструменты**　[NumPy, pandas и PyTorch](tools.md#t-ml)

**Как ограничить запрос GPT**　Открой параметры расчёта, источник данных и знаменатель. Отдели измеренное от ожидаемого, укажи, чего метрика не доказывает. В пределах текущей задачи используйте только применимые подсказки из [карты языков](ai.md#langs).

### [88а](practice.md#b88a) · Внимание, запросы, ключи и значения

**Частично**　EN · Версию и зависимости сверить с источником. Условия и ограничения указаны в источнике.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Головы внимания, маска, остаточные связи и полносвязный блок. В фокусе — NumPy, pandas и PyTorch. Представляют массивы, таблицы и тензоры. Операция по оси определяет, какие наблюдения объединяются. |
| 90 | Проектирование | Какие позиции доступны текущему токену? Зафиксировать решение по теме «Схема слоя трансформера». |
| 75 | Частично | Harvard Attention, маскированное слово и визуализации голов. Интерфейс scaled_dot_product_attention и тесты CS336 только для чтения. Выделить доступную часть. GPT может разобрать ограничение или подготовить разрешённое локальное изменение. |
| 75 | Ревью и проверка | Распределение слов и диаграммы внимания по Harvard Attention. Виден путь от входных токенов до оценок следующего токена. |

**Материалы**　[Hugging Face · трансформеры · RU](https://huggingface.co/learn/llm-course/ru/chapter1/4) · [Transformer Explainer · GPT-2 · EN](https://poloclub.github.io/transformer-explainer/) · [D2L · трансформер · EN](https://d2l.ai/chapter_attention-mechanisms-and-transformers/transformer.html) · [PyTorch · тензоры · EN](https://docs.pytorch.org/tutorials/beginner/basics/tensorqs_tutorial.html) · [Stanford CS336 · требования и структура · EN](https://stanford-cs336.github.io/spring2025/)

**Условие или пример автора**　[Harvard CS50 AI · Attention · EN](https://cs50.harvard.edu/ai/2024/projects/6/attention/) · [Stanford · тесты Transformer · EN](https://github.com/stanford-cs336/assignment1-basics/blob/main/tests/test_model.py)

**Открытый вопрос**　Самостоятельная проверка всего пути данных через блок трансформера

### [88б](practice.md#b88b) · Предобучение, дообучение и согласование с предпочтениями

**Частично**　RU · Условия и ограничения указаны в источнике.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Инференс, распределение вероятностей, температура и ошибки. Проверить форму, тип, пропуски, размер до и после группировки и направление умножения. В PyTorch проследить вход, выход и зависимость потерь от параметра. |
| 90 | Проектирование | Как отделить влияние обучения от параметров генерации? Зафиксировать решение по теме «Описание возможностей и пределов модели». |
| 75 | Частично | Вопросы конца первой главы, декодирование охвачено частично. Выделить доступную часть. GPT может разобрать ограничение или подготовить разрешённое локальное изменение. |
| 75 | Ревью и проверка | Письменные вопросы к главе о трансформерах и официальные ответы. Названа разница между изменением весов и новым контекстом. |

**Материалы**　[Hugging Face · трансформеры · RU](https://huggingface.co/learn/llm-course/ru/chapter1/4) · [Google · языковые модели · RU](https://developers.google.com/machine-learning/crash-course/llm?hl=ru) · [Hugging Face · ограничения · RU](https://huggingface.co/learn/llm-course/ru/chapter1/8)

**Условие или пример автора**　[Hugging Face · трансформеры · RU](https://huggingface.co/learn/llm-course/ru/chapter1/4)

**Открытый вопрос**　Сопоставление изменения контекста, весов и параметров декодирования

### Решение и защита

| Минуты | Часть | Ориентир |
| --- | --- | --- |
| 60 | Проектирование · решение по данным | Схема слоя трансформера. Для этапа «Q5, построение представлений и вычисление косинуса. Отделить свойства векторов от фактической точности» отделить известные ограничения от допущений. Что можно узнать о качестве поиска и ответа без доверия к генератору? |
| 60 | Проектирование · представление и метрика | Описание возможностей и пределов модели. Сопоставить выбранный вариант с ближайшей альтернативой. Указать, что может измениться при другом входе, масштабе или ограничении. |
| 90 | Итоговая работа · этап 8 из 12 | Q5, построение представлений и вычисление косинуса. Отделить свойства векторов от фактической точности. Сохранить только подтверждённую часть результата и отметить, что ещё не проверено. |
| 90 | Разбор без подсказки | Почему уверенная формулировка не задаёт вероятность истины? Распределение следующего токена и достоверность сообщения относятся к разным вопросам. Внимание само по себе не доказывает причину ответа. Решение ученика — принять, вернуть на доработку или отложить до появления данных. |

**Источники этапа**　[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv)

**Метод**　[Hugging Face · трансформеры · RU](https://huggingface.co/learn/llm-course/ru/chapter1/4) · [Transformer Explainer · GPT-2 · EN](https://poloclub.github.io/transformer-explainer/) · [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Atlassian · премортем · EN](https://www.atlassian.com/team-playbook/plays/pre-mortem)

[Предыдущая неделя](level-08.md#w87) · [Работа 8](projects.md#p8) · [Следующая неделя](level-08.md#w89)

<a id="w89"></a>

## Неделя 89. Мультимодальность и локальный запуск

[Открыть календарь](index.html#w89) · Python · 15 часов

**Опора**　Обучение, внимание и генерация.

**Инструменты**　[GPT и контекст задачи](tools.md#t-gpt)

**Как ограничить запрос GPT**　Открой параметры расчёта, источник данных и знаменатель. Отдели измеренное от ожидаемого, укажи, чего метрика не доказывает. В пределах текущей задачи используйте только применимые подсказки из [карты языков](ai.md#langs).

### [89а](practice.md#b89a) · Изображения, латентное представление и условие

**По инструкции**　EN · Условия и ограничения указаны в источнике.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Добавление шума, обратный процесс и роль текстового описания. В фокусе — GPT и контекст задачи. Преобразует описание и видимый контекст в предложение. Уточнения снижают риск молчаливого изменения требований. |
| 90 | Проектирование | Как условие управляет результатом генерации изображения? Зафиксировать решение по теме «Выбор модальности и среды». |
| 75 | По инструкции | Unit 1, читать текст и результаты блокнота, запуск ускорителя необязателен. Пройти пример автора. С GPT разобрать, от чего зависит показанный результат. |
| 75 | Ревью и проверка | Сравнение с описанными шагами диффузионной модели. Сопоставлены пошаговая генерация токенов и устранение шума. |

**Материалы**　[Hugging Face · diffusion, unit 1 · EN](https://huggingface.co/learn/diffusion-course/unit1/1) · [Microsoft · генеративный ИИ · RU](https://github.com/microsoft/generative-ai-for-beginners/blob/main/translations/ru/README.md)

**Условие или пример автора**　[Hugging Face · diffusion, unit 1 · EN](https://huggingface.co/learn/diffusion-course/unit1/1)

**Открытый вопрос**　Практика по шагам диффузии без требования мощного GPU

### [89б](practice.md#b89b) · Память модели, квантизация, локальный и удалённый вывод

**Частично**　EN · Условия и ограничения указаны в источнике.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Разрядность весов, KV-кеш, скорость чтения памяти и генерации. Проверка формата JSON отдельно от достоверности ответа. Дать обезличенные выдержки, версии и запреты. Сначала запросить неизвестные и план без изменений. Проверить предпосылки по файлам. |
| 90 | Проектирование | Какие ограничения накладывают память, формат ответа и задержка? Зафиксировать решение по теме «Контракт результата и запасной путь». |
| 75 | Частично | Inference and serving quiz, вопросы 1, 2 и 4. Сначала выбрать ответ о декодировании, памяти KV-кеша и 4-битных весах, затем сверить объяснение. Примеры JSON читать отдельно. Выделить доступную часть. GPT может разобрать ограничение или подготовить разрешённое локальное изменение. |
| 75 | Ревью и проверка | Ответы проверяются по ключу и пояснениям к вопросам. Память весов и память контекста рассматриваются раздельно. Различает расход памяти на параметры и на контекст, скорость вывода и валидность ответа. |

**Материалы**　[Ollama · локальный запуск · EN](https://docs.ollama.com/quickstart) · [Ollama · HTTP API · EN](https://docs.ollama.com/api/introduction) · [Ollama · схема результата · EN](https://docs.ollama.com/capabilities/structured-outputs) · [Google PAIR · ментальные модели · EN](https://pair.withgoogle.com/guidebook-v2/chapter/mental-models/) · [Hugging Face · выбор способа квантования · EN](https://huggingface.co/docs/transformers/en/quantization/selecting)

**Условие или пример автора**　[AIML Rounds · память и квантование, вопросы 1, 2 и 4 · EN](https://aimlrounds.com/quiz/inference-and-serving/) · [Hugging Face · выбор способа квантования · EN](https://huggingface.co/docs/transformers/en/quantization/selecting)

**Открытый вопрос**　Вопросы проверяют механизм. Независимого сравнения задержки и качества при квантизации на одинаковом оборудовании нет

### Решение и защита

| Минуты | Часть | Ориентир |
| --- | --- | --- |
| 60 | Проектирование · решение по данным | Выбор модальности и среды. Для этапа «Q1 и Q6, hit rate и ROUGE на опубликованных данных» отделить известные ограничения от допущений. Что можно узнать о качестве поиска и ответа без доверия к генератору? |
| 60 | Проектирование · представление и метрика | Контракт результата и запасной путь. Сопоставить выбранный вариант с ближайшей альтернативой. Указать, что может измениться при другом входе, масштабе или ограничении. |
| 90 | Итоговая работа · этап 9 из 12 | Q1 и Q6, hit rate и ROUGE на опубликованных данных. Сохранить только подтверждённую часть результата и отметить, что ещё не проверено. |
| 90 | Разбор без подсказки | Как пользователь представляет возможности модели и чем опасно завышенное ожидание? Синтаксически корректная структура может содержать неверные сведения. Проверяются отдельно формат, происхождение и смысл. Решение ученика — принять, вернуть на доработку или отложить до появления данных. |

**Источники этапа**　[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · эталон поиска · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/ground-truth-data.csv) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv)

**Метод**　[Hugging Face · трансформеры · RU](https://huggingface.co/learn/llm-course/ru/chapter1/4) · [Transformer Explainer · GPT-2 · EN](https://poloclub.github.io/transformer-explainer/) · [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Atlassian · премортем · EN](https://www.atlassian.com/team-playbook/plays/pre-mortem)

[Предыдущая неделя](level-08.md#w88) · [Работа 8](projects.md#p8) · [Следующая неделя](level-08.md#w90)

<a id="w90"></a>

## Неделя 90. Поиск по документам

[Открыть календарь](index.html#w90) · Python · 15 часов

**Опора**　Векторы, сходство и набор для независимой проверки.

**Инструменты**　[Minsearch, TF-IDF, SVD и ROUGE](tools.md#t-eval)

**Как ограничить запрос GPT**　Открой параметры расчёта, источник данных и знаменатель. Отдели измеренное от ожидаемого, укажи, чего метрика не доказывает. В пределах текущей задачи используйте только применимые подсказки из [карты языков](ai.md#langs).

### [90а](practice.md#b90a) · Подготовка корпуса, разбиение и индекс

**Локальная адаптация с GPT**　EN · Версию и зависимости сверить с источником. Только локально, без отправки.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Поиск по близости, фильтрация доступа и ранжирование. В фокусе — Minsearch, TF-IDF, SVD и ROUGE. Измеряют попадание нужного документа и два разных вида сходства ответа. TF-IDF учитывает частоту слов, SVD уменьшает размерность. |
| 90 | Проектирование | Какой идентификатор связывает найденный документ с эталоном? Зафиксировать решение по теме «Происхождение фрагментов». |
| 75 | Локальная адаптация с GPT | Search Evaluation Q1, Minsearch text. Q2–3 как углубление на том же корпусе. Поручить GPT локальную реализацию по условию. Сверить патч с исходными примерами без отправки. |
| 75 | Ревью и проверка | Hit rate для сопоставления с эталонным идентификатором по условиям Q1. Расхождение локализовано по ID документа и параметрам поиска. |

**Материалы**　[Яндекс · архитектура RAG · RU](https://yandex.cloud/ru/blog/posts/2025/05/retrieval-augmented-generation-basics) · [Google · векторные представления · RU](https://developers.google.com/machine-learning/crash-course/embeddings/interactive-exercises?hl=ru) · [Qdrant · оценка поиска · EN](https://github.com/qdrant/workshop-improving-r-in-rag)

**Условие или пример автора**　[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · документы с идентификаторами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/documents-with-ids.json) · [Zoomcamp · эталон поиска · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/ground-truth-data.csv)

### [90б](practice.md#b90b) · Сборка контекста, ссылка и ответ при нехватке данных

**Частично**　EN · Версию и зависимости сверить с источником. Условия и ограничения указаны в источнике.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Эталонный набор, релевантность и доказуемость ответа. Сначала проверить ID и соответствие строк. Для Q1 считать попадание среди найденных, Q5 — среднее косинусов, Q6 — среднее ROUGE-1 F1 по парам. |
| 90 | Проектирование | Чем подтвердить ответ, если нужного фрагмента нет? Зафиксировать решение по теме «Показатели поиска и ответа». |
| 75 | Частично | Проверка ссылок в раундах 2–3 и Q6 по ROUGE, нет цельной проверки доказательности. Выделить доступную часть. GPT может разобрать ограничение или подготовить разрешённое локальное изменение. |
| 75 | Ревью и проверка | Соответствие ссылки исходному фрагменту отдельно от сходства пар ответов по Q6. У утверждения есть подтверждающий фрагмент или явное ограничение. |

**Материалы**　[Яндекс · архитектура RAG · RU](https://yandex.cloud/ru/blog/posts/2025/05/retrieval-augmented-generation-basics) · [OpenAI · оценка качества · EN](https://developers.openai.com/api/docs/guides/evaluation-best-practices) · [Hugging Face · ограничения · RU](https://huggingface.co/learn/llm-course/ru/chapter1/8)

**Условие или пример автора**　[Critical AI Literacy · раунды 2–3 · EN](https://criticalailiteracy.net/citation-reality-check-online.html) · [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv)

**Открытый вопрос**　Доказуемость ответа и контроль недоступных документов в RAG

### Решение и защита

| Минуты | Часть | Ориентир |
| --- | --- | --- |
| 60 | Проектирование · решение по данным | Происхождение фрагментов. Для этапа «Q1 и Q6, hit rate и ROUGE на опубликованных данных» отделить известные ограничения от допущений. Что можно узнать о качестве поиска и ответа без доверия к генератору? |
| 60 | Проектирование · представление и метрика | Показатели поиска и ответа. Сопоставить выбранный вариант с ближайшей альтернативой. Указать, что может измениться при другом входе, масштабе или ограничении. |
| 90 | Итоговая работа · этап 10 из 12 | Q1 и Q6, hit rate и ROUGE на опубликованных данных. Сохранить только подтверждённую часть результата и отметить, что ещё не проверено. |
| 90 | Разбор без подсказки | Проверка цитат и инструкций внутри недоверенных документов. Ссылка проверяется по первоисточнику. Содержимое найденного документа рассматривается как данные, без права изменять задачу. Решение ученика — принять, вернуть на доработку или отложить до появления данных. |

**Источники этапа**　[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · эталон поиска · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/ground-truth-data.csv) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv)

**Метод**　[Hugging Face · трансформеры · RU](https://huggingface.co/learn/llm-course/ru/chapter1/4) · [Transformer Explainer · GPT-2 · EN](https://poloclub.github.io/transformer-explainer/) · [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Atlassian · премортем · EN](https://www.atlassian.com/team-playbook/plays/pre-mortem)

[Предыдущая неделя](level-08.md#w89) · [Работа 8](projects.md#p8) · [Следующая неделя](level-08.md#w91)

<a id="w91"></a>

## Неделя 91. Инструменты и агенты

[Открыть календарь](index.html#w91) · Rust, TypeScript и JavaScript · 15 часов

**Опора**　Контекст, найденный фрагмент, API и границы действий.

**Инструменты**　[Codex, AGENTS.md и разрешения](tools.md#t-agent) · [OpenAPI](tools.md#t-api)

**Как ограничить запрос GPT**　Открой параметры расчёта, источник данных и знаменатель. Отдели измеренное от ожидаемого, укажи, чего метрика не доказывает. В пределах текущей задачи используйте только применимые подсказки из [карты языков](ai.md#langs).

### [91а](practice.md#b91a) · Вызов инструмента, аргументы и наблюдение

**По инструкции**　EN · Условия и ограничения указаны в источнике.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Оркестрация, предел действий, подтверждение и остановка. В фокусе — Codex, AGENTS.md и разрешения. Агент читает рабочую копию и может изменять файлы или вызывать команды в пределах доступа. |
| 90 | Проектирование | Кто проверяет полномочия до вызова инструмента? Зафиксировать решение по теме «Карта инструментов». |
| 75 | По инструкции | Последовательность вызова функции в готовом примере документации, только разбор сообщений. Пройти пример автора. С GPT разобрать, от чего зависит показанный результат. |
| 75 | Ревью и проверка | Различает запрос инструмента, проверку аргументов, исполнение и возврат результата. Показывает, кто разрешает действие и что увидит модель. |

**Материалы**　[Яндекс · вызов функций · RU](https://aistudio.yandex.ru/ru/docs/ai-studio/concepts/generation/function-call) · [Ollama · функции · EN](https://docs.ollama.com/capabilities/tool-calling) · [Anthropic · агенты · EN](https://www.anthropic.com/research/building-effective-agents)

**Условие или пример автора**　[Ollama · функции · EN](https://docs.ollama.com/capabilities/tool-calling)

**Открытый вопрос**　Без независимого стенда оценить поведение исполнителя при ошибке нельзя

### [91б](practice.md#b91b) · MCP, клиент, сервер, ресурсы и инструменты

**Частично**　EN · Условия и ограничения указаны в источнике.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Изоляция, права, журнал и обработка ошибок. В фокусе — OpenAPI. Описывает пути, методы, схемы тел и коды ответов на границе клиента и сервера. |
| 90 | Проектирование | Как ограничить действия, если источник содержит посторонние команды? Зафиксировать решение по теме «Границы доверия и восстановления». |
| 75 | Частично | Hugging Face, Quiz 1 MCP Fundamentals. Вопросы 2–4 о ролях, доступе к данным, инструментах и транспорте. После собственного ответа открыть пояснения. Выделить доступную часть. GPT может разобрать ограничение или подготовить разрешённое локальное изменение. |
| 75 | Ревью и проверка | Сверка участников обмена, ресурса и действия с ключом. Вид транспорта отделён от прав. Объясняет разделение возможностей клиента и сервера. |

**Материалы**　[MCP · архитектура · EN](https://modelcontextprotocol.io/docs/learn/architecture) · [MCP · сервер · EN](https://modelcontextprotocol.io/docs/develop/build-server) · [Codex · разрешения · EN](https://developers.openai.com/codex/agent-approvals-security/)

**Условие или пример автора**　[Hugging Face · проверка понимания MCP · EN](https://huggingface.co/learn/context-course/unit2/quiz1)

**Открытый вопрос**　Вопросы не проверяют остановку и откат реального вызова. Независимой лабораторной на это не найдено

### Решение и защита

| Минуты | Часть | Ориентир |
| --- | --- | --- |
| 60 | Проектирование · решение по данным | Карта инструментов. Для этапа «Сопоставление трёх величин и условий, при которых ответ нельзя использовать автоматически» отделить известные ограничения от допущений. Что можно узнать о качестве поиска и ответа без доверия к генератору? |
| 60 | Проектирование · представление и метрика | Границы доверия и восстановления. Сопоставить выбранный вариант с ближайшей альтернативой. Указать, что может измениться при другом входе, масштабе или ограничении. |
| 90 | Итоговая работа · этап 11 из 12 | Сопоставление трёх величин и условий, при которых ответ нельзя использовать автоматически. Сохранить только подтверждённую часть результата и отметить, что ещё не проверено. |
| 90 | Разбор без подсказки | Проверка полномочий агента и риска повторного действия. Предложение вызвать инструмент и выполненное действие различаются по журналу. Ответственность за подтверждение и права остаётся у приложения. Решение ученика — принять, вернуть на доработку или отложить до появления данных. |

**Источники этапа**　[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv) · [Atlassian · премортем · EN](https://www.atlassian.com/team-playbook/plays/pre-mortem)

**Метод**　[Hugging Face · трансформеры · RU](https://huggingface.co/learn/llm-course/ru/chapter1/4) · [Transformer Explainer · GPT-2 · EN](https://poloclub.github.io/transformer-explainer/) · [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Atlassian · премортем · EN](https://www.atlassian.com/team-playbook/plays/pre-mortem)

[Предыдущая неделя](level-08.md#w90) · [Работа 8](projects.md#p8) · [Следующая неделя](level-08.md#w92)

<a id="w92"></a>

## Неделя 92. Качество ИИ и контроль со стороны человека

[Открыть календарь](index.html#w92) · Python · 15 часов

**Опора**　Данные оценки отдельно от настройки и сведения о доступном запуске.

**Инструменты**　[Minsearch, TF-IDF, SVD и ROUGE](tools.md#t-eval) · [GPT и контекст задачи](tools.md#t-gpt)

**Как ограничить запрос GPT**　Открой параметры расчёта, источник данных и знаменатель. Отдели измеренное от ожидаемого, укажи, чего метрика не доказывает. В пределах текущей задачи используйте только применимые подсказки из [карты языков](ai.md#langs).

### [92а](practice.md#b92a) · Правило, модель, ручная альтернатива и ожидания пользователя

**Частично**　EN · Версию и зависимости сверить с источником. Условия и ограничения указаны в источнике.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Слепое сравнение, доля ошибок, цена верного результата и вред ошибочного принятия. В фокусе — Minsearch, TF-IDF, SVD и ROUGE. Измеряют попадание нужного документа и два разных вида сходства ответа. TF-IDF учитывает частоту слов, SVD уменьшает размерность. |
| 90 | Проектирование | Какая ошибка делает автоматизацию неприемлемой? Зафиксировать решение по теме «Качество ответа, границы автоматизации и возможность отказа». |
| 75 | Частично | Q1, Q5–6 на открытых данных Zoomcamp. Разбор возможного вреда по PAIR. Выделить доступную часть. GPT может разобрать ограничение или подготовить разрешённое локальное изменение. |
| 75 | Ревью и проверка | Разные основания для оценки поиска, сходства ответа и решения о применении. Приведён источник каждой метрики. Для непроверенных затрат и задержки явно указан пробел. |

**Материалы**　[OpenAI · оценка качества · EN](https://developers.openai.com/api/docs/guides/evaluation-best-practices) · [Hugging Face · оценка агента · EN](https://huggingface.co/learn/agents-course/unit4/hands-on) · [Google PAIR · ментальные модели · EN](https://pair.withgoogle.com/guidebook-v2/chapter/mental-models/) · [LLM Zoomcamp · условия проекта и рубрика · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/project.md)

**Условие или пример автора**　[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv) · [Zoomcamp · эталон поиска · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/ground-truth-data.csv) · [Atlassian · премортем · EN](https://www.atlassian.com/team-playbook/plays/pre-mortem)

**Открытый вопрос**　Фактическая верность и безопасность ответа не следуют из трёх агрегатов

### [92б](practice.md#b92b) · Исправление, отказ от предложения и контроль действия

**Частично**　EN · Условия и ограничения указаны в источнике.

| Минуты | Часть | Что разобрать |
| --- | --- | --- |
| 60 | Теория и инструмент | Версии модели, данных и инструкций, деградация и решение о выпуске. В фокусе — GPT и контекст задачи. Преобразует описание и видимый контекст в предложение. Уточнения снижают риск молчаливого изменения требований. |
| 90 | Проектирование | Кто может отклонить ответ или остановить действие? Зафиксировать решение по теме «Цена ошибки при автоматическом принятии». |
| 75 | Частично | Google PAIR, упражнение 1 о контроле со стороны пользователя, затем разбор риска. Отдельно нужна проверка смены версии. Выделить доступную часть. GPT может разобрать ограничение или подготовить разрешённое локальное изменение. |
| 75 | Ревью и проверка | Лист Feedback + Control и границы согласия человека. Человек может заметить ошибку, исправить или отвергнуть результат. Решение о выпуске учитывает цену ошибочного согласия. |

**Материалы**　[Google PAIR · обратная связь и контроль · EN](https://pair.withgoogle.com/guidebook-v2/chapter/feedback-controls/) · [SRE Workbook · EN](https://sre.google/workbook/table-of-contents/) · [DORA · эффект ИИ · EN](https://dora.dev/ai/roi/report/) · [Thoughtworks · Radar · EN](https://www.thoughtworks.com/radar/faq)

**Условие или пример автора**　[Google PAIR · тетрадь об управлении · EN](https://pair.withgoogle.com/worksheet/feedback-control.pdf) · [Atlassian · премортем · EN](https://www.atlassian.com/team-playbook/plays/pre-mortem)

**Открытый вопрос**　Решение о выпуске по результату смены модели и деградации

### Решение и защита

| Минуты | Часть | Ориентир |
| --- | --- | --- |
| 60 | Проектирование · решение по данным | Качество ответа, границы автоматизации и возможность отказа. Для этапа «Сопоставление трёх величин и условий, при которых ответ нельзя использовать автоматически» отделить известные ограничения от допущений. Что можно узнать о качестве поиска и ответа без доверия к генератору? |
| 60 | Проектирование · представление и метрика | Цена ошибки при автоматическом принятии. Сопоставить выбранный вариант с ближайшей альтернативой. Указать, что может измениться при другом входе, масштабе или ограничении. |
| 90 | Итоговая работа · этап 12 из 12 | Сопоставление трёх величин и условий, при которых ответ нельзя использовать автоматически. Получены hit rate, средний косинус и средний ROUGE-1 F1 по правилам авторов. Отдельно объяснены различия поиска, текстового сходства и фактической верности. |
| 90 | Защита уровня | Какие признаки позволяют человеку заметить ошибку уверенно отвечающей модели? Частота ошибок на отложенных данных, цена проверки и право отказаться определяют ценность модели для конкретного пользователя. Подмена корпуса, смешение эталонов или вывод о правдивости только из сходства делают вывод недостоверным. |

**Источники этапа**　[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv) · [Atlassian · премортем · EN](https://www.atlassian.com/team-playbook/plays/pre-mortem)

**Метод**　[Hugging Face · трансформеры · RU](https://huggingface.co/learn/llm-course/ru/chapter1/4) · [Transformer Explainer · GPT-2 · EN](https://poloclub.github.io/transformer-explainer/) · [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Atlassian · премортем · EN](https://www.atlassian.com/team-playbook/plays/pre-mortem)

**Защита работы**　Получены hit rate, средний косинус и средний ROUGE-1 F1 по правилам авторов. Отдельно объяснены различия поиска, текстового сходства и фактической верности. Это оценка сохранённых ответов. Работа не подтверждает качество сегодняшней модели, интерактивного агента или самостоятельную тренировку нейросети.

[Предыдущая неделя](level-08.md#w91) · [Работа 8](projects.md#p8) · [Следующая неделя](level-09.md#w93)
