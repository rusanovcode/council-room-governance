# История версий Governance

**Русский** · [English](VERSION_EN.md)

## v1.1 — ЗАМОРОЖЕНА 2026-05-28

### Статус: ЗАМОРОЖЕНА — фаза операционной валидации

### Принятые принципы

1. **Policy first, tooling second** — этот документ задаёт семантику governance. Инструменты enforcement — отдельный слой.
2. **Human-readable primary** — текст для человека = источник намерения. Machine-readable (phase-policy.yaml) = дополнение для enforcement.
3. **Incident-first evolution** — v1.2 создаётся только тогда, когда этого требуют операционные инциденты.
4. **Binary execution status** — DONE / BLOCKED / FAIL / NO_CHANGE_REQUIRED. Никакого confidence вместо статуса.
5. **Governance ≠ overhead** — если накладные расходы governance превышают время реализации, режим понижается (с одобрения пользователя).

### Что входит в v1.1

| Раздел | Что добавлено |
|---|---|
| 0.3 | Режимы работы: LIGHT / STANDARD / STRICT / CRITICAL |
| 0.4 | Разделение Policy vs Enforcement |
| 0.5 | Governance Override (аварийный режим) |
| 1.2 | Debate Budget + Stale Detection + DEBATE_COMPLETE + CONFIDENCE по каждому claim |
| 1.2 | Таксономия BLOCKING_CONTRADICTION / RESEARCH_UNCERTAINTY |
| 1.4 | Machine-readable policy (phase-policy.yaml) + branch policy |
| 1.5 | Чеклист gate: max(Mode, Tier), разрешённые типы действий |
| 2.3 | NO_CHANGE_REQUIRED как валидный статус |
| 3.6 | Reviewer Conflict Rule |
| 4.8 | Dependency Governance |
| 4.9 | Известные режимы отказа AI (10 паттернов + Verification Anti-Patterns + Governance Fatigue) |
| 4.10 | Incident Log с dual control + severity S1/S2/S3 |
| 4.11 | Decision Freeze |
| 4.12 | Scope Expansion Protocol |
| 10/11 | Governance Metrics |

### Политика изменений

**v1.2 требует ВСЕХ условий:**
- [ ] 2+ завершённых реальных проекта на v1.1
- [ ] ≥5 записей в INCIDENT_LOG.md
- [ ] Measurable friction в ≥2 метриках (стабильно выше нормы)
- [ ] Конкретный failure mode, который v1.1 не покрывает

**Запрещённые добавления без операционных данных:**
- Слои формальной логики
- Ontology / DSL
- AI с автоматическим принятием решений
- Взвешенная алгебра confidence
- Meta-governance

### Roadmap (не входит в спецификацию v1.1 — сначала требуется операционная валидация)

**Минимальный governance CLI** — только утилиты, без оркестрации:
```
governance-cli validate --checklist docs/phaseN_checklist.md
governance-cli metrics --phase phaseN --append governance/metrics.md
governance-cli incident --new
```
Читает `phase-policy.yaml`. Не принимает решений. Не запускает код агентов.
Реализовать только после того, как операционные испытания v1.1 дадут данные о friction.

---

## v1.0 — 2026-05-28 (заменена)

Первоначальный документ. Единственный режим работы (по сути STRICT). Без debate budget, без системы инцидентов, без таксономии отказов.
