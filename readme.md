# official test

Тестовый бот для движка AnyWay Chat Bot System.

## Структура

- `profile/` — иконка, имя и id бота (`id.txt` → `official test`).
- `Scenes/start/scene_data.awbs` — сценарий с триггером `/start` (задан через `option trigger`).
- `Scenes/Привет/scene_data.awbs` — сценарий с триггером `Привет`, спрашивает имя и передаёт его в `data.name`.
- `Mini app/` — мини-приложение; движок отдаёт путь к нему через плейсхолдер `{bot.mini_app}`.
- `creator.txt` — id человека, который может публиковать бота.

## Команды

- `/start` — меню с кнопками «Привет» и «Перейти».
- `Привет` — бот спросит имя и вернёт в меню.
