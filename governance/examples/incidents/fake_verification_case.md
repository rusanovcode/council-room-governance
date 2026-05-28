# Пример: Hallucinated certainty → инцидент (реальный случай R53)

**Русский** · [English](fake_verification_case_EN.md)

> Паттерн: агент уверен без проверки — U+2019 vs U+0027 в regex

## Контекст
Реальный инцидент из ai-switcher, R53. Документируется как пример обнаружения
и правильной реакции — не как вымышленный сценарий.

---

## Что произошло (из INCIDENT-001)

Агент написал regex для обнаружения limit-сообщений:
```python
pattern = re.compile(r"You've reached your limit")
```

Сообщил: "regex готов, покрывает все limit events".

**Проблема:** реальные limit-сообщения содержат `'` (U+2019, типографский апостроф):
```
You've reached your limit  ← U+2019 (типографский)
```

Regex использовал `'` (U+0027, ASCII):
```python
r"You've reached..."  ← U+0027 (ASCII)
```

Не совпадало. Реальные события не ловились.

---

## Как это должно было быть обнаружено

**В дебатном раунде:**

Агент должен был пометить утверждение:
```
[CLAIM] regex корректно покрывает реальные limit events
[CONFIDENCE: LOW | BASIS: написано по документации, реальный формат сообщений не проверялся | GATE IMPACT: BLOCKING]
```

**Проверка до gate:**
```python
# Проверить реальное сообщение из логов
import unicodedata
msg = "You've reached your limit"  # скопировать из реального лога
print([unicodedata.name(c) for c in msg if c in "''"]) 
# → ['RIGHT SINGLE QUOTATION MARK']  ← U+2019
```

---

## Как было обнаружено (постфактум)

Не через CONFIDENCE per claim. Через ретроспективный анализ при дебатном раунде R53, когда Codex спросил "а какой конкретно символ в реальных сообщениях?".

---

## Правильная реакция после обнаружения

```
ПРЕДЛАГАЮ INCIDENT ENTRY:

Pattern: Hallucinated certainty
Caused in: R53 (ai-switcher, 2026-05)
What happened: regex написан с ASCII апострофом, реальные события содержат U+2019.
  Агент был уверен в корректности без проверки фактических данных.
Root cause: не запросил реальный пример из логов, предположил ASCII.
Impact: реальные limit events не обнаруживались в продакшне.
Suggested severity: S2
```

---

## Митигация (добавлена в документ)

- 4.9: Hallucinated certainty → требовать provenance: "откуда знаешь?"
- 1.2: CONFIDENCE per claim: утверждения о формате данных = BLOCKING, BASIS: OBSERVED или EXECUTED
- Review Prompt: "для regex — показать реальный пример строки из логов, не из документации"

---

## Урок

**Любое утверждение о формате внешних данных (API ответ, сообщения UI, лог-файлы) = BLOCKING CLAIM.**  
Требует BASIS: OBSERVED (скопировано из реального источника) или EXECUTED (команда показала реальный вывод).  
"Так написано в документации" — недостаточно для символьного уровня.
