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

**Это АВТОМАТИЧЕСКАЯ генерация tasks.md на основе дизайн-артефактов!**

**Входные файлы:**
- `plan.md` - технический план (ОБЯЗАТЕЛЬНО)
- `spec.md` - спецификация с user stories P1, P2, P3... (ОБЯЗАТЕЛЬНО)
- `data-model.md` (опционально) - сущности
- `contracts/` (опционально) - API контракты
- `research.md` (опционально) - технические решения
- `.specify/templates/tasks-template.md` - ШАБЛОН для генерации

**Что происходит:**

1. **Подготовка:**
   - Запускает `.specify/scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks`
   - Получает FEATURE_DIR и список доступных документов
   - Загружает все дизайн-документы

2. **Анализ User Stories из spec.md:**
   ```markdown
   spec.md содержит:
   - P1 (высокий приоритет): User Story 1 - Регистрация пользователей
   - P2 (средний): User Story 2 - Аутентификация
   - P3 (низкий): User Story 3 - Профиль пользователя
   ```

3. **Извлечение сущностей из data-model.md:**
   ```markdown
   User, Session, Profile → какая story их использует?
   ```

4. **Извлечение эндпоинтов из contracts/:**
   ```yaml
   /api/users POST → User Story 1
   /api/auth/login POST → User Story 2
   /api/profile GET → User Story 3
   ```

5. **Генерация tasks.md по фазам:**

```markdown
## Phase 0: Planning (автоматически добавляется)
- [ ] P001 Анализ задач и определение необходимых агентов
- [ ] P002 Создание недостающих агентов через meta-agent-v3
- [ ] P003 Назначение исполнителей (MAIN/существующие/новые агенты)
- [ ] P004 Решение исследовательских задач

## Phase 1: Setup
- [ ] T001 Создать структуру проекта
- [ ] T002 Инициализировать Node.js с Next.js
- [ ] T003 [P] Настроить линтеры и форматтеры

## Phase 2: Foundational (блокирующие зависимости)
- [ ] T004 Настроить БД схему и миграции
- [ ] T005 [P] Реализовать auth middleware
- [ ] T006 [P] Настроить API роутинг

## Phase 3: User Story 1 - Регистрация (P1) MVP
**Goal**: Пользователь может зарегистрироваться в системе
**Independent Test**: Создать юзера через POST /api/users

### Implementation for User Story 1
- [ ] T007 [P] [US1] Create User model in src/models/user.ts
- [ ] T008 [US1] Implement UserService in src/services/user.ts
- [ ] T009 [US1] Create POST /api/users endpoint in src/app/api/users/route.ts
- [ ] T010 [US1] Add validation and error handling

## Phase 4: User Story 2 - Аутентификация (P2)
**Goal**: Пользователь может войти в систему
**Independent Test**: Аутентификация через POST /api/auth/login

### Implementation for User Story 2
- [ ] T011 [P] [US2] Create Session model in src/models/session.ts
- [ ] T012 [US2] Implement AuthService in src/services/auth.ts
- [ ] T013 [US2] Create POST /api/auth/login endpoint

## Phase 5: User Story 3 - Профиль (P3)
...

## Phase N: Polish & Cross-Cutting Concerns
- [ ] T050 [P] Обновить документацию
- [ ] T051 Рефакторинг кода
```

6. **Помечает параллельные задачи [P]:**
   - Разные файлы + нет зависимостей = `[P]`
   - T007, T008 НЕ параллельны (T008 зависит от T007)
   - T007, T011 параллельны (разные stories, разные файлы)

7. **Создаёт граф зависимостей:**
```markdown
## Dependencies & Execution Order

### Phase Dependencies
- Setup (Phase 1): Без зависимостей
- Foundational (Phase 2): Зависит от Setup - БЛОКИРУЕТ все stories
- User Stories (Phase 3+): Зависят от Foundational
  - US1, US2, US3 могут выполняться параллельно

### Parallel Opportunities
- После Foundational: все stories параллельно
- Внутри story: все модели с [P] параллельно
```

**Выходной файл:**
- `tasks.md` - упорядоченный список задач с:
  - Task IDs (T001, T002...)
  - Story labels ([US1], [US2], [US3])
  - Parallel markers ([P])
  - Точные пути к файлам
  - Граф зависимостей

**ВАЖНО:** tasks.md генерируется ИИ АВТОМАТИЧЕСКИ, НО:
- Основывается на шаблоне `.specify/templates/tasks-template.md`
- Использует данные из `plan.md` и `spec.md`
- Может быть создан вручную пользователем, если нужно

---

#### Шаг 3: Выполнение (`/speckit.implement`)

**Входные файлы:**
- `tasks.md` - список задач (ОБЯЗАТЕЛЬНО)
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

**В этом варианте tasks.md НЕ создаётся** - используется только TodoWrite для UI

---

## Создание tasks.md: Три способа

### 1. Автоматически через `/speckit.tasks` (РЕКОМЕНДУЕТСЯ)

```bash
# Шаг 1: Создать spec.md и plan.md
/speckit.specify "Описание фичи"
/speckit.plan

# Шаг 2: Сгенерировать tasks.md автоматически
/speckit.tasks
```

**ИИ создаёт tasks.md на основе:**
- User stories из `spec.md` (P1, P2, P3...)
- Архитектуры из `plan.md`
- Сущностей из `data-model.md`
- API из `contracts/`

**Преимущества:**
- Структурированный подход
- Граф зависимостей автоматически
- Задачи организованы по user stories
- Готов к incremental delivery

### 2. Вручную пользователем

Пользователь может создать `tasks.md` самостоятельно:

```markdown
# Tasks: My Feature

## Phase 1: Setup
- [ ] T001 Create project structure
- [ ] T002 Install dependencies

## Phase 2: Implementation
- [ ] T003 [P] Create User model in src/models/user.ts
- [ ] T004 [P] Create Auth service in src/services/auth.ts
- [ ] T005 Create API endpoint in src/api/users.ts
```

**Требования к формату:**
- `- [ ]` - чекбокс (обязательно)
- `[T001]` - Task ID (обязательно)
- `[P]` - parallel marker (опционально)
- `[US1]` - story label (опционально)
- Точный путь к файлу в описании

**Затем запустить:**
```bash
/speckit.implement
```

### 3. Частично вручную, частично ИИ

Можно создать базовый tasks.md вручную, а затем попросить ИИ дополнить:

```
Пользователь: "У меня есть tasks.md с базовыми задачами.
Добавь задачи для реализации User Story 2"

ИИ:
- Читает существующий tasks.md
- Анализирует User Story 2 из spec.md
- Добавляет новые задачи в правильном формате
- Обновляет граф зависимостей
```

---

## TodoWrite vs tasks.md

### TodoWrite (UI для текущей сессии)

**Что это:**
- Встроенный инструмент Claude Code
- UI-компонент для отображения прогресса
- Временный чек-лист высокого уровня

**Когда используется:**
- В Main Pattern (без tasks.md)
- В Health Workflows для фаз
- Для отображения прогресса в реальном времени

**Пример:**
```typescript
TodoWrite({
  todos: [
    { content: "Create User model", status: "completed", activeForm: "Creating User model" },
    { content: "Create Auth service", status: "in_progress", activeForm: "Creating Auth service" },
    { content: "Create API endpoint", status: "pending", activeForm: "Creating API endpoint" }
  ]
})
```

**Отображается в UI:**
```
✅ Create User model
🔄 Create Auth service (Creating Auth service...)
⏳ Create API endpoint
```

### tasks.md (постоянный файл проекта)

**Что это:**
- Markdown файл в репозитории
- Детальный план реализации фичи
- Организован по user stories
- Коммитится в git

**Когда используется:**
- В SpecKit workflow (`/speckit.tasks` → `/speckit.implement`)
- Для крупных фич с несколькими user stories
- Когда нужен incremental delivery

**Пример:**
```markdown
## Phase 3: User Story 1 - Registration (P1)

**Goal**: User can register in the system
**Independent Test**: Create user via POST /api/users

- [ ] T007 [P] [US1] Create User model in src/models/user.ts
- [ ] T008 [US1] Create UserService in src/services/user.ts
- [ ] T009 [US1] Create POST /api/users endpoint in src/app/api/users/route.ts
```

**Обновляется после каждой задачи:**
```markdown
- [X] T007 [P] [US1] Create User model in src/models/user.ts
  → Artifacts: [user.ts](src/models/user.ts), [user.schema.ts](src/schemas/user.schema.ts)
```

### Сравнение

| Аспект | TodoWrite | tasks.md |
|--------|-----------|----------|
| **Тип** | UI-компонент | Markdown файл |
| **Где** | Интерфейс Claude Code | Репозиторий проекта |
| **Lifetime** | Текущая сессия | Постоянно (git) |
| **Детализация** | Высокий уровень | Детальные задачи |
| **Обновление** | Real-time в UI | После каждой задачи + commit |
| **Формат** | JSON для TodoWrite tool | Markdown checklist |
| **Использование** | Main Pattern (95%) | SpecKit workflow |
| **Пример задачи** | "Implement authentication" | "Create AuthService in src/services/auth.ts" |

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

**TodoWrite в Health Workflows:**

```typescript
// bug-orchestrator создаёт TodoWrite для фаз:
TodoWrite({
  todos: [
    { content: "Phase 0: Pre-flight validation", status: "completed", activeForm: "..." },
    { content: "Phase 1: Bug detection", status: "in_progress", activeForm: "Detecting bugs" },
    { content: "Phase 2: Bug fixing - Critical", status: "pending", activeForm: "..." },
    { content: "Phase 3: Bug fixing - High", status: "pending", activeForm: "..." },
    { content: "Phase 4: Verification", status: "pending", activeForm: "..." }
  ]
})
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
│   │   └── format-todo-list/     # Форматирование для TodoWrite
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
├── .specify/                      # SpecKit framework
│   ├── memory/
│   │   └── constitution.md
│   ├── templates/
│   │   └── tasks-template.md     # ⭐ ШАБЛОН для генерации tasks.md
│   └── scripts/bash/
│       ├── check-prerequisites.sh
│       ├── setup-plan.sh
│       └── update-agent-context.sh
│
├── specs/                         # Feature specifications (per feature)
│   └── [###-feature-name]/
│       ├── spec.md               # User stories с приоритетами
│       ├── plan.md               # Технический план
│       ├── tasks.md              # ⭐ ГЕНЕРИРУЕТСЯ /speckit.tasks
│       ├── research.md           # Технические решения
│       ├── data-model.md         # Модель данных
│       ├── quickstart.md         # Сценарии тестирования
│       └── contracts/            # API контракты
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
└── CLAUDE.md                      # ⭐ ГЛАВНЫЙ файл - правила оркестрации
```

---

## Резюме: Создание и использование tasks.md

### Как tasks.md создаётся?

**1. Автоматически (РЕКОМЕНДУЕТСЯ):**
```bash
/speckit.tasks
```
- ИИ читает `plan.md`, `spec.md`, `data-model.md`, `contracts/`
- Использует шаблон `.specify/templates/tasks-template.md`
- Генерирует tasks.md с:
  - Задачами, организованными по user stories
  - Task IDs, story labels, parallel markers
  - Точными путями к файлам
  - Графом зависимостей

**2. Вручную:**
- Пользователь создаёт tasks.md самостоятельно
- Следует формату: `- [ ] [T001] [P?] [US1?] Description with path/to/file.ts`
- Затем запускает `/speckit.implement`

**3. Смешанно:**
- Базовый tasks.md вручную
- ИИ дополняет по запросу

### Когда tasks.md используется?

- **В SpecKit workflow** - для крупных фич с user stories
- **Для incremental delivery** - каждая story = отдельный деплой
- **Для параллельной работы** - несколько разработчиков

### Когда tasks.md НЕ нужен?

- Простые задачи без SpecKit
- Используется только TodoWrite для UI
- Health workflows (используют plan files вместо tasks.md)

### TodoWrite vs tasks.md

| | TodoWrite | tasks.md |
|-|-----------|----------|
| **Создаётся** | ИИ в коде через tool | `/speckit.tasks` ИЛИ вручную |
| **Где** | UI Claude Code | Файл в репозитории |
| **Формат** | JSON → UI чек-лист | Markdown checklist |
| **Lifetime** | Сессия | Постоянно (git) |
| **Когда** | Main Pattern, Health | SpecKit workflow |

**Главная идея:**
- **tasks.md** = постоянный детальный план фичи (файл в git)
- **TodoWrite** = временный UI для отслеживания прогресса (UI в сессии)
