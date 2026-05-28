# AGENT WORKFLOW PLAYBOOK — Приложение: Реальные примеры из чатов

**Русский** · [English](AGENT_WORKFLOW_PLAYBOOK_EXAMPLES_EN.md)

> Дополнение к AGENT_WORKFLOW_PLAYBOOK.md (Governance v1.1).
> Извлечены из сессий Council Room: проект ai-switcher (2026-05-25) и game_agent (2026-05-22).
> Используй как образцы — копируй структуру, подставляй свои данные.

---

### 10.1 ПРИМЕР: Первый дебатный раунд (Codex, R1)

**Тема:** Использовать 2 аккаунта Claude + Codex, автопереключение при лимитах.

**Что Codex ответил на задачу пользователя:**

```
QUESTION: Какие именно планы у вас: ChatGPT Plus/Pro/Team или API, Claude Pro/Max/Team 
или Anthropic API? Вы хотите использовать оба аккаунта лично или распределять доступ 
между людьми? Нужна именно автоматическая смена аккаунта в CLI или достаточно 
отдельного профиля/терминала на каждый аккаунт?

Моя предварительная позиция: делать "оркестратора", который авторизован во всех 
личных аккаунтах и автоматически переключается — не стоит. По официальным условиям 
OpenAI нельзя обходить rate limits.

Приемлемая архитектура: отдельные явно названные профили/рабочие каталоги для каждого 
аккаунта, ручное подтверждение переключения, без хранения паролей и без копирования 
cookies/session-токенов.

Запрещено на этой фазе: автоматизировать логин через браузер, вытаскивать токены из 
локальных хранилищ, патчить CLI-авторизацию, смешивать личные и чужие аккаунты, 
хранить секреты в plaintext.

Общая модель управления: status.md с текущим активным профилем, лимитами, владельцем, 
временем последней проверки, разрешенными командами и правилом "смена профиля только 
после явного подтверждения пользователя".

Позицию Claude сравнить нельзя: его ответа нет, обсуждение не готово к реализации.

REPORT:
done: дана риск-позиция и первичные критерии приемки.
risks: нарушение ToS, блокировка аккаунтов, утечка сессий.
open questions: типы подписок, личное/командное использование.
recommended next task: Claude Code должен проверить официальные варианты и предложить 
безопасную схему профилей без обхода лимитов.
```

**Что здесь хорошо:** Codex сразу задал уточняющие вопросы. Явно назвал запреты. Сказал, что без Claude реализацию начинать нельзя. Чёткий REPORT-блок.

---

### 10.2 ПРИМЕР: Ответный раунд Claude (R3) — согласие + нахождение слабых мест

**Тема:** Claude отвечает на позицию Codex R2 и находит технические слабые места.

```
Позиция: с уточнениями пользователя согласен с Codex R2 — это «мягкий failover», не магия.

Согласие с Codex R2:
- архитектура (shell-switcher, изолированный каталог .ai-switcher/)
- запрет трогать чужие папки в C:/AI
- auto только для заранее одобренной пары аккаунтов в profiles.json

Противоречие снято: пользователь явно разрешил auto без --confirm — достаточный safeguard.
Разные номера телефонов снимают ToS-риск «один человек обходит лимиты».

Слабые места, которые надо закрыть ДО реализации:

1. Точные env-переменные не подтверждены локально. CLAUDE_CONFIG_DIR и CODEX_HOME — 
   гипотеза по документации, не проверенный факт. Нужна локальная разведка:
   claude --version, claude --help | grep -i config

2. Сигнатура limit-ошибки не подтверждена. Нужно один раз искусственно довести аккаунт 
   до лимита и записать stderr/exit — иначе свитчер будет ловить ложные срабатывания.

3. Перенос контекста: при смене CLAUDE_CONFIG_DIR история сессий теряется. Нужно решить:
   общий --add-dir или явный re-prompt с кратким summary из handoff.md.

Запрещения фазы (фиксирую):
- не трогать C:/AI/game_agent, C:/AI/adaptive_systems_lab
- не патчить CLI, не копировать токены между профилями
- не запускать два процесса на одном профиле одновременно (race на auth-файлы)
- wrapper живёт только в C:/AI/ai-switcher/

Контракт управления (shared между Codex и Claude):
- Команды: ai-claude, ai-codex, ai-status, ai-switch <service> <profile>
- Файлы: profiles.json, active.json, limits.ndjson, handoff.md
- Правило свитча: ТОЛЬКО при матче whitelisted limit-pattern + non-zero exit

REPORT:
done: ToS-риск переоценён вниз (разные номера = два реальных юзера), согласие по архитектуре.
risks: env/exit-коды не подтверждены, потеря истории Claude Code при смене config dir.
open questions: точные сигнатуры limit-ошибок на текущих версиях CLI.
next task: Codex подтверждает, что фаза 0 «локальная разведка» нужна до checklist. 
           Реализацию не начинать.
```

**Что здесь хорошо:** Явное "согласен/не согласен". Нашёл 3 конкретных слабых места с описанием почему это опасно. Зафиксировал Контракт управления. Запреты вынесены явным блоком.

---

### 10.3 ПРИМЕР: Codex замечает scope drift (R36)

**Ситуация:** через 30+ раундов Codex заметил, что задачи смешались.

```
Позиция: после первых 30 сообщений мы упустили, что текущая задача была не "починить 
Codex любой ценой", а отделить временный запуск второго набора аккаунтов от будущего 
локального gateway/failover.

С Claude R35 согласен только в узкой части: фикс runCodexCLI через cmd.exe нужен, 
потому что shell_snapshot for PowerShell не имеет отношения к лимитам.

Что реально упустили:
1. council2.bat — это костыль A0, не архитектура failover.
2. Claude-limit надо детектить не по stderr, а по JSONL isApiErrorMessage:true.
3. Codex-ошибка PowerShell обязана быть deny-событием, а не поводом переключать аккаунт.
4. Для всех проектов нужен projects.policy.json и runtime-команды ai-policy.
5. Нельзя строить авто-switch без profiles.json, active.json, locks/, audit.ndjson.
6. codex.failoverEnabled=false до подтвержденного Codex-limit sample.

Запрещения на эту фазу:
- не трогать auth-файлы
- не копировать сессии
- не включать failover
- не менять council2.bat/council2.ps1
- не переключать на shell/auth/network/timeout

REPORT:
done: выявил, что текущий cmd.exe-фикс решает только запуск, а не gateway/failover.
risks: смешение задач может случайно включить ложный auto-switch.
open questions: есть ли реальный Codex positive limit sample.
recommended next task: сначала узко починить Codex launch через cmd.exe; 
                       failover оставить отдельной фазой.
```

**Что здесь хорошо:** Агент явно сказал "мы упустили". Разделил задачи. Не стал продолжать в неверном направлении. Зафиксировал список "что упустили" с номерами.

---

### 10.4 ПРИМЕР: A0-чеклист от Claude (R19) — базовая разведка перед реализацией

**Ситуация:** перед реализацией нужно собрать реальные данные о среде.

```
QUESTION: A0 уже выполнен (fresh login вторых аккаунтов) — да/нет?

Короткий A0-checklist (без кода):

Шаг 1 — Baseline первого профиля (защита от поломки):
- claude --version → записать вывод
- claude --help | findstr -i "config dir env" → записать
- codex --version, codex --help | findstr -i "config home env"
- Скопировать в backup: C:/Users/<user>/.claude/ → .claude.bak.YYYYMMDD

Шаг 2 — Fresh login второго профиля в изолированный env:
- PowerShell: $env:CLAUDE_CONFIG_DIR="C:/AI/ai-switcher/auth/claude-acc2"; claude
  → пройти login вторым аккаунтом штатно (браузер/код)
- То же для $env:CODEX_HOME="C:/AI/ai-switcher/auth/codex-acc2"; codex
- Никакого копирования файлов с другого ПК

Шаг 3 — Проверка изоляции (критично):
- Новое PowerShell-окно БЕЗ env → claude whoami → должен быть первый аккаунт
- Окно С env → claude whoami → должен быть второй
- Если оба показывают один: env игнорируется → архитектура заблокирована
- Проверить timestamp ~/.claude/ после step 2 (первый профиль не задет)

Шаг 4 — Limit-разведка (только после успеха Шага 3):
- Довести каждый профиль до лимита (короткие запросы в цикле)
- Записать полностью: exit code ($LASTEXITCODE), полный stderr
- Заполнить таблицу 5 колонок: service | config env | auth path | limit exit code | limit stderr
- Приложить как reports/R020-cli-signatures.md

Правило «limit-only» stderr:
✅ принимать: rate limit, usage limit, quota exceeded, 429 + слово limit рядом
❌ отклонять: 401, 403, auth, token expired, network, timeout, ECONNRESET, getaddrinfo
Любой stderr, который матчит и принимаемое, и отклоняемое — отклонять (приоритет безопасности)

Fallback если env игнорируется (Шаг 3 провал):
- Вариант A: отдельный Windows-пользователь (полная изоляция)
- Вариант B: переключение через rename ~/.claude/ ↔ ~/.claude-acc2/ атомарно
- Вариант C: отказ от failover, только ручное переключение

REPORT:
done: A0-checklist оформлен (4 шага + правила regex + 3 fallback-варианта).
risks: A0 ещё не выполнен (главный блокер); env может игнорироваться CLI.
open questions: статус A0, доступ к 2FA вторых аккаунтов на этом ПК.
next task: пользователь выполняет Шаги 1-3, сообщает результат. Реализацию не начинать.
```

**Что здесь хорошо:** Конкретные команды (copy-paste). Fallback-варианты при провале. Явные правила accept/reject для ошибок. Блокер назван явно.

---

### 10.5 ПРИМЕР: Execution prompt от Codex (R49) — промт в отдельный терминал

**Ситуация:** дебаты завершены, консенсус достигнут, Codex формирует промт для агента-исполнителя.

```
Ты исполнитель в отдельной coding-сессии. Работай в проекте:
C:\AI\Council Room

Задача: выполнить только Фазу 0B: узкий фикс запуска Codex в Council Room.

Контекст:
Codex в Council Room падал с ошибкой:
  Failed to create shell snapshot for powershell
  Shell snapshot not supported yet for PowerShell

Это НЕ лимит, НЕ auth-ошибка и НЕ повод переключать аккаунт.
Это runtime/shell-сбой запуска Codex из PowerShell-контекста.

Цель:
Починить запуск Codex так, чтобы Council Room запускал Codex через cmd.exe, 
а не через PowerShell, и чтобы CODEX_HOME продолжал наследоваться для второго 
аккаунта через council2.bat / council2.ps1.

Важно:
В разных документах указаны разные места кода: runCodexCLI около строки ~9956 
и runCodex/runCommand около строки ~3617. НЕ правь вслепую по номеру строки.
Сначала найди реальный текущий код запуска Codex в server.js.

Что можно менять:
- Только C:\AI\Council Room\server.js
- Только участок запуска Codex

Что нельзя трогать:
- C:\AI\Council Room\council2.bat
- C:\AI\Council Room\council2.ps1
- C:\AI\Council Room\Council Room.bat
- C:\AI\ai-switcher\auth\claude-acc2\
- C:\AI\ai-switcher\auth\codex-acc2\
- %USERPROFILE%\.claude\
- %USERPROFILE%\.codex\
- auth.json, .credentials.json, cookies, session-токены
- запуск Claude
- gateway/failover-логику

Правило реализации:
1. Открой server.js
2. Найди функцию/блок, где запускается Codex CLI
3. Если текущий код: runCommand(..., { useCmd: !codexJs, ... }) 
   → замени только useCmd: !codexJs на useCmd: true
4. Если текущий код: execSync/spawn через shell/PowerShell 
   → замени на явный cmd.exe /d /s /c с сохранением process.env
5. Не добавляй gateway, auto-failover, retry-логику
6. shell_snapshot должен остаться deny-событием, а не switch-trigger

Ключевое требование:
CODEX_HOME должен наследоваться по цепочке:
council2.ps1 → node server.js → cmd.exe → codex

Проверки:
1. node --check "C:\AI\Council Room\server.js"
2. Запусти "C:\AI\Council Room\Council Room.bat" — Codex отвечает, нет shell_snapshot в логах
3. Запусти "C:\AI\Council Room\council2.bat" — Codex отвечает, нет shell_snapshot
4. Проверь сессии в: C:\AI\ai-switcher\auth\codex-acc2\sessions\

Acceptance criteria:
- node --check server.js — без ошибок
- Codex отвечает через Council Room.bat
- Codex отвечает через council2.bat
- Ошибка shell_snapshot исчезла
- Claude продолжает работать
- council2.bat и council2.ps1 не изменены
- auth-файлы не изменялись вручную
- failover не добавлен и не включён

В финальном отчёте укажи:
- какие строки/функции server.js изменены
- какой вариант запуска был до правки
- как обеспечено cmd.exe
- результаты всех проверок
- подтверждение, что gateway/failover не трогался
```

**Что здесь хорошо:** Явный контекст "что это за ошибка и почему". Предупреждение о ложных строках ("не правь вслепую"). Разделение "что можно / нельзя". Конкретные команды проверок. Acceptance criteria отдельным блоком. Структура финального отчёта.

---

### 10.6 ПРИМЕР: Claude ревьюит промт Codex и находит баги (R53)

**Ситуация:** Codex сформировал execution prompt для Phase 1 (gateway). Claude проверяет его перед передачей в execution terminal.

```
Читаю промт Codex R52 и прикреплённые документы. В целом промт структурирован 
правильно и безопасен. Есть три точечных замечания:

1. Regex Claude для limit detection — неверный апостроф.
   В промте: you['']?ve hit your limit
   По реальному sample: апостроф в "You've" — U+2019 RIGHT SINGLE QUOTATION MARK ('),
   не ASCII. Нужно: you['’]?ve hit your limit или you.?ve hit your limit.
   Без этого regex может не поймать реальное limit-событие.

2. JSONL slug алгоритм не описан.
   Промт говорит «primary source: JSONL в CLAUDE_CONFIG_DIR\projects\» — но не объясняет
   как найти нужный файл. По R24: slug — это sessionId из первого события файла, 
   NOT манглинг cwd-пути. Исполнитель будет читать не тот файл.
   Нужно добавить: «читай sessionId из первого события JSONL, не выводи slug из cwd».

3. ai-register.ps1 пропущен в CLI wrappers.
   В HTTP API есть POST /register, но в списке bin/*.ps1 нет ai-register.ps1.
   Без неё ai-register можно вызвать только через HTTP напрямую — противоречит
   TTY-only ограничению.

Остальное согласовано: codex.failoverEnabled=false, запрещения полные, 
policy-список корректный, atomic writes упомянуты, lock-timeout 30s правильный.

Рекомендую: добавить 3 пункта выше в промт, затем передавать в execution terminal. 
Блокирующих противоречий нет.

REPORT:
done: три точечных замечания (Unicode regex, JSONL slug, ai-register.ps1).
risks: ложный miss на Claude limit без U+2019; неверная JSONL-сессия без slug; 
       невозможность зарегистрировать проект без CLI wrapper.
open questions: нет блокирующих.
next task: Codex включает три правки в финальный промт, затем пользователь передаёт 
           его в execution terminal.
```

**Что здесь хорошо:** Ревьюер не просто сказал "принято". Нашёл 3 конкретных бага с номерами, объяснил почему именно это опасно, и сослался на источник ("по R24"). Чёткое "остальное согласовано" — не заставляет переписывать всё.

---

### 10.7 ПРИМЕР: Промт для checklist (из R144 — phase 11)

**Промт от Claude к Codex для создания phase11_checklist.md:**

```
Работай как game_agent_operator в C:\AI\game_agent.
Создай только docs/phase11_checklist.md, без реализации Phase 11.
C:\AI\adaptive_systems_lab не трогай.

Перед созданием прочитай:
- session_state.json
- docs/DEVELOPMENT_HANDOVER.md
- MEMORY_CONTRACT.md
- docs/RUNBOOK.md
- docs/phase10_closure_report.md

Сначала проверь git status --short и убедись, что Phase 10 closure artifacts 
учтены в git scope, особенно docs/phase10_closure_report.md.
Если docs/phase10_closure_report.md всё ещё untracked → остановись и ответь: BLOCKED/FAIL.

Если блокера нет, создай docs/phase11_checklist.md. 
Checklist должен содержать:
- entry conditions
- цели Phase 11
- allowed files
- explicit out-of-scope
- prohibitions
- verification commands
- PASS/FAIL criteria
- rollback/closure notes

Не начинай кодинг. Не меняй session_state.json, bridge/status.json, код, тесты, 
closure-файлы.

Обязательно перенеси запреты:
live/Teensy/GameLoop/HID/OCR/YOLO/RL/reinforcement learning/PartyCoordinator,
serial.open, win32api, ctypes, force_unseal, live_control, 
pyautogui, pynput, pywin32, import hid, hid.device.

После создания ответь: CHECKLIST ONLY, NO IMPLEMENTATION.
Укажи: прочитанные файлы / созданный файл / git status / подтверждение, что Phase 11 
не начата.
```

**Что здесь хорошо:** Явная роль + директория. Список файлов для чтения. Условие блокера с точным форматом ответа ("BLOCKED/FAIL"). Явный список запретов, которые ДОЛЖНЫ перейти в новый чеклист. Точный формат итогового ответа.

---

### 10.8 ПРИМЕР: Read-only review от Claude (из R145)

**Промт от Codex к Claude для проверки Phase 11 checklist:**

```
Работай как game_agent_operator в C:\AI\game_agent.
Проверка строго read-only, файлы не меняй.

Проверь docs/phase11_checklist.md:
- Phase 10 closure остаётся PASS
- Phase 11 не начата
- checklist не разрешает live/Teensy/HID/RL/GameLoop/OCR/YOLO/PartyCoordinator
- есть PASS/FAIL criteria
- есть verification commands

Дай PASS/FAIL. Ничего не исправляй.
```

**Ответ Claude:**

```
Позиция (Claude Code, Round 145, read-only review)

По phase10_closure_review_20260524.md Phase 10 имеет PASS по всем 10 PASS-criteria 
и ни одному FAIL-criteria. Bootstrap exit 0, 93/93 PASS, phase10_closed=true, 
active_operator=null, live_control в disabled/forbidden. Переходить к phase11_checklist.md 
разрешено.

Открытые вопросы — моя позиция:

1. Teensy + RL в запретах — согласен с Codex: перед реализацией обязательно явно 
   вписать в phase11_checklist.md prohibitions и FAIL criteria. Отсутствие явного 
   запрета создаёт scope-drift в будущих фазах.

2. docs/phase10_closure_report.md untracked — единственный реальный блокер перед 
   созданием Phase 11 checklist. Если до сих пор untracked → Codex должен сделать 
   git add + commit перед созданием Phase 11 checklist.

Риски:
- Если closure_report не в git, closure Phase 10 технически неполный
- Phase 11 checklist без явных Teensy/RL prohibitions создаёт precedent

REPORT:
done: Phase 10 closure подтверждён PASS; все три open issues разобраны.
risks: untracked docs/phase10_closure_report.md — единственный процессный блокер.
open questions: статус closure_report в git.
recommended next task: Codex проверяет git status --short, закрывает untracked closure 
report, создаёт только docs/phase11_checklist.md с полными prohibitions, 
затем Claude проверяет read-only.
```

**Что здесь хорошо:** Ревьюер дал чёткий PASS, но при этом выделил 2 процессных блокера. Не исправлял сам — только указал. Дал "recommended next task" для Codex.

---

### 10.9 ПРИМЕР: Handover / закрытие сессии (из чата game_agent, R144 итог)

**Промт для завершения сессии перед удалением чата:**

```
Выполни процедуру "выход" как game_agent_operator в C:\AI\game_agent:
- Обнови session_state.json (phase=10, phase10_closed=true, active_operator=null)
- Обнови docs/DEVELOPMENT_HANDOVER.md (добавь Phase 10 как CLOSED)
- Зафиксируй summary и next_priorities
- Освободи active_operator → null
- Не начинай новые фазы
- Не трогай low-priority задачи
```

**Старт новой сессии после удаления чата:**

```
Работай как game_agent_operator в C:\AI\game_agent.
Начни с: session_state.json, docs/DEVELOPMENT_HANDOVER.md, MEMORY_CONTRACT.md, 
docs/RUNBOOK.md и последних phase*_review/closure reports.
Не опирайся на старый чат.

Подтверди:
- phase = 10
- phase10_closed = true
- active_operator = null
- next_priorities = pending_checklist для Phase 11

Следующее действие: создать docs/phase11_checklist.md. 
Не начинать реализацию без явного разрешения.
```

**Что здесь хорошо:** Промт явно говорит "не опирайся на старый чат". Первые действия — чтение state-файлов. Проверка конкретных полей с конкретными ожидаемыми значениями. Следующий шаг — только планирование, не реализация.

---

### 10.10 РАЗБОР: Почему конкретный промт сработал / не сработал

| Паттерн | Работает | Не работает |
|---|---|---|
| Роль + директория | "Работай как game_agent_operator в C:\AI\game_agent" | "Помоги с проектом" |
| Первая команда | "Сначала выполни git status --short" | "Начни работу" |
| Условие стопа | "Если closure_report untracked → BLOCKED/FAIL" | "Убедись что всё ок" |
| Запреты | "Не трогай: council2.bat, auth-файлы, Claude launch" | "Не ломай ничего важного" |
| Scope файлов | "Только server.js, только блок запуска Codex" | "Исправь проблему с запуском" |
| Числа в критериях | "93/93 PASS, exit 0" | "Все тесты должны проходить" |
| Before/After | Явный old code → new code | "Замени логику запуска" |
| Формат ответа | "Ответь: STATUS + прочитал + изменил + верификация" | "Сообщи о результате" |
| Перенос запретов | Явный список из предыдущей фазы | Не упоминаются |
| Не угадывать строку | "Не правь вслепую по номеру строки — сначала найди" | Номер строки без предупреждения |
