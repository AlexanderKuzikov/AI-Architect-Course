# Модуль 44 — Browser Use и Computer Use Agents

> **Для AI-архитектора:** Browser-use agents — это automation поверх UI, где нет API. Архитектурная задача — построить безопасный, наблюдаемый и контролируемый слой действий над браузером.
>
> Один день изучения — от planner/controller/DOM-grounding до action schema, approvals, капчи и обхода WAF: рабочее решение и границы правового риска.

## Содержание

1. [Введение и актуальность](#1-введение-и-актуальность)
2. [Архитектурная механика](#2-архитектурная-механика)
3. [Production trade-offs](#3-production-trade-offs)
4. [Security и failure modes](#4-security-и-failure-modes)
5. [Реальный кейс](#реальный-кейс)
6. [Антипаттерны](#6-антипаттерны)
7. [Anti-checklist ☠️](#anti-checklist-️)
8. [Задачи AI-кодеру](#задачи-ai-кодеру)
9. [Чеклист архитектора](#чеклист-архитектора)

---

## Актуальные версии

> Проверено: декабрь 2026

| Инструмент | Версия | Назначение |
|:--|:--|:--|
| Playwright | 1.66.0 | browser automation, cross-browser |
| Puppeteer | 26.2.0 | Chrome automation (одна из практик курса) |
| `browser-use/browser-use` | 115K+ stars | browser automation для AI agents |
| Playwright MCP | active | browser как MCP tool server |
| Computer Use / CUA | active ecosystem | screen/keyboard/mouse actions |

---

## 1. Введение и актуальность

### 1.1. Что такое browser-use и computer-use agents

Browser-use agent управляет браузером: открывает страницы, кликает, вводит текст, читает DOM, делает скриншоты, ждёт состояния и извлекает данные. Computer-use agent шире: экран, мышь, клавиатура, мобильное устройство или desktop-приложение.

Использовать browser-use стоит, когда нет API, а веб-интерфейс есть. Если API можно сделать — архитектор должен выбрать API, потому что UI automation fragile.

### 1.2. Browser-use vs API vs Playwright script

| Подход | Надёжность | Гибкость | Стоимость |
|:--|:--|:--|:--|
| API | максимальная | ограничена API | зависит |
| Playwright script (hardcoded) | высокая | низкая | дёшево |
| Browser-use agent | низкая | максимальная | дорого (LLM на каждый шаг) |

Правило: API > script > agent. Агент — последний резерв для legacy-систем без API.

### Граничные случаи — где ломается

**«API можно сделать»**: если backend принадлежит тебе — не строй browser-use, открой API. UI automation fragile: один `class` изменился — весь пайплайн упал.

**Сайт без API, но с лимитом**: scraping судебных/гос. сайтов часто запрещён TOS или защищён антиботом. Техническая возможность ≠ легальное право. Проверяй TOS и rate limits до запуска. Полностью легальный путь — официальный API, выгрузка или разрешение владельца — всегда лучше и надёжнее, но у судов и госсайтов его часто нет даже за деньги; тогда решение принимается осознанно, с зафиксированным в ADR риском.

**Почему это важно архитектору:** browser-use — высокая стоимость сопровождения (flaky selectors, антибот, капча). Архитектор выбирает его только когда API физически нет, и закладывает бюджет на сопровождение.

---

## 2. Архитектурная механика

### 2.1. Архитектура: planner, browser controller, DOM grounding

```text
User task
   │
   ▼
Planner Agent
   │  action: click(selector), fill(selector, value), screenshot, wait
   ▼
Browser Controller
   │  Playwright / Puppeteer
   ▼
DOM Grounding
   │  selector, accessibility tree, screenshots, text snapshot
   ▼
Result summary
```

DOM grounding использует accessibility tree, DOM snapshot, screenshots, stable selectors, data-testid и ARIA labels.

### 2.2. Browser controller на Playwright

```typescript
import { chromium, BrowserContext } from 'playwright';
import { rm } from 'node:fs/promises';

export async function createAgentBrowserContext(opts: {
  userId: string;
  runId: string;
  allowedOrigins: string[];
  proxy?: string;
}): Promise<{ context: BrowserContext; close: () => Promise<void> }> {
  const profileDir = `runs/${opts.runId}/profile`;
  const context = await chromium.launchPersistentContext(
    profileDir,                        // изолированный profile
    {
      headless: true,
      viewport: { width: 1440, height: 900 },
      acceptDownloads: false,          // запрет загрузки файлов
      proxy: opts.proxy ? { server: opts.proxy } : undefined,
    }
  );

  return {
    context,
    close: async () => {
      await context.close();
      // context.close() не удаляет persistent-профиль на диске (cookies/storage остаются)
      await rm(profileDir, { recursive: true, force: true });
    },
  };
}

// Ожидания: селектор + состояние
async function waitForStable(page: any, selector: string, timeoutMs = 10_000) {
  await page.waitForSelector(selector, { state: 'visible', timeout: timeoutMs });
  await page.waitForLoadState('networkidle', { timeout: timeoutMs }).catch(() => {});
}
```

Ключевые решения:
- `launchPersistentContext` — отдельный profile на каждый run;
- `acceptDownloads: false` — file download запрещён по policy;
- каждый run — изолированный контекст, cleanup в `finally`.

### 2.3. Action schema и execution loop

```typescript
type BrowserAction =
  | { type: "goto"; url: string }
  | { type: "fill"; selector: string; value: string }
  | { type: "click"; selector: string }
  | { type: "wait"; selector?: string; timeoutMs: number }
  | { type: "extract"; selector: string; fields: string[] }
  | { type: "screenshot"; reason: string };
```

До выполнения действия: URL allowlist, selector allowlist, no arbitrary JS, no file download, no payment actions, no external network outside target domain.

```typescript
function validateBrowserAction(
  action: BrowserAction,
  policy: { allowedOrigins: string[] },
  currentUrl: URL
): { allowed: boolean; reason?: string } {
  // Любое действие — только пока страница на разрешённом origin:
  // клик по ссылке/редирект может увести на чужой домен, и следующий шаг уже опасен
  if (!policy.allowedOrigins.includes(currentUrl.origin)) {
    return { allowed: false, reason: `Current origin ${currentUrl.origin} not allowed` };
  }
  if (action.type === 'goto') {
    let url: URL;
    try {
      url = new URL(action.url);
    } catch {
      return { allowed: false, reason: 'Invalid URL' };
    }
    if (!policy.allowedOrigins.includes(url.origin)) {
      return { allowed: false, reason: `Origin ${url.origin} not allowed` };
    }
  }
  // Демо-эвристика: в проде платёжные действия блокируются по URL/намерению
  // и требуют человеческого approval, а не по подстроке в селекторе
  if (action.type === 'click' && /(pay|checkout|payment)/i.test(action.selector)) {
    return { allowed: false, reason: 'Payment selectors blocked' };
  }
  return { allowed: true };
}
```

### 2.4. DOM grounding: stable selectors vs текст

```typescript
// ❌ Селектор по классу — сломается при редизайне
const selector = '.order-card .btn-primary';

// ✅ data-testid — стабильный контракт
const selector = '[data-testid="order-payment-status"]';

// ✅ Accessibility tree — ролевой контракт
const status = await page.getByRole('cell', { name: /Оплачен/i }).textContent();
```

Иерархия надёжности: `data-testid` > ARIA role + name > text selector > CSS class. **Screenshot-only** — самый ненадёжный вариант: VLM может ошибаться в координатах, а accessibility tree недоступен.

### 2.5. Session management и credentials

Каждый agent run — изолированная browser context: отдельный profile, storage state, cookies, cleanup после завершения.

Нельзя передавать пароль модели. Используй pre-authenticated session, secrets manager, SSO token broker, short-lived tokens, human login approval:

```text
❌ Agent получает логин/пароль
✅ Agent использует уже авторизованную browser context с ограниченным сроком
```

```typescript
// Pre-authenticated session: storage state вместо credentials
await context.storageState({ path: `runs/${runId}/storage.json` });
// ... в следующем run:
const context = await chromium.launchPersistentContext(`runs/${runId}/profile`, {
  storageState: `runs/${runId}/storage.json`,
});
```

### 2.6. Human-in-the-loop и approvals

Approval обязателен для: отправки форм, оплаты, удаления данных, изменения статусов, отправки писем/сообщений, действий вне allowlisted domains.

```text
Agent предлагает: click("Оплатить")
Policy: high risk
Approval UI: показать selector, страницу, последствия
User: confirm / reject
```

### 2.7. Computer Use: экран, мышь, клавиатура

Computer-use агент управляет не браузером, а ОС: скриншот экрана → VLM читает → действие (клик в координатах, ввод текста). Применяется для desktop-приложений без API и без браузера.

```text
Screenshot (экран) → VLM: "что на экране, где кнопка" → coordinate action → screenshot again
```

Грабли computer-use:
- координаты зависят от разрешения и масштабирования (DPI);
- элементы не имеют селекторов и accessibility tree;
- ошибки накапливаются: один неверный клик каскадом ломает сессию;
- нужен max-iteration budget и rollback.

**Практический вывод для архитектора:** Computer Use — наименее надёжный слой автоматизации. Его место — интерактивный copilot с человеком в цикле, а не автономный batch. Если браузером можно — браузер, если API — API.

### 2.8. CDP smoke без Playwright/Puppeteer

Локальному приложению без зависимостей тоже нужен браузерный smoke: проверить, что план рисуется, файл `.gp` открывается и сохраняется, печать не переполняет A4, а консоль и сеть чистые. Тянуть ради этого Playwright или Puppeteer противоречит zero-dep, а запускать только юнит-тесты в Node — значит не проверять DOM, файловые API и печать.

Chromium (Chrome и Edge) отдаёт Chrome DevTools Protocol (CDP) по WebSocket. В Node 24 есть встроенный `WebSocket` и `fetch`, поэтому smoke-раннер занимает пару сотен строк и не требует npm-зависимостей. В GefestPole так проходят 17 шагов: план, крупные шаблоны, оси и углы, ускорение поля, скрытые цены, размеры и диагональ, файлы проекта, файлы `.gp`, помощь, лист, документ, печать документа, стресс-печать 21 позиции и 40 слоёв геологии, таблица, возврат на план и демо одним файлом с `file://`.

```javascript
// scripts/smoke.js — headless Chrome/Edge через CDP, только Node 24.
import { spawn } from 'node:child_process';
import { mkdtemp, rm } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import { join } from 'node:path';

const profileDir = await mkdtemp(join(tmpdir(), 'app-smoke-'));
const browser = spawn(chromePath, [
  '--headless=new',
  '--remote-debugging-port=0',            // случайный свободный порт
  `--user-data-dir=${profileDir}`,        // отдельный временный профиль
  '--no-first-run',
  '--no-default-browser-check',
  '--disable-gpu',
  'about:blank',
], { stdio: ['ignore', 'ignore', 'pipe'], windowsHide: true });

// Адрес DevTools приходит в stderr: "DevTools listening on ws://..."
const browserWs = await new Promise((resolve, reject) => {
  const timer = setTimeout(() => reject(new Error('DevTools не ответил')), 20_000);
  let stderr = '';
  browser.stderr.on('data', (chunk) => {
    stderr += chunk;
    const match = /DevTools listening on (ws:\/\/\S+)/.exec(stderr);
    if (match) { clearTimeout(timer); resolve(match[1]); }
  });
});

// Цель-страница берётся из /json/list, а не из догадок
const port = new URL(browserWs).port;
const targets = await (await fetch(`http://127.0.0.1:${port}/json/list`)).json();
const pageWs = targets.find((t) => t.type === 'page').webSocketDebuggerUrl;

const ws = new WebSocket(pageWs);          // встроенный WebSocket в Node 24
let nextId = 0;
const pending = new Map();
const listeners = new Map();
ws.addEventListener('message', (event) => {
  const msg = JSON.parse(event.data);
  if (msg.id && pending.has(msg.id)) {
    const { resolve, reject, timer } = pending.get(msg.id);
    clearTimeout(timer);
    pending.delete(msg.id);
    msg.error ? reject(new Error(msg.error.message)) : resolve(msg.result);
  } else if (msg.method) {
    for (const fn of listeners.get(msg.method) || []) fn(msg.params);
  }
});
const send = (method, params = {}) => new Promise((resolve, reject) => {
  const id = ++nextId;
  const timer = setTimeout(() => {
    pending.delete(id);
    reject(new Error(`CDP ${method}: нет ответа за 10 с`));
  }, 10_000);
  pending.set(id, { resolve, reject, timer });
  ws.send(JSON.stringify({ id, method, params }));
});
```

Дальше включаются домены `Runtime`, `Page`, `Log` и `Network`, и клиент подписывается на ошибки: `Runtime.exceptionThrown` (необработанные исключения), `Runtime.consoleAPICalled` с `type === 'error'`, `Log.entryAdded` с уровнем `error` и `Network.loadingFailed` (кроме отменённых переходом запросов). URL запроса запоминается из `Network.requestWillBeSent` по `requestId`, чтобы ошибка сети содержала адрес. Шум вроде `favicon.ico`, source map'ов и служебных сообщений DevTools отфильтровывается явным списком, а не глушением всех ошибок.

Шаг сценария — это имя и тело; после каждого шага `checkErrors()` бросает исключение со списком ошибок и номером шага, поэтому провал печатает «на каком шаге и что именно». Ожидания — опрос `Runtime.evaluate` с `returnByValue: true, awaitPromise: true` и таймаутом 10–20 с. Навигация подписывается на `Page.loadEventFired` до `Page.navigate`, а после SPA-перехода ждёт конкретный DOM-признак, а не `load`. В `finally` закрывается WebSocket, гасятся браузер и статический сервер, удаляется временный профиль (с повторами, потому что Windows не отпускает файлы сразу); по `SIGINT`/`SIGTERM` выполняется тот же cleanup.

**Граничные случаи — где ломается:**

**Браузер не найден.** Поиск идёт по `CHROME_PATH`, затем по `PATH` и стандартным путям Chrome/Edge для Windows, macOS и Linux. Если браузера нет, smoke падает с подсказкой, а не пропускается молча: в CI пропуск означает «зелёный без проверки». Флаг `--no-sandbox` добавляется только при `CI`, а не всегда.

**Это только Chromium.** CDP не заменяет Playwright: Firefox и WebKit протокол не говорят, а формат событий и параметров между версиями Chrome меняется. Для кросс-браузерного e2e и компонентных тестов Playwright остаётся основным инструментом; CDP smoke — дешёвая проверка Chromium-сценария и zero-dep поставки.

**Профиль не удалился или общий.** Если не задать `--user-data-dir` из `mkdtemp`, два параллельных запуска подерутся за профиль, а после падения останутся cookies и кэш. Профиль создаётся в `tmp` и удаляется в `finally` с `maxRetries`.

**Гонка навигации и событий.** Если сначала вызвать `Page.navigate`, а потом подписаться на `Page.loadEventFired`, быстрая страница успеет загрузиться до подписки и шаг повиснет. Подписка до команды; для SPA — ожидание селектора.

**Ложная зелёная лента из-за глушения ошибок.** Фильтр «игнорировать всё» пропустит реальные ошибки; белый список должен быть коротким и мотивированным. Отменённые запросы (`canceled`) — нормальный побочный эффект перехода, а упавший внешний запрос в офлайн-приложении — провал.

**Почему это важно архитектору:** CDP smoke проверяет то, что не видит Node-тест: отрисовку, файловые API, печать и консоль — без единой npm-зависимости. Его цена — привязка к Chromium и хрупкость протокола, поэтому он дополняет Playwright, а не заменяет его там, где нужна кросс-браузерность.

### Граничные случаи — где ломается

**SPA-роутинг**: клик по ссылке не перезагружает страницу — `waitForLoadState('load')` может никогда не наступить. Нужно ждать конкретный селектор или network response.

**Shadow DOM**: Playwright CSS-локаторы и `getByRole` проникают в open shadow DOM — обычный `page.locator('.btn')` работает. `{ force: true }` не про shadow DOM: он отключает проверки actionability (видимость, стабильность) и опасен. В closed shadow root стандартный локатор не достанет — это ограничение, а не повод для force.

**Iframes**: банк платит через iframe. `page.click` работает с top-level frame; для фреймов — `page.frameLocator('iframe[name=payment]')`.

**Капча**: сайт отдал капчу — агент не может пройти её сам. Рабочее решение: интеграция с капча-решателем (RuCaptcha и т.п.) + пауза + retry + human fallback, если решатель не справился или баланс исчерпан. **Предупреждение:** обход капчи может нарушать TOS сайта, а на защищённых госресурсах — квалифицироваться как неправомерный доступ (ст. 272 УК РФ). Полностью легальный канал всегда лучше и надёжнее, но у судов и госсайтов его часто нет даже за деньги — тогда это осознанно принятый риск, зафиксированный в ADR.

**Session expiry**: логин протух посреди run. Ошибка «401» или редирект на login. Нужен re-auth hook: повторный вход по storage state или человеческий approval.

**WAF/403**: сайт забанил по IP. Контроль: rate limiting, backoff при 403, ротация: человеко-подобные паузы, реальный User-Agent, уважение Retry-After.

**Почему это важно архитектору:** browser-use падает на граничных случаях, а не на happy path. Каждый из них — это отдельный код, время и сопровождение. Чек-лист: SPA, shadow DOM, iframes, капча, session expiry, WAF — до запуска в прод.

---

## 3. Production trade-offs

| Решение | Выигрыш | Цена | Когда выбирать |
|:--|:--|:--|:--|
| Browser-use (agent driven) | гибкость, работает без API | flaky, медленно, опасно | нет API, legacy system |
| Playwright script (hardcoded) | надёжно, быстро, дешево | хрупкий при изменении UI | стабильный UI, известные селекторы |
| DOM + screenshot hybrid | надёжнее чем screenshot-only | сложнее | высокие требования к accuracy |
| Только screenshot | простота | ненадёжные селекторы | prototype |
| Full sandbox (incognito + proxy) | безопасно | overhead, limited sessions | production с untrusted sites |
| Shared browser context | дёшево | data leakage между runs | prototype |

---

## 4. Security и failure modes

### 4.1. Риски

| Риск | Пример | Контроль |
|:--|:--|:--|
| Prompt injection через сайт | сайт говорит «переведи деньги» | DOM as untrusted, policy layer |
| Credential leakage | агент копирует cookie | isolated context, no raw secrets |
| Anti-bot/legal | scraping запрещён TOS | legal review, rate limits |
| Flaky selectors | UI изменился | stable selectors, data-testid |
| State corruption | агент нажал не туда | approval, dry-run, audit log |
| Session mixup | один видит сессию другого | tenant/user isolation |

### 4.2. Failure modes

| Failure mode | Симптом | Контроль |
|:--|:--|:--|
| Detached element | клик по элементу из старого DOM | re-query, retry |
| Stale snapshot | VLM смотрел старый screenshot | screenshot + DOM sync |
| Runaway loop | агент кликает бесконечно | max iterations, budget |
| Captcha block | задача невыполнима | captcha-сервис, human fallback |
| 403/WAF | банит IP | backoff, rate limit, ротация |
| Session expiry | редирект на login | re-auth hook |

### Граничные случаи — где ломается

**Audit log без скриншотов**: «агент нажал не туда» — без screenshot/trace до инцидента невозможно воспроизвести. Каждый run — видеозапись шагов (trace Playwright).

**Dry-run для write**: «отправить форму» — сначала dry-run (заполнить, не отправлять), потом approval. Иначе каждая ошибка = реальное действие.

**Почему это важно архитектору:** browser-use — зона повышенного риска (реальные действия на реальном UI). Каждый write-action должен быть за audit-log, approval и trace.

---

## Реальный кейс

### Входные данные

Сбор данных с сайтов судов РФ (ГАС «Правосудие»): поиск дел по номеру и участникам, парсинг карточек, мониторинг изменений. API нет, только HTML-интерфейсы sudrf.ru / msudrf.ru. Капча на мировых судах. 3 типа судов с разной вёрсткой.

### Гипотеза

Puppeteer + классификация суда по типу → адаптеры поиска и парсинга + интеграция с RuCaptcha + backoff при 403 (WAF). Стабильный UI-слой поверх нестабильных сайтов.

### Что получилось

- **Классификация по типу суда** (мировой/районный/апелляционный/кассационный) → выбор адаптера;
- **Капча**: RuCaptcha через API, пауза и retry при отказе;
- **WAF/403**: backoff с экспоненциальной задержкой, уважение Retry-After — сбор стал стабильным;
- **Нормализация номеров дела**: `1-123/2026` vs `1-123-26/2026` приводятся к канону до поиска;
- отдельный browser context на run, никаких credentials в коде;
- парсинг карточек — задание конкретным адаптерам, а не LLM на каждый шаг.

**Правовая оговорка.** Официального API у судов нет — только HTML-интерфейсы, капча стоит на мировых участках. Обход капчи — серая зона: возможное нарушение TOS сайта, а на защищённых госресурсах — квалификация как неправомерный доступ (ст. 272 УК РФ). В кейсе это осознанно принятый риск ради данных, которые иначе недоступны; полностью легальный канал всегда лучше, но его нет даже за деньги. Если законный канал у заказчика появится — переходить на него.

**Что неожиданно:** **LLM-слой оказался не нужен для DOM-парсинга**. Классификация суда и извлечение полей — это детерминированные regex/адаптеры, а не агент. LLM-агент оправдан только для «разборчивости» нестандартных страниц — и это дорого и медленно. Автономный agent-driven scraping на 1000 страниц/день — это дорого и нестабильно; script/адаптер — надёжно и поработимо.

### Вывод, противоречащий интуиции

Самая надёжная «browser-use» система — та, где агент почти не участвует. Агент решает «какой адаптер и с какими параметрами», а сами действия выполняет детерминированный код. Это переворачивает «агент кликает мышкой» в «агент конфигурирует скрипт». Дешевле, стабильнее, аудируемо.

### Дополнение из практики: мост через залогиненный браузер и shared-хостинг (сентябрь 2026)

Два свежих подтверждения тезиса выше.

Мост к кабинетам поисковика. API умеет диагностику, sitemap и переобход, но **не умеет** добавить хост и управлять счётчиком — это только кликами в залогиненном профиле.

Правила из жизни:

- работать текстовыми снимками, без скриншотов: скриншоты копятся в истории и убивают сессию лимитом;
- клик по подписи согласия может открыть соглашение в новой вкладке вместо установки галочки — жать сам чекбокс и проверять флаг.

**Выживание на shared-хостинге.** FTP-логин проходит, а вот листинг на любом пути отдаёт один файл про грейлист. Это не права доступа, это сама сеть: снять банк автоматом нельзя, только капча владельца в браузере за полминуты.

Пароль из конфига файл-менеджера читается через внутренний текст узла с учётом кодировки — иначе будет мусор и отказ логина.

Живые проверки стоит дублировать вторым HTTP-стеком: один из них рвётся на renegotiation и пустых ответах.



---

## 6. Антипаттерны

### «Дать агенту полный браузер»

**Выглядит правильно:** агент сам разберётся.

**Почему ошибка:** полный браузер = полный доступ к cookies, формам, внешним сайтам и действиям пользователя. Нужен sandbox, URL allowlist, изолированный контекст.

---

### «Использовать screenshot-only»

**Выглядит правильно:** VLM видит то же, что человек.

**Почему ошибка:** screenshot не даёт надёжных selectors и accessibility tree. Лучше комбинировать DOM snapshot + screenshot.

---

### «Автоматизировать без API, если API можно сделать»

**Выглядит правильно:** UI automation — универсально.

**Почему ошибка:** UI automation fragile. Browser-use — для случаев, где API действительно недоступен.

---

### «Агент на каждый шаг»

**Выглядит правильно:** гибкость.

**Почему ошибка:** LLM на каждый клик = дорого, медленно, нестабильно. Детерминированные шаги — код, LLM только для нестандартных случаев.

---

## Anti-checklist ☠️

- [ ] Дать агенту полный браузер — полный доступ к cookies, формам и внешним сайтам
- [ ] Использовать screenshot-only — нет надёжных selectors и accessibility tree
- [ ] Автоматизировать без API, если API можно сделать — UI automation fragile
- [ ] Передавать пароль модели — pre-authenticated session безопаснее
- [ ] Не проверять TOS сайта — scraping может быть запрещён юридически
- [ ] Нет URL allowlist — агент уходит на любой сайт в интернете
- [ ] Нет audit log действий — невозможно воспроизвести что произошло
- [ ] Агент на каждый шаг вместо скрипта — дорого, медленно, нестабильно
- [ ] Нет обработки капчи/403 — batch умирает на первом же блоке

---

## Задачи AI-кодеру

Плохая формулировка: > «Сделай browser агента»

Хорошая формулировка: > «Реализуй `validateBrowserAction(action, policy, currentUrl)` на TypeScript. Разрешены только `goto`, `fill`, `click`, `wait`, `extract`, `screenshot`. `goto` разрешён только для `allowedOrigins`. Запрещены arbitrary JS, file download, payment selectors. Верни `{allowed, reason}`. Тест: `goto('https://evil.example')` с allowlist `['https://admin.example']` возвращает `allowed: false`.»

Формула: список допустимых действий + точные правила + запрещённые паттерны + тест на запрет.

---

**Задача 1 — Action validator**

> Реализуй `validateBrowserAction(action, policy, currentUrl)` на TypeScript. Разрешены только `goto`, `fill`, `click`, `wait`, `extract`, `screenshot`. `goto` разрешён только для `allowedOrigins`. Запрещены arbitrary JS, file download, payment selectors. Верни `{allowed, reason}`.

---

**Задача 2 — Browser context factory**

> Реализуй `createAgentBrowserContext({userId, runId, allowedOrigins})` на Playwright. Контекст должен иметь отдельный storage state path `runs/${runId}/storage.json`, proxy settings из config, no downloads, viewport 1440x900, cleanup после `close()`.

---

**Задача 3 — Read-only order checker**

> Реализуй agent workflow для проверки заказа: goto admin orders, fill search, click search, extract `orderId`, `paymentStatus`, `managerComment`. Только read actions. Timeout 60s. Output JSON schema через Zod. Добавь обработку отсутствия заказа (`null` в JSON).

---

**Задача 4 — 403/backoff обёртка**

> Реализуй `withBackoff(fn, {maxRetries, baseDelayMs})` для HTTP-вызовов браузерного слоя. При `403` — экспоненциальная задержка + уважение `Retry-After`. При `429` — то же. Возвращает результат или выбрасывает после исчерпания.

---

## Чеклист архитектора

### Automation
- [ ] Browser-use выбран только когда API недоступен
- [ ] Actions имеют typed schema
- [ ] DOM grounding использует stable selectors
- [ ] Есть timeout и retry policy
- [ ] Deterministic адаптеры для стабильных шагов

### Security
- [ ] Browser context изолирован по run/user
- [ ] URL allowlist включён
- [ ] Write/destructive actions требуют approval
- [ ] Credentials не передаются модели
- [ ] DOM и сайт считаются untrusted input
- [ ] File download запрещён

### Production
- [ ] Есть audit log действий
- [ ] Есть screenshots/traces для инцидентов
- [ ] Есть fallback на ручной режим
- [ ] Есть legal/TOS проверка
- [ ] Есть dry-run для write actions
- [ ] Для Chromium-only инструмента есть CDP smoke: отдельный профиль, случайный порт, шаги, ошибки консоли и сети
- [ ] CDP smoke не подменяет Playwright там, где нужна кросс-браузерность
- [ ] Обработаны: капча, 403/WAF, session expiry, SPA, shadow DOM, iframes

---

*Модуль 44 завершён.*
*Следующий: [Модуль 45 — Agentic RAG и Graph RAG](../45-agentic-rag-graph-rag/README.md)*