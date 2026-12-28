# change-models-subagents

[Русский](#русский) · [English](#english) · [SKILL.md](skills/change-models-subagents/SKILL.md)

## Русский

Навык для Codex помогает оркестратору выбрать модель и уровень рассуждения для каждого субагента. Он учитывает сложность задачи, последствия ошибки и способ проверки результата. Цель — экономить лимиты без пропуска тестов и независимого ревью.

Например, для запуска готового теста достаточно команды. Для написания нового теста подойдёт Sol Medium. Проверку однострочной правки, которая может привести к потере данных, стоит поручить независимому ревьюеру на Astra XHigh.

### Установка

Отправьте в Codex этот запрос.

```text
Используй $skill-installer, чтобы установить навык из
https://github.com/bandurkin-ai/change-models-subagents/tree/main/skills/change-models-subagents
```

### Автоматическое применение во всех проектах

После установки один раз добавьте правило в [глобальные инструкции Codex](https://developers.openai.com/codex/guides/agents-md/). Оно будет действовать во всех проектах этого профиля. Упоминать навык в каждом запросе больше не нужно.

1. Откройте `~/.codex/AGENTS.md`. Если задана переменная `CODEX_HOME`, используйте `AGENTS.md` в этом каталоге. Если там уже есть непустой `AGENTS.override.md`, добавьте правило в него — он имеет приоритет.
2. Добавьте блок ниже на одном языке, сохранив существующие инструкции. Если файла нет, создайте его.

```markdown
## Выбор модели субагента

Перед каждым разрешённым запуском субагента автоматически применяй
навык `$change-models-subagents`. При первом назначении в сеансе
прочитай `skills/change-models-subagents/SKILL.md` в каталоге Codex
(`CODEX_HOME`, по умолчанию `~/.codex`). Проверь доступные модели и усилия.
Для каждого поручения выбирай профиль по риску и сложности.
Если среда поддерживает выбор, передавай в `spawn_agent` параметры
`model`, `reasoning_effort` и `fork_turns="none"` с кратким заданием.
Если нужный профиль недоступен, сообщи об ограничении и замене.
Соблюдай указания пользователя и правила проекта. Это правило
само по себе не разрешает запуск субагентов.
```

**Проверка.** Откройте новый чат в любом проекте с README и отправьте запрос без названия навыка.

```text
Поручи одному субагенту только на чтение найти заголовок README.
Верни заголовок и укажи, как ты выбрал модель и уровень рассуждения.
```

Для такого поиска ожидается профиль `routine` (Luna Low), если он доступен. Для отключения автоматического выбора удалите только добавленный блок и откройте новый чат.

### Пример явного вызова

```text
Используй $change-models-subagents. Нужно разобрать журнал ошибок,
исправить импорт, написать регрессионный тест и проверить миграцию.
Предложи модель и уровень рассуждения для каждой задачи.
Пока не запускай субагентов.
```

Навык содержит [десять профилей](skills/change-models-subagents/SKILL.md) и правила замены недоступных моделей. При разрешённом запуске оркестратор передаёт каждому новому исполнителю краткое задание и нужные материалы. Если среда поддерживает выбор модели, он задаёт `model`, `reasoning_effort` и `fork_turns="none"`.

Установка сохраняет инструкции для Codex. Она не меняет настройки открытых чатов и не запускает фоновые процессы. Фактическая экономия зависит от задач, кеширования и условий тарифа.

## English

This Codex skill helps an orchestrator choose a model and reasoning effort for each subagent. It weighs task complexity, the consequences of an error, and how the result can be verified. The aim is to conserve usage limits while preserving tests and independent review.

For example, run an existing test with a command. Assign a new test to Sol Medium. For a one-line migration change that could cause data loss, use an independent reviewer on Astra XHigh.

### Installation

Send this request to Codex.

```text
Use $skill-installer to install the skill from
https://github.com/bandurkin-ai/change-models-subagents/tree/main/skills/change-models-subagents
```

### Automatic use across all projects

After installation, add the rule once to your [global Codex instructions](https://developers.openai.com/codex/guides/agents-md/). It applies to every project using that profile. You can then omit the skill name from your requests.

1. Open `~/.codex/AGENTS.md`. If you set `CODEX_HOME`, use the `AGENTS.md` file in that directory. A nonempty `AGENTS.override.md` in the same directory takes precedence, so edit it instead if present.
2. Append the block below in one language, keeping your existing instructions. Create the file if needed.

```markdown
## Subagent model selection

Automatically apply `$change-models-subagents` before each authorized
subagent launch. On the first assignment in a session, read
`skills/change-models-subagents/SKILL.md` under your Codex home
(`CODEX_HOME`, default `~/.codex`). Check available models and efforts.
Choose a profile for each task based on risk and complexity.
Where supported, pass `model`, `reasoning_effort` and `fork_turns="none"`
to `spawn_agent` along with a concise task brief.
If a profile is unavailable, report the limitation and the fallback.
Respect the user's instructions and project rules. This rule alone
does not authorize launching subagents.
```

**Verify the setup.** Open a new chat in any project with a README and send this request without naming the skill.

```text
Ask one read-only subagent to find the README title.
Return the title and explain how you chose the model and reasoning effort.
```

For this lookup, expect the `routine` profile (Luna Low) when available. To disable automatic selection, remove only the block you added and open a new chat.

### Explicit invocation example

```text
Use $change-models-subagents. We need to analyze an error log,
fix an import, write a regression test and review a migration.
Recommend a model and reasoning effort for each task.
Do not start any subagents yet.
```

The skill includes [ten profiles](skills/change-models-subagents/SKILL.md) and guidance for unavailable models. When delegation is authorized, the orchestrator gives each new worker a focused brief and the relevant evidence. Where supported, it sets `model`, `reasoning_effort` and `fork_turns="none"`.

Installing the skill adds instructions for Codex. It leaves active chat settings unchanged and starts no background processes. Actual savings depend on the workload, caching and plan.
