
# ER-диаграмма (Entity Relationship Diagram)

## 1. Назначение

Диаграмма представляет логическую модель
данных модуля отчётности по эффективности.

Нотация: Crow's Foot.
Инструмент: Mermaid.

## 2. ERD

```mermaid
erDiagram
    DEPARTMENTS ||--o{ USERS : contains
    USERS o|--o{ DEPARTMENTS : manages
    USERS ||--o{ ISSUE_REPORTS : records

    USERS {
        bigint id PK
        varchar firstName
        varchar lastName
        bigint departmentId FK
    }

    DEPARTMENTS {
        bigint id PK
        varchar name
        bigint headOfDepartmentId FK
    }

    ISSUE_REPORTS {
        bigint userId FK
        varchar calculationType
        decimal reportHours
        smallint reportYear
        smallint reportMonth
        date MonthYear
    }

    MONTH_OPTIONS {
        smallint optionYear
        smallint optionMonth
        smallint workingDays
        date MonthYear
    }

    CALENDAR {
        date Date PK
        smallint Year
        smallint Month
        varchar MonthName
    }
```

## 3. Связи аналитической модели

```mermaid
flowchart LR
    C[Календарь] -->|Отчётный месяц| IR[ISSUE REPORTS]
    C -->|Отчётный месяц| MO[MONTH OPTIONS]
    D[Departments] -->|departmentId| U[Users]
    U -->|userId| IR
    IR --> R[Расчёт показателей]
    MO --> R
    R --> UI[Отчёт по эффективности]
```

Вторая диаграмма показывает логические
зависимости и потоки данных.

Она не определяет физические внешние ключи
или направление фильтрации в Power BI.

## 4. Описание кардинальностей

| Связь | Кардинальность | Описание |
|---|---|---|
| Departments - Users | 1:N | Отдел содержит сотрудников |
| Users - ISSUE REPORTS | 1:N | Сотрудник имеет записи рабочего времени |
| Users - Departments | 0..1:N | Пользователь может руководить отделами |

Кардинальности являются предварительными.

Возможность руководства несколькими отделами
и обязательность назначения руководителя
требуют согласования.

## 5. Условные обозначения

- PK - первичный ключ.
- FK - внешний ключ.
- 1:N - один ко многим.
- 0..1 - ноль или один.
- 0..N - ноль или много.

## 6. Примечание

Названия ISSUE_REPORTS, MONTH_OPTIONS
и CALENDAR используются для совместимости
с синтаксисом Mermaid.

Диаграмма является реконструкцией
логической модели, а не физической
схемой базы данных.
```
