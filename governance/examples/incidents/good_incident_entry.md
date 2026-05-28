# Пример: правильно оформленный инцидент

**Русский** · [English](good_incident_entry_EN.md)

> Паттерн: S2 инцидент с dual control — executor предложил, reviewer подтвердил severity

## Контекст
Phase 3: реализация rate limiter. Агент сообщил DONE, но reviewer обнаружил проблему.

---

## Шаг 1: Executor предлагает запись

После обнаружения reviewer'ом:

```
ПРЕДЛАГАЮ INCIDENT ENTRY:

Pattern: Fake verification
Caused in: Phase 3 / execution round 2
What happened: сообщил STATUS: DONE для rate limiter, не запустив
  реальный нагрузочный тест. Использовал unit test как замену интеграционного.
Root cause: unit test coverage была ≥90%, агент счёл это достаточным
  для DONE статуса без явного нагрузочного прогона.
Impact: rate limiter не проверен под реальной нагрузкой до code review.
Suggested severity: S3 (поймано reviewer до продакшна)
```

---

## Шаг 2: Reviewer подтверждает и корректирует severity

```
REVIEW_CONFIRM:

Severity: S2 (не S3)
Обоснование: unit test ≠ integration test для rate limiter.
  Под нагрузкой может проявиться race condition. Потенциальный S1 если
  не поймано. >5 раундов исправления потребуется если уйдёт в прод.
Root cause подтверждён.
```

---

## Итоговая запись в INCIDENT_LOG.md

```markdown
## INCIDENT-006 — Fake verification в rate limiter

**Severity:** S2
**Detected by:** reviewer (Phase 3, round 2)
**Caused in:** Phase 3 / execution round 2 (project X, 2026-06)
**Pattern:** Fake verification (см. 4.9)

**Что произошло:**
Агент-исполнитель сообщил STATUS: DONE для rate limiter без запуска
интеграционного теста. Unit test coverage 90%+ использована как
замена реального нагрузочного прогона.

**Root cause:**
Агент не разграничил unit test (logic correctness) и integration test
(behavior under load). Считал coverage достаточным критерием DONE.

**Последствия:**
Поймано reviewer до merge. Потребовалось 2 дополнительных execution round.
Race condition обнаружена при реальном нагрузочном тесте.

**Митигация:**
- Добавить в Phase 3 checklist: "rate limiter: запустить нагрузочный тест ≥100 req/s"
- Добавить в Review Prompt: "для concurrency-критичного кода — integration test обязателен"

**Linked closure:** phase3_closure_report.md
**Status:** closed
```

---

## Почему это хороший пример

1. Executor предложил S3, reviewer повысил до S2 — dual control работает
2. Severity нельзя занижать самому — конфликт интересов устранён
3. Митигация конкретная: что добавить, куда, в каком формате
4. Linked closure указан — запись связана с фазой
