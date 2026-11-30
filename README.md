# 🌌 ALPHASTATES — 3D Portfolio

Современное портфолио разработчика с интерактивной 3D-графикой, кастомным курсором, горизонтальным слайдером проектов и звуковым сопровождением.

## 🚀 Демо

🔗 [Открыть сайт](https://alphastatex.github.io/alpha-3d/)

## 💼 Проекты в портфолио

- ☕ **[Ombre Coffee](https://alphastatex.github.io/ombre-coffee/)** — лендинг с CRM и Telegram Mini App.
- 💈 **[Brutal Style](https://alphastatex.github.io/barbershop/)** — бруталистичный лендинг с интеграцией Telegram.
- 🎮 **[Neon Arena](https://alphastatex.github.io/neon-arena/)** — киберспортивный клуб (Vite + Canvas 2D + Web Audio).
- 🪑 **[PAZZ](https://alphastatex.github.io/pazz/)** — демо-кейс мебельного бренда: editorial-сетка, каталог на 8 позиций и 2.5D-сцена шип-паза на CSS/GSAP.
- **[FORM & SPACE](https://alphastatex.github.io/form-space/)** — портфолио-кейс вымышленного архитектурного бюро: MPA на Vite + Three.js, WebGL-hero со scroll-орбитой и fallback, RU/EN, WebP/AVIF, page transitions и интерактивный SVG-план. Изображения — концепт-визуализации.

## 🛠 Стек технологий

- **Фронтенд:** Vanilla JS (ES-модули), HTML5, CSS3
- **3D-графика:** Three.js (WebGL, Post-processing / UnrealBloomPass)
- **Анимации:** GSAP (ScrollTrigger, Timeline), Lenis (Smooth Scroll)
- **Звук:** Web Audio API (процедурная генерация)
- **Сборка и деплой:** Vite, GitHub Actions (CI/CD)

## ✨ Главные фичи

- **Интерактивная 3D-сфера:** реагирует на курсор, взрывается при клике и скролле, пост-обработка через `UnrealBloom`.
- **Горизонтальный слайдер проектов:** Drag-to-scroll (перетаскивание мышкой), плавная инерция и примагничивание к центру на GSAP. Модальные окна с превью кейсов.
- **Превью «прокрутка сайта»:** у всех пяти кейсов в карточке лёгкая обложка; высокий кадр живого лендинга догружается при первом hover и плавно прокручивается сверху вниз за 10 с, в модалке — с той же скоростью. Без привязки к позиции курсора. На мобилке и при `prefers-reduced-motion` — статичная обложка.
- **Умный редактор кода:** кастомный парсер с подсветкой синтаксиса (как в VS Code) и процедурным звуком механической печати (Web Audio API) с рандомным ритмом и частотой.
- **Кастомный курсор:** инверсионный курсор с магнетизмом на кнопках и изменением состояния при наведении на работы.
- **Плавный скролл:** полная интеграция Lenis с анимациями GSAP ScrollTrigger.
- **Адаптив:** полная перестройка сеток и отключение тяжелых эффектов на мобильных устройствах.

## 🖼 Превью проектов

- `public/images/<project>-cover.{avif,webp}` — лёгкая 16:9-обложка.
- `public/images/<project>-scroll.{avif,webp}` — высокий кадр live-лендинга (1280 px, reduced-motion). Грузится только при первом hover.
- В HTML: `<picture>` + `data-preview-src` / `data-preview-fallback`. Пути относительные (`images/...`), потому что Vite не переписывает data-атрибуты под base `/alpha-3d/`.
- В `main.js`: hover-load, `object-position` 0→100% за 10 с, модалка с той же авто-прокруткой; на мобилке и при `prefers-reduced-motion` — статичная обложка.
- Кадры снимаются Playwright (fullPage, 1280 px, reduced-motion) и сжимаются `sharp` в WebP/AVIF.
- Legacy PNG-обложки и шаблонные ассеты Vite удалены; в `public/images` остались только используемые файлы.

## 🚀 Деплой

- `npm run dev` — локальная разработка, `npm run build` — сборка в `dist/`.
- `npm run deploy` — публикация `dist` в ветку `gh-pages`.
- В репозитории также есть `.github/workflows/deploy.yml` (запуск на push в `main`). После изменений проверяй live.
