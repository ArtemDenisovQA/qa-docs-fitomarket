# QA Docs — Fitomarket

Репозиторий для ведения документации по тестированию Fitomarket на GitHub.

## Что уже добавлено

- исходный Excel с тест-кейсами: `test-cases/web/fitomarket/WEB tests fitomarket.ru.xlsx`
- нормализованный экспорт кейсов в CSV (для удобного diff)
- шаблоны QA-документов (test case / bug / test plan / test report)
- базовая структура папок для дальнейшей работы

## Структура

```text
qa-docs-fitomarket/
├── README.md
├── test-cases/
│   └── web/
│       └── fitomarket/
│           ├── WEB tests fitomarket.ru.xlsx
│           ├── fitomarket_test_cases_normalized.csv
│           ├── workbook_sheets_summary.csv
│           └── README.md
├── checklists/
├── reports/
├── templates/
├── processes/
└── .github/
    └── ISSUE_TEMPLATE/
```

## Быстрый workflow

1. Создайте ветку: `qa/update-fitomarket-cases`
2. Обновите файл Excel и/или Markdown/CSV
3. Сделайте commit (например: `Update Fitomarket checkout cases`)
4. Откройте Pull Request
5. В описании PR укажите:
   - что изменили
   - почему
   - к какому релизу/задаче относится

## Сводка по текущему файлу

- Листов в Excel: **21**
- Нормализованных тест-кейсов: **1596**
- Есть отдельные листы для: Smoke / Critical / функциональных областей / Regression (пока пустой)

## Рекомендации

- **Markdown** — для чек-листов, отчетов, тест-планов
- **CSV** — для плоских списков тест-кейсов (удобно видеть изменения)
- **XLSX** — можно хранить как основной источник, если команде так привычнее

## Важно

Если репозиторий публичный — не храните в нем реальные логины/пароли, токены, персональные данные и внутренние ссылки.
