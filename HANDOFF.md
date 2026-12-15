# HANDOFF — AI-Architect-Course

> Создан: 2026-12-16
> Причина: переключение сессии; зафиксирован план новых тем и разделов

## Старт новой сессии

1. Прочитать HANDOFF и нужные файлы: `AGENTS.md`, `docs/CONTEXT.md`,
   `docs/DECISIONS.md`, `docs/REVIEW_NOTES.md`, `README.md`, `Prompt.md` и ключевые файлы ниже.
2. Удалить HANDOFF (коммит удаления).
3. Выполнить план ниже. Уточнять у автора только настоящие блокеры; объём и
   формулировки в рамках плана выбирать самостоятельно.
4. После работы: `npm run check` → `git add -A` → коммит → `git push origin main`.

## Статус на момент передачи

- 58 модулей, `course.html` 6.8 MB, `npm run check` — 0 замечаний.
- Последний коммит `d2d1ab3` — миграция примеров под мажоры и pg-boss 12.42:
  - @hyzyla/pdfium 3 API в модулях 15/16 переписан;
  - pg-boss 12.42.1 — per-call `{ db: adapter }` в модуле 18, DAG через `flow()`;
  - OTel 0.302 — `metricReaders`, `sdk.start()`, `requestHook`;
  - vite-plugin-pwa 2, BundleMon 3, p-retry 9, quick-lru 8 проверены;
    Puppeteer обновлён до 26.2.0 (API в примерах не используется);
  - закрыты open-пункты #5, #9, #11 в `docs/CONTEXT.md`.
- Открыто и не входит в эту итерацию: внешняя юридическая вычитка модулей
  56–58 (open #10); подтверждение автором деталей кейсов 27–40, 51–55, 56–58;
  строка 52 про 5xx и `idempotencyKey`.
- Новые проекты проверены на целевые пакеты: `GefestPole`, `GefestSvai`,
  `KompleksCustomers`, `KompleksMap` их не используют. Но в них есть практика
  для новых тем — источник плана ниже.

## План: новые темы и разделы

### 1. Новый модуль 59 — «Локальные офлайн-приложения и файловые протоколы»

Каталог: `59-local-offline-apps/` — `README.md` + `GLOSSARY.md`.
Источники фактов и примеров (читать перед написанием, цифры не выдумывать):
- `D:\GitHub\GefestPole\README.md`, `docs/CONTEXT.md`, `scripts/smoke.js` (CDP smoke);
- `D:\GitHub\GefestSvai\README.md`, `docs/CONTEXT.md` (Node 24 + TypeScript 7,
  SVG → PDF, шрифтовые профили, артефакты, снимки);
- `D:\GitHub\KompleksCustomers\README.md`, `docs/CONTEXT.md` (offline React/AG Grid,
  staging, SQL-патч).

Структура по `Prompt.md` (заголовок, blockquote, «Актуальные версии»,
тематические разделы, «Реальный кейс», «Антипаттерны», «Anti-checklist ☠️»,
«Задачи AI-кодеру», «Чеклист архитектора», финальная строка модуля).

Содержание (6 тем):
1. **Когда приложение живёт без сервера.** Local-first/offline, чистое
   ES-модульное приложение в браузере против сборщика; когда zero-dep оправдан,
   а когда нет; сборка в один HTML-файл; границы применимости.
2. **Файловый контракт проекта.** ZIP-контейнер `.gp`/`.gs`:
   `manifest.json`, `project.json`, `preview.png`; streaming unzip с потолком
   фактического размера и защитой от zip-bomb; версия схемы, строгая валидация
   импорта, миграция v0 → v1; транзакционная загрузка состояния с откатом.
3. **Файловое сохранение в браузере.** File System Access API в Chromium и
   fallback (скачивание + `<input type=file>`) в остальных; IndexedDB как
   хранилище привязки к файлу, недавних проектов и версий перед перезаписью;
   один job и поколение для файловых операций, таймаут превью, гонки
   открытия/сохранения.
4. **Состояние без DOM.** Фабрика состояния и действий без DOM, undo/redo
   снимками, `loadProjectTransactional`, лимиты коллекций и строк, тесты модели
   в Node без браузера; почему бизнес-логика не должна жить в обработчиках DOM.
5. **Сборка, TypeScript и проверка артефактов.** Node 24 исполняет TypeScript
   напрямую, TS 7 только для `typecheck`; SVG → PNG/PDF через headless-браузер;
   профили встраивания шрифта (woff2/ttf/external/substitute/outline);
   структурная проверка артефактов (сигнатура, размер, страница, шрифт,
   контент) и детерминированные снимки как регрессия.
6. **Безопасность и границы.** CSV-выгрузка: UTF-8 BOM, `;`, CRLF, десятичная
   запятая, защита от формул после ведущих пробелов/табов/управляющих символов;
   локальный статический сервер только на `127.0.0.1`, dot-пути 403, битый URL
   400; что локальное приложение НЕ защищает (XSS, чужой файл, фишинг).

Обязательно: в каждом тематическом разделе — «Граничные случаи — где ломается»
или встроенный блок с поломками и **практический вывод для архитектора**;
1 mermaid-диаграмма (диаграмм станет 11); минимум 2 задачи AI-кодеру с
«Формулой:»; Anti-checklist 5–7 пунктов; реальный кейс на GefestPole/GefestSvai
с честными числами из их README/CONTEXT (633 теста, 17 шагов CDP smoke и т. п. —
сверить перед вставкой). Версии в таблице «Актуальные версии»: Node 26 Active
LTS / 24 maintenance, TypeScript 7.0.2, Chromium/File System Access API,
IndexedDB, React 19 / AG Grid 36 (только если упоминаются), Vite 8 (если нужен).

`59-local-offline-apps/GLOSSARY.md` — термины модуля по алфавиту (латиница
первой, потом кириллица), только термины из модуля: local-first/offline-first,
File System Access API, IndexedDB, zip-bomb, streaming unzip, manifest,
transactional load, undo/redo, CDP smoke, snapshot/artifact check, font
embedding profile, standalone build, CSV injection, generation guard и др.

### 2. Разделы в существующие модули

- **44-browser-use-computer-use** (и короткая ссылка/пункт в 21-testing):
  подраздел «CDP smoke без Playwright/Puppeteer» — headless Chrome/Edge через
  DevTools Protocol: отдельный профиль, случайный порт, встроенный WebSocket,
  шаги сценария, сбор ошибок консоли и сети, порог падения. Источник —
  GefestPole `scripts/smoke.js` (17 шагов). Указать границы: только Chromium,
  протокол хрупкий, Playwright остаётся для кросс-браузера. Обновить глоссарий
  44 (CDP/smoke) и чеклист.
- **49-sql-database-design**: подраздел в §2.4 (миграции) — staging-БД SQLite
  отдельно от боевой, `PRAGMA user_version` и миграция legacy-баз, guard по
  исходному значению и патч под legacy MySQL 5.0 (cp1251, `NULL`/`''`,
  частичное применение MyISAM и откат из бэкапа). Источник — KompleksCustomers.
- **57-reconciliation-without-erp**: подраздел в §6 (сверка как процесс) —
  staging-слой правок без записи в учётную систему: `before → after`, источник
  и важность, отклонённое запоминается, stale после нового дампа, массовая
  приёмка в одной транзакции; SQL-патч только принятых правок. Граничный случай
  и практический вывод. Обновить глоссарий 57 и чеклист.
- **56-accounting-document-graph**: подраздел в §7 (правило отбора проверок) —
  «предложения вместо формы»: детерминированные правила дают `было → станет` с
  источником/важностью, manual и конфликты не автоприменяются, «Принять
  безопасные (N)» одной транзакцией, дубли/конфликты реквизитов — в ручные
  предложения. Источник — KompleksCustomers. Обновить глоссарий 56 и чеклист.
- **58-tax-compliance-preflight**: в финале заменить «Курс пройден…» на
  «Следующий: Модуль 59 — Локальные офлайн-приложения и файловые протоколы»
  (ссылка на `../59-local-offline-apps/README.md`), чтобы не было двух финалов.
- Мелочи из новых проектов можно дать граничными случаями там же, без
  раздувания: offline React 19 + AG Grid 36 через локальный Vite (без CDN);
  кэш ответов важнее секретного ключа в обогащении (57); пересборка среза из
  дампа (49/57).

### 3. Инфраструктура и счётчики

- `scripts/modules.mjs`: добавить
  `59: { dir: '59-local-offline-apps', name: 'Локальные офлайн-приложения и файловые протоколы' }`.
- `scripts/build-html.mjs`: добавить трек в `tracks` (например
  `Local-first / Offline`, range `[59, 59]`); при необходимости обновить
  meta description (число модулей там уже `${LAST_MODULE}`).
- Счётчики `58` → `59` в `README.md`, `AGENTS.md`, `ARCHITECTURE_LANDSCAPE.md`,
  `QUICKREF.md` (аудит `STALE_COUNT` проверяет именно эти файлы; `Prompt.md`
  синхронизировать вручную). В `ARCHITECTURE_LANDSCAPE.md` обновить ASCII-карту,
  список треков, cross-cutting и добавить production-систему «Local-first
  инструмент». В `QUICKREF.md` — строку модуля 59.
- `TOOLS_COMPARISON.md`: добавить раздел/строки для локального контура (File
  System Access API, IndexedDB, ZIP/streaming, headless CDP без Playwright,
  standalone HTML) с «когда брать / когда не брать».
- `GLOSSARY.md` (корень): добавить термины модуля 59 в правильные буквы; сборка
  `glossary-links.mjs` сама расставит ссылки, но термины должны быть.
- `docs/CONTEXT.md`: статус «Всего модулей 59», «Сборка 59/59», строка статуса
  модуля 59, журнал работ; `docs/DECISIONS.md` — append-only решение о модуле
  59 и новых разделах; `docs/REVIEW_NOTES.md` — что проверить автору (факты из
  GefestPole/GefestSvai/KompleksCustomers, числа тестов/шагов smoke, границы
  применимости).
- `course.html` пересобрать через `npm run check`; commit + push.

### 4. Проверка и критерии готовности

- `npm run check` → 59 модулей, 63 секции, 11 диаграмм, «Аудит: проблем не найдено».
- Новый модуль проходит `STRUCTURE` (Актуальные версии, Задачи AI-кодеру,
  Чеклист архитектора, Граничные случаи, практический вывод), у него есть
  `GLOSSARY.md`.
- Существующие номера разделов не сдвигать — только добавлять подразделы, чтобы
  не ломать якоря и ссылки «§N».
- Термины и счётчики синхронизированы; `course.html` закоммичен.
- Коммит и пуш в `main`; после удаления HANDOFF — отдельный коммит удаления.

## Решения, которые не переспрашивать

- Модуль 59 — отдельный, не размазывать его по 27/48; существующие модули
  получают только прицельные подразделы.
- Факты и цифры брать только из файлов проектов-источников; если число не
  подтверждено — писать качественно, без выдуманного замера.
- Новых `.md` кроме `59-local-offline-apps/README.md`,
  `59-local-offline-apps/GLOSSARY.md` и HANDOFF не создавать; план не выделять
  в отдельный файл.
- Модели вне раздела «Актуальные версии» не упоминать; TOC руками не править.

## Ключевые файлы

- `scripts/modules.mjs`, `scripts/build-html.mjs`, `scripts/audit.mjs`
- `docs/CONTEXT.md`, `docs/DECISIONS.md`, `docs/REVIEW_NOTES.md`
- `README.md`, `AGENTS.md`, `Prompt.md`, `QUICKREF.md`, `ARCHITECTURE_LANDSCAPE.md`,
  `TOOLS_COMPARISON.md`, `GLOSSARY.md`
- `44-browser-use-computer-use/README.md`, `49-sql-database-design/README.md`,
  `56-accounting-document-graph/README.md`, `57-reconciliation-without-erp/README.md`,
  `58-tax-compliance-preflight/README.md`
- Источники: `D:\GitHub\GefestPole`, `D:\GitHub\GefestSvai`,
  `D:\GitHub\KompleksCustomers`, `D:\GitHub\KompleksMap`

## Команды для проверки

```bash
npm run check
```

Ожидаемый вывод: 59 модулей, 63 секции, 11 диаграмм, «Аудит: проблем не найдено».

## Следующий шаг

Читать HANDOFF, удалить его коммитом и выполнять план: модуль 59 → разделы
44/49/56/57 (и финал 58) → счётчики/треки/глоссарии → `npm run check` →
обновить docs → commit/push.
