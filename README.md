# Портфолио — Pavel Retunskih

🌐 **[portfolio-umber-psi-73.vercel.app](https://portfolio-umber-psi-73.vercel.app)**

Личный сайт-портфолио в стилистике редактора кода: обо мне, проекты,
сниппеты кода и форма связи. Next.js 15 (App Router), TypeScript, Tailwind CSS.

![Главная страница](./docs/screenshot.png)

## Что внутри

**Игра «Змейка» на главной.**
Игровой цикл на `setInterval`, а актуальное состояние (змейка, направление,
еда) хранится в `useRef`, чтобы цикл не захватывал устаревшие значения
из замыканий. Разворот на 180° блокируется, еда не появляется на теле змейки.
Управление стрелками и экранными кнопками.

**Проекты с фильтрацией на сервере.**
Страница проектов — серверный компонент: выбранные технологии хранятся
в `searchParams`, фильтрация выполняется на сервере, поэтому состояние
фильтра живёт в URL и им можно поделиться ссылкой.

**Сниппеты кода из GitHub Gists.**
Route Handlers проксируют GitHub API с токеном на сервере — токен не попадает
в браузер. Прокси содержимого принимает только HTTPS и хосты из белого списка
(`api.github.com`, `gist.githubusercontent.com`, `raw.githubusercontent.com`),
чтобы его нельзя было использовать для запросов на произвольные адреса.
Подсветка синтаксиса — Prism.

**Форма связи → Telegram.**
React Hook Form + Zod на клиенте, отправка через Route Handler в Telegram Bot API:
сообщения с сайта приходят прямо в мессенджер.

**Раздел «Обо мне»** — динамические маршруты `about_me/[slug]` с данными
из API-роута; состояния загрузки через `loading.tsx` и скелетоны карточек сниппетов.

**Адаптивность** — отдельное мобильное меню и бургер, кастомные скроллбары.

## Стек

Next.js 15 (App Router, Route Handlers, Turbopack) · React 19 · TypeScript ·
Tailwind CSS · Radix UI · React Hook Form · Zod · Embla Carousel ·
Prism / react-syntax-highlighter · Vercel Analytics и Speed Insights ·
Next Bundle Analyzer

## Запуск

```bash
npm install
npm run dev
```

Переменные окружения:

| Переменная | Назначение |
|---|---|
| `BOT_TOKEN`, `CHAT_ID` | Telegram-бот для формы связи |
| `GITHUB_GISTS_TOKEN`, `GITHUB_GISTS_URL` | Загрузка сниппетов из GitHub Gists |
| `API_URL` | Базовый адрес сайта для серверных запросов к API-роутам |

Анализ бандла: `npm run analyze`.

---

Дизайн — на основе шаблона из Figma Community.
Другие проекты: **[Zapison](https://github.com/Pavel-Retunskih/zapison-showcase)** —
платформа онлайн-записи к мастерам (Next.js + NestJS, в проде).
