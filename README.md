# frontend-animations

Claude Agent Skill (SKILL.md) для автоматического добавления анимаций при создании любого веб-фронтенда — Claude Code сам выбирает уровень интенсивности (сдержанный / выраженный / максимальный) по типу проекта, без запроса подтверждения у разработчика.

## Установка

```
npx openskills install <your-org>/frontend-animations
```

или вручную — скопировать папку `frontend-animations/` в `.claude/skills/` проекта.

## Структура

- `SKILL.md` — триггер, логика выбора тира, базовый reveal-код
- `references/tiers.md` — конкретные реализации под каждый тир
