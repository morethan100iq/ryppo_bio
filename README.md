# ryppo profile

Мой сайт.

<<<<<<< HEAD
## Запуск

`npm run dev` — локально. `npm run build` — сборка в `dist/` с проверкой ресурсов.

## Текст

Всё в `index.html`. Разделы: `about / projects / stack / contact` (01–04), общий шаблон `.section-heading`. Лейблы короткие, на английском; описания — на русском. Названия проектов и технологий не трогаем.

## Вёрстка

Токены в `:root` (`styles.css`): чёрный фон, cyan `#75e4f7`, типографика, сетка. Размеры фиксированные, без `clamp()`; отрицательный трекинг оставлен только на декоративных гигантских надписях. `--page-width` / `--page-gutter` задают общую ширину, вертикальная линия идёт через секции. Декоративные надписи скрыты от скринридеров, фокус не обрезается.

Шрифты: `--display` — TT Travels Next (логотип, заголовки, CTA), `--sans` — Cygre (текст, карточки, навигация), `--mono` — Geist Mono (номера, статусы, подписи).

Hero: 60svh, короткая подпись и ссылка `01 / about`, текст приподнят над нижней кромкой. Parallax до 28 px в общем обработчике прокрутки, выключен при `prefers-reduced-motion`. HurmoBot — отдельный `.featured-project`: 60% блока на десктопе, до 860 px одна колонка; наведение и фокус дают cyan-рамку и лёгкий зум картинки.

projects: под HurmoBot — карточка видео-бота поменьше, без подписи, и ARCHIVE со строками LycheVPN, pro100code, wishlist. Статусных пилюль и лейблов нет: `open` — cyan с подчёркиванием, в ARCHIVE — `archived`. Ссылки на ботов указаны автором; на отключённую веб-часть LycheVPN ссылки нет.

stack: `code`, `backend`, `infra`, `bots / api` в две колонки, без иконок и рамок; на узких экранах одна колонка.

Раздел 04: «Есть идея — пиши.», крупная ссылка `@ryppo ↗`, фоновая надпись `ryppo.`. При наведении и фокусе ссылка становится cyan, подчёркивание раскрывается слева направо. Footer: `RYPPO.`, `ryppo / 2026`, Telegram/GitHub, `↑ Наверх`. Плавающая стрелка скрывается, когда видна нижняя ссылка.

## Скрипты

Подключён только `main.js`: меню, раскрытие контента, прокрутка, parallax. Старые `reveal.js`, `liquid-glass-*`, `ice-display.css` удалены, сборка чистит только `dist/`. При `prefers-reduced-motion` анимации и parallax выключены. Без JS навигация и контент доступны.

## Ассеты и лицензии

Картинки проектов — `public/assets/projects/`, WebP, до 960 px. Тяжёлые исходники в `pic/` игнорируются Git. OG-картинка `public/assets/og-ryppo.png` — 1200×630, локальный Unbounded; исходник — `scripts/og-image.html`.

`TT Travels Next` — триал из локального архива, только для локального теста. Trial-лицензия TypeType запрещает выкладывать шрифт на публичную страницу без письменного разрешения: перед публикацией получите разрешение или Webfont-лицензию.

Cygre Regular/Medium/SemiBold — локально, TTF. Комплект: https://www.fonts.uprock.ru/fonts/cygre, автор: https://randommaerks.gumroad.com/l/rm_cygre, лицензия: `public/assets/fonts/Cygre-EULA.pdf`. Geist Mono (кириллица) — Google Fonts v6, `public/assets/fonts/OFL-Geist.txt`, https://github.com/vercel/geist-font. `scripts/download-assets.mjs` сохраняет кириллицу при повторной загрузке.

## Публикация

Домен не выбран. Когда появится — задайте `SITE_URL` и запустите `npm run build`: добавятся canonical, `og:url` и абсолютные URL для OG/Twitter. Без переменной пути относительные; шаринг проверьте после выкладки.
=======
>>>>>>> 56d694d5289ca9b09ea7d7337c2c2c89d13dbc80
