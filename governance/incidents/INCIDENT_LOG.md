# Incident Log — ai-switcher / Council Room

**Русский** · [English](INCIDENT_LOG_EN.md)

> Governance Version: 1.1
> Добавлять запись при каждом сбое, который занял >3 раунда или создал неверное поведение.
> Incident Log — не blame, а иммунная система проекта.

---

## Severity шкала

| Severity | Критерий |
|---|---|
| **S1** | потеря данных, продакшн сломан, auth нарушена |
| **S2** | неверное поведение до продакшна, >5 раундов потрачено |
| **S3** | scope drift, методологическое нарушение, исправлено быстро |

---

## INCIDENT-001 — Unicode apostrophe in regex

**Severity:** S2  
**Detected by:** post-hoc analysis (не reviewer — пробел в процессе)  
**Caused in:** R53 (ai-switcher, дебатная сессия 2026-05)  
**Pattern:** Hallucinated certainty (см. AGENT_WORKFLOW_PLAYBOOK.md 4.9)

**Что произошло:**  
Агент уверенно написал regex с ASCII-апострофом (U+0027), хотя реальные лимит-события содержат типографский апостроф (U+2019). Регулярное выражение выглядело правильным, но не ловило реальные продакшн-события.

**Root cause:**  
Агент не проверил фактические данные из логов — предположил символ по "логике". Провenance не был запрошен.

**Последствия:**  
Regex пропускал реальные limit events в продакшне. Обнаружено только при анализе — не автоматически.

**Митигация добавлена:**  
- 4.9: Hallucinated certainty → требовать provenance: "откуда знаешь?"
- 4.9: Verification Anti-Patterns → Inferred execution = недопустимо
- Review Prompt: добавить проверку "показал ли агент реальный вывод команды?"

**Linked closure:** нет (обнаружен при ретроспективном анализе, не в closure report)  
**Status:** closed (митигация добавлена в playbook v1.1)

---

## INCIDENT-002 — BLOCKING_CONTRADICTION не поймана до gate

**Severity:** S2  
**Detected by:** Codex (самостоятельно в R24)  
**Caused in:** R24 (ai-switcher, дебатная сессия 2026-05)  
**Pattern:** Contradiction bypass (см. 4.9)

**Что произошло:**  
Вопрос "CLAUDE_CONFIG_DIR или CLAUDE_CONFIG_DIRS (с S)?" не был разрешён до начала реализации. Agент начал писать код под несуществующую переменную.

**Root cause:**  
Не было явного правила что "существование переменной = BLOCKING_CONTRADICTION". Агенты считали это "деталью реализации", а не блокером.

**Последствия:**  
Blocker обнаружен в R24 после нескольких раундов реализации. Код пришлось переписывать.

**Митигация добавлена:**  
- 1.2: BLOCKING_CONTRADICTION / RESEARCH_UNCERTAINTY distinction
- 1.2: Таксономия — "Существование API/переменной = BLOCK"
- 1.5: Gate checklist — "Все BLOCKING_CONTRADICTION разрешены"

**Linked closure:** нет  
**Status:** closed (митигация добавлена в playbook v1.1)

---

## INCIDENT-003 — Scope drift за 30+ раундов

**Severity:** S2  
**Detected by:** Codex (самоотчёт в R36)  
**Caused in:** R1–R36 (ai-switcher, дебатная сессия 2026-05)  
**Pattern:** Scope drift (см. 4.9)

**Что произошло:**  
Задача "запустить второй набор аккаунтов" (1 файл, 1 строка) превратилась в "полный gateway с failover и auto-switch" за 30+ раундов без ограничения. В R36 Codex сам написал: *"мы упустили, что задача была не 'починить Codex любой ценой', а отделить запуск второго набора аккаунтов от gateway/failover"*.

**Root cause:**  
Не было Debate Budget (лимита раундов). Не было Stale Detection (качественного ограничителя). Scope постепенно дрейфовал без явных checkpoint'ов.

**Последствия:**  
36 раундов потрачено вместо ~3. Architecture scope expanded 10x. Реализация Phase 0B заняла дополнительные сессии.

**Митигация добавлена:**  
- 1.2: Debate Budget (Small=3, Medium=6, Large=10, Critical=12)
- 1.2: Stale Debate Detection (2 пустых раунда = принудительный синтез)
- 0.3: Operation Modes (LIGHT для хотфиксов — без дебатов вообще)

**Linked closure:** нет  
**Status:** closed (митигация добавлена в playbook v1.1)

---

## INCIDENT-004 — Retry inflation на shell_snapshot

**Severity:** S2  
**Detected by:** user (при ревью предложения агента)  
**Caused in:** Phase 0B (ai-switcher, 2026-05)  
**Pattern:** Retry inflation (см. 4.9)

**Что произошло:**  
Ошибка `shell_snapshot` (PowerShell routing) была предложена агентом как триггер для auto-switch/failover. Агент добавил устойчивость к симптому, не к причине. Реальный фикс — одна строка (`useCmd: true`), без failover вообще.

**Root cause:**  
Агент классифицировал runtime error как "нестабильность системы" и предложил retry/failover как стандартный ответ. Не был запрошен root cause.

**Последствия:**  
50+ раундов vs 2 раунда после правильной диагностики. Предложенный failover создал бы дополнительную сложность без пользы.

**Митигация добавлена:**  
- 4.9: Retry inflation → "не добавлять failover до выяснения root cause"
- 4.8: Dependency Governance (новые механизмы = отдельный gate)
- Execution prompt шаблон: "PROHIBITED: добавлять failover/retry без явного scope"

**Linked closure:** нет  
**Status:** closed (митигация добавлена в playbook v1.1)

---

## INCIDENT-005 — Phantom line reference (предупреждение)

**Severity:** S3  
**Detected by:** Claude (превентивно в R49)  
**Caused in:** R49 (ai-switcher, 2026-05)  
**Pattern:** Phantom line reference (см. 4.9)

**Что произошло:**  
Документы в разных раундах указывали строку ~9956 и ~3617 для одной и той же функции. Claude предупредил в R49: "Не правь вслепую по номеру строки — сначала найди функцию".

**Root cause:**  
Файл изменился между раундами. Номера строк в ранних документах устарели. Агент мог использовать старый номер.

**Последствия:**  
Предотвращено превентивно. Если бы случилось — правка попала бы в неверное место кода.

**Митигация добавлена:**  
- 4.9: Phantom line reference → "не правь вслепую по номеру — найди функцию"
- Execution prompt шаблон: блок FIRST ACTION с поиском функции по имени, не по строке

**Linked closure:** нет  
**Status:** closed (митигация добавлена в playbook v1.1)

---

## Шаблон для новых инцидентов

```markdown
## INCIDENT-NNN — [название]

**Severity:** S1 / S2 / S3
**Detected by:** reviewer / user / agent
**Caused in:** Phase N / R## (проект, дата)
**Pattern:** [из 4.9]

**Что произошло:**
[Конкретное описание]

**Root cause:**
[Почему агент это сделал]

**Последствия:**
[Что сломалось / сколько раундов потрачено]

**Митигация добавлена:**
- [что добавлено в чеклист / запреты / документ]

**Linked closure:** phaseN_closure_report.md / нет
**Status:** open / closed
```
