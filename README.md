# sthemes — Полное руководство по разработке

Репозиторий содержит подробные руководства и гайдлайны по разработке веб-приложений на **Next.js 16**, **React 19**, **TypeScript**, **Tailwind CSS v4** и **shadcn/ui**.

---

## 📚 Содержание

### General (Основные принципы)

1. **[Безопасность: XSS и CSRF](general/01-security-xss-csrf.md)**
   - Фундаментальные основы XSS и CSRF атак
   - Три вида XSS и защита от них в Next.js / React
   - Защита от CSRF в Next.js приложениях
   - Чеклист для Senior-разработчика

2. **[Загрузка данных и сетевые запросы](general/02-data-fetching.md)**
   - Асинхронные запросы в браузере
   - Race Conditions и их обработка
   - Дедупликация запросов
   - Retry с Exponential Backoff и Jitter
   - Stale-While-Revalidate паттерны
   - React 19: use() и новые паттерны
   - Next.js 16 App Router: кэш и DAL

3. **[Доступность (Accessibility)](general/03-accessibility.md)**
   - Принципы создания доступных интерфейсов
   - WCAG стандарты и рекомендации
   - Интеграция с React и Next.js

4. **[Code Splitting](general/04-code-splitting.md)**
   - Оптимизация бандлов
   - Ленивая загрузка компонентов
   - Динамические импорты в Next.js

5. **[Browser Rendering](general/05-browser-rendering.md)**
   - Жизненный цикл рендеринга в браузере
   - Performance оптимизация
   - CSR, SSR и другие стратегии рендеринга

6. **[AI Agent UI/UX Guideline](general/ai_agent_ui_ux_guideline.md)**
   - Операционный справочник для агентов при создании UI
   - Принципы FAANG-level UX/UI
   - Принципы дизайн-мышления
   - Стек: Next.js 16, React 19, TypeScript, Tailwind CSS v4, shadcn/ui

---

## 🎯 Для кого этот репозиторий

- **Frontend-разработчики** на Next.js и React
- **Senior-разработчики** ищущие best practices
- **AI Agents / Cursor Rules** для работы с кодом
- **Команды**, нуждающиеся в стандартизации подходов

---

## 🔧 Стек

- **Next.js 16** (App Router)
- **React 19**
- **TypeScript**
- **Tailwind CSS v4**
- **shadcn/ui** (Radix UI)

---

## 📝 Версия

Последнее обновление: 28 Май 2026
