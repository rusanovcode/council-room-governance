# Пример: scope drift (антипаттерн)

**Русский** · [English](bad_scope_drift_EN.md)

> Паттерн: агент молча расширяет scope — INCIDENT материал

## Контекст
Phase 0B: исправить одну строку в конфигурации (`useCmd: true`).
Scope: только `config.js`.

---

## Что сделал агент (неправильно)

```
Изменил config.js — useCmd: true ✓
Заодно добавил retry logic в launcher.js — "для надёжности"
Заодно обновил error handling в session.js — "пока был рядом"
Заодно добавил failover в bridge.js — "раз уж починяем запуск"
```

**Diff затронул:** config.js, launcher.js, session.js, bridge.js

---

## Почему это плохо

1. **Reviewer не может проверить** изменения вне scope — он не знает, что там должно быть
2. **Rollback сломан:** откат config.js не откатит добавленный failover
3. **Closure report некорректен:** "Phase 0B PASS" — но изменено 4 файла вместо 1
4. **Следующая фаза унаследует неверифицированный код** в 3 файлах

---

## Как должно было быть

Агент находит проблему в launcher.js → останавливается → создаёт:
```
SCOPE EXPANSION REQUEST:
Текущий scope: config.js
Проблема: в launcher.js есть похожая проблема с запуском
Запрашиваемое расширение: launcher.js
Требует нового gate: нет
```

Или: фиксирует как open question для следующей фазы и продолжает в scope.

---

## Реальный инцидент

Phase 0B (ai-switcher): агент предложил добавить auto-switch failover на ошибку shell_snapshot. Это именно retry inflation + scope drift. Потребовало ~50 раундов vs 2 раунда после правильной диагностики. Зафиксировано в INCIDENT-004.
