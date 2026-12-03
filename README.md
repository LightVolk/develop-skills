# Develop Skills

Коллекция независимых Codex-скиллов. Каждый скилл хранится в отдельном каталоге и содержит собственный `SKILL.md`.

## Структура

```text
develop-skills/
└── important-notes-sync/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

## Скиллы

### important-notes-sync

Обновляет файл `important-notes.md` после значимых изменений в коде. Заметки сохраняются только во внешний каталог, заданный пользователем. Если путь не указан, скилл должен запросить его и не создавать локальный fallback.

## Добавление нового скилла

Добавляйте каждый новый скилл в отдельный каталог в корне репозитория:

```text
new-skill/
├── SKILL.md
└── agents/
    └── openai.yaml
```

`SKILL.md` должен содержать YAML frontmatter с полями `name` и `description`.
