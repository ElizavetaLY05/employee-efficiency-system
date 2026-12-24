
# ИС оценки эффективности сотрудников

## О проекте

Реконструкция коммерческого кейса по проектированию
функциональности оценки эффективности сотрудников
во внутренней информационной системе IT-компании.

## Моя роль

Аналитик данных, выполняющий задачи системного анализа.


## Выполненные задачи

- Сбор и анализ бизнес-требований.
- Разработка технического задания.
- Формализация функциональных требований.
- Проектирование ролевой модели (2 роли доступа).
- Описание бизнес-правил.
- Разработка алгоритмов расчёта показателей.
- Анализ структуры и взаимосвязей 5 сущностей.
- Проектирование прототипов интерфейсов.
- Передача требований технической команде.


## Результат

Подготовлено техническое задание и передано
технической команде для реализации.


## Документация

| Артефакт | Описание |
|---|---|
| [Бизнес-требования (BRD)](01-business-requirements/README.md) | Цели, Scope, Stakeholders |
| [Функциональные требования (FR)](02-system-requirements/functional-requirements.md) | Функциональность и трассировка требований |
| [Нефункциональные требования (NFR)](02-system-requirements/non-functional-requirements.md) | Производительность, безопасность, надёжность |
| [Техническое задание](employee_efficiency_public.docx) | Обезличенное ТЗ |
| [Ролевая модель (RBAC)](04-role-model/role-model.md) | Роли и правила назначения |
| [Матрица прав доступа](04-role-model/access-matrix.md) | Разрешения и ограничения |
| [Алгоритм авторизации](04-role-model/authorization-flow.md) | Диаграмма определения прав доступа |
| [Модель данных](05-data-model/data-model.md) | Сущности, связи и уровни детализации |
| [Словарь данных](05-data-model/data-dictionary.md) | Атрибуты, типы данных и ключи |
| [ER-диаграмма](05-data-model/erd.md) | Логическая модель данных |
| [Правила качества данных](05-data-model/data-quality-rules.md) | Проверки целостности и SQL-запросы |
| [Описание бизнес-процесса](06-diagrams/bpmn/process-description.md) | Участники, этапы, AS-IS и TO-BE |
| [BPMN AS-IS](06-diagrams/bpmn/AS-IS.svg) | Исходный процесс получения отчётности |
| [BPMN TO-BE](06-diagrams/bpmn/TO-BE.svg) | Целевой автоматизированный процесс |
| [UML Use Case Diagram](06-diagrams/use-case/use-case.png) | Акторы и варианты использования |
| [Use Case Specification](06-diagrams/use-case/use-case-specification.md) | Основные и альтернативные сценарии |
| [UML Sequence Diagrams](06-diagrams/sequence/README.md) | Взаимодействие компонентов системы |
| [SD-001. Открытие отчёта](06-diagrams/sequence/open-report.png) | Авторизация и получение данных |
| [SD-002. Изменение фильтров](06-diagrams/sequence/change-filters.png) | Фильтрация и пересчёт показателей |
| [SD-003. Выбор сотрудника](06-diagrams/sequence/select-employee.png) | Обновление графиков |
| [SD-004. Экспорт отчёта](06-diagrams/sequence/export-report.png) | Формирование Excel-файла |
| [Прототип интерфейса](07-prototypes/README.md) | Описание интерфейса и пользовательских сценариев |
| [Интерактивный прототип](07-prototypes/efficiency-prototype.html) | Демонстрация поведения интерфейса |
| [Общий вид отчёта](07-prototypes/report-overview.png) | Визуализация аналитического отчёта |
| [Acceptance Criteria](08-acceptance-criteria/README.md) | Критерии приёмки функциональности |
| [Gherkin Scenarios](08-acceptance-criteria/acceptance-criteria.feature) | Сценарии Given / When / Then |
| [Acceptance Criteria Registry](08-acceptance-criteria/acceptance-criteria.md) | Реестр критериев и связь с требованиями |
| [Requirements Traceability Matrix](09-traceability-matrix/traceability-matrix.md) | Трассировка требований и проектных артефактов |
| [Coverage Analysis](09-traceability-matrix/coverage-analysis.md) | Анализ полноты покрытия требований |



## О материалах проекта

В основе проекта лежит техническое задание,
подготовленное в рамках коммерческой деятельности.

Дополнительные аналитические артефакты разработаны
для портфолио на основе исходного ТЗ.

Примеры расчётов содержат демонстрационные данные.

Статус реализации технического задания неизвестен.
