# Механика работы: от задачи до выполнения

## Два основных паттерна

### 🎯 Main Pattern (95% случаев)
**Для:** разработка фичей, багфиксы, рефакторинг

### 🔧 Health Workflows (5% случаев)
**Для:** автоматизированные проверки через `/health-*` команды

---

## Main Pattern: Разработка фичей

### Вариант 1: Полный цикл через SpecKit

```
Пользователь → Задача → /speckit.plan → /speckit.tasks → /speckit.implement
```

#### Шаг 1: Планирование (`/speckit.plan`)

**Входные файлы:**
- `.specify/memory/constitution.md` - принципы проекта
- `spec.md` - спецификация фичи (создаётся командой `/speckit.specify`)

**Что происходит:**
1. Читает спецификацию фичи из `spec.md`
2. Читает конституцию проекта
3. Запускает `.specify/scripts/bash/setup-plan.sh` для создания структуры
4. **Phase 0: Research** - исследует неясные технические решения
   - Создаёт `research.md` с решениями по технологиям
   - Простые вопросы: решает сразу через WebSearch, Context7, Supabase docs
   - Сложные вопросы: создаёт промпт в `research/`, пользователь запускает deepresearch
5. **Phase 1: Design** - проектирует архитектуру
   - Создаёт `data-model.md` (сущности, связи, валидация)
   - Создаёт `contracts/` (OpenAPI/GraphQL схемы API)
   - Создаёт `quickstart.md` (сценарии интеграции)
   - Обновляет `.claude/memory/agent-context.md` через скрипт

**Выходные файлы:**
- `plan.md` - технический план
- `research.md` - технические решения
- `data-model.md` - модель данных
- `contracts/*.yaml` - API контракты
- `quickstart.md` - сценарии тестирования
- `.claude/memory/agent-context.md` - обновлённый контекст для агентов

---

#### Шаг 2: Генерация задач (`/speckit.tasks`)

**Входные файлы:**
- `plan.md` - технический план
- `spec.md` - спецификация с user stories (P1, P2, P3...)
- `data-model.md` (опционально)
- `contracts/` (опционально)
- `research.md` (опционально)
- `.specify/templates/tasks-template.md` - шаблон

**Что происходит:**
1. Запускает `.specify/scripts/bash/check-prerequisites.sh` для проверки
2. Загружает дизайн-документы из FEATURE_DIR
3. Анализирует user stories из `spec.md` (P1, P2, P3...)
4. Создаёт фазы реализации:
   - **Phase 1: Setup** - инициализация проекта
   - **Phase 2: Foundational** - блокирующие зависимости для всех stories
   - **Phase 3+: User Stories** - по одной фазе на каждую story (в порядке приоритета)
   - **Final Phase: Polish** - кросс-функциональные улучшения
5. Для каждой story генерирует задачи:
   - Тесты (если запрошены TDD)
   - Модели (из data-model.md)
   - Сервисы (бизнес-логика)
   - Эндпоинты/UI (из contracts/)
6. Помечает параллельные задачи тегом `[P]`
7. Генерирует граф зависимостей между stories

**Формат задачи:**
```
- [ ] [T001] [P?] [US1?] Описание задачи в путь/к/файлу.ts
      └─┬─┘ └┬┘ └┬┘ └─────────┬─────────────────────┘
        │    │   │            └─ Описание с точным путём
        │    │   └─ Story label (US1, US2...) - только для фазы user story
        │    └─ [P] если параллельна (разные файлы, нет зависимостей)
        └─ Task ID (T001, T002...)
```

**Выходные файлы:**
- `tasks.md` - упорядоченный список задач с зависимостями

---

#### Шаг 3: Выполнение (`/speckit.implement`)

**Входные файлы:**
- `tasks.md` - список задач
- `plan.md` - технический план
- `data-model.md`, `contracts/`, `research.md` - дизайн-документы
- `.claude/agents/` - каталог специализированных агентов

**Что происходит:**

##### **Phase 0: Planning** (автоматически, перед реализацией)

1. **Task Analysis** - анализирует все задачи
   - Определяет какие агенты нужны
   - Классифицирует: MAIN (тривиальные), существующие агенты, новые агенты

2. **Agent Creation** (если нужны новые)
   - Запускает N вызовов `meta-agent-v3` в одном сообщении
   - Каждый вызов создаёт одного агента
   - Просит пользователя перезапустить claude-code
   - После перезапуска проверяет что агенты созданы

3. **Executor Assignment** - назначает исполнителя каждой задаче
   - `[EXECUTOR: MAIN]` - только для тривиальных (1-2 строки, импорты)
   - `[EXECUTOR: existing-agent]` - если 100% совпадение возможностей
   - `[EXECUTOR: specific-agent]` - для всех остальных задач
   - Добавляет маркеры `[SEQUENTIAL]` или `[PARALLEL-GROUP-X]`

4. **Research Resolution** - решает исследовательские вопросы
   - Простые: решает инструментами агента
   - Сложные: создаёт промпт в `research/`, ждёт deepresearch от пользователя

**Выход:** Обновлённый `tasks.md` с аннотациями исполнителей

##### **Phase 1+: Execution Loop** (для каждой задачи)

```
ДЛЯ КАЖДОЙ ЗАДАЧИ:
1. Читает описание задачи из tasks.md
2. ✅ UPDATE TODO: Помечает задачу `in_progress` в TodoWrite

3. 🔍 GATHER CONTEXT (ОБЯЗАТЕЛЬНО):
   - Читает существующий код в связанных файлах
   - Ищет похожие паттерны в кодовой базе (Grep, Glob)
   - Проверяет документацию (spec.md, plan.md, research.md)
   - Смотрит недавние коммиты в затронутых областях
   - Понимает зависимости и точки интеграции

4. 🎯 EXECUTE (в зависимости от EXECUTOR):

   A. [EXECUTOR: MAIN] - выполнить напрямую (только тривиальное):
      - Использует Edit/Write для 1-2 строчных правок
      - Добавляет импорты
      - Устанавливает одну зависимость

   B. [EXECUTOR: subagent-name] - делегировать:
      - Запускает Task tool с subagent_type
      - Передаёт ПОЛНЫЙ контекст:
        * Фрагменты кода из шага 3
        * Пути к файлам
        * Найденные паттерны
        * Критерии валидации
      - Даёт точные инструкции что должно быть на выходе

5. ✔️ VERIFY (НИКОГДА НЕ ПРОПУСКАТЬ):
   - Читает ВСЕ изменённые файлы (Read tool)
   - Запускает type-check (npm run type-check / tsc)
   - Проверяет регрессии (нет поломанного кода)

6. 🔄 ACCEPT/REJECT:
   - Успех? → переход к шагу 7
   - Провал? → Пере-делегирование с исправлениями и ошибками, возврат к шагу 4

7. ✅ UPDATE TODO: Помечает задачу `completed` в TodoWrite

8. 📝 UPDATE tasks.md:
   - Помечает задачу [X]
   - Добавляет артефакты: `→ Artifacts: [file1](path), [file2](path)`

9. 💾 COMMIT: Запускает `/push patch` (коммит + пуш изменений)

10. ➡️ NEXT TASK: Переход к следующей невыполненной задаче
```

**Критические правила:**
- ⛔ НИКОГДА не пропускать верификацию
- ⛔ НИКОГДА не продолжать если задача провалилась
- ⛔ НИКОГДА не батчить коммиты (1 задача = 1 коммит)
- ⚠️ ОДНА задача `in_progress` в один момент времени (атомарное выполнение)
- ⚠️ **Правило атомарности**: 1 Задача = 1 Вызов Агента
  - Параллельные задачи: N вызовов Task в одном сообщении
  - Последовательные: 1 вызов → ждать завершения → следующий

**Ключевые агенты** (из `.claude/agents/`):
- `fullstack-nextjs-specialist` - фуллстек разработка
- `database-architect` - схемы БД, миграции, RLS
- `api-builder` - tRPC роутеры, middleware
- `typescript-types-specialist` - типы, интерфейсы, Zod схемы
- `test-writer` - юнит-тесты (Vitest)
- `integration-tester` - интеграционные тесты

---

### Вариант 2: Прямая задача (без SpecKit)

Если пользователь ставит простую задачу напрямую:

```
Пользователь: "Добавь темную тему в settings"

Агент:
1. 🔍 GATHER CONTEXT:
   - Читает существующий код settings
   - Ищет паттерны темизации в проекте
   - Проверяет конвенции в CLAUDE.md

2. 📋 CREATE TODO LIST (TodoWrite):
   - "Create dark mode toggle component"
   - "Add dark mode state management"
   - "Update components for theme switching"

3. 🎯 DELEGATE or EXECUTE:
   - Если сложная: делегирует nextjs-ui-designer
   - Если простая: выполняет напрямую

4. ✔️ VERIFY каждую задачу после выполнения

5. 💾 COMMIT: /push patch после завершения
```

**Опирается на файлы:**
- `CLAUDE.md` - правила оркестрации (ГЛАВНЫЙ файл)
- `.claude/agents/` - специализированные агенты
- `.claude/memory/agent-context.md` - контекст проекта для агентов

---

## Health Workflows Pattern (5% случаев)

### Команды: `/health-bugs`, `/health-security`, `/health-cleanup`, `/health-deps`

#### Архитектура (трёхуровневая)

```
User → Slash Command → L1 Orchestrator → Workers
        (main)           (subagent)        (subagents)
```

**Уровни:**
1. **Slash Command** (`.claude/commands/health-*.md`) - главный координатор
2. **L1 Orchestrator** (`.claude/agents/health/orchestrators/`) - создаёт планы, валидирует
3. **Workers** (`.claude/agents/health/workers/`) - выполняют работу

#### Пример: `/health-bugs`

**Входные файлы:**
- `.claude/commands/health-bugs.md` - инструкции для команды
- `.claude/agents/health/orchestrators/bug-orchestrator.md` - логика координации
- `.claude/agents/health/workers/bug-hunter.md` - обнаружение багов
- `.claude/agents/health/workers/bug-fixer.md` - исправление багов

**Процесс:**

```
1. User runs: /health-bugs
   ↓
2. Slash Command → Task tool → bug-orchestrator (Phase: detection)
   ↓
3. bug-orchestrator:
   - Создаёт план: .tmp/current/plans/.bug-detection-plan.json
   - Возвращает управление
   ↓
4. Command читает plan file
   - Видит nextAgent: "bug-hunter"
   ↓
5. Command → Task tool → bug-hunter
   ↓
6. bug-hunter:
   - Читает план из .tmp/current/plans/.bug-detection-plan.json
   - Сканирует код, находит баги
   - Генерирует отчёт: .tmp/current/reports/bug-hunting-report.md
   - Логирует изменения: .tmp/current/changes/.bug-changes.json
   - Возвращает управление
   ↓
7. Command → Task tool → bug-orchestrator (Phase: validation)
   ↓
8. bug-orchestrator:
   - Читает отчёт bug-hunter
   - Валидирует через Quality Gates:
     * Report exists and well-formed ✓
     * Type-check passes ✓
     * Build passes ✓
   - Создаёт план для фиксов: .tmp/current/plans/.bug-fixing-critical-plan.json
   - Возвращает управление
   ↓
9. Command → Task tool → bug-fixer
   ↓
10. bug-fixer:
    - Читает план, фиксит critical баги
    - Обновляет changes log
    - Возвращает управление
    ↓
11. Повторяется для high, medium, low приоритетов
    ↓
12. Финальная верификация и отчёт
```

**Ключевые файлы:**

**Plan Files** (`.tmp/current/plans/`):
```json
{
  "workflow": "bug-management",
  "phase": "detection",
  "config": {
    "priority": "all",
    "severity": "critical"
  },
  "validation": {
    "required": ["report-exists", "type-check", "build"],
    "optional": ["tests-pass"]
  },
  "nextAgent": "bug-hunter"
}
```

**Changes Log** (`.tmp/current/changes/`):
```json
{
  "phase": "bug-fixing",
  "timestamp": "2025-01-10T14:30:00Z",
  "files_modified": [
    {
      "path": "src/components/Button.tsx",
      "backup": ".tmp/current/backups/Button.tsx.backup"
    }
  ],
  "files_created": ["src/utils/newHelper.ts"],
  "commands_executed": ["npm install lodash"]
}
```

**Reports** (`.tmp/current/reports/`, потом архивируются в `docs/reports/`):
- bug-hunting-report.md
- security-audit.md
- dead-code-report.md

**Quality Gates:**
- Блокирующие: report exists, type-check, build
- Не блокирующие: tests, lint

**Критические правила:**
- ⛔ Orchestrator НЕ может использовать Task tool (только plan files)
- ⛔ Worker НЕ может вызывать других агентов
- ✅ Всегда валидировать через Quality Gates
- ✅ Логировать все изменения для rollback
- ✅ Максимум 3 итерации, чтобы избежать бесконечных циклов

---

## Основные правила CLAUDE.md

**1. GATHER FULL CONTEXT FIRST (ОБЯЗАТЕЛЬНО)**
- Читать существующий код
- Искать похожие паттерны
- Проверять документацию
- Смотреть недавние коммиты
- Понимать зависимости

**2. DELEGATE TO SUBAGENTS**
- Передавать полный контекст
- Указывать точные критерии валидации
- ВСЕГДА верифицировать результаты
- Пере-делегировать при ошибках

**3. EXECUTE DIRECTLY (МИНИМАЛЬНО)**
Только для:
- Одна зависимость
- Одна строка фикса
- Простой импорт
- Минимальное изменение конфига

**4. TRACK PROGRESS**
- TodoWrite в начале задачи
- `in_progress` ПЕРЕД началом
- `completed` ПОСЛЕ верификации

**5. COMMIT STRATEGY**
`/push patch` после КАЖДОЙ завершённой задачи

**6. ATOMICITY RULE (КРИТИЧНО)**
**1 Задача = 1 Вызов Агента**
- Параллельные: N Task calls в одном сообщении
- Последовательные: 1 call → wait → next call

---

## Структура файлов проекта

```
.
├── .claude/
│   ├── agents/                    # Специализированные агенты
│   │   ├── health/
│   │   │   ├── orchestrators/    # bug-orchestrator, security-orchestrator
│   │   │   └── workers/          # bug-hunter, bug-fixer, security-scanner
│   │   ├── fullstack/            # fullstack-nextjs-specialist
│   │   └── ...
│   ├── commands/                  # Slash commands
│   │   ├── speckit.plan.md
│   │   ├── speckit.tasks.md
│   │   ├── speckit.implement.md
│   │   └── health-*.md
│   ├── skills/                    # Reusable utilities
│   │   ├── run-quality-gate/
│   │   ├── validate-plan-file/
│   │   └── ...
│   └── memory/
│       ├── agent-context.md       # Контекст проекта для агентов
│       └── constitution.md        # Принципы проекта
│
├── .tmp/                          # Temporary orchestration files (git ignored)
│   ├── current/
│   │   ├── plans/                # Plan files для workers
│   │   ├── reports/              # Temporary reports
│   │   ├── changes/              # Changes logs для rollback
│   │   └── backups/              # File backups
│   └── archive/                  # Исторические запуски (auto-cleanup > 7 days)
│
├── docs/
│   ├── reports/                   # Permanent reports
│   │   └── health/
│   │       └── 2025-01/
│   │           ├── bug-report.md
│   │           └── security-audit.md
│   └── Agents Ecosystem/
│       ├── AGENT-ORCHESTRATION.md
│       └── ARCHITECTURE.md
│
├── .specify/                      # SpecKit framework
│   ├── memory/
│   │   └── constitution.md
│   ├── templates/
│   │   └── tasks-template.md
│   └── scripts/bash/
│       ├── check-prerequisites.sh
│       ├── setup-plan.sh
│       └── update-agent-context.sh
│
└── CLAUDE.md                      # ⭐ ГЛАВНЫЙ файл - правила оркестрации
```

---

## Резюме: Что происходит когда пользователь ставит задачу?

### Сценарий 1: Сложная фича (через SpecKit)

```
1. /speckit.specify - создать spec.md из описания
2. /speckit.plan - спланировать архитектуру → plan.md, data-model.md, contracts/
3. /speckit.tasks - создать tasks.md из плана
4. /speckit.implement - выполнить tasks.md пошагово
   └─ Planning Phase → создать/назначить агентов
   └─ Execution Loop → для каждой задачи: context → delegate → verify → commit
```

### Сценарий 2: Простая задача

```
1. Читаю CLAUDE.md и контекст
2. Создаю TodoWrite список
3. Gather context для каждой todo
4. Delegate to subagent ИЛИ execute directly (если тривиальная)
5. Verify результаты
6. Commit через /push patch
```

### Сценарий 3: Health workflow

```
1. /health-bugs
2. Command → bug-orchestrator → план
3. Command → bug-hunter → отчёт
4. Command → bug-orchestrator → валидация
5. Command → bug-fixer → фикс
6. Повтор для разных приоритетов
7. Финальный отчёт
```

**Главные файлы на которые опирается система:**
- `CLAUDE.md` - правила оркестрации (95% случаев)
- `docs/Agents Ecosystem/AGENT-ORCHESTRATION.md` - health workflows (5% случаев)
- `.claude/agents/` - специализированные агенты
- `.claude/memory/agent-context.md` - контекст проекта
- `.specify/memory/constitution.md` - принципы проекта
