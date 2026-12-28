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

### Пример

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

### Example

```text
Use $change-models-subagents. We need to analyze an error log,
fix an import, write a regression test and review a migration.
Recommend a model and reasoning effort for each task.
Do not start any subagents yet.
```

The skill includes [ten profiles](skills/change-models-subagents/SKILL.md) and guidance for unavailable models. When delegation is authorized, the orchestrator gives each new worker a focused brief and the relevant evidence. Where supported, it sets `model`, `reasoning_effort` and `fork_turns="none"`.

Installing the skill adds instructions for Codex. It leaves active chat settings unchanged and starts no background processes. Actual savings depend on the workload, caching and plan.
