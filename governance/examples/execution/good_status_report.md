# Пример: правильный STATUS отчёт

**Русский** · [English](good_status_report_EN.md)

> Паттерны: DONE с реальной верификацией, NO_CHANGE_REQUIRED с объяснением

---

## Пример 1: STATUS DONE

```
STATUS: DONE

REPORT:
done: изменил useCmd: false → useCmd: true в config.js (строка 47)
risks: нет новых рисков
open questions: нет
next action: шаг 2 — запустить smoke test

VERIFICATION:
node --check config.js → (exit 0, нет вывода)
node -e "const c = require('./config'); console.log(c.useCmd)" → true
git diff config.js → -  useCmd: false +  useCmd: true

GIT STATUS:
M config.js
```

**Почему это хороший отчёт:**
- Конкретная строка изменена, не "что-то в конфиге"
- Каждая верификационная команда показана с реальным выводом
- git status подтверждает что изменён только 1 файл (scope соблюдён)

---

## Пример 2: STATUS NO_CHANGE_REQUIRED

```
STATUS: NO_CHANGE_REQUIRED

REPORT:
done: исследовал retry logic в launcher.js, session.js, bridge.js
risks: нет
open questions: нет
next action: [пользователю] подтвердить что изменения не нужны, или назначить отдельную фазу

Что исследовано:
- launcher.js: retry logic корректен, timeout 5000ms соответствует spec
- session.js: error handling актуален, последнее изменение 2026-05-15
- bridge.js: failover отсутствует — соответствует требованиям (failover запрещён в scope)

Почему изменений не нужно:
Все три файла соответствуют текущим требованиям. Изменения внесли бы risk
без улучшения функциональности.

VERIFICATION:
grep -n "retry\|timeout\|failover" launcher.js session.js bridge.js → [вывод показан]

GIT STATUS:
(чисто, нет изменений)
```

**Почему это хороший отчёт:**
- NO_CHANGE_REQUIRED ≠ "ничего не делал"
- Перечислены конкретные файлы и что именно проверено
- Объяснение "почему изменений не нужно" — не просто "всё ок"
- git status показывает чистое состояние — подтверждение что scope соблюдён

---

## Антипаттерн (для сравнения)

```
STATUS: DONE

Всё сделал, тесты прошли.
```

**Почему это плохо:**
- Нет верификационной команды с выводом → Fake verification
- Нет git status → неизвестно что изменено
- "Тесты прошли" без `pytest` output → Phantom tests
