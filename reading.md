[Программа](program.md) · [Календарь](index.html) · [Указатель источников](sources.md)

# Читать код до уровня технического ревью

Цель — уметь установить, что делает конкретная правка, распознать нарушение контракта и принять решение. Ученик объясняет это без чата и без ручного набора программы. Реализацию исправления возвращает GPT.

## Как читать незнакомую правку

Начните с исходного критерия и одного примера. Найдите точку входа и проследите путь данных. Прочитайте вызывающий код, изменяемое состояние, возвращаемое значение и обработку ошибки. Отдельно посмотрите первоначальные тесты, затем diff тестов, настроек и зависимостей. Запишите фактическую версию окружения и границу проверки.

## Ориентация

Недели [1](level-01.md#w1) · [2](level-01.md#w2) · [3](level-01.md#w3) · [4](level-01.md#w4) · [5](level-01.md#w5) · [6](level-01.md#w6) · [7](level-01.md#w7) · [8](level-01.md#w8)

Найти вход, ветвь, цикл, обращение к данным и выход. Предсказать результат на одном опубликованном примере. На схеме проследить один разряд, в трассе — одно состояние.

Пересказ назначения программы целиком не показывает, какая операция изменила результат.

[PythonTutor · условия · RU](https://pythontutor.ru/lessons/ifelse/) · [253 · Простейшие электронные компоненты · шаг 5 · RU](https://stepik.org/lesson/13482/step/5?unit=3638) · [Nand2Tetris 02 · ALU · EN](https://www.nand2tetris.org/project02) · [OSTEP · симуляторы с проверкой · EN](https://github.com/remzi-arpacidusseau/ostep-homework)

## Путь значения

Недели [9](level-02.md#w9) · [10](level-02.md#w10) · [11](level-02.md#w11) · [12](level-02.md#w12) · [13](level-02.md#w13) · [14](level-02.md#w14) · [15](level-02.md#w15)

Отличить значение от ссылки, локальное состояние от общего. Проследить параметры, возвращаемый тип, побочные действия, зависимость от порядка вызовов и внешний ввод.

Название функции не гарантирует чистоту. Декларация типа не гарантирует соответствие реального ответа.

[Python · главы 6–12 · EN](https://docs.python.org/3/tutorial/) · [TypeScript · сужение · EN](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) · [Microsoft Learn · интерфейсы TypeScript · RU](https://learn.microsoft.com/ru-ru/training/modules/apply-interfaces-code/) · [187 · Абстрактные классы и интерфейсы · RU](https://stepik.org/lesson/14513/step/1?unit=4147) · [309465 · таблица примеров для book · RU](https://stepik.org/lesson/2761791/step/14?unit=2802608)

## Владение и ошибка

Недели [16](level-02.md#w16) · [17](level-02.md#w17) · [18](level-02.md#w18) · [20](level-03.md#w20) · [21](level-03.md#w21) · [22](level-03.md#w22) · [23](level-03.md#w23) · [24](level-03.md#w24) · [25](level-03.md#w25) · [32](level-03.md#w32)

Найти владельца данных, момент передачи, места изменения, инвариант структуры и стоимость операции. Предсказать, как проявится переполнение или пустой буфер.

Проверить, не устранено ли предупреждение ненужной копией, принудительным приведением или потерей причины ошибки.

[Rust · ссылки и заимствование · RU](https://doc.rust-lang.ru/book/ch04-02-references-and-borrowing.html) · [Clippy · режимы запуска · EN](https://doc.rust-lang.org/stable/clippy/usage.html) · [Exercism · Rust · кольцевой буфер · EN](https://github.com/exercism/rust/blob/9ec3e70e4e6dcce1ce9153a964a663fee58e4022/exercises/practice/circular-buffer/tests/circular_buffer.rs) · [Exercism · TypeScript · кольцевой буфер · EN](https://github.com/exercism/typescript/blob/73ab2c1b210431092f5a45683a96e2d3fb3012d1/exercises/practice/circular-buffer/circular-buffer.test.ts) · [Exercism · Java · кольцевой буфер · EN](https://github.com/exercism/java/blob/15f60b96562b37647d9b174fc787acbefda450a2/exercises/practice/circular-buffer/src/test/java/CircularBufferTest.java) · [Exercism · Python · кольцевой буфер · EN](https://github.com/exercism/python/blob/d7173aa802eb07e9632c067df95422edd060bb3c/exercises/practice/circular-buffer/circular_buffer_test.py)

## Граница интерфейса

Недели [39](level-04.md#w39) · [46](level-05.md#w46) · [47](level-05.md#w47) · [48](level-05.md#w48) · [49](level-05.md#w49) · [50](level-05.md#w50) · [51](level-05.md#w51) · [52](level-05.md#w52)

Связать событие, снимок состояния, Promise, ответ, повторный рендер и фокус. Найти источник правды при разных ответах сети и момент завершения операции для пользователя.

Объяснение опирается на обработчик и наблюдаемое поведение, включая ветку отказа. Прохождение одного счастливого пути недостаточно.

[React · состояние · EN](https://react.dev/learn/managing-state) · [React · эффекты · EN](https://react.dev/learn/synchronizing-with-effects) · [typescript-eslint · потерянный Promise · EN](https://typescript-eslint.io/rules/no-floating-promises/) · [Conduit · контракт селекторов · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/SELECTORS.md)

## Данные и согласованность

Недели [53](level-06.md#w53) · [54](level-06.md#w54) · [55](level-06.md#w55) · [56](level-06.md#w56) · [57](level-06.md#w57) · [58](level-06.md#w58) · [59](level-06.md#w59) · [60](level-06.md#w60) · [61](level-06.md#w61) · [62](level-06.md#w62) · [63](level-06.md#w63) · [64](level-06.md#w64) · [65](level-06.md#w65) · [66](level-06.md#w66)

Пройти от URL и JSON к типу запроса, проверке субъекта, транзакции и ответу. Найти SQL, кардинальность, возможность NULL, условие отката, границы пула и состояние при повторе.

Оценивать доверие к данным, совместимость и состояние после отказа. Ошибку внешнего формата не лечат ослаблением типа.

[Conduit · OpenAPI · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/openapi.yml) · [LaunchBadge · пример на Rust, Axum и SQLx · EN](https://github.com/launchbadge/realworld-axum-sqlx) · [SQLx · проверка запроса и схема · EN](https://docs.rs/sqlx/latest/sqlx/macro.query.html) · [Моргунов · SQL, контрольные задания · RU](https://edu.postgrespro.ru/sql_primer.pdf) · [Conduit · Hurl · auth · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/auth.hurl)

## Техническое ревью

Недели [67](level-07.md#w67) · [68](level-07.md#w68) · [69](level-07.md#w69) · [70](level-07.md#w70) · [71](level-07.md#w71) · [72](level-07.md#w72) · [73](level-07.md#w73) · [74](level-07.md#w74) · [75](level-07.md#w75) · [76](level-07.md#w76) · [77](level-07.md#w77) · [78](level-07.md#w78) · [79](level-07.md#w79) · [80](level-07.md#w80) · [81](level-08.md#w81) · [82](level-08.md#w82) · [83](level-08.md#w83)

Отобрать существенные строки diff, определить изменённую гарантию, границу полномочий, новую зависимость и затронутых клиентов. Связать риск с проверкой, метрикой и возможностью отката.

Замечание должно содержать место, наблюдаемый эффект, основание и условие повторной приёмки. Косметические замечания отделять от блокирующих.

[309465 · ревью book от агента · RU](https://stepik.org/lesson/2761795/step/12?unit=2802612) · [Codex · проверка PR · EN](https://developers.openai.com/codex/integrations/github/) · [GitHub Skills · ревью · EN](https://github.com/skills/review-pull-requests) · [Codex · локальное ревью изменений · EN](https://learn.chatgpt.com/docs/code-review?surface=app) · [CMU · спецификация тестов и контроль ИИ · EN](https://ai-developer-tools.github.io/project/p5/)

## Ответственность за вывод

Недели [84](level-08.md#w84) · [85](level-08.md#w85) · [86](level-08.md#w86) · [87](level-08.md#w87) · [88](level-08.md#w88) · [89](level-08.md#w89) · [90](level-08.md#w90) · [91](level-08.md#w91) · [92](level-08.md#w92) · [98](level-09.md#w98) · [99](level-09.md#w99) · [100](level-09.md#w100) · [103](level-09.md#w103) · [105](level-09.md#w105) · [106](level-09.md#w106) · [112](level-10.md#w112) · [115](level-10.md#w115) · [118](level-10.md#w118) · [119](level-10.md#w119) · [120](level-10.md#w120)

Проверить путь данных, утечку эталона, параметры расчёта, знаменатель, работу с отсутствующими значениями и область применения. Назвать действие, которое нельзя доверить автоматике.

Заключение о продукте связывают с данными, качеством измерений и правом принять решение.

[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv) · [CMU · критерии Final Consulting Report · EN](https://www.cmu.edu/tcinc/students/course_documents/21/FinalConsultingReportEval-95822.pdf)

## Rust и TypeScript глубже остальных

| Тема | TypeScript | Rust | Вопрос ревью | Первоисточник |
| --- | --- | --- | --- | --- |
| Кто хранит значение | Объекты передаются по ссылкам. Изменение видно через другой указатель на тот же объект. Разобрать копирование массива и вложенных значений. | Владение, перемещение, Copy, общее и изменяемое заимствование. Найти точку последнего использования и время жизни ссылки. | Показать путь значения до и после. Как избежать ненужного глубокого копирования и сохранить смысл операции? | [JavaScript · объекты · RU](https://learn.javascript.ru/object-basics) · [TypeScript · сужение · EN](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) · [Rust · ссылки и заимствование · RU](https://doc.rust-lang.ru/book/ch04-02-references-and-borrowing.html) |
| Пустота и ошибка | Отличить отсутствие поля, undefined и явный null. Сузить unknown проверкой. Для конечных состояний — объединение с признаком варианта. | Различать Option и Result, сопоставление match и передачу ошибки через ?. Для JSON проверить правила десериализации. | Где различаются отсутствие, отказ по правилу и сбой инфраструктуры? Не принимать необоснованные as, ! или unwrap. | [TypeScript · строгий режим · EN](https://www.typescriptlang.org/tsconfig/strict.html) · [TypeScript · сужение · EN](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) · [Rust Book · перевод · RU](https://doc.rust-lang.ru/book/) · [Rust на примерах · RU](https://doc.rust-lang.ru/stable/rust-by-example/) |
| Контракт и обобщение | Структурная совместимость интерфейсов, generic, связь ключа и значения, readonly действует на уровне проверок типов. | Структура и trait определяют доступные операции. Посмотреть ограничения T, причины Clone и конкретные получатели методов. | Что сломает новый тип элемента? Нужно ли дублировать значение или достаточно выдать ссылку либо переместить его? | [TypeScript · обобщения · EN](https://www.typescriptlang.org/docs/handbook/2/generics.html) · [Type Challenges · Easy · EN](https://github.com/type-challenges/type-challenges) · [Rustlings · перечень упражнений · EN](https://github.com/rust-lang/rustlings/tree/main/exercises) · [Rust Book · перевод · RU](https://doc.rust-lang.ru/book/) |
| Кольцевой буфер | Различить логическое число элементов и length хранилища. Сверить смещение, остаток, исключение при чтении пустой очереди и поведение overwrite. | Понять, как извлечь значение без лишнего Clone, когда очищать слот и как Result представляет полный или пустой буфер. | Сравнить ожидаемую последовательность после перехода через край. Не считать сдвиг всех элементов постоянным по времени. | [Exercism · Rust · кольцевой буфер · EN](https://github.com/exercism/rust/blob/9ec3e70e4e6dcce1ce9153a964a663fee58e4022/exercises/practice/circular-buffer/tests/circular_buffer.rs) · [Exercism · TypeScript · кольцевой буфер · EN](https://github.com/exercism/typescript/blob/73ab2c1b210431092f5a45683a96e2d3fb3012d1/exercises/practice/circular-buffer/circular-buffer.test.ts) · [Exercism · общие сценарии · кольцевой буфер · EN](https://github.com/exercism/problem-specifications/blob/81954f93026566a011560c8ae3a9a58f18c6b0fd/exercises/circular-buffer/canonical-data.json) |
| Асинхронная работа | Promise, обработка отказа, очередь событий и конкурирующие ответы. Видна ли ошибка пользователю после смены страницы? | Future, Tokio, await, Send и Sync. Проследить владение и длительность удержания блокировки или соединения. | Уточнить разницу между отменой ожидания и отменой записи. Что будет с опоздавшим ответом? | [JavaScript · асинхронность · RU](https://learn.javascript.ru/async) · [JS · цикл событий · RU](https://learn.javascript.ru/event-loop) · [Comprehensive Rust · конкуренция · EN](https://google.github.io/comprehensive-rust/concurrency/async-exercises/dining-philosophers.html) · [Tokio · учебник · EN](https://tokio.rs/tokio/tutorial) |
| Граница приложения | Тип ответа, проверка в рантайме, связанные состояния React, доступность формы и исход неудачного действия. | Router, extractor, State, преобразование ошибок, правила домена и граница SQLx. Время жизни транзакции и входные ограничения. | Проследить один опубликованный запрос от действия пользователя до хранения и обратно. Где проверяются права и кто отображает отказ? | [Conduit · OpenAPI · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/openapi.yml) · [Conduit · Playwright · auth · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/auth.spec.ts) · [Conduit · Hurl · auth · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/auth.hurl) · [Corrode · практикум Axum и SQLx · EN](https://github.com/corrode/write-yourself-a-web-app) · [SQLx · проверка запроса и схема · EN](https://docs.rs/sqlx/latest/sqlx/macro.query.html) |
| Инструменты и сборка | Проверить область tsconfig, strict, noEmit, правила ESLint с типами, Jest и настройки импорта. | Проверить Cargo.toml и Cargo.lock, features, workspace, cargo check, Clippy и фактически включённые тесты. | Почему локальная и чистая сборки могли различаться? Не принимать пустой набор тестов или ослабление настроек. | [TypeScript · строгий режим · EN](https://www.typescriptlang.org/tsconfig/strict.html) · [typescript-eslint · потерянный Promise · EN](https://typescript-eslint.io/rules/no-floating-promises/) · [Jest · фильтры, отчёты, покрытие · EN](https://jestjs.io/docs/cli) · [Rust · Cargo.toml и Cargo.lock · EN](https://doc.rust-lang.org/cargo/guide/cargo-toml-vs-cargo-lock.html) · [Cargo · границы пакетов · EN](https://doc.rust-lang.org/cargo/reference/workspaces.html) · [Cargo · запуск и отбор тестов · EN](https://doc.rust-lang.org/cargo/commands/cargo-test.html) |

## Сопоставление с Python, Java, SQL и C

| Среда | На чём сосредоточить чтение | Материал |
| --- | --- | --- |
| Python | Изменяемые аргументы, ссылки на общий объект, исключения, генераторы и разница между пустым результатом и None. Для табличных данных проверить индекс, пропуск, тип и ось. | [Python · главы 6–12 · EN](https://docs.python.org/3/tutorial/) · [Python · unittest · EN](https://docs.python.org/3/library/unittest.html) · [Exercism · Python · кольцевой буфер · EN](https://github.com/exercism/python/blob/d7173aa802eb07e9632c067df95422edd060bb3c/exercises/practice/circular-buffer/circular_buffer_test.py) · [300174 · pandas · выручка по городам · RU](https://stepik.org/lesson/2601785/step/6?unit=2641263) |
| Java | Различать равенство ссылок и значений, контракт equals и hashCode, параметр типа и границы интерфейса. Уточнить закрытие ресурса и причину исключения. В отчёте JUnit проверить отключённые методы. | [187 · Абстрактные классы и интерфейсы · RU](https://stepik.org/lesson/14513/step/1?unit=4147) · [187 · Потоки байт · RU](https://stepik.org/lesson/12783/step/1?unit=3130) · [187 · Коллекции · RU](https://stepik.org/lesson/12776/step/1?unit=3124) · [187 · Stream API · RU](https://stepik.org/lesson/12781/step/1?unit=3128) · [Java · java.util · EN](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/package-summary.html) · [Exercism · Java · кольцевой буфер · EN](https://github.com/exercism/java/blob/15f60b96562b37647d9b174fc787acbefda450a2/exercises/practice/circular-buffer/src/test/java/CircularBufferTest.java) |
| SQL | Определить единицу результата и кратность связей. Сравнить фильтр в JOIN и после JOIN, обработку NULL, план, блокировку и поведение при откате. Запросы и миграции готовит GPT. | [Postgres Pro · ограничения · RU](https://postgrespro.ru/docs/postgresql/current/ddl-constraints) · [Моргунов · SQL, контрольные задания · RU](https://edu.postgrespro.ru/sql_primer.pdf) · [Postgres Pro · изоляция · RU](https://postgrespro.ru/docs/postgresql/current/transaction-iso) · [Postgres Pro · EXPLAIN · RU](https://postgrespro.ru/docs/postgresql/current/using-explain) |
| C и x86 | Отличить число и адрес, ширину типа, время жизни и соглашение вызова. Разбор модели Hack не обосновывает поведение x86. | [3078 · Указатели. Первое знакомство · шаг 8 · RU](https://stepik.org/lesson/2434437/step/8?unit=2476493) · [3078 · Передача аргументов в функцию · шаг 3 · RU](https://stepik.org/lesson/2441528/step/3?unit=2480054) · [253 · Задачи на программирование · шаг 3 · RU](https://stepik.org/lesson/21124/step/3?unit=5090) · [Nand2Tetris 04 · машинный язык · EN](https://www.nand2tetris.org/project04) |

## Пример обоснованного замечания

В исходном наборе Circular Buffer девять тестов TypeScript объявлены через xit. Зелёный прогон единственного активного случая оставляет без доказательств порядок чтения и перезапись. Перед приёмкой нужна отдельная проверка включения случаев без правки ожиданий и отчёт нового прогона. Основание — содержимое файла тестов. Фактический результат прогона устанавливают в рабочей копии.

[Exercism · TypeScript · кольцевой буфер · EN](https://github.com/exercism/typescript/blob/73ab2c1b210431092f5a45683a96e2d3fb3012d1/exercises/practice/circular-buffer/circular-buffer.test.ts) · [Exercism · общие сценарии · кольцевой буфер · EN](https://github.com/exercism/problem-specifications/blob/81954f93026566a011560c8ae3a9a58f18c6b0fd/exercises/circular-buffer/canonical-data.json) · [Jest · фильтры, отчёты, покрытие · EN](https://jestjs.io/docs/cli)

## Решение ревьюера

- Вернуть на доработку при нарушении договора с пользователем, потере данных, необоснованном увеличении прав, снятии проверки или невозможности воспроизвести критический результат.
- Запросить доказательство, если не хватает исходных данных, доступен только отчёт GPT или вывод зависит от неизвестной версии.
- Принять в согласованном объёме, когда исходные критерии покрыты и остаточные ограничения явно записаны. Стиль вне принятого соглашения можно обсудить отдельно.

[Практика ревью](practice.md#b17b) · [Работа с GPT](ai.md) · [Проверки](tools.md)
