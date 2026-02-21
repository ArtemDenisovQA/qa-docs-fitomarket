# Как обновлять QA-документацию в GitHub

## Обязательные правила
1. Изменения в тест-кейсах — через commit/PR
2. Для каждого релиза добавляйте test report в папку `reports/`
3. Для регрессии/смоука используйте чек-листы в `checklists/`
4. Если изменился функционал — обновите test cases и чек-лист

## Именование файлов
- `YYYY-MM-DD-smoke-report.md`
- `YYYY-MM-DD-regression-report.md`
- `feature-name-checklist.md`

## Коммиты (примеры)
- `Add Fitomarket smoke checklist`
- `Update catalog test cases`
- `Add regression report 2026-02-20`

## Pull Request (что писать)
- Что изменено
- Почему
- Связанные задачи/тикеты
- Риски (если есть)
