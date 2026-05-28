# Council Room Governance — Agent Workflow Playbook

**Русский** · [English](README_EN.md)

Методология управления AI-агентами на полном цикле разработки (SDLC): **до / во время / после**. Регламент выкристаллизовался через 7 раундов внешнего ревью и заморожен как **Governance v1.1**.

## Что это

Council Room — локальный дебат-сервер, где два агента (Codex + Claude Code) обсуждают задачу до реализации. Этот репозиторий — governance-слой: правила, по которым агенты ведут дебаты, проходят Implementation Gate, фиксируют инциденты и закрывают фазы.

Ключевые принципы:

- **Policy first, tooling second** — документ задаёт семантику; инструменты enforcement вторичны.
- **No implementation without an explicit Implementation Gate** — дебаты строго read-only до открытия гейта.
- **Incident-first evolution** — версия v1.2 создаётся только после реальных операционных инцидентов.
- **Governance ≠ overhead** — если регламент дороже реализации, режим понижается (с подтверждения пользователя).

## Документы

| Файл | Описание |
|---|---|
| [AGENT_WORKFLOW_PLAYBOOK.md](AGENT_WORKFLOW_PLAYBOOK.md) | Основной регламент (RU) |
| [AGENT_WORKFLOW_PLAYBOOK_EN.md](AGENT_WORKFLOW_PLAYBOOK_EN.md) | Main playbook (EN) |
| [AGENT_WORKFLOW_PLAYBOOK_EXAMPLES.md](AGENT_WORKFLOW_PLAYBOOK_EXAMPLES.md) | Приложение: реальные примеры из чатов (RU) |
| [AGENT_WORKFLOW_PLAYBOOK_EXAMPLES_EN.md](AGENT_WORKFLOW_PLAYBOOK_EXAMPLES_EN.md) | Appendix: real chat examples (EN) |
| [governance/](governance/) | VERSION, метрики, журнал инцидентов, примеры применения правил |

Все документы доступны на двух языках: русский — основной файл, английский — файл с суффиксом `_EN`. Файлы в `governance/` тоже имеют `_EN`-версии (`VERSION_EN.md`, `metrics_EN.md`, `INCIDENT_LOG_EN.md`, `*_EN.md` в `examples/`).

Структура частей (0–10): системные принципы · до разработки · во время · после · спец-случаи · структура ТЗ · шаблоны промтов · handover · быстрый справочник · субагенты · метрики governance.

## Финальная инженерная оценка

| Категория | Оценка |
|---|---|
| Semantic coherence | 10/10 |
| Governance discipline | 10/10 |
| Operational realism | 10/10 |
| Failure modeling | 10/10 |
| Extensibility restraint | 10/10 |
| Overengineering resistance | 9.5/10 |
| Human-agent practicality | 9/10 |
| Long-term viability | 9.5/10 |

**Средняя: 9.75/10.**

## Версия

Governance v1.1 — заморожена 2026-05-28. Следующие изменения только на основе реальных инцидентов (см. [governance/VERSION.md](governance/VERSION.md)).
