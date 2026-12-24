
# Правила качества данных (Data Quality Rules)

## 1. Назначение

Документ определяет предлагаемые проверки
качества данных, используемых для формирования
отчёта по эффективности сотрудников.

Статус: Proposed / Требует согласования.

## 2. Реестр проверок

| ID | Проверка | Ожидаемый результат |
|---|---|---|
| DQ-001 | Уникальность Users.id | Отсутствие дубликатов |
| DQ-002 | Уникальность Departments.id | Отсутствие дубликатов |
| DQ-003 | Проверка Users.departmentId | Ссылка на существующий отдел |
| DQ-004 | Проверка Departments.headOfDepartmentId | Ссылка на существующего пользователя |
| DQ-005 | Проверка ISSUE REPORTS.userId | Ссылка на существующего сотрудника |
| DQ-006 | Проверка reportMonth | Значение от 1 до 12 |
| DQ-007 | Проверка optionMonth | Значение от 1 до 12 |
| DQ-008 | Проверка reportHours | Корректное числовое значение |
| DQ-009 | Проверка workingDays | Целое число от 0 до количества дней месяца |
| DQ-010 | Проверка calculationType | Значение из согласованного классификатора |
| DQ-011 | Проверка нормативов | Наличие норматива для отчётного месяца |
| DQ-012 | Проверка MonthYear | Первый календарный день месяца |
| DQ-013 | Проверка пропорции выработки | Значение от 0 до 1 либо BLANK |
| DQ-014 | Проверка нормы рабочего времени | workingDays × 8 |
| DQ-015 | Согласованность экспорта | Соответствие данным отчёта |
| DQ-016 | Проверка периода | Дата входит в диапазон календаря |
| DQ-017 | Проверка доступности данных | Данные соответствуют области доступа |

## 3. Примеры SQL-проверок

SQL-запросы приведены для демонстрационной
схемы с использованием синтаксиса MySQL.

Физические названия таблиц и полей
необходимо проверить перед выполнением.

### DQ-001. Поиск дубликатов сотрудников

```sql
SELECT
    id,
    COUNT(*) AS duplicate_count
FROM Users
GROUP BY id
HAVING COUNT(*) > 1;
```

### DQ-003. Проверка принадлежности к отделу

```sql
SELECT
    u.id,
    u.departmentId
FROM Users AS u
LEFT JOIN Departments AS d
    ON u.departmentId = d.id
WHERE u.departmentId IS NOT NULL
  AND d.id IS NULL;
```

### DQ-005. Поиск записей без сотрудника

```sql
SELECT
    ir.userId,
    ir.reportYear,
    ir.reportMonth
FROM `ISSUE REPORTS` AS ir
LEFT JOIN Users AS u
    ON ir.userId = u.id
WHERE ir.userId IS NULL
   OR u.id IS NULL;
```

### DQ-006. Проверка отчётного месяца

```sql
SELECT
    userId,
    reportYear,
    reportMonth
FROM `ISSUE REPORTS`
WHERE reportMonth NOT BETWEEN 1 AND 12
   OR reportMonth IS NULL;
```

### DQ-010. Проверка типа рабочего времени

```sql
SELECT DISTINCT
    calculationType
FROM `ISSUE REPORTS`
WHERE calculationType NOT IN (
    'commercial',
    'internal',
    'absence',
    'overtime-vacation'
)
OR calculationType IS NULL;
```

Запрос выявляет значения за пределами
известного классификатора.

Дополнительные типы могут быть допустимыми
и требуют согласования.

### DQ-011. Проверка наличия нормативов

```sql
SELECT DISTINCT
    ir.reportYear,
    ir.reportMonth
FROM `ISSUE REPORTS` AS ir
LEFT JOIN `MONTH OPTIONS` AS mo
    ON ir.reportYear = mo.optionYear
   AND ir.reportMonth = mo.optionMonth
WHERE mo.optionYear IS NULL;
```

## 4. Обработка нарушений

Предлагается:

1. Выявить нарушение качества данных.
2. Зафиксировать тип нарушения.
3. Определить затронутые показатели.
4. Передать информацию ответственному лицу.
5. Согласовать способ исправления.
6. Повторно проверить данные.

Автоматическое изменение исходных данных
не входит в функциональность отчёта.

## 5. Трассировка

- NFR-014 - корректность отображения.
- NFR-016 - обработка нулевого знаменателя.
- NFR-017 - согласованность данных.
- RULE-001–011 - расчёт показателей.
- FR-033 - ограничения при экспорте.

## 6. Примечание

Проверки качества данных разработаны
дополнительно для портфолио.

SQL-запросы не выполнялись на production-БД.

Результаты фактического выполнения
и показатели качества данных отсутствуют.
```
