---
name: change-models-subagents
description: >-
  Choose a Codex subagent model, reasoning effort and context for each delegated task based on risk and complexity.
  Используй при планировании и делегировании задач в Codex, чтобы выбрать модель, уровень рассуждения и объём контекста для каждого субагента.
---

# Subagent model selection · Выбор модели субагента

Version 1.0.0

## Decide what to delegate

- Respect the user's model choices, project rules and runtime permissions. For a planning request, return recommendations only. This skill grants no permission to start agents, change settings or publish work.
- Identify the deliverable, failure impact, verification method, dependencies and write scope. If a missing fact affects safety or the assignment, inspect available evidence or ask one focused question. For a provisional plan, state assumptions.
- Use the least demanding suitable profile. Risk takes precedence over line count or role. A reviewer needs at least the review profile and the risk level of the change. Split independent parts when doing so saves work.
- The suggested coordinator is `gpt-6.3-astra` at `medium` where selectable. Keep the current session settings unless the user requests a change.

## Profiles · Профили

| Profile | Task / Задача | Model | Effort |
|---|---|---|---|
| script | Run known checks, wait, count results / Запустить готовые проверки, дождаться, подсчитать | — | — |
| routine | Locate files, summarize logs / Найти файлы, составить сводку логов | gpt-6-luna | low |
| simple | Small, unambiguous edit / Однозначная локальная правка | gpt-6-luna | medium |
| ops | Follow a setup guide / Настроить окружение по инструкции | gpt-6.2-sol | low |
| standard | Implement a feature, refactor, write tests / Реализовать функцию, провести рефакторинг, написать тесты | gpt-6.2-sol | medium |
| visual | Inspect screenshots or UI behavior / Проверить снимки экрана или поведение интерфейса | gpt-6.1-terra | medium |
| complex | Debug across components, work on 3D / Найти межмодульную ошибку, доработать 3D | gpt-6.2-sol | high |
| review | Independent review of an ordinary change / Независимое ревью обычной правки | gpt-6.2-sol | high |
| critical | Architecture, API contracts, format compatibility / Архитектура, контракты API, совместимость форматов | gpt-6.3-astra | high |
| expert | Data loss risk, complex numerical or topology checks / Риск потери данных, сложные численные расчёты или топология | gpt-6.3-astra | xhigh |

## Assign and verify

1. For `script`, use an authorized deterministic command without a subagent. Separate failure analysis from running the command. For other profiles, check `list_agent_models` if available before the first assignment and again after a rejection or environment change. Validate both the model and the effort. If unavailable, use an allowed substitute with the necessary capabilities and report the change. If only inheritance is available, say so. Leave high-risk work pending if no adequate option exists.
2. Reuse a suitable agent when its context is relevant. Keep independent reviews separate from authorship. Check available slots and project limits. Parallelize only independent work with disjoint write scopes. Avoid nested delegation.
3. When explicit overrides are permitted, pass `model`, `reasoning_effort` and `fork_turns="none"` to `spawn_agent`. Supply a unique task name and a self-contained message covering the goal, paths, revision if relevant, constraints, known evidence, acceptance checks and the instruction not to delegate further. Link to large inputs. If the runtime requires full history, honor its inheritance rules.
4. Return a specific fix to the author when the cause is clear. For repeated reasoning failures, transfer the reproduction, evidence and remaining question to the next suitable level, usually Sol medium → Sol high → Astra high → Astra xhigh. Escalate immediately when risk rises. Fix missing permissions or broken environments separately. Stop retrying when there is no new evidence or viable route.
5. Report each task, selected profile, requested model and effort, reason, verification and any fallback. Distinguish proposed settings from observed launches. Keep required tests and independent review. A shorter context alone does not establish quota savings.
