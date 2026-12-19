[Программа](program.md) · [Календарь](index.html) · [Указатель источников](sources.md)

# Десять итоговых работ

В основе каждой защиты лежит существующее условие, набор проверок или опубликованный кейс. Выбор языков, ограничение объёма, порядок этапов и критерии защиты относятся к этой программе. Несколько этапов одной работы не добавляют отдельных проектов. Самостоятельно защищается инженерное решение. Файлы реализации готовит GPT.

[Учебный и полевой результаты](competencies.md) · [Практика](practice.md) · [Инструменты](tools.md)

| № | Недели | Работа | Формат |
| --- | --- | --- | --- |
| 1 | [1](level-01.md#w1)–[8](level-01.md#w8) | [Nand2Tetris 02 · арифметико-логическое устройство](#p1) | Локальная адаптация с GPT |
| 2 | [9](level-02.md#w9)–[18](level-02.md#w18) | [Stepik 309465 · «Переговорка»](#p2) | Автор допускает агента в указанном шаге |
| 3 | [19](level-03.md#w19)–[32](level-03.md#w32) | [Exercism · Circular Buffer](#p3) | Локальная адаптация с GPT |
| 4 | [33](level-04.md#w33)–[40](level-04.md#w40) | [Kurose и Ross · Wireshark HTTP v9.0](#p4) | Самостоятельный разбор |
| 5 | [41](level-05.md#w41)–[52](level-05.md#w52) | [RealWorld · Conduit, клиент React и TypeScript](#p5) | Локальная адаптация с GPT |
| 6 | [53](level-06.md#w53)–[66](level-06.md#w66) | [RealWorld · Conduit, API на Axum и SQLx](#p6) | Локальная адаптация с GPT |
| 7 | [67](level-07.md#w67)–[80](level-07.md#w80) | [RealWorld · Conduit, сквозная приёмка и выпуск](#p7) | Локальная адаптация с GPT |
| 8 | [81](level-08.md#w81)–[92](level-08.md#w92) | [DataTalksClub · LLM Zoomcamp, Search Evaluation](#p8) | Локальная адаптация с GPT |
| 9 | [93](level-09.md#w93)–[108](level-09.md#w108) | [MIT 15.390 · New Enterprises](#p9) | Разбор и проектирование по условиям MIT |
| 10 | [109](level-10.md#w109)–[120](level-10.md#w120) | [Carnegie Mellon · Technology Consulting in the Community](#p10) | Разбор опубликованного кейса CMU |

<a id="p1"></a>

## 1. Nand2Tetris 02 · арифметико-логическое устройство

[Устройство компьютера и поведение программы](level-01.md) · 120 часов · Локальная адаптация с GPT

**Условие**　Contract и Testing проекта 02, встроенные вентили предыдущего этапа и авторские тесты. Публичная выкладка решений не нужна.

[Nand2Tetris 02 · ALU · EN](https://www.nand2tetris.org/project02) · [Nand2Tetris · инструменты и файлы проекта · EN](https://www.nand2tetris.org/software) · [Nand2Tetris · условия использования · EN](https://www.nand2tetris.org/license) · [Nand2Tetris 01 · логика · EN](https://www.nand2tetris.org/project01)

**На входе**　Достаточно арифметики и навыка открыть файл. Сначала познакомиться с таблицей истинности и готовыми вентилями. Симулятор Nand2Tetris, исходные файлы проекта 02 и просмотрщик изменений. Без аккаунта учебного курса.

**На выходе**　Один приватный комплект чипов проекта 02 вплоть до ALU с результатами симулятора. Описания HDL генерирует GPT.

| Недели | Часть общей работы | Основание |
| --- | --- | --- |
| [1](level-01.md#w1)–[2](level-01.md#w2) | Контракт чипа, готовые вентили и сравнение выходов в симуляторе | [Nand2Tetris 01 · логика · EN](https://www.nand2tetris.org/project01) · [Nand2Tetris · инструменты и файлы проекта · EN](https://www.nand2tetris.org/software) · [Nand2Tetris 02 · ALU · EN](https://www.nand2tetris.org/project02) |
| [3](level-01.md#w3) | HalfAdder и FullAdder, сумма и перенос по данным .cmp | [Nand2Tetris 02 · ALU · EN](https://www.nand2tetris.org/project02) |
| [4](level-01.md#w4)–[5](level-01.md#w5) | Add16 и Inc16. Разрядность и выход за пределы слова | [Nand2Tetris 02 · ALU · EN](https://www.nand2tetris.org/project02) · [Яндекс · 2.2 Двоичная система · RU](https://contest.yandex.ru/tracks/cs/how-computers-emerged/why-computers-use-binary) |
| [6](level-01.md#w6)–[7](level-01.md#w7) | Управляющие входы ALU, затем варианты с флагами и без флагов | [Nand2Tetris 02 · ALU · EN](https://www.nand2tetris.org/project02) |
| [8](level-01.md#w8) | Полный комплект проекта 02, повторная проверка и объяснение выхода | [Nand2Tetris 02 · ALU · EN](https://www.nand2tetris.org/project02) · [Nand2Tetris · инструменты и файлы проекта · EN](https://www.nand2tetris.org/software) |

### Проект 02. Сначала таблица, затем HDL

Использовать входы и выходы Contract. Если доступен выбор интерфейса симулятора, сохранить точное имя совпадающей пары теста и эталона. Для ALU автор предусматривает промежуточную проверку без флагов. Полный результат сверяют с ALU.tst, включая zr и ng. Достаточно частной учебной копии.

[Nand2Tetris 02 · ALU · EN](https://www.nand2tetris.org/project02) · [Nand2Tetris · инструменты и файлы проекта · EN](https://www.nand2tetris.org/software) · [Nand2Tetris · условия использования · EN](https://www.nand2tetris.org/license)

### Защита

**Кто проверяет**　Наставник или напарник с тем же симулятором

**Что предъявить**　Входы, предсказанные выходы, фактические флаги и первое расхождение в сравнении.

**Как принять**　HalfAdder, FullAdder, Add16, Inc16 и ALU проходят соответствующие .tst и .cmp. Видна проверка флагов zr и ng. Ученик объясняет один разряд и распространение переноса.

**Когда вернуть**　Подмена файла сравнения или отсутствие объяснения переноса блокируют приёмку.

**Предел вывода**　ALU — комбинационная схема. Состояние регистра, x86 и ядро ОС оцениваются отдельно. Задания по правилам учебного заведения выполнять с учётом его ограничений.

**К следующему этапу**　Связывает арифметику, хранение и исполнение. Показывает границу между моделью Hack и реальным процессором.

<a id="p2"></a>

## 2. Stepik 309465 · «Переговорка»

[Языки, спецификация и техническое ревью](level-02.md) · 150 часов · Автор допускает агента в указанном шаге

**Условие**　Курс 309465, разделы 1–9. Часть вопросов решает сам ученик. Реализацию делегируют в шаге 7.11, где предусмотрен агент.

[Stepik 309465 · «Переговорка» · RU](https://stepik.org/course/309465/promo) · [309465 · спецификация «Бронирование v1» · RU](https://stepik.org/lesson/2761790/step/13?unit=2802607) · [309465 · таблица примеров для book · RU](https://stepik.org/lesson/2761791/step/14?unit=2802608) · [309465 · план фичи «Перенос брони» · RU](https://stepik.org/lesson/2761793/step/13?unit=2802610) · [309465 · ревью book от агента · RU](https://stepik.org/lesson/2761795/step/12?unit=2802612) · [309465 · реализация reschedule · RU](https://stepik.org/lesson/2761796/step/11?unit=2802613) · [309465 · AGENTS.md для «Переговорки» · RU](https://stepik.org/lesson/2761937/step/14?unit=2802754) · [309465 · строка, из-за которой Гамма не бронируется на 16 · RU](https://stepik.org/lesson/2761938/step/12?unit=2802755)

**На входе**　Условие, функция, трасса и рабочая папка. Git, Python и доступ к тексту 309465. Для чтения примеров TS и Rust нужны соответствующие локальные среды либо показ наставника.

**На выходе**　Одна история изменения бронирования от исходного требования до принятого или отклонённого reschedule. Python по условию. Rust и TypeScript изучаются рядом, портировать всю программу не требуется.

| Недели | Часть общей работы | Основание |
| --- | --- | --- |
| [9](level-02.md#w9)–[10](level-02.md#w10) | Реплики заказчика и редакция спецификации бронирования | [309465 · разберите фразы из чата · RU](https://stepik.org/lesson/2761790/step/12?unit=2802607) · [309465 · спецификация «Бронирование v1» · RU](https://stepik.org/lesson/2761790/step/13?unit=2802607) |
| [11](level-02.md#w11)–[12](level-02.md#w12) | Проверяемость требований и таблица примеров для book | [309465 · какие критерии можно проверить · RU](https://stepik.org/lesson/2761791/step/13?unit=2802608) · [309465 · таблица примеров для book · RU](https://stepik.org/lesson/2761791/step/14?unit=2802608) |
| [13](level-02.md#w13)–[14](level-02.md#w14) | Пробелы и спорные случаи переноса до выбора реализации | [309465 · настоящие пробелы черновика · RU](https://stepik.org/lesson/2761792/step/13?unit=2802609) · [309465 · что вернёт перенос · RU](https://stepik.org/lesson/2761792/step/14?unit=2802609) |
| [15](level-02.md#w15) | Связи задач отмены, затем порядок шагов переноса | [309465 · порядок задач «Отмены брони» · RU](https://stepik.org/lesson/2761793/step/12?unit=2802610) · [309465 · план фичи «Перенос брони» · RU](https://stepik.org/lesson/2761793/step/13?unit=2802610) |
| [16](level-02.md#w16)–[17](level-02.md#w17) | Ревью book и ослабленной проверки, выбор правил для AGENTS.md | [309465 · какая правка в тестах ослабляет проверку · RU](https://stepik.org/lesson/2761795/step/11?unit=2802612) · [309465 · ревью book от агента · RU](https://stepik.org/lesson/2761795/step/12?unit=2802612) · [309465 · AGENTS.md, спецификация или никуда · RU](https://stepik.org/lesson/2761937/step/13?unit=2802754) · [309465 · AGENTS.md для «Переговорки» · RU](https://stepik.org/lesson/2761937/step/14?unit=2802754) |
| [18](level-02.md#w18) | Работа с агентом в reschedule и локализация ошибки по отчёту. Реализация теста 9.13 только для чтения | [309465 · реализация reschedule · RU](https://stepik.org/lesson/2761796/step/11?unit=2802613) · [309465 · строка, из-за которой Гамма не бронируется на 16 · RU](https://stepik.org/lesson/2761938/step/12?unit=2802755) · [309465 · тест на регрессию по баг-репорту · RU](https://stepik.org/lesson/2761938/step/13?unit=2802755) |

### Переговорка. Что можно передать агенту

Шаги 1.12, 2.13, 3.13–14, 4.12, 6.11, 8.13 и 9.12 подходят для собственного разбора. Ввод текстовой спецификации и замечания к строке может быть оформлен у автора как code. В 5.11 автор ожидает собственноручные тесты. Читаем требование, без подмены его результатом модели. Агент подключается к 7.11. Материал 9.13 нужен для чтения критериев регрессии.

[309465 · разберите фразы из чата · RU](https://stepik.org/lesson/2761790/step/12?unit=2802607) · [309465 · какие критерии можно проверить · RU](https://stepik.org/lesson/2761791/step/13?unit=2802608) · [309465 · что вернёт перенос · RU](https://stepik.org/lesson/2761792/step/14?unit=2802609) · [309465 · какая правка в тестах ослабляет проверку · RU](https://stepik.org/lesson/2761795/step/11?unit=2802612) · [309465 · ревью book от агента · RU](https://stepik.org/lesson/2761795/step/12?unit=2802612) · [309465 · тесты для free_slots · RU](https://stepik.org/lesson/2761794/step/11?unit=2802611) · [309465 · реализация reschedule · RU](https://stepik.org/lesson/2761796/step/11?unit=2802613) · [309465 · тест на регрессию по баг-репорту · RU](https://stepik.org/lesson/2761938/step/13?unit=2802755)

### Защита

**Кто проверяет**　Проверяющий по условиям «Переговорки»

**Что предъявить**　Условие, пример, намерение каждого фрагмента изменения, протокол воспроизведения.

**Как принять**　Примеры book согласованы с требованиями. Для переноса указано поведение при отказе, показаны изменения и замечание к ослабленной проверке. Объяснён баг из раздела 9.

**Когда вернуть**　Нельзя принять исчезновение старой брони при неудачном переносе, даже если агент сообщил об успехе.

**Предел вывода**　Самостоятельное написание тестов из 5.11 пропускается. Автозачёт всего курса и чужого варианта кода не подразумевается.

**К следующему этапу**　Может ограничить изменения GPT, прочесть тип, замыкание, Result, диагностическое сообщение и diff.

<a id="p3"></a>

## 3. Exercism · Circular Buffer

[Алгоритмы и структуры данных в четырёх языках](level-03.md) · 210 часов · Локальная адаптация с GPT

**Условие**　Условие Exercism и canonical-data. Отдельные закреплённые тесты Rust, TypeScript, Java, Python. Ведущая пара Rust и TS.

[Exercism · условия Circular Buffer · EN](https://github.com/exercism/rust/blob/9ec3e70e4e6dcce1ce9153a964a663fee58e4022/exercises/practice/circular-buffer/.docs/instructions.md) · [Exercism · общие сценарии · кольцевой буфер · EN](https://github.com/exercism/problem-specifications/blob/81954f93026566a011560c8ae3a9a58f18c6b0fd/exercises/circular-buffer/canonical-data.json) · [Exercism · Rust · кольцевой буфер · EN](https://github.com/exercism/rust/blob/9ec3e70e4e6dcce1ce9153a964a663fee58e4022/exercises/practice/circular-buffer/tests/circular_buffer.rs) · [Exercism · TypeScript · кольцевой буфер · EN](https://github.com/exercism/typescript/blob/73ab2c1b210431092f5a45683a96e2d3fb3012d1/exercises/practice/circular-buffer/circular-buffer.test.ts) · [Exercism · Java · кольцевой буфер · EN](https://github.com/exercism/java/blob/15f60b96562b37647d9b174fc787acbefda450a2/exercises/practice/circular-buffer/src/test/java/CircularBufferTest.java) · [Exercism · Python · кольцевой буфер · EN](https://github.com/exercism/python/blob/d7173aa802eb07e9632c067df95422edd060bb3c/exercises/practice/circular-buffer/circular_buffer_test.py)

**На входе**　Типы, ссылки, ошибки, чтение теста. Для сравнения важен публичный интерфейс. Рабочие копии упражнений той же ревизии, Rust и Cargo, Node и Jest, JDK и Gradle, Python и стандартный unittest. Сначала проверить видимость тестов.

**На выходе**　Одна матрица контракта Circular Buffer, четыре локальные реализации GPT и четыре протокола тестов. Общая спецификация, разные языковые интерфейсы.

| Недели | Часть общей работы | Основание |
| --- | --- | --- |
| [19](level-03.md#w19)–[20](level-03.md#w20) | Общий интерфейс, начальные состояния, исключения и ожидаемый порядок чтения | [Exercism · условия Circular Buffer · EN](https://github.com/exercism/rust/blob/9ec3e70e4e6dcce1ce9153a964a663fee58e4022/exercises/practice/circular-buffer/.docs/instructions.md) · [Exercism · общие сценарии · кольцевой буфер · EN](https://github.com/exercism/problem-specifications/blob/81954f93026566a011560c8ae3a9a58f18c6b0fd/exercises/circular-buffer/canonical-data.json) |
| [21](level-03.md#w21)–[22](level-03.md#w22) | Сценарии полного буфера, перезаписи и очистки в Rust | [Exercism · Rust · кольцевой буфер · EN](https://github.com/exercism/rust/blob/9ec3e70e4e6dcce1ce9153a964a663fee58e4022/exercises/practice/circular-buffer/tests/circular_buffer.rs) · [Exercism · общие сценарии · кольцевой буфер · EN](https://github.com/exercism/problem-specifications/blob/81954f93026566a011560c8ae3a9a58f18c6b0fd/exercises/circular-buffer/canonical-data.json) |
| [23](level-03.md#w23)–[24](level-03.md#w24) | Сопоставление той же семантики и исключений в TypeScript | [Exercism · TypeScript · кольцевой буфер · EN](https://github.com/exercism/typescript/blob/73ab2c1b210431092f5a45683a96e2d3fb3012d1/exercises/practice/circular-buffer/circular-buffer.test.ts) · [Exercism · общие сценарии · кольцевой буфер · EN](https://github.com/exercism/problem-specifications/blob/81954f93026566a011560c8ae3a9a58f18c6b0fd/exercises/circular-buffer/canonical-data.json) |
| [25](level-03.md#w25)–[26](level-03.md#w26) | Сверка Java и поведения готового набора JUnit | [Exercism · Java · кольцевой буфер · EN](https://github.com/exercism/java/blob/15f60b96562b37647d9b174fc787acbefda450a2/exercises/practice/circular-buffer/src/test/java/CircularBufferTest.java) · [Exercism · общие сценарии · кольцевой буфер · EN](https://github.com/exercism/problem-specifications/blob/81954f93026566a011560c8ae3a9a58f18c6b0fd/exercises/circular-buffer/canonical-data.json) |
| [27](level-03.md#w27)–[28](level-03.md#w28) | Сверка Python и ожидаемых ошибок в unittest | [Exercism · Python · кольцевой буфер · EN](https://github.com/exercism/python/blob/d7173aa802eb07e9632c067df95422edd060bb3c/exercises/practice/circular-buffer/circular_buffer_test.py) · [Exercism · общие сценарии · кольцевой буфер · EN](https://github.com/exercism/problem-specifications/blob/81954f93026566a011560c8ae3a9a58f18c6b0fd/exercises/circular-buffer/canonical-data.json) |
| [29](level-03.md#w29)–[30](level-03.md#w30) | Различия владения значениями, обобщений и повторной записи в тестах Rust и TS | [Exercism · Rust · кольцевой буфер · EN](https://github.com/exercism/rust/blob/9ec3e70e4e6dcce1ce9153a964a663fee58e4022/exercises/practice/circular-buffer/tests/circular_buffer.rs) · [Exercism · TypeScript · кольцевой буфер · EN](https://github.com/exercism/typescript/blob/73ab2c1b210431092f5a45683a96e2d3fb3012d1/exercises/practice/circular-buffer/circular-buffer.test.ts) |
| [31](level-03.md#w31)–[32](level-03.md#w32) | Сводка по четырём наборам и доказательство сохранности порядка по canonical-data | [Exercism · общие сценарии · кольцевой буфер · EN](https://github.com/exercism/problem-specifications/blob/81954f93026566a011560c8ae3a9a58f18c6b0fd/exercises/circular-buffer/canonical-data.json) · [Exercism · Rust · кольцевой буфер · EN](https://github.com/exercism/rust/blob/9ec3e70e4e6dcce1ce9153a964a663fee58e4022/exercises/practice/circular-buffer/tests/circular_buffer.rs) · [Exercism · TypeScript · кольцевой буфер · EN](https://github.com/exercism/typescript/blob/73ab2c1b210431092f5a45683a96e2d3fb3012d1/exercises/practice/circular-buffer/circular-buffer.test.ts) · [Exercism · Java · кольцевой буфер · EN](https://github.com/exercism/java/blob/15f60b96562b37647d9b174fc787acbefda450a2/exercises/practice/circular-buffer/src/test/java/CircularBufferTest.java) · [Exercism · Python · кольцевой буфер · EN](https://github.com/exercism/python/blob/d7173aa802eb07e9632c067df95422edd060bb3c/exercises/practice/circular-buffer/circular_buffer_test.py) |

### Circular Buffer. Что на самом деле запускалось

В каноническом файле 14 сценариев. В проверенных ревизиях Rust 18 тестов, из них 17 с ignore. В TypeScript 10, из них 9 xit. В Java 14, из них 13 @Disabled. В Python 14 методов unittest, файл circular_buffer_test.py. При стандартном поиске Python сверить шаблон «*_test.py». Сначала сохранить исходный набор. В отдельной локальной копии GPT включает пропуски там, где разрешено, без правки ожиданий. Сверить этот diff отдельно. Указать обнаружено, выполнено, прошло, упало, пропущено и причины. Нельзя складывать четыре набора как одинаковый экзамен.

[Exercism · общие сценарии · кольцевой буфер · EN](https://github.com/exercism/problem-specifications/blob/81954f93026566a011560c8ae3a9a58f18c6b0fd/exercises/circular-buffer/canonical-data.json) · [Exercism · Rust · кольцевой буфер · EN](https://github.com/exercism/rust/blob/9ec3e70e4e6dcce1ce9153a964a663fee58e4022/exercises/practice/circular-buffer/tests/circular_buffer.rs) · [Exercism · TypeScript · кольцевой буфер · EN](https://github.com/exercism/typescript/blob/73ab2c1b210431092f5a45683a96e2d3fb3012d1/exercises/practice/circular-buffer/circular-buffer.test.ts) · [Exercism · Java · кольцевой буфер · EN](https://github.com/exercism/java/blob/15f60b96562b37647d9b174fc787acbefda450a2/exercises/practice/circular-buffer/src/test/java/CircularBufferTest.java) · [Exercism · Python · кольцевой буфер · EN](https://github.com/exercism/python/blob/d7173aa802eb07e9632c067df95422edd060bb3c/exercises/practice/circular-buffer/circular_buffer_test.py)

### Защита

**Кто проверяет**　Напарник по четырём протоколам

**Что предъявить**　Прикреплены исходные версии тестов, число выполненных случаев и обоснование записи в полный буфер.

**Как принять**　Проверены чтение, полная запись, overwrite, очистка и переход через край. Видна стоимость операции, порядок FIFO и причина различий. Не осталось необъяснённых отключений.

**Когда вернуть**　Отчёт только о первой включённой проверке либо изменение ожидаемого результата не засчитываются.

**Предел вывода**　Наборы не идентичны. Проверка одной структуры на четырёх языках не означает реализации всей матрицы структур. Без отправки в Exercism.

**К следующему этапу**　Рецензирует инвариант, обобщения, обработку ошибок и сложность без подсказки.

<a id="p4"></a>

## 4. Kurose и Ross · Wireshark HTTP v9.0

[Сети и протоколы по наблюдаемым данным](level-04.md) · 120 часов · Самостоятельный разбор

**Условие**　Страницы HTTP лабораторной, разделы 1–4. Воспользоваться trace files из раздачи книги, без захвата реального трафика.

[Kurose и Ross · HTTP v9.0, разделы 1–4 · EN](https://www-net.cs.umass.edu/wireshark-labs/Wireshark_HTTP_v9.0.pdf) · [Kurose и Ross · учебные трассы · EN](https://gaia.cs.umass.edu/kurose_ross/wireshark.php) · [Kurose и Ross · интерактивные задачи · EN](https://gaia.cs.umass.edu/kurose_ross/interactive/)

**На входе**　Биты, адреса, процесс, буфер и ввод-вывод. Wireshark, авторский архив готовых трасс и PDF HTTP v9.0. Сверить версию трасс с листом.

**На выходе**　Один разбор четырёх разделов лабораторной по HTTP на готовых трассах авторов.

| Недели | Часть общей работы | Основание |
| --- | --- | --- |
| [33](level-04.md#w33)–[34](level-04.md#w34) | Инструкции к авторским файлам, раздел 1, запрос и ответ HTTP GET | [Kurose и Ross · HTTP v9.0, разделы 1–4 · EN](https://www-net.cs.umass.edu/wireshark-labs/Wireshark_HTTP_v9.0.pdf) · [Kurose и Ross · учебные трассы · EN](https://gaia.cs.umass.edu/kurose_ross/wireshark.php) |
| [35](level-04.md#w35)–[36](level-04.md#w36) | Раздел 2, условная повторная загрузка и ответ сервера | [Kurose и Ross · HTTP v9.0, разделы 1–4 · EN](https://www-net.cs.umass.edu/wireshark-labs/Wireshark_HTTP_v9.0.pdf) |
| [37](level-04.md#w37)–[38](level-04.md#w38) | Раздел 3, передача длинного документа, границы сегментов | [Kurose и Ross · HTTP v9.0, разделы 1–4 · EN](https://www-net.cs.umass.edu/wireshark-labs/Wireshark_HTTP_v9.0.pdf) |
| [39](level-04.md#w39)–[40](level-04.md#w40) | Раздел 4, страница со встроенными объектами. Сверка ответов по трассам | [Kurose и Ross · HTTP v9.0, разделы 1–4 · EN](https://www-net.cs.umass.edu/wireshark-labs/Wireshark_HTTP_v9.0.pdf) |

### HTTP. Где искать подтверждение

В архиве авторов выбрать файлы http-wireshark-trace для нужной части и сопоставить версию с текстом листа. Для GET и условного запроса смотреть поля сообщений. Для длинного объекта снять фильтр HTTP при анализе сегментов. Для встроенных объектов сравнить адреса, номера и времена. Зашифрованный трафик других пользователей не требуется.

[Kurose и Ross · HTTP v9.0, разделы 1–4 · EN](https://www-net.cs.umass.edu/wireshark-labs/Wireshark_HTTP_v9.0.pdf) · [Kurose и Ross · учебные трассы · EN](https://gaia.cs.umass.edu/kurose_ross/wireshark.php)

### Защита

**Кто проверяет**　Рецензент с теми же файлами

**Что предъявить**　Ссылка на пакет, поле и наблюдаемое значение для каждого вывода.

**Как принять**　Ответы привязаны к номеру пакета, полю и направлению. Разобраны условный GET, сегментация и несколько объектов. Ученик объясняет границы вывода.

**Когда вернуть**　Картина сети, выдуманная GPT без пакетов, не служит свидетельством.

**Предел вывода**　Используются только учебные файлы, без данных пользователей и раздела про аутентификацию. Запуск живого сервера не требуется.

**К следующему этапу**　Отделяет задержку сети от обработки и может объяснить, чего в трассе не видно.

<a id="p5"></a>

## 5. RealWorld · Conduit, клиент React и TypeScript

[Поведение, UI/UX и клиент TypeScript](level-05.md) · 180 часов · Локальная адаптация с GPT

**Условие**　Функции, маршруты, шаблоны и контракт селекторов RealWorld. Приёмы исследования по MIT и GOV.UK. Работу с генерацией по спецификации иллюстрирует CMU P3.

[RealWorld · Conduit · EN](https://github.com/realworld-apps/realworld) · [RealWorld · функции продукта · EN](https://docs.realworld.show/implementation-creation/features/) · [Conduit · шаблоны страниц · EN](https://docs.realworld.show/specifications/frontend/templates/) · [Conduit · навигация · EN](https://docs.realworld.show/specifications/frontend/routing/) · [Conduit · контракт селекторов · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/SELECTORS.md) · [RealWorld · проверка клиента · EN](https://docs.realworld.show/specifications/frontend/tests/) · [CMU · макеты и генерация клиента · EN](https://ai-developer-tools.github.io/project/p3/) · [GOV.UK · тесты удобства · EN](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing)

**На входе**　HTTP, события, типы и чтение ошибок JS. Полевые наблюдения только с согласия. Бумага или бесплатный редактор прототипов, браузер с DevTools, Node, React и TypeScript. Подмена ответов локальная.

**На выходе**　Первая защита Conduit. Карта пути, прототип и локальный клиент с подменённым API для входа, чтения, публикации и комментариев.

| Недели | Часть общей работы | Основание |
| --- | --- | --- |
| [41](level-05.md#w41)–[42](level-05.md#w42) | Сценарий входа и перехода к статье. Исследование задачи, структура страниц и эскиз | [RealWorld · функции продукта · EN](https://docs.realworld.show/implementation-creation/features/) · [Conduit · навигация · EN](https://docs.realworld.show/specifications/frontend/routing/) · [MIT 6.831 · анализ задач · EN](https://ocw.mit.edu/courses/6-831-user-interface-design-and-implementation-spring-2011/pages/in-class-activities/task-analysis/) · [MIT 6.831 · варианты интерфейса · EN](https://ocw.mit.edu/courses/6-831-user-interface-design-and-implementation-spring-2011/cf39798006c93881056c9d20b5692831_MIT6_831S11_gr02.pdf#page=1) |
| [43](level-05.md#w43)–[44](level-05.md#w44) | Регистрация, редактор и сообщения об ошибке. Сопоставление макета с шаблоном | [Conduit · шаблоны страниц · EN](https://docs.realworld.show/specifications/frontend/templates/) · [Conduit · контракт селекторов · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/SELECTORS.md) · [CMU · макеты и генерация клиента · EN](https://ai-developer-tools.github.io/project/p3/) |
| [45](level-05.md#w45)–[46](level-05.md#w46) | Чтение статьи и список. Адаптивная раскладка, семантика и события браузера | [Conduit · шаблоны страниц · EN](https://docs.realworld.show/specifications/frontend/templates/) · [Conduit · навигация · EN](https://docs.realworld.show/specifications/frontend/routing/) |
| [47](level-05.md#w47)–[48](level-05.md#w48) | Компоненты и состояния редактора и комментариев на локальных ответах | [RealWorld · функции продукта · EN](https://docs.realworld.show/implementation-creation/features/) · [Conduit · OpenAPI · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/openapi.yml) · [Conduit · Playwright · comments · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/comments.spec.ts) |
| [49](level-05.md#w49)–[50](level-05.md#w50) | Контракт клиентских типов, маршруты и доступные точки взаимодействия | [Conduit · контракт селекторов · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/SELECTORS.md) · [Conduit · навигация · EN](https://docs.realworld.show/specifications/frontend/routing/) · [Conduit · Playwright · articles · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/articles.spec.ts) |
| [51](level-05.md#w51)–[52](level-05.md#w52) | Проверка UI по шагам спецификации и сессия по методике GOV.UK при наличии участника | [RealWorld · проверка клиента · EN](https://docs.realworld.show/specifications/frontend/tests/) · [Conduit · Playwright · auth · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/auth.spec.ts) · [GOV.UK · тесты удобства · EN](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing) · [GOV.UK · анализ результатов наблюдений · EN](https://www.gov.uk/service-manual/user-research/analyse-a-research-session) |

### Conduit. Что входит в клиент

Сквозное ядро программы — регистрация и вход, список и чтение статьи, редактор, комментарии. Смотреть в routing, templates и SELECTORS.md. На этом уровне допустимы локальные заглушки с формой ответа из OpenAPI. Отдельно отмечаются поведение формы при ошибке, навигация с клавиатуры и потеря данных. Подписки, избранное и дополнительные фильтры учитываются в отчёте по фактическому объёму. Дизайн-исследование и прототипирование — метод программы.

[RealWorld · функции продукта · EN](https://docs.realworld.show/implementation-creation/features/) · [Conduit · навигация · EN](https://docs.realworld.show/specifications/frontend/routing/) · [Conduit · шаблоны страниц · EN](https://docs.realworld.show/specifications/frontend/templates/) · [Conduit · контракт селекторов · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/SELECTORS.md) · [Conduit · OpenAPI · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/openapi.yml) · [CMU · макеты и генерация клиента · EN](https://ai-developer-tools.github.io/project/p3/)

### Защита

**Кто проверяет**　Рецензент интерфейса, с согласия также участник

**Что предъявить**　Исходная гипотеза о поведении, состояние до и после действия, проверка клавиатуры, фиксация затруднений.

**Как принять**　Переходы согласованы с маршрутами, видно ожидание, ошибку и восстановление. Пройдена проверка клавиатурой и разобраны несоответствия шаблонам и селекторам. Наблюдения отделены от прогнозов.

**Когда вернуть**　Без сессии выводы о пользователе остаются гипотезами.

**Предел вывода**　Клиент на заглушке не подтверждает работу БД и сервера. Экспертный обход не подтверждает поведение реального человека.

**К следующему этапу**　Рецензирует React-состояние и типы, объясняет, что заставило пользователя ошибиться и чем это подтверждается.

<a id="p6"></a>

## 6. RealWorld · Conduit, API на Axum и SQLx

[Сервер на Rust и данные PostgreSQL](level-06.md) · 210 часов · Локальная адаптация с GPT

**Условие**　RealWorld OpenAPI и коллекции. Пример LaunchBadge для чтения устройства модулей. Метод работы с модулями по CMU P4.

[Conduit · OpenAPI · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/openapi.yml) · [RealWorld · контракт сервера · EN](https://docs.realworld.show/specifications/backend/introduction/) · [RealWorld · операции API · EN](https://docs.realworld.show/specifications/backend/endpoints/) · [Conduit · инструкции для Hurl и Bruno · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/README.md) · [Conduit · Hurl · auth · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/auth.hurl) · [Conduit · Hurl · articles · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/articles.hurl) · [Conduit · Hurl · comments · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/comments.hurl) · [LaunchBadge · пример на Rust, Axum и SQLx · EN](https://github.com/launchbadge/realworld-axum-sqlx) · [CMU · модель модулей и генерация сервера · EN](https://ai-developer-tools.github.io/project/p4/) · [Conduit · запуск набора Hurl · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/run-api-tests-hurl.sh) · [Conduit · Bruno · коллекции · EN](https://github.com/realworld-apps/realworld/tree/4248dbe042138a357578c15a655a38c12abba353/specs/api/bruno)

**На входе**　Контракт экрана уровня 5, HTTP и Rust. До хранения повторить Result, Future и сериализацию. Rust, Axum, SQLx, отдельная PostgreSQL с вымышленными пользователями, Hurl или Bruno. Только адрес своего сервера.

**На выходе**　Вторая защита Conduit. Сервис, схема БД, история миграций и отчёт по согласованной части контракта.

| Недели | Часть общей работы | Основание |
| --- | --- | --- |
| [53](level-06.md#w53)–[54](level-06.md#w54) | От сценария к маршрутам API, типам запросов и ошибкам входа | [Conduit · OpenAPI · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/openapi.yml) · [RealWorld · контракт сервера · EN](https://docs.realworld.show/specifications/backend/introduction/) · [Corrode · практикум Axum и SQLx · EN](https://github.com/corrode/write-yourself-a-web-app) |
| [55](level-06.md#w55)–[56](level-06.md#w56) | Данные пользователей, статей, комментариев. Сопоставление связей и выборок с контрактом | [Conduit · OpenAPI · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/openapi.yml) · [LaunchBadge · пример на Rust, Axum и SQLx · EN](https://github.com/launchbadge/realworld-axum-sqlx) · [Моргунов · SQL, контрольные задания · RU](https://edu.postgrespro.ru/sql_primer.pdf) |
| [57](level-06.md#w57)–[58](level-06.md#w58) | Правила изменения данных, транзакция, ограничения и чтение плана | [Моргунов · SQL, контрольные задания · RU](https://edu.postgrespro.ru/sql_primer.pdf) · [RealWorld · операции API · EN](https://docs.realworld.show/specifications/backend/endpoints/) |
| [59](level-06.md#w59)–[60](level-06.md#w60) | Схема, подключение SQLx, принадлежность объекта и реальный вход на тестовых данных | [LaunchBadge · пример на Rust, Axum и SQLx · EN](https://github.com/launchbadge/realworld-axum-sqlx) · [Conduit · Hurl · auth · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/auth.hurl) · [Conduit · Hurl · articles · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/articles.hurl) |
| [61](level-06.md#w61)–[62](level-06.md#w62) | Запрос и повторное чтение статьи. Сверка кода, тела и свежести ответа | [Conduit · Hurl · articles · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/articles.hurl) · [Conduit · OpenAPI · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/openapi.yml) |
| [63](level-06.md#w63)–[64](level-06.md#w64) | Публикация комментария и подтверждение операции. Гарантии повтора сверяются с контрактом | [Conduit · Hurl · comments · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/comments.hurl) · [Conduit · OpenAPI · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/openapi.yml) |
| [65](level-06.md#w65)–[66](level-06.md#w66) | Согласование UI и API. Прогон независимых запросов по трём группам и отчёт о границах | [Conduit · Hurl · auth · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/auth.hurl) · [Conduit · Hurl · articles · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/articles.hurl) · [Conduit · Hurl · comments · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/comments.hurl) · [Conduit · запуск набора Hurl · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/run-api-tests-hurl.sh) |

### Conduit. Что входит в API

Зафиксирована ревизия 4248dbe042138a357578c15a655a38c12abba353. В README приведён HOST с /api, при этом скрипт передаёт значение host без изменения и сами .hurl добавляют /api. Для этих файлов нужен адрес своего сервера без хвоста /api, например http://localhost:8000. Сначала сверить итоговый путь регистрации /api/users. Для Bruno отдельно проверить активную среду и адрес. Разобрать первое расхождение. Если выбранные группы требуют дополнительных функций, явно записать их как непокрытые. Не менять утверждения под свой ответ.

[Conduit · инструкции для Hurl и Bruno · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/README.md) · [Conduit · запуск набора Hurl · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/run-api-tests-hurl.sh) · [Conduit · Hurl · auth · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/auth.hurl) · [Conduit · Hurl · articles · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/articles.hurl) · [Conduit · Hurl · comments · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/hurl/comments.hurl) · [Conduit · Bruno · коллекции · EN](https://github.com/realworld-apps/realworld/tree/4248dbe042138a357578c15a655a38c12abba353/specs/api/bruno)

### Защита

**Кто проверяет**　Рецензент API и модели данных

**Что предъявить**　Примеры запросов без секретов, фактическая БД, обратное чтение и точное место расхождения.

**Как принять**　Вход, статья и комментарий прослежены от запроса до записи и обратного чтения. Показаны проверка права, ответ при ошибке, результаты Hurl и список непокрытых операций.

**Когда вернуть**　Снятие ограничений схемы или прав ради успешного теста требует отклонения.

**Предел вывода**　Rust — выбор программы. Старая реализация не определяет действующий контракт. Наборы HTTP не подтверждают интерфейс.

**К следующему этапу**　Обосновывает границу транзакции, индекс, преобразование ошибки и совместимость с клиентом.

<a id="p7"></a>

## 7. RealWorld · Conduit, сквозная приёмка и выпуск

[Системный дизайн, интеграция и эксплуатация](level-07.md) · 210 часов · Локальная адаптация с GPT

**Условие**　Тесты RealWorld и селекторы. Для эксплуатационной части отдельно использованы готовые материалы Docker, Postgres Pro и SRE Workbook.

[Conduit · режимы запуска · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/helpers/config.ts) · [Conduit · параметры Playwright · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/playwright.base.ts) · [Conduit · сквозные тесты · EN](https://github.com/realworld-apps/realworld/tree/4248dbe042138a357578c15a655a38c12abba353/specs/e2e) · [Conduit · Playwright · auth · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/auth.spec.ts) · [Conduit · Playwright · articles · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/articles.spec.ts) · [Conduit · Playwright · comments · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/comments.spec.ts) · [Conduit · контракт селекторов · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/SELECTORS.md) · [SRE Workbook · EN](https://sre.google/workbook/table-of-contents/) · [Postgres Pro · DBA1, материалы версии 16 · RU](https://postgrespro.ru/education/courses/DBA1)

**На входе**　Два предыдущих результата с согласованными версиями контракта. Локальные клиент, сервер, тестовая БД, Playwright и окружение контейнеров. Никаких обращений к демонстрационному серверу.

**На выходе**　Третья защита Conduit. Интегрированная локальная версия, карта системы, решение об архитектуре, протоколы выпуска и восстановления.

| Недели | Часть общей работы | Основание |
| --- | --- | --- |
| [67](level-07.md#w67)–[68](level-07.md#w68) | Границы модулей, контекст системы и причины совместного или раздельного выпуска | [Architecture Kata Toolkit · этапы 1–5 · EN](https://github.com/thomshaa/architecture-kata-toolkit) · [C4 · уровни представления системы · EN](https://c4model.com/diagrams) · [ADR · контекст, решение, последствия · RU](https://architecture-decision-record.github.io/ru-001/) · [Conduit · навигация · EN](https://docs.realworld.show/specifications/frontend/routing/) |
| [69](level-07.md#w69)–[70](level-07.md#w70) | Проектные ограничения, нагрузка и права разных компонентов. Согласование решений | [Карта System Design · песочница · RU](https://butyavk.github.io/system-design/ru/practice/sandbox/) · [DDD Crew · границы контекста · EN](https://github.com/ddd-crew/bounded-context-canvas) · [Conduit · OpenAPI · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/api/openapi.yml) |
| [71](level-07.md#w71)–[72](level-07.md#w72) | Локальная связка браузера, сервера и хранилища. Адреса, сеть и сохранность данных | [Хельсинки · Docker networking · EN](https://courses.mooc.fi/org/uh-cs/courses/devops-with-docker/chapter-3/docker-networking) · [Хельсинки · тома и прокси · EN](https://courses.mooc.fi/org/uh-cs/courses/devops-with-docker/chapter-3/volumes-in-action) · [Conduit · параметры Playwright · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/playwright.base.ts) |
| [73](level-07.md#w73)–[74](level-07.md#w74) | Воспроизводимая сборка и сквозная проверка авторизации, статей и комментариев | [Conduit · режимы запуска · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/helpers/config.ts) · [Conduit · Playwright · auth · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/auth.spec.ts) · [Conduit · Playwright · articles · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/articles.spec.ts) · [Conduit · Playwright · comments · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/comments.spec.ts) |
| [75](level-07.md#w75)–[76](level-07.md#w76) | Наблюдаемость пути, показатели и границы локального измерения по методикам практикумов | [k6 · связь нагрузки, журналов и трасс · RU](https://potapov.me/ru/education/courses/k6-load-testing/11-analysis-observability) · [k6 · метрики и пороги по цели сервиса · RU](https://potapov.me/ru/education/courses/k6-load-testing/09-metrics-checks-thresholds) · [Google · SLO · EN](https://sre.google/workbook/implementing-slos/) |
| [77](level-07.md#w77)–[78](level-07.md#w78) | Проверка восстановления данных и ревью прав, секретов, зависимостей | [Postgres Pro · DBA1, материалы версии 16 · RU](https://postgrespro.ru/education/courses/DBA1) · [Dependabot · оповещения о зависимостях · RU](https://docs.github.com/ru/code-security/tutorials/secure-your-dependencies/dependabot-quickstart) · [GitHub · уведомления об утечках секретов · RU](https://docs.github.com/ru/code-security/concepts/secret-security/secret-scanning) |
| [79](level-07.md#w79)–[80](level-07.md#w80) | Разбор инцидента по материалам SRE, повторный запуск сквозного набора и решение о выпуске | [SRE Workbook · EN](https://sre.google/workbook/table-of-contents/) · [Google · управление инцидентом · EN](https://sre.google/workbook/incident-response/) · [Conduit · сквозные тесты · EN](https://github.com/realworld-apps/realworld/tree/4248dbe042138a357578c15a655a38c12abba353/specs/e2e) · [Conduit · режимы запуска · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/helpers/config.ts) |

### Conduit. Что означает сквозная проверка

В той же ревизии baseURL направить на локальный интерфейс. Для полностью своей системы TEST_MODE=fullstack. При этом BROWSER_API и EXTERNAL_API ложны, отдельные сценарии могут быть пропущены. Сверить флаги и причины с config.ts. Учитывать отдельно auth, articles и comments, действия, требующие внешних данных, повторные попытки и отказы. После проверки через UI нужен отдельный отчёт по HTTP. Операционная защита добавляет свидетельства восстановления из DBA1.

[Conduit · режимы запуска · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/helpers/config.ts) · [Conduit · параметры Playwright · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/playwright.base.ts) · [Conduit · Playwright · auth · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/auth.spec.ts) · [Conduit · Playwright · articles · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/articles.spec.ts) · [Conduit · Playwright · comments · EN](https://github.com/realworld-apps/realworld/blob/4248dbe042138a357578c15a655a38c12abba353/specs/e2e/comments.spec.ts) · [Postgres Pro · DBA1, материалы версии 16 · RU](https://postgrespro.ru/education/courses/DBA1)

### Защита

**Кто проверяет**　Напарник, способный воспроизвести запуск и возврат версии

**Что предъявить**　Соответствие схемы реальному запросу, отчёт сквозной проверки, причины пропусков, свидетельство восстановления.

**Как принять**　Показан сквозной путь без заглушек и отдельный прогон API. Объяснены отказ, наблюдаемый сигнал, цена решения и порядок возврата версии. Данные после восстановления сверены.

**Когда вернуть**　Необъяснённое исключение сценария или неподтверждённый откат исключают вывод о готовности.

**Предел вывода**　SLO, резервная копия и выпуск — перенос методов соседних практикумов. Публичный хостинг, промышленная нагрузка и полная сертификация RealWorld не предполагаются.

**К следующему этапу**　Решает, можно ли выпускать изменение, по воспроизводимым результатам и явно оставшимся рискам.

<a id="p8"></a>

## 8. DataTalksClub · LLM Zoomcamp, Search Evaluation

[Нейросети, поиск и качество ответов GPT](level-08.md) · 180 часов · Локальная адаптация с GPT

**Условие**　Домашняя работа 2025 года с актуальными путями cohorts/2025. Вычислительную часть пишет GPT. Модель заново не вызывается.

[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · эталон поиска · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/ground-truth-data.csv) · [Zoomcamp · документы с идентификаторами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/documents-with-ids.json) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv)

**На входе**　Python для чтения данных, векторы, статистика. Повторение встроено в недели 84–86. Python, CPU, открытые файлы Zoomcamp. Зависимости из условия Q1, Q5, Q6. API-ключ, GPU и отдельный векторный сервер не нужны.

**На выходе**　Одна локальная репликация Q1, Q5 и Q6 на исходных FAQ, эталонах поиска и готовых ответах GPT.

| Недели | Часть общей работы | Основание |
| --- | --- | --- |
| [81](level-08.md#w81)–[83](level-08.md#w83) | Граница данных Zoomcamp. Структура входных документов и связь question, course и document. Ревью типов на знакомом API отдельно | [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · документы с идентификаторами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/documents-with-ids.json) · [Zoomcamp · эталон поиска · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/ground-truth-data.csv) |
| [84](level-08.md#w84)–[85](level-08.md#w85) | Evaluation data и Q1. Признаки, индексы, ограничения выборки и эталонные идентификаторы | [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · документы с идентификаторами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/documents-with-ids.json) · [Zoomcamp · эталон поиска · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/ground-truth-data.csv) |
| [86](level-08.md#w86)–[88](level-08.md#w88) | Q5, построение представлений и вычисление косинуса. Отделить свойства векторов от фактической точности | [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv) |
| [89](level-08.md#w89)–[90](level-08.md#w90) | Q1 и Q6, hit rate и ROUGE на опубликованных данных | [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · эталон поиска · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/ground-truth-data.csv) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv) |
| [91](level-08.md#w91)–[92](level-08.md#w92) | Сопоставление трёх величин и условий, при которых ответ нельзя использовать автоматически | [LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv) · [Atlassian · премортем · EN](https://www.atlassian.com/team-playbook/plays/pre-mortem) |

### Zoomcamp. Почему важны пути и выборка

Внутри Homework встречаются старые пути без cohorts/2025. Использовать три отдельные ссылки ниже. Для Q1 сравниваются document эталона и id результата с параметрами автора. Для Q5 использовать TF-IDF с min_df=3 и SVD на 128 компонент с random_state=1 по условию. Для Q6 у автора приведена проверка на строке с индексом 10, затем требуется среднее ROUGE-1 F1 по всем парам. Набор ответов содержит 1 830 строк данных. Отсутствие живого вызова GPT позволяет повторить расчёт на CPU. Q2–4 факультативны.

[LLM Zoomcamp · поиск, оценка · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/homework.md) · [Zoomcamp · документы с идентификаторами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/documents-with-ids.json) · [Zoomcamp · эталон поиска · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/search_evaluation/ground-truth-data.csv) · [Zoomcamp · 1 830 ответов GPT с эталонами · EN](https://github.com/DataTalksClub/llm-zoomcamp/blob/main/cohorts/2025/03-evaluation/rag_evaluation/data/results-gpt4o-mini.csv)

### Защита

**Кто проверяет**　Проверяющий по тексту Homework и исходным файлам

**Что предъявить**　Ревизия данных, размер выборки, фактические показатели и корректная интерпретация.

**Как принять**　Получены hit rate, средний косинус и средний ROUGE-1 F1 по правилам авторов. Отдельно объяснены различия поиска, текстового сходства и фактической верности.

**Когда вернуть**　Подмена корпуса, смешение эталонов или вывод о правдивости только из сходства делают вывод недостоверным.

**Предел вывода**　Это оценка сохранённых ответов. Работа не подтверждает качество сегодняшней модели, интерактивного агента или самостоятельную тренировку нейросети.

**К следующему этапу**　Объясняет обучение и вывод, источник ошибки, ограничения метрик, необходимость подтверждения действия человеком.

<a id="p9"></a>

## 9. MIT 15.390 · New Enterprises

[Создание продукта, аналитика и проверка рынка](level-09.md) · 240 часов · Разбор и проектирование по условиям MIT

**Условие**　New Enterprises, Final Paper и оценочный лист. В Syllabus приведены примеры проектов курса. Продуктовая аналитика закрепляется отдельно в опубликованном кейсе «Полка».

[MIT 15.390 · Final Paper и оценочный лист · EN](https://ocw.mit.edu/courses/15-390-new-enterprises-spring-2013/pages/assignments/assignment-12/) · [MIT 15.390 · задания 1–12 · EN](https://ocw.mit.edu/courses/15-390-new-enterprises-spring-2013/pages/assignments/) · [MIT · примеры запусков New Enterprises · EN](https://ocw.mit.edu/courses/15-390-new-enterprises-spring-2013/pages/syllabus/)

**На входе**　Опыт работы с приложением и данными. Для полевой отметки заранее нужен доступ к представителям аудитории. Листы MIT и открытые данные практикумов. Реальный пилот нужен только для подтверждения полевых результатов.

**На выходе**　Связный план предприятия из Assignment 12. Задания 1–10 служат промежуточными частями одной работы.

| Недели | Часть общей работы | Основание |
| --- | --- | --- |
| [93](level-09.md#w93)–[95](level-09.md#w95) | New Enterprises, части 1–3. Идея, целевой клиент, предложение и черновое резюме | [MIT 15.390 · задания 1–12 · EN](https://ocw.mit.edu/courses/15-390-new-enterprises-spring-2013/pages/assignments/) · [MIT · примеры запусков New Enterprises · EN](https://ocw.mit.edu/courses/15-390-new-enterprises-spring-2013/pages/syllabus/) |
| [96](level-09.md#w96)–[98](level-09.md#w98) | Задания 4, 5 и 8. Рынок, отличие от альтернатив и продуктовая часть | [MIT 15.390 · задания 1–12 · EN](https://ocw.mit.edu/courses/15-390-new-enterprises-spring-2013/pages/assignments/) |
| [99](level-09.md#w99)–[102](level-09.md#w102) | Задания 6 и 7. Привлечение клиентов, цена и выход на рынок | [MIT 15.390 · задания 1–12 · EN](https://ocw.mit.edu/courses/15-390-new-enterprises-spring-2013/pages/assignments/) |
| [103](level-09.md#w103)–[105](level-09.md#w105) | Задание 9. Финансовая часть и затраты на команду | [MIT 15.390 · задания 1–12 · EN](https://ocw.mit.edu/courses/15-390-new-enterprises-spring-2013/pages/assignments/) |
| [106](level-09.md#w106)–[108](level-09.md#w108) | Задание 10 и финальный документ 12, оценочный лист MIT | [MIT 15.390 · Final Paper и оценочный лист · EN](https://ocw.mit.edu/courses/15-390-new-enterprises-spring-2013/pages/assignments/assignment-12/) · [MIT 15.390 · задания 1–12 · EN](https://ocw.mit.edu/courses/15-390-new-enterprises-spring-2013/pages/assignments/) |

### MIT. Где заканчивается учебная защита

Использовать части New Enterprises и критерии итогового документа, отмечая происхождение цифр. Аналитические упражнения с готовыми данными не являются фактами о собственном рынке. Выделить расчётный прогноз, наблюдение прототипа и когорту с полным окном. Пилот отмечать только при фактическом участии людей.

[MIT 15.390 · задания 1–12 · EN](https://ocw.mit.edu/courses/15-390-new-enterprises-spring-2013/pages/assignments/) · [MIT 15.390 · Final Paper и оценочный лист · EN](https://ocw.mit.edu/courses/15-390-new-enterprises-spring-2013/pages/assignments/assignment-12/) · [MIT · примеры запусков New Enterprises · EN](https://ocw.mit.edu/courses/15-390-new-enterprises-spring-2013/pages/syllabus/)

### Защита

**Кто проверяет**　Наставник по листу MIT, затем представитель аудитории

**Что предъявить**　Обоснование цены и рынка, экономика и срок. Для подтверждённого пилота нужны факт использования, условия наблюдения и решение по данным.

**Как принять**　В учебном режиме проверить согласованность сегмента, цены, каналов, расходов и сроков по листу MIT. Для полевого статуса нужны реальные наблюдения использования и их сроки.

**Когда вернуть**　Симуляция может завершить учебную часть. Вывод о реальном удержании ждёт созревания когорты.

**Предел вывода**　Бизнес-план не подтверждает запуск, продажу или удержание. Если нет наблюдений за полный период, отметить это в результате.

**К следующему этапу**　Обосновывает продолжение или остановку, различает активность, повторную пользу, причинность и прогноз.

<a id="p10"></a>

## 10. Carnegie Mellon · Technology Consulting in the Community

[Продуктовый инженер в действующем бизнесе](level-10.md) · 180 часов · Разбор опубликованного кейса CMU

**Условие**　В учебном режиме основа — опубликованный контекст и рамки кейса, затем раздел Outcomes для сверки. В поле использовать формат CMU с согласившейся организацией.

[CMU · работа консультанта с организацией · EN](https://www.cmu.edu/tcinc/students/how_works.html) · [CMU · критерии Final Consulting Report · EN](https://www.cmu.edu/tcinc/students/course_documents/21/FinalConsultingReportEval-95822.pdf) · [CMU · Slow Food Pittsburgh, итоговый отчёт · EN](https://www.cmu.edu/tcinc/reports/SFP-Hale.pdf) · [CMU · архив внедрений · EN](https://www.cmu.edu/tcinc/partners/past_cp_chronological.html)

**На входе**　Оценка процессов, технических рисков и стоимости. Для внедрения нужны согласованные рамки работы с владельцем и сотрудником. Материалы CMU, обезличенный учебный разбор. Для полевого статуса нужны доступ и согласие владельца.

**На выходе**　Формат Final Consulting Report. Документированный случай — смена процесса обновления сайта Slow Food Pittsburgh, отчёт М. Хейл.

| Недели | Часть общей работы | Основание |
| --- | --- | --- |
| [109](level-10.md#w109)–[110](level-10.md#w110) | Модель взаимодействия CMU. В учебной версии — описание организации в отчёте Slow Food Pittsburgh, без чтения выводов заранее | [CMU · работа консультанта с организацией · EN](https://www.cmu.edu/tcinc/students/how_works.html) · [CMU · Slow Food Pittsburgh, итоговый отчёт · EN](https://www.cmu.edu/tcinc/reports/SFP-Hale.pdf) |
| [111](level-10.md#w111)–[114](level-10.md#w114) | Контекст и Scope of Work. Указанные факты об ограничениях, вариантах и ролях | [CMU · Slow Food Pittsburgh, итоговый отчёт · EN](https://www.cmu.edu/tcinc/reports/SFP-Hale.pdf) · [CMU · критерии Final Consulting Report · EN](https://www.cmu.edu/tcinc/students/course_documents/21/FinalConsultingReportEval-95822.pdf) |
| [115](level-10.md#w115)–[117](level-10.md#w117) | Внедрение, возможности сотрудников и результаты по разделу III. В учебном режиме сверка с опубликованным примером | [CMU · Slow Food Pittsburgh, итоговый отчёт · EN](https://www.cmu.edu/tcinc/reports/SFP-Hale.pdf) |
| [118](level-10.md#w118)–[119](level-10.md#w119) | Разделы Outcomes и Recommendations, проверка обоснования по листу CMU | [CMU · Slow Food Pittsburgh, итоговый отчёт · EN](https://www.cmu.edu/tcinc/reports/SFP-Hale.pdf) · [CMU · критерии Final Consulting Report · EN](https://www.cmu.edu/tcinc/students/course_documents/21/FinalConsultingReportEval-95822.pdf) |
| [120](level-10.md#w120) | Итоговый отчёт и презентация по формату партнёрства CMU | [CMU · работа консультанта с организацией · EN](https://www.cmu.edu/tcinc/students/how_works.html) · [CMU · критерии Final Consulting Report · EN](https://www.cmu.edu/tcinc/students/course_documents/21/FinalConsultingReportEval-95822.pdf) |

### CMU. Где заканчивается учебная защита

Материалы об организации и Scope of Work в Slow Food Pittsburgh читаются до раздела с результатами. После собственного анализа сопоставить вывод с Outcomes и оценочным листом. Записи автора характеризуют исторический кейс. Реальное внедрение требует отдельного подтверждения владельца и исполнителя.

[CMU · работа консультанта с организацией · EN](https://www.cmu.edu/tcinc/students/how_works.html) · [CMU · Slow Food Pittsburgh, итоговый отчёт · EN](https://www.cmu.edu/tcinc/reports/SFP-Hale.pdf) · [CMU · критерии Final Consulting Report · EN](https://www.cmu.edu/tcinc/students/course_documents/21/FinalConsultingReportEval-95822.pdf) · [CMU · архив внедрений · EN](https://www.cmu.edu/tcinc/partners/past_cp_chronological.html)

### Защита

**Кто проверяет**　Наставник по листу CMU, затем владелец и исполнитель

**Что предъявить**　Использованы факты об исходном процессе и результате. В поле требуются приёмка и самостоятельная работа сотрудника.

**Как принять**　Критерии CMU для итогового отчёта. В полевом режиме — подтверждение владельца и наблюдаемая самостоятельная работа сотрудника после передачи.

**Когда вернуть**　Прогноз из отчёта, рабочая демонстрация и переданное изменение должны различаться.

**Предел вывода**　Отчёт 2008 года показывает переход к самостоятельному обновлению сайта. Он не служит рекомендацией современного стека. Контакты из отчёта не переносить в портфолио.

**К следующему этапу**　Сопоставляет изменение с исходным процессом и подтверждает, кто и как будет сопровождать решение.
