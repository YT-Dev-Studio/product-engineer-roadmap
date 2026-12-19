[Программа](program.md) · [Календарь](index.html) · [Указатель источников](sources.md)

# Проектирование от потребности до эксплуатации

В какой момент можно обещать человеку, что данные сохранены? Ответ затрагивает поведение человека, состояние экрана, API, транзакцию, наблюдаемость и восстановление. Эта глава показывает, как связать решения. Иллюстрации служат для разбора существующих условий. Отдельных придуманных практических заданий в главе нет.

[Поведение и UI/UX](design.md) · [Источники упражнений](practice.md) · [Проверка архитектурных границ](tools.md#t-boundary) · [Работы 5–7](projects.md#p5)

## Проблема, граница и сценарий

Недели [10](level-02.md#w10) · [11](level-02.md#w11) · [15](level-02.md#w15) · [18](level-02.md#w18) · [41](level-05.md#w41)

Реплика пользователя может содержать предложение реализации. Отделить цель от предложенного механизма. Определить участника, точку старта, результат, отказ и всё, что не входит в договорённость.

Для переноса брони важен исход при занятом слоте. Таблица примеров из курса уточняет требование раньше кода. Если исход не определён, его согласуют с владельцем.

[309465 · разберите фразы из чата · RU](https://stepik.org/lesson/2761790/step/12?unit=2802607) · [309465 · спецификация «Бронирование v1» · RU](https://stepik.org/lesson/2761790/step/13?unit=2802607) · [309465 · таблица примеров для book · RU](https://stepik.org/lesson/2761791/step/14?unit=2802608) · [309465 · что вернёт перенос · RU](https://stepik.org/lesson/2761792/step/14?unit=2802609) · [Agile Alliance · пользовательские истории · EN](https://agilealliance.org/glossary/user-stories/) · [UML · варианты использования · EN](https://agilemodeling.com/artifacts/useCaseDiagram.htm)

## Состояния и интерфейс

Недели [15](level-02.md#w15) · [42](level-05.md#w42) · [44](level-05.md#w44) · [48](level-05.md#w48) · [49](level-05.md#w49) · [50](level-05.md#w50)

Экран отражает состояние операции. Для каждого перехода определить причину, разрешённые действия, обратную связь и способ восстановления. Проверить мышь, клавиатуру и повторное открытие.

Редактор может показать ожидание до ответа сервера. Потеря ответа оставляет исход неизвестным. Новый запрос без сверки рискует повторить операцию. Это анализ риска, гарантию нужно найти в контракте.

[Mermaid · диаграммы состояний · EN](https://mermaid.js.org/syntax/stateDiagram.html) · [Conduit · шаблоны страниц · EN](https://docs.realworld.show/specifications/frontend/templates/) · [Conduit · контракт селекторов · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/SELECTORS.md) · [USWDS · тесты кнопки · EN](https://designsystem.digital.gov/components/button/accessibility-tests/)

## Домен, команды и события

Недели [15](level-02.md#w15) · [54](level-06.md#w54) · [60](level-06.md#w60) · [67](level-07.md#w67) · [68](level-07.md#w68)

Собрать термины, события в прошедшем времени и команды. Уточнить владельца данных. У разных частей продукта одно слово может означать разные вещи. Объединить правила, которые должны соблюдаться вместе.

Авторство статьи относится к правам изменения. Экран профиля отображает сведения автора. Такая разница в обязанностях ещё не требует двух сервисов или двух копий пользователя.

[Microsoft · анализ домена · RU](https://learn.microsoft.com/ru-ru/azure/architecture/microservices/model/domain-analysis) · [DDD Crew · процесс моделирования · EN](https://github.com/ddd-crew/ddd-starter-modelling-process) · [DDD Crew · границы контекста · EN](https://github.com/ddd-crew/bounded-context-canvas) · [EventStorming · моделирование с участниками · EN](https://www.eventstorming.com/) · [Microsoft Learn · архитектурные принципы · RU](https://learn.microsoft.com/ru-ru/dotnet/architecture/modern-web-apps-azure/architectural-principles)

## Контекст и контейнеры C4

Недели [53](level-06.md#w53) · [54](level-06.md#w54) · [64](level-06.md#w64) · [68](level-07.md#w68) · [71](level-07.md#w71)

Снаружи показать людей и внешние системы. Внутри — развёртываемые приложения и хранилища с подписанными протоколами. Углубиться до компонентов только там, где нужно показать конкретное решение.

Для Conduit браузер с React вызывает HTTP API на Axum, сервер читает и меняет PostgreSQL. На уровне компонентов видны обработчик, правило и доступ к записи. Контейнер C4 обозначает работающую часть системы и может не иметь связи с Docker.

[C4 · уровни представления системы · EN](https://c4model.com/diagrams) · [C4 · контейнеры · EN](https://c4model.com/diagrams/container) · [RealWorld · функции продукта · EN](https://docs.realworld.show/implementation-creation/features/) · [LaunchBadge · пример на Rust, Axum и SQLx · EN](https://github.com/launchbadge/realworld-axum-sqlx)

## Данные и их жизненный цикл

Недели [55](level-06.md#w55) · [56](level-06.md#w56) · [57](level-06.md#w57) · [58](level-06.md#w58) · [59](level-06.md#w59) · [77](level-07.md#w77)

ER-диаграмма связывает сущности, ключи, кратности, ограничения удаления и источник истины. Для каждой записи важны владелец, срок жизни, операция обновления и восстановление.

Во внешнем представлении статьи виден автор. В реляционной модели связь по идентификатору и хранение копии имени ведут себя по-разному при переименовании. Выбор меняет свежесть и цену чтения.

[Mermaid · кардинальность и ER-диаграммы · EN](https://mermaid.js.org/syntax/entityRelationshipDiagram.html) · [Моргунов · SQL, контрольные задания · RU](https://edu.postgrespro.ru/sql_primer.pdf) · [Postgres Pro · EXPLAIN · RU](https://postgrespro.ru/docs/postgresql/current/using-explain) · [SQLx · проверка запроса и схема · EN](https://docs.rs/sqlx/latest/sqlx/macro.query.html)

## Последовательность и контракт

Недели [39](level-04.md#w39) · [40](level-04.md#w40) · [54](level-06.md#w54) · [61](level-06.md#w61) · [63](level-06.md#w63) · [64](level-06.md#w64) · [65](level-06.md#w65)

На диаграмме последовательности отделить вызов, ответ и тайм-аут. В OpenAPI сверить метод, путь, обязательные поля, статусы и ошибки. Отдельно зафиксировать последствия повтора и совместимость клиентов.

При создании комментария ответ подтверждает действие, повторное чтение проверяет видимый результат. Тест без ответа на повторный запрос не подтверждает идемпотентность. Ключ повтора — возможное изменение контракта, его нельзя приписывать RealWorld.

[UML · диаграммы последовательностей · RU](https://plantuml.com/ru/sequence-diagram) · [Conduit · OpenAPI · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/openapi.yml) · [Conduit · Hurl · comments · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/comments.hurl) · [Conduit · Playwright · comments · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/comments.spec.ts) · [AWS · повтор операции · EN](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)

## Модули и зависимости

Недели [17](level-02.md#w17) · [47](level-05.md#w47) · [53](level-06.md#w53) · [61](level-06.md#w61) · [67](level-07.md#w67) · [68](level-07.md#w68) · [82](level-08.md#w82)

Сгруппировать причины изменения. Направление импорта и допустимые зависимости видны в публичных границах. Проверить, можно ли заменить адаптер без переписывания правила.

Компонент редактора передаёт команду через клиент API. Rust-обработчик преобразует вход в доменную операцию, адаптер SQLx хранит результат. Сравнить с простой прямой функцией по объёму кода и цене изменения.

[Microsoft Learn · архитектурные принципы · RU](https://learn.microsoft.com/ru-ru/dotnet/architecture/modern-web-apps-azure/architectural-principles) · [Microsoft · анализ домена · RU](https://learn.microsoft.com/ru-ru/azure/architecture/microservices/model/domain-analysis) · [ESLint · границы импортов · EN](https://eslint.org/docs/latest/rules/no-restricted-imports) · [Cargo · границы пакетов · EN](https://doc.rust-lang.org/cargo/reference/workspaces.html) · [CMU · модель модулей и генерация сервера · EN](https://ai-developer-tools.github.io/project/p4/)

## Масштаб и компромисс

Недели [62](level-06.md#w62) · [63](level-06.md#w63) · [69](level-07.md#w69) · [74](level-07.md#w74) · [76](level-07.md#w76) · [119](level-10.md#w119)

Среднюю частоту оценить как число операций за интервал, делённое на секунды. Явно указать пик, долю записей, размер данных и горизонт хранения. Отдельно оценить задержку, доступность и допустимую давность данных.

Чтение с реплики может вернуть устаревшую статью непосредственно после изменения. Варианты — читать у владельца записи или показать состояние синхронизации. Потребность в очереди, кеше и разделении данных обосновывается измерением.

[System Design · прикидочный расчёт · RU](https://butyavk.github.io/system-design/ru/start/estimation/) · [System Design · монолит, модульный монолит и микросервисы · RU](https://butyavk.github.io/system-design/ru/architecture/monolith-and-microservices/) · [System Design · модели согласованности · RU](https://butyavk.github.io/system-design/ru/fundamentals/consistency-patterns/) · [Карта System Design · партиции и шарды · RU](https://butyavk.github.io/system-design/ru/data/partitioning-and-sharding/) · [System Design · балансировщики нагрузки · RU](https://butyavk.github.io/system-design/ru/traffic/load-balancers/) · [Карта System Design · песочница · RU](https://butyavk.github.io/system-design/ru/practice/sandbox/)

## Решение и пересмотр

Недели [68](level-07.md#w68) · [69](level-07.md#w69) · [73](level-07.md#w73) · [80](level-07.md#w80) · [83](level-08.md#w83) · [97](level-09.md#w97) · [114](level-10.md#w114)

Короткая ADR хранит контекст, статус, варианты, решение и последствия. Обратимость, стоимость владения и проверяемое условие пересмотра важнее числа технологий.

Для локального Conduit разумна одна служба с границами модулей. Снижается число сетевых отказов, но выпуск остаётся общим. Независимая частота изменений или измеримое узкое место могут оправдать выделение части.

[Architectural Decision Records · EN](https://adr.github.io/) · [ADR · контекст, решение, последствия · RU](https://architecture-decision-record.github.io/ru-001/) · [Architecture Kata Toolkit · этапы 1–5 · EN](https://github.com/thomshaa/architecture-kata-toolkit) · [The Kata Log · защита решений финалистов · EN](https://github.com/TheKataLog)

## Доступ, выпуск и отказ

Недели [60](level-06.md#w60) · [70](level-07.md#w70) · [72](level-07.md#w72) · [73](level-07.md#w73) · [75](level-07.md#w75) · [76](level-07.md#w76) · [77](level-07.md#w77) · [78](level-07.md#w78) · [79](level-07.md#w79) · [80](level-07.md#w80) · [118](level-10.md#w118)

Отметить границу доверия, минимальные права, опасные данные в журналах, сигнал ошибки, ответственного и обратный путь. Согласовать SLI, период SLO, допустимую потерю данных и срок восстановления.

Успех пользовательского действия, доступность процесса и сохранность записи измеряются раздельно. Откат приложения после несовместимой миграции нужно отличить от восстановления базы и проверки данных.

[OWASP · проверка прав · EN](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · [OWASP · секреты · EN](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) · [Google · SLO · EN](https://sre.google/workbook/implementing-slos/) · [SRE Workbook · EN](https://sre.google/workbook/table-of-contents/) · [Postgres Pro · выгрузка и восстановление · RU](https://postgrespro.ru/docs/postgresql/current/backup-dump) · [Google · управление инцидентом · EN](https://sre.google/workbook/incident-response/)

## Как выбрать глубину описания

Для локальной правки достаточно указать сценарий, границы изменения и проверку. Для нового модуля нужно объяснить владельца состояния, публичный интерфейс и допустимые зависимости. Для распределённого решения добавляются узкие места, отказ, журналирование, безопасность и стоимость сопровождения. Документ нужен там, где он помогает принять или пересмотреть решение.

## Что можно защитить по готовому условию

Выбранная архитектурная ката даёт исходный контекст и ограничения. Работайте с авторским условием. По этапам Toolkit уточните требования, представьте решение, обсудите альтернативы и сравните защиту с открытыми примерами только после своего разбора. Схема без объяснения компромисса не закрывает архитектурное ревью.

[Architectural Katas · EN](https://www.architecturalkatas.com/) · [Architecture Kata Toolkit · этапы 1–5 · EN](https://github.com/thomshaa/architecture-kata-toolkit) · [The Kata Log · защита решений финалистов · EN](https://github.com/TheKataLog)
