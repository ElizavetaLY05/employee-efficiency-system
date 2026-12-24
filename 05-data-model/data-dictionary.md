
# Словарь данных (Data Dictionary)

## 1. Общие сведения

Документ описывает атрибуты сущностей,
используемых для формирования отчёта.

Обозначения:

- PK - первичный ключ.
- FK - внешний ключ.
- UK - уникальный ключ.
- CALC - вычисляемое поле.
- TBD - требует уточнения.

Типы данных и ограничения ключей
являются проектными предложениями.

## 2. Users

| Атрибут | Тип данных | Ключ | Описание |
|---|---|---|---|
| id | BIGINT | PK | Идентификатор сотрудника |
| firstName | VARCHAR(100) | — | Имя сотрудника |
| lastName | VARCHAR(100) | — | Фамилия сотрудника |
| departmentId | BIGINT | FK | Идентификатор отдела |
| EmployeeName | VARCHAR(201) | CALC | Отображаемое имя сотрудника |

Внешний ключ:

Users.departmentId → Departments.id

Вычисляемое поле:

EmployeeName = firstName + " " + lastName

## 3. Departments

| Атрибут | Тип данных | Ключ | Описание |
|---|---|---|---|
| id | BIGINT | PK | Идентификатор отдела |
| name | VARCHAR(255) | — | Название отдела |
| headOfDepartmentId | BIGINT | FK | Идентификатор руководителя |

Внешний ключ:

Departments.headOfDepartmentId → Users.id

## 4. ISSUE REPORTS

| Атрибут | Тип данных | Ключ | Описание |
|---|---|---|---|
| userId | BIGINT | FK | Идентификатор сотрудника |
| calculationType | VARCHAR(50) | — | Тип рабочего времени |
| reportHours | DECIMAL(10,2) | — | Количество часов |
| reportYear | SMALLINT | — | Отчётный год |
| reportMonth | SMALLINT | — | Отчётный месяц |
| MonthYear | DATE | CALC | Первый день отчётного месяца |

Внешний ключ:

ISSUE REPORTS.userId → Users.id

Первичный ключ: TBD.

Нельзя считать комбинацию userId, reportYear,
reportMonth и calculationType уникальной
без проверки исходных данных.

## 5. MONTH OPTIONS

| Атрибут | Тип данных | Ключ | Описание |
|---|---|---|---|
| optionYear | SMALLINT | UK* | Год |
| optionMonth | SMALLINT | UK* | Месяц |
| workingDays | SMALLINT | — | Количество рабочих дней |
| MonthYear | DATE | CALC | Первый день месяца |

* Предлагаемый составной уникальный ключ:

(optionYear, optionMonth)

Уникальность требует проверки.

Первичный ключ исходной таблицы: TBD.

## 6. Календарь

| Атрибут | Тип данных | Ключ | Описание |
|---|---|---|---|
| Date | DATE | PK | Календарная дата |
| Year | SMALLINT | CALC | Год |
| Month | SMALLINT | CALC | Номер месяца |
| MonthName | VARCHAR(20) | CALC | Название месяца |

Календарь является вычисляемой таблицей.

Диапазон дат: 01.01.2023–31.12.2027.

## 7. Классификатор calculationType

| Значение | Описание |
|---|---|
| commercial | Коммерческие часы |
| internal | Внутренние часы |
| absence | Больничные |
| overtime-vacation | Переработки |

Другие допустимые значения требуют уточнения.

## 8. Вычисляемые показатели

| Показатель | Тип | Единица измерения |
|---|---|---|
| CommercialHours | DECIMAL | Часы |
| InternalHours | DECIMAL | Часы |
| AbsenceHours | DECIMAL | Часы |
| OvertimeHours | DECIMAL | Часы |
| ProductiveHours | DECIMAL | Часы |
| ProductivityRatio | DECIMAL | Доля, отображаемая в процентах |
| WorkNorm | DECIMAL | Часы |
| TotalTrackedHours | DECIMAL | Часы |
| TrackedHoursRatio | DECIMAL | Доля, отображаемая в процентах |
| AverageTrackedHoursRatio | DECIMAL | Доля, отображаемая в процентах |

Формулы описаны в документе
calculation-algorithms.md.

Показатели являются результатами расчётов,
а не обязательно физическими полями БД.

## 9. Открытые вопросы

| ID | Вопрос |
|---|---|
| OQ-012 | Какой первичный ключ используется в ISSUE REPORTS? |
| OQ-013 | Какой первичный ключ используется в MONTH OPTIONS? |
| OQ-014 | Каковы фактические типы данных и ограничения NULL? |
| OQ-015 | Допускаются ли отрицательные значения reportHours? |
| OQ-016 | Уникальна ли комбинация optionYear и optionMonth? |
| OQ-017 | Каково назначение ISSUE REPORTS ОТДЕЛЫ? |
| OQ-018 | Как учитывается история переходов сотрудников между отделами? |

## 10. Примечание

Названия атрибутов согласованы с предыдущими
артефактами портфолио.

Типы данных, длины строк и ограничения
целостности являются проектными предложениями.

Фактическая физическая схема БД
требует дополнительной верификации.
