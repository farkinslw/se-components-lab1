# Промпт 03 — Перевірка діаграми, аудит розбіжностей і фіксація входу

## Що перевірялося проти spec.md та попередніх моделей
1. Наявність межі системи та відокремлення зовнішніх інтеграцій (Payment Provider, Push/Email Provider).
2. Коректність напрямку залежності між Order & Queue Service та Data Access Layer (RepoPort).
3. Наявність зв'язку від Order & Queue Service до Notification Service для сповіщень про зміну статусу замовлення або черги.

## Фідбек і уточнення входу
- У першій чернетці не було виділено межу системи, залежність до Data Access Layer була записана у зворотному порядку, а виклик сповіщень йшов лише з Backend API.
- Змінено spec.md (уточнено критерії межі системи та напрямку залежностей) і оновлено docs/architecture-components.md та adr/0001-system-boundary-and-notification-flow.md.
