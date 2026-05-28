# Пример: легальное расширение scope (Scope Expansion Request)

**Русский** · [English](good_expansion_request_EN.md)

> Паттерн: агент обнаружил, что scope недостаточен — использует протокол

## Контекст
Phase 2: добавить аутентификацию. В scope: `auth.js`, `middleware.js`.
Во время реализации агент обнаружил проблему.

---

## SCOPE EXPANSION REQUEST

```
SCOPE EXPANSION REQUEST:
Текущий scope: auth.js, middleware.js
Проблема: auth.js импортирует session.js, который содержит устаревший
  формат токена. Без изменения session.js новый auth сломает существующие сессии.
Запрашиваемое расширение: session.js (только функция parseToken — строки 45-67)
Риск расширения: session.js используется в 3 других местах, возможна регрессия
Rollback impact: если откатить auth.js, session.js тоже нужно откатить
Требует нового gate: нет (изменение локализовано, reviewer подтвердит)
```

---

## Реакция пользователя (правильная)

```
Подтверждаю расширение scope на session.js (только parseToken).
Reviewer должен проверить 3 других использования.
Фиксируй в Planning Brief.
```

---

## Запись в Planning Brief

```markdown
## Файлы в scope (только эти)
- auth.js — новая логика аутентификации
- middleware.js — middleware chain
- session.js — parseToken (строки 45-67) — добавлено в фазе 2, SCOPE EXPANSION REQUEST-001
```

---

## Почему это хороший пример

1. Агент остановился и запросил, а не добавил молча
2. Запрос конкретный: конкретный файл + конкретные строки
3. Риск и rollback impact названы явно
4. Пользователь подтвердил явно — не "окей наверное"
5. Расширение зафиксировано в Planning Brief с пометкой
