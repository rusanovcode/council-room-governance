# Governance Metrics

**Русский** · [English](metrics_EN.md)

> Governance Version: 1.1 | Проект: ai-switcher / Council Room
> Обновлять после каждой завершённой фазы.

---

## Как заполнять

После каждой фазы добавить строку в таблицу фаз и обновить итоговые счётчики.

**Stale rounds** — раунды, где все три поля "New facts / risks / alternatives" = "нет".  
**Scope expansions** — количество SCOPE EXPANSION REQUEST за фазу.  
**Frozen reopened** — количество DECISION REOPENED events.  
**Human interventions** — явные эскалации к пользователю (не счёт раундов, а число событий типа "что делать?").  
**Checklist violations** — число явно отмеченных reviewer нарушений чеклиста.

---

## Метрики по фазам

| Фаза | Проект | Режим | Раундов | Stale rounds | Scope exp. | Frozen reopened | Инциденты | Rollback | Human inter. | Checklist viol. | Результат |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Phase 0B | ai-switcher | STRICT | ~50* | ~30* | 0 | 0 | 1 (S2) | 0 | 3 | — | PASS |
| Phase 1 | ai-switcher | STRICT | ~15 | ~3 | 0 | 0 | 1 (S2) | 0 | 2 | — | BLOCKED |

> \* Данные до v1.1 — оценочные, точных записей нет. Phase 0B работала без governance framework.

---

## Сводные показатели (all-time)

| Метрика | Значение | Норма (целевая) | Статус |
|---|---|---|---|
| Avg debate rounds / фаза | ~32 (до v1.1) | ≤6 (STANDARD) | ⚠️ исторически высокое |
| % stale rounds | ~60% (оценка Phase 0B) | ≤20% | ⚠️ |
| Scope expansion frequency | 0 / фаза | — | ✅ |
| Reopened frozen decisions | 0 | 0 | ✅ |
| Incident count S1 | 0 | 0 | ✅ |
| Incident count S2 | 2 | ≤1 / 3 фазы | ⚠️ |
| Incident count S3 | 2 | — | — |
| Rollback frequency | 0 | — | ✅ |
| Human intervention freq. | ~5 / фаза (оценка) | — | — |
| Checklist violation count | — | — | не собиралось до v1.1 |

---

## Замороженные решения (Decision Freeze Registry)

| ID | Решение | Заморожено в | Дата | Статус |
|---|---|---|---|---|
| DF-001 | Использовать cmd.exe для shell_snapshot в Codex (не PowerShell routing) | Phase 0B / R49 | 2026-05 | closed |

---

## Порог для v1.2

Создавать v1.2 только при выполнении ВСЕХ условий:
- [ ] 2+ завершённых проекта на v1.1
- [ ] ≥5 инцидентов в INCIDENT_LOG.md
- [ ] Measurable friction в ≥2 метриках (значение стабильно выше нормы)
- [ ] Конкретный failure mode, который v1.1 не покрывает
