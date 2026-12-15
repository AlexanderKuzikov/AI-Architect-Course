# Модуль 21 — Тестирование: unit, integration, e2e

> **Для AI-архитектора:** тестирование — это не про покрытие кода, а про уверенность в системе при изменениях.
> AI-кодер напишет тесты за минуты. Твоя задача — задать правильные границы, иначе ты получишь 100% coverage и нулевую confidence.
> Один день изучения — стратегия и граничные случаи.

---

## Содержание

1. [Test Strategy Architecture — не пирамида, а контекст](#1-test-strategy-architecture)
2. [Unit testing — механика и границы](#2-unit-testing)
3. [Integration testing с реальными зависимостями](#3-integration-testing)
4. [E2E — когда и сколько](#4-e2e-testing)
5. [Тестирование в AI-assisted разработке](#5-тестирование-в-ai-assisted-разработке)
6. [Тестирование AI-выводов](#6-тестирование-ai-выводов)
7. [Snapshot-тестирование](#7-snapshot-тестирование)
8. [Contract testing для сервисов](#8-contract-testing-для-сервисов)
9. [Performance testing](#9-performance-testing)
10. [Реальный кейс: тестирование PDF/VLM-пайплайна](#10-реальный-кейс)
11. [Антипаттерны](#11-антипаттерны)
12. [Задачи AI-кодеру](#задачи-ai-кодеру)
13. [Чеклист архитектора](#чеклист-архитектора)

---

## Актуальные версии

> Декабрь 2026

| Инструмент | Версия | Назначение |
| :-- | :-- | :-- |
| Vitest | **5.1.2** | Unit / integration, Node.js + Vite |
| Playwright | **1.66.x** | E2E, component testing |
| testcontainers | **12.2.2** | Real dependencies в тестах |
| Supertest | **7.x** | HTTP integration testing |
| Jest | **30.x** | Legacy проекты, CJS |

---

## 1. Test Strategy Architecture

### Пирамида, трофей, сота

Классическая пирамида (много unit, мало e2e) — разработана во времена, когда интеграция стоила дорого. В 2026 с Docker и testcontainers запустить реальный Postgres дешевле, чем написать качественный мок.

```
Test Pyramid (классика)          Test Trophy (Kent C. Dodds)     Test Honeycomb (Spotify)
        /\                              /\                              /\
       /e2e\                           /e2e\                         / e2e \
      /------\                        /------\                      /--------\
     /integra-\                      /integra-\                    / service  \
    /  tion    \                    /  tion    \                  / integration\
   /------------\                  /============\                /=============\
  /    unit      \                /    unit      \              / (unit minor)  \
 /________________\              /________________\            /_________________\
```

Выбор стратегии зависит от типа системы:
- **Бизнес-логика с чистыми функциями** → Test Pyramid. Много unit, быстрый feedback.
- **Node.js API / сервисы с БД** → Test Trophy. Integration tests дают максимальный ROI.
- **Микросервисы / AI pipeline** → Honeycomb. Контракт между сервисами важнее unit-деталей.

**Практический вывод для архитектора:** перед выбором инструментов ответь на один вопрос — что означает «юнит» в твоей системе? Функция, модуль, HTTP-эндпоинт или сервис? Ответ определяет весь стек.

### Confidence per cost — реальная метрика

```
Тип теста   | Скорость | Стоимость написания | Confidence | CI стоимость
------------|----------|---------------------|------------|-------------
unit        | ~1ms     | низкая              | низкая*    | ~$0
integration | ~100ms   | средняя             | высокая    | ~$0.01
e2e         | ~3-10s   | высокая             | очень выс. | ~$0.1

* unit с правильными границами — высокая; unit с моками — иллюзия
```

### Граничные случаи — где ломается

**Проблема**: архитектор выбирает пирамиду, AI-кодер пишет 500 unit-тестов с моками. Система деплоится, в продакшне падает интеграция с Postgres, потому что мок вёл себя не так, как реальный драйвер при конфликте транзакций.

**Почему это важно архитектору:** test strategy — архитектурное решение. Если не зафиксировать в `CONTRIBUTING.md` или `vitest.config.ts`, AI-кодер выберёт самый простой путь — всё замокировать.

---

## 2. Unit testing

### Механика Vitest 5.x

Vitest 5.1.2 требует Node.js ≥ 22.12 и Vite ≥ 6.4. Ключевое отличие от Jest: статический анализ `vi.mock()` поднят на уровень Vite-плагина, hoisting происходит до выполнения модуля.

```typescript
// ✅ Правильно — тестируем поведение, не имплементацию
import { describe, it, expect, vi } from 'vitest'
import { processInvoice } from './invoice'

describe('processInvoice', () => {
  it('возвращает overdue для просроченных счетов', () => {
    const invoice = { dueDate: new Date('2020-01-01'), amount: 100 }
    expect(processInvoice(invoice).status).toBe('overdue')
  })
})

// ❌ Неправильно — тест знает о внутреннем вызове
it('вызывает _calculateDays внутри', () => {
  const spy = vi.spyOn(invoice, '_calculateDays')
  processInvoice(...)
  expect(spy).toHaveBeenCalled() // сломается при любом рефакторинге
})
```

### vi.mock() — статический анализ, не runtime

`vi.mock()` хойстится компилятором до импортов. Это ломает динамические паттерны:

```typescript
// ❌ Не работает — factory вызывается до присвоения переменной
const mockValue = 'test'
vi.mock('./config', () => ({ value: mockValue })) // mockValue === undefined здесь

// ✅ Работает
vi.mock('./config', () => ({ value: 'test' }))

// ✅ Или через vi.mocked + beforeEach для динамики
vi.mock('./config')
beforeEach(() => {
  vi.mocked(config).value = computedValue
})
```

### Что тестировать юнитом, а что нет

```
Тестировать юнитом:              НЕ тестировать юнитом:
- Pure functions                 - Database queries (мок даст ложную confidence)
- Business rules / calculations  - HTTP calls (интеграция важнее)
- Validation logic               - File I/O
- State machines                 - Криптографию (только реальные данные)
- Алгоритмы трансформации        - ORM-маппинг (testcontainers дешевле)
```

**Практический вывод для архитектора:** unit-тесты окупаются на чистой бизнес-логике. Как только появляется I/O — стоимость правильного мока растёт быстрее, чем стоимость интеграционного теста с реальной зависимостью.

### Граничные случаи — где ломается

**Temporal coupling в тестах**: тесты зависят от порядка выполнения — глобальное состояние, синглтоны, DB-соединения без изоляции. Vitest 5.x запускает файлы в worker threads параллельно — это выявляет coupling, которого Jest (однопоточный по умолчанию) не замечал.

```typescript
// ❌ Падает в Vitest при параллельном запуске
let counter = 0
it('test 1', () => { counter++; expect(counter).toBe(1) })
it('test 2', () => { counter++; expect(counter).toBe(2) })

// ✅ Изолированное состояние
it('test 1', () => {
  const counter = createCounter()
  counter.increment()
  expect(counter.value).toBe(1)
})
```

**Почему это важно архитектору:** при переезде с Jest на Vitest 5.x падают тесты, которые годами проходили. Это не баги Vitest — это баги в тестах, которые Jest скрывал.

---

## 3. Integration testing

### testcontainers — механика

testcontainers 12.2.2 запускает реальные Docker-контейнеры из тестов. Пакеты ставится по частям: `@testcontainers/postgresql`, `@testcontainers/redis` и др. Жизненный цикл контейнера управляется через `AsyncDisposable` (TS 5.2+ `using`).

```typescript
import { PostgreSqlContainer } from '@testcontainers/postgresql'
import { describe, it, beforeAll, afterAll, expect } from 'vitest'

describe('DocumentRepository', () => {
  let container: StartedPostgreSqlContainer
  let repo: DocumentRepository

  beforeAll(async () => {
    // Реальный Postgres — никаких моков
    container = await new PostgreSqlContainer('postgres:16-alpine')
      .withDatabase('testdb')
      .start()

    repo = new DocumentRepository(container.getConnectionUri())
    await repo.migrate() // реальные миграции
  })

  afterAll(async () => {
    await container.stop()
  })

  it('сохраняет и возвращает документ', async () => {
    const doc = await repo.save({ content: 'test', status: 'pending' })
    const found = await repo.findById(doc.id)
    expect(found.status).toBe('pending')
  })
})
```

### Стратегии изоляции данных между тестами

```typescript
// Стратегия 1: Transaction rollback — быстро, но не работает с COMMIT внутри логики
beforeEach(async () => { await db.query('BEGIN') })
afterEach(async () => { await db.query('ROLLBACK') })

// Стратегия 2: Truncate tables — медленнее, но честнее
afterEach(async () => {
  await db.query('TRUNCATE documents, events RESTART IDENTITY CASCADE')
})

// Стратегия 3: Отдельная БД на тест-файл (testcontainers per suite)
// Дорого по времени, но полная изоляция — для критичных тестов
```

### Supertest — HTTP integration без поднятия порта

```typescript
import request from 'supertest'
import { app } from '../app' // Express/Fastify instance

it('POST /documents возвращает 201', async () => {
  const res = await request(app)
    .post('/documents')
    .send({ content: 'hello' })
    .set('Authorization', `Bearer ${testToken}`)

  expect(res.status).toBe(201)
  expect(res.body.id).toBeDefined()
})
```

**Практический вывод для архитектора:** Supertest + testcontainers даёт полный HTTP-стек с реальной БД без запуска сервера. Это покрывает 80% confidence за 20% стоимости e2e.

### Граничные случаи — где ломается

**CI/CD + testcontainers**: в GitHub Actions / GitLab CI нужен Docker-in-Docker или privileged mode. В некоторых средах Ryuk (cleanup daemon) блокируется файрволом.

```bash
# Для CI без privileged Docker
TESTCONTAINERS_RYUK_DISABLED=true
DOCKER_HOST=unix:///var/run/docker.sock
```

**N+1 в beforeEach**: `beforeAll` поднимает контейнер один раз на suite — это правильно. `beforeEach` поднимает контейнер перед каждым тестом — 50 тестов × 3 секунды старта = 2.5 минуты только на инициализацию.

**Почему это важно архитектору:** медленный CI убивает культуру тестирования. Архитектор проектирует lifecycle контейнеров, AI-кодер — только пишет тесты внутри.

---

## 4. E2E testing

### Playwright 1.66 — архитектура

Playwright запускает реальные браузеры (Chromium, Firefox, WebKit) в изолированных контекстах. С версии 1.56 добавлены **Test Agents** — planner/generator/healer loops для AI-assisted authoring.

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test'

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,      // ✅ retry только в CI
  workers: process.env.CI ? 4 : undefined,
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',            // ✅ трейс только при падении
    video: 'off',                       // ❌ video: 'on' убьёт диск в CI
  },
  webServer: {                          // ✅ поднимает сервер автоматически
    command: 'npm run start:test',
    port: 3000,
    reuseExistingServer: !process.env.CI,
  },
})
```

### CDP smoke без Playwright/Puppeteer — коротко

Если приложение — локальный Chromium-инструмент без npm-зависимостей (модуль 59), браузерный smoke можно поднять через Chrome DevTools Protocol: headless Chrome/Edge с `--remote-debugging-port=0`, отдельным временным профилем, встроенным в Node 24 `WebSocket`, целью из `/json/list`, шагами сценария и сбором ошибок консоли, исключений и сети. Это дешевле Playwright по зависимостям и проверяет реальный рендер, файловые API и печать.

Границы жёсткие: только Chromium, протокол хрупкий между версиями, нет кросс-браузерных движков и богатых фикстур. Подробная механика, код клиента и грабли — в модуле 44, §2.8.

**Практический вывод для архитектора:** CDP smoke — дополнение к Node-тестам модели, а не замена Playwright: для Chromium-only zero-dep продукта он обязателен, для кросс-браузерного e2e остаётся Playwright.

### Сколько e2e тестов достаточно

E2E тесты — дорогие (медленные, flaky, требуют полного стека). Правило: покрывать только **critical user paths**, не UI-детали.

```
Что покрывать e2e:                  Что НЕ покрывать e2e:
- Регистрация / логин               - Валидация форм (unit)
- Основной бизнес-флоу (checkout)   - Стили и layout (visual regression)
- Критичные интеграции (оплата)     - CRUD операции (integration)
- Smoke tests после деплоя          - Error messages (integration)
```

### Flakiness — системная причина

Flaky тесты — не случайность, а симптом архитектурной проблемы:

```typescript
// ❌ Race condition — тест иногда падает
await page.click('#submit')
expect(await page.locator('.result').textContent()).toBe('Success')

// ✅ Явное ожидание состояния
await page.click('#submit')
await page.waitForSelector('.result[data-status="success"]')
// или
await expect(page.locator('.result')).toHaveText('Success')
// Playwright ждёт автоматически, но waitForSelector явно выражает намерение
```

**Практический вывод для архитектора:** если flakiness > 2% — это архитектурная проблема (race conditions, внешние зависимости, порядок тестов). Retry маскирует проблему, не решает.

### Граничные случаи — где ломается

**Playwright Test Agents (1.56+)**: AI-генерация тестов через healer loop. Генерирует рабочие тесты, но с хрупкими селекторами (`data-testid` vs CSS-классы). Архитектор должен задать стратегию селекторов до того, как AI-кодер начнёт писать e2e.

```typescript
// ❌ Хрупкий селектор — сломается при рефакторинге CSS
page.locator('.btn-primary.checkout-submit')

// ✅ Семантический селектор — устойчив к UI-изменениям
page.getByRole('button', { name: 'Оформить заказ' })
page.getByTestId('checkout-submit') // если роль неоднозначна
```

**Почему это важно архитектору:** хрупкие e2e тесты стоят дороже, чем их отсутствие — они создают ложную тревогу и блокируют деплой.

---

## 5. Тестирование в AI-assisted разработке

### Специфика AI-кодера как автора тестов

AI-кодер оптимизирует по метрикам, которые видит: coverage %, количество тестов, отсутствие ошибок линтера. Это создаёт системные проблемы:

```typescript
// ❌ AI напишет именно такой тест при задаче "покрой функцию тестами"
it('processDocument calls validator', () => {
  const mockValidator = vi.fn().mockReturnValue(true)
  processDocument({ content: 'x' }, mockValidator)
  expect(mockValidator).toHaveBeenCalled()
  // coverage: 100%. Confidence: 0. Тест проверяет мок, не логику.
})

// ✅ Правильная постановка задачи даёт правильный тест
it('processDocument отклоняет документ без content', () => {
  expect(() => processDocument({ content: '' }))
    .toThrow('Content cannot be empty')
})
```

### Mock hell — как AI создаёт иллюзию тестирования

AI склонен мокировать всё, что требует инфраструктуры. Проект с 200 тестами и 95% coverage может иметь 0 тестов, проверяющих реальное взаимодействие с БД.

```
Признаки mock hell в кодовой базе:
- vi.mock() в каждом тест-файле
- Моки возвращают идеальные данные (без null, без ошибок, без edge cases)
- Тесты падают при изменении внутренней структуры, но не при изменении поведения
- Нет ни одного testcontainers импорта в проекте
```

### Coverage как ложная метрика

100% coverage достижимо без единого значимого assertion:

```typescript
// ❌ 100% coverage, 0% confidence
it('does not throw', () => {
  expect(() => complexBusinessLogic(validInput)).not.toThrow()
  // функция может вернуть неправильный результат — тест пройдёт
})
```

**Практический вывод для архитектора:** coverage — метрика отсутствия, не наличия. Полезна как минимальная планка (< 60% = явная проблема). Выше 80% — смотри на качество assertions, не на процент.

### Граничные случаи — где ломается

**AI-кодер и testcontainers**: без явного указания в задаче AI не использует реальные контейнеры — слишком сложная настройка. Архитектор должен предоставить `vitest.config.ts` с готовым setup и шаблон теста с testcontainers как точку старта.

**Почему это важно архитектору:** если не задать паттерн тестирования до начала разработки — рефакторинг тестовой базы из mock hell в реальные интеграции стоит дороже, чем написать их правильно с начала.

---

## 6. Тестирование AI-выводов

### Проблема: LLM output недетерминирован

Обычный assertion `expect(result).toBe('expected')` не работает с LLM — тот же промпт может дать разные формулировки.

```typescript
// ❌ Не работает для LLM
it('извлекает название суда', async () => {
  const result = await extractCourt(text);
  expect(result.name).toBe('Арбитражный суд г. Москвы');
  // Ошибка: модель вернула "АС г. Москвы" или "Арбитражный суд Москвы"
});
```

### Три подхода к тестированию AI

**Подход 1: Schema validation (детерминированный)**

Проверяем структуру, не содержание:

```typescript
it('возвращает валидный JSON по схеме', async () => {
  const result = await extractCourt(text);
  const parsed = CourtRecord.safeParse(JSON.parse(result));
  expect(parsed.success).toBe(true);
  expect(parsed.data!.name).toBeDefined();
  expect(typeof parsed.data!.region_code).toBe('number');
});
// ✅ Всегда работает, независимо от формулировок LLM
// ✅ Быстро, не требует LLM-судьи
// ❌ Не проверяет семантическую корректность
```

**Подход 2: Semantic similarity (LLM-as-Judge)**

Проверяем семантическую близость к эталону:

```typescript
it('извлекает название суда семантически верно', async () => {
  const result = await extractCourt(text);
  const expected = 'Арбитражный суд г. Москвы';
  const got = result.name;
  const embA = await embed(expected);
  const embB = await embed(got);
  const similarity = cosineSimilarity(embA, embB);
  expect(similarity).toBeGreaterThan(0.85);
});
```

**Подход 3: Deterministic checks + golden dataset**

Для regression-тестов — фиксированный датасет с ожидаемыми полями:

```typescript
interface GoldenTestCase {
  input: string;
  expectedFields: Partial<CourtRecord>;
}

const GOLDEN_DATASET: GoldenTestCase[] = [
  {
    input: 'Арбитражный суд г. Москвы, ул. Большая Тульская, 17',
    expectedFields: { court_type: 'АРБИТРАЖНЫЙ', region_code: 77 },
  },
];

describe('extraction golden dataset', () => {
  it.each(GOLDEN_DATASET)('извлекает данные из: $input',
    async ({ input, expectedFields }) => {
      const result = await extractCourt(input);
      for (const [field, expected] of Object.entries(expectedFields)) {
        expect(result[field]).toBe(expected);
      }
    }
  );
});
```

### Когда какой подход

| Подход | Скорость | Confidence | Когда использовать |
|--------|----------|------------|-------------------|
| Schema validation | ~1ms | Средняя | Каждый PR |
| Semantic similarity | ~20ms | Высокая | Nightly / pre-release |
| Golden dataset | ~1s | Очень высокая | Regression suite |
| Human evaluation | ~5min/case | Максимальная | Pre-production |

---

## 7. Snapshot-тестирование

LLM output может меняться от версии к версии. Snapshot-тесты фиксируют «текущее состояние» и сигнализируют о незапланированных изменениях:

```typescript
it('генерация SEO-описания стабильна', async () => {
  const description = await generateMetaDescription('Шуруп 5x20');
  expect(description).toMatchSnapshot('seo-desc-screw-5x20');
});
```

```bash
# Обновить snapshots после осознанного изменения промпта
npx vitest --update
```

**Когда snapshot полезен:** SEO-генерация, template rendering, classification
**Когда не полезен:** extraction с вариативным контентом, creative generation

---

## 8. Contract testing для сервисов

В multi-agent архитектуре контракты между сервисами проверяются без запуска всех вместе:

```typescript
// Consumer test (agent вызывает MCP tool)
it('MCP server возвращает документ по ID', async () => {
  await pact
    .given('документ DOC-123 существует')
    .uponReceiving('запрос getDocument')
    .withRequest({
      method: 'POST',
      path: '/mcp/call_tool',
      body: { tool: 'getDocument', args: { id: 'DOC-123' } },
    })
    .willRespondWith({
      status: 200,
      body: { documentId: 'DOC-123', title: 'Договор поставки' },
    });

  await pact.executeTest(async (mockServer) => {
    const client = new McpClient({ url: mockServer.url });
    const doc = await client.callTool('getDocument', { id: 'DOC-123' });
    expect(doc.documentId).toBe('DOC-123');
  });
});
```

### Контракт модуля вместо теста на соседей

Юнит-тест, мокающий всё подряд, проверяет не модуль, а моки: он зелёный, пока моки совпадают с тем, что модуль ожидал, и красный, когда модуль меняет внутренний вызов, хотя его поведение не изменилось. Тест защищает не контракт, а конкретную реализацию — самую хрупкую вещь, которую можно защищать.

Проверяется другое: **что модуль обещал и что он делает при нарушении обещания.**

```typescript
// ❌ Тест реализации: зелен, пока mock не совпадает с внутренним вызовом
vi.mock('../db.js');
it('сохраняет дело', async () => {
  vi.mocked(db.insert).mockResolvedValue({ id: 'c1' });
  await createCase(draft);
  expect(db.insert).toHaveBeenCalledWith(expect.objectContaining({ id: 'c1' }));
});

// ✅ Тест контракта: проверяет результат и отказ, а не внутренние вызовы
it('возвращает созданное дело со всеми гарантированными полями', async () => {
  const saved = await saveCase(buildDraft({ court: courtRef }));

  expect(saved.id).toBeTypeOf('string');
  expect(saved.stage).toBe('new');
  expect(saved.court.id).toBe(courtRef.id);
});

it('не сохраняет дело без суда — до обращения к хранилищу', async () => {
  await expect(saveCase(buildDraft({ court: undefined })))
    .rejects.toThrow(ValidationError);   // отказ — часть контракта
});
```

Разница видна по последствиям. Первый тест при замене хранилища с SQL на HTTP-клиент падает и требует переписывания, хотя API модуля не изменился. Второй проходит — и при этом проверяет больше: гарантированные поля и поведение при отказе.

### Граничные случаи — где ломается

**«Мок — значит быстрый тест».** Мок ускоряет не тест, а отказ от проверки. Если подменено всё, тест проверяет, что модуль вызывает то, что сам же и подменил, — единственное содержание в нём: компилируется ли код.

**Граница модуля вместо границы реализации.** Если модуль объявляет наружу типы хранилища (модуль 53), тест обязан знать про колонки — и падает при их переименовании. Протечка в типах превращается в протечку в тестах, то есть делает смену хранилища дорогой в трёх местах сразу.

**Тест на контракт без теста на отказ.** Гарантия модуля — это не только «что возвращает», но и «что делает с невалидным входом». Тест, покрывающий только счастливый путь, оставляет половину контракта непроверенной.

**Мок соседа, а не зависимости.** Сосед — это другой модуль со своим контрактом. Мокать его целиком значит тестировать против выдуманного соседа. Мокается порт (то, что модуль объявил нужным) или подставляется реализация целиком.

**Почему это важно архитектору:** тесты на реализацию делают рефакторинг дорогим, а рефакторинг — это то, ради чего строятся границы. Тест на контракт позволяет менять всё внутри модуля, не трогая его тесты, — и это и есть проверка, что граница настоящая.

---

## 9. Performance testing

Минимальный benchmark для LLM pipeline:

```typescript
import { bench, describe } from 'vitest';

describe('extraction throughput', () => {
  const testCases = loadTestCases(100);

  bench('sequential', async () => {
    for (const tc of testCases) await extractCourt(tc.input);
  }, { iterations: 3 });

  bench('parallel x5', async () => {
    const batch = testCases.slice(0, 5);
    await Promise.all(batch.map(tc => extractCourt(tc.input)));
  }, { iterations: 3 });
});
```

Мониторинг качества в production:

```typescript
interface ExtractionQualityMetric {
  successRate: number;        // валидный JSON
  semanticAccuracy: number;    // A/B с evaluator
  avgLatencyMs: number;
  costUsd: number;
}

function checkQualityAlert(m: ExtractionQualityMetric): string | null {
  if (m.successRate < 0.95) return 'SUCCESS_RATE_DROP';
  if (m.semanticAccuracy < 0.80) return 'SEMANTIC_ACCURACY_DROP';
  if (m.avgLatencyMs > 5000) return 'LATENCY_INCREASE';
  return null;
}
```

---

## 10. Реальный кейс: тестирование PDF/VLM-пайплайна

### Контекст

PDFtoText — пайплайн «PDF → текст/рендер → VLM → structured JSON»: ~500 PDF/день (судебные решения, договоры, сканы 1С). Два класса проблем: парсинг документов (битый ToUnicode, Type1-шрифты — модуль 15/16) и недетерминированные AI-выводы (модуль 6/7).

### Задача

Тесты, которые ловят регрессии парсинга И деградацию AI-выводов, не превращаясь в хрупкие «тесты на равенство строк».

### Гипотеза

Три уровня вместо пирамиды юнит-тестов:

1. **Golden dataset** — фиксированная выборка документов с ожидаемыми результатами;
2. **Schema-валидация** — каждый VLM-вывод проверяется на структуру (модуль 7);
3. **Пороговые метрики** — не равенство, а «не хуже N%» на выборке (модуль 9).

### Что получилось

Golden-выборка из 50 PDF стала главным тестом регрессий рендера. Реальное сравнение движков (модуль 16 §10) — это и был golden-тест:

| Метрика | PDF.js + canvas | PDFium WASM |
|---------|----------------|-------------|
| 1С-документы: текстовые артефакты | 12 документов | **0** |
| Сложные шрифты (кириллица) | 8 с глифами | **0** |
| Среднее время на страницу | ~42ms | ~26ms |

- Выборка фиксирована, результаты — часть CI: новый движок/библиотека, давшая артефакты на 2 документах больше, — красный билд;
- PUA-диагностика (>5% PUA-символов → render → VLM) — тестируемое поведение, а не «магия»: golden-тест проверяет, что маршрут выбран правильно для каждого класса документа;
- VLM-выводы: не «строка равна», а schema-валидация + порог `successRate ≥ 0.95` на выборке (алерт `SUCCESS_RATE_DROP` — выше в §9).

### Грабли, найденные в production

1. **Golden-выборка устаревает**: новые классы PDF (новые источники 1С) не попадают в выборку — регрессия проходит тесты. Выборку пополняют инцидентами: «документ, на котором упало в прод-е, обязан стать golden-тестом».
2. **VLM-недетерминизм**: два прогона одной выборки дают разные JSON-ответы. Тест на равенство — флаки; тест на схему + порог — стабилен.
3. **Контрактные тесты для 1С** (модуль 51): CI проверяет, что сервер согласуется со спецификацией — это закрыло класс регрессий «поменяли формат, забыли обновить контракт».

### Вывод, противоречащий интуиции

В пайплайне с AI самые ценные тесты — не юнит-тесты компонентов, а **контракты**: golden-выборка (контракт парсинга), schema (контракт вывода), OpenAPI (контракт API). Юнит-тесты покрывают форс-мажорные ветки, но регрессии, которые реально больно бьют, ловятся контрактами на выборке данных.

**Практический вывод для архитектора:** «тестируемость» AI-пайплайна закладывается данными: фиксированная выборка + схема + пороги. Каждый прод-инцидент обязан пополнять выборку — это превращает тесты из обязанности в растущий актив.

### Дополнение из практики: golden-сверка со старой системой и DoD (сентябрь 2026)

Миграция со старой учётной системы закрывается выгрузкой из неё и дифф-отчётом новой платформы с критерием ноль расхождений: только тогда старую можно отключать. Расчёты покрываются golden-тестами поштучно, деньги — отдельным набором с капами и балансом. Демо-фабрика генерирует правдоподобные сущности со связными именами и сценариями — для демо, разработки и тестов, а не руками собранные три строки.

Definition of Done как тестовая петля: типы зелёные, линтер зелёный, тесты модуля зелёные с новым тестом на изменённую логику, описания затронутых модулей актуальны, запись в журнале контекста. Проверка приёмки — повторением статики принимающей стороной, а не доверием отчёту: типы, полный прогон, линтер, обе сборки. Живые проверки, невыполнимые в среде сессии, в приёмку не пишутся.

---

## 11. Антипаттерны

**1. Мокировать всё, что «медленное»**
Мок репозитория позволяет написать быстрый тест, который падает в продакшне из-за специфики реального SQL. testcontainers + Postgres 16 Alpine стартует за ~2 секунды — это приемлемая цена за реальную confidence.

**2. Тестировать имплементацию, не контракт**
Каждый spy на приватный метод — это тест, который сломается при следующем рефакторинге. Контракт: входные данные → выходные данные / side effects. Имплементация: как именно это достигается.

**3. `beforeEach` поднимает контейнер**
```typescript
// ❌ 50 тестов × 3s = 150s только на Docker startup
beforeEach(async () => { container = await new PostgreSqlContainer().start() })

// ✅ Один контейнер на suite, изоляция через truncate
beforeAll(async () => { container = await new PostgreSqlContainer().start() })
afterEach(async () => { await db.query('TRUNCATE ...') })
```

**4. E2E как замена integration**
E2E тест, который проверяет что форма сохраняет данные в БД — это integration test в дорогой обёртке. 10x медленнее, в 5x сложнее дебажить, не даёт больше confidence.

**5. Coverage как KPI для AI-кодера**
При задаче «достигни 90% coverage» AI напишет тесты, оптимизированные под покрытие строк, а не под поведение системы. Ставь задачу через поведение: «протестируй все ветки валидации с реальными данными».

---

## Anti-checklist ☠️

- [ ] Мокировать DB/HTTP — testcontainers Postgres стартует за 2s, мок даёт ложную уверенность
- [ ] Тестировать имплементацию (spy на приватные методы) — сломается при рефакторинге
- [ ] `beforeEach` поднимает Docker контейнер — 50 тестов × 3s = 150s
- [ ] Coverage как KPI для AI-кодера — напишет тесты на покрытие строк, не на поведение
- [ ] E2E вместо интеграционных тестов — 10× медленнее, не даёт больше confidence
- [ ] `test.only` в закоммиченном тесте — CI runs only one test
- [ ] Тест на реализацию вместо контракта — мокает всё подряд и падает при смене хранилища при неизменном API
- [ ] Мокать соседний модуль целиком — тест против выдуманного соседа, а не против реального контракта
- [ ] Тест на контракт без теста на отказ — половина гарантии (поведение при невалидном входе) не проверена
- [ ] В тестах знать про колонки чужой таблицы — протечка в типах (модуль 02) делает смену схемы дорогой в трёх местах

---

## 12. Задачи AI-кодеру

**Плохая формулировка:**
> «Напиши тесты для модуля DocumentService»

**Хорошая формулировка:**
> «Используя Vitest 5.1.2 и testcontainers 12.2.2, напиши integration-тест для `DocumentService.process()`.
> Подними Postgres 16-alpine через `@testcontainers/postgresql`.
> Сценарии: (1) документ со статусом `pending` переходит в `processed`, (2) документ с пустым `content` бросает `ValidationError`, (3) дубликат по `externalId` возвращает существующий документ без создания нового.
> Не мокировать DB-слой. Изоляция через TRUNCATE в afterEach. Шаблон контейнера — в `test/helpers/postgres.ts`»

Формула: Vitest + testcontainers (версии) + сценарии (успех/ошибка/дубль) + без моков DB + изоляция через TRUNCATE.

---

**Плохая формулировка:**
> «Добавь e2e тесты для checkout»

**Хорошая формулировка:**
> «Используя Playwright 1.66.x, напиши e2e тест для флоу оформления заказа.
> Селекторы — только `getByRole` и `getByTestId`, не CSS-классы.
> Покрыть: успешный checkout с валидной картой, отказ при невалидной карте (mock payment API через `page.route()`).
> Добавить `data-testid` к кнопке submit и confirmation message, если их нет.
> `retries: 0` — flaky тест = баг, не retry.»

Формула: Playwright + селекторы (getByRole/getByTestId) + сценарии (успех/отказ) + mock API через page.route + retries: 0.

---

## 13. Чеклист архитектора

**Стратегия**
- [ ] Определён тип системы → выбрана стратегия (pyramid / trophy / honeycomb)
- [ ] Зафиксировано что считается «юнитом» в данном проекте
- [ ] Задана целевая пропорция unit / integration / e2e
- [ ] Coverage floor задан как минимальная планка, не KPI

**Конфигурация**
- [ ] `vitest.config.ts` задаёт `pool: 'threads'` и изоляцию по умолчанию
- [ ] `playwright.config.ts` задаёт стратегию селекторов (запрещены CSS-классы)
- [ ] Для zero-dependency Chromium-инструмента есть CDP smoke (модуль 44 §2.8), для кросс-браузера — Playwright
- [ ] Шаблоны testcontainers вынесены в `test/helpers/`
- [ ] CI pipeline разделяет unit (быстро) и integration (параллельно)

**Интеграция**
- [ ] testcontainers lifecycle: `beforeAll` / `afterAll` per suite, не per test
- [ ] Стратегия изоляции данных выбрана (rollback vs truncate) и задокументирована
- [ ] `TESTCONTAINERS_RYUK_DISABLED` настроен для CI-среды

**AI-кодер**
- [ ] Шаблон integration-теста с testcontainers предоставлен как точка старта
- [ ] Задача формулируется через поведение и сценарии, не через «покрой модуль»
- [ ] Запрещено мокировать DB/HTTP без явного обоснования в задаче

---

*Модуль 21 завершён.*
*Следующий: [Модуль 22 — Worker Threads / Piscina](../22-worker-threads/README.md)*
