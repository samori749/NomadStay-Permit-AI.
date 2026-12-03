# Как загрузить NomadStay на GitHub и включить сайт

Эта папка — готовая копия проекта **без** служебной папки `.git`. Всё, что нужно
для работы сайта, уже внутри. Можно загружать как есть.

## Вариант 1. Через сайт GitHub (без установки программ)

1. Войдите на [github.com](https://github.com) → **New repository**.
2. Имя: `NomadStay-Permit-AI` (символ `&` GitHub не разрешает).
   Тип: **Public** или **Private**. Не добавляйте README — он уже есть.
3. На странице пустого репозитория нажмите **uploading an existing file**.
4. Перетащите **всё содержимое** этой папки мышкой на страницу GitHub
   (файлы и папки, не саму папку):
   `index.html`, `pitch.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`,
   `assets`, `js`, `docs`, `workers`, `.github` и остальные файлы.

   > Кнопка «choose your files» умеет выбирать только файлы. Папки `assets`,
   > `js`, `docs`, `workers`, `.github` добавляются **только перетаскиванием
   > мышкой**. Без них сайт не откроется, поэтому не удаляйте их.
5. Нажмите **Commit changes**.

> Важно: `.nojekyll`, `.github`, `.gitignore` — скрытые на некоторых системах.
> Включите показ скрытых файлов, иначе GitHub Pages и автодеплой не заработают.

## Вариант 2. Через Git (если установлен)

Откройте терминал в этой папке:

```bash
git init -b main
git add -A
git commit -m "NomadStay & Permit AI: offline-first PWA"
git remote add origin https://github.com/ВАШ-ЛОГИН/NomadStay-Permit-AI.git
git push -u origin main
```

Если Git просит имя/почту:

```bash
git config user.name "Ваше Имя"
git config user.email "ваша@почта"
```

## Включить сайт (GitHub Pages)

1. В репозитории: **Settings → Pages**.
2. **Source**: `GitHub Actions` (не «Deploy from a branch»).
3. Откройте вкладку **Actions** и дождитесь зелёной галочки `Deploy PWA to GitHub Pages`.
4. Сайт появится по адресу:
   `https://ВАШ-ЛОГИН.github.io/NomadStay-Permit-AI/`

Если Actions не запускаются: **Settings → Actions → General → Allow all actions**.

## Что уже работает без сервера

Сайт полностью работает в демо-режиме: брони, офлайн-очередь, карта, пропуск,
4 языка, установка на телефон. Данные хранятся в браузере посетителя.

## Подключить бесплатный сервер (необязательно)

Инструкция: `docs/FREE-SERVERS.md`.

Кратко:

1. Cloudflare → Worker + D1 (free-tier).
2. Задеплоить `workers/api/src/index.js`, выполнить `workers/api/schema.sql`.
3. Вставить URL Worker в `js/config.js`:

```js
window.NS_CONFIG = {
  apiBase: "https://nomadstay-api.ВАШ-АККАУНТ.workers.dev",
  ...
};
```

4. Запушить изменение. В шапке сайта появится «Облако · синхронно».

## Что показать жюри

- `index.html` — само приложение.
- `pitch.html` — одностраничный питч (кнопка «Сохранить PDF»).
- `docs/PITCH.md` — полный питч.
- `docs/DEMO.md` — сценарий демо на 3 минуты.
- `docs/JUDGE-QA.md` — ответы на вопросы жюри.
- `docs/FREE-SERVERS.md` — бесплатный бэкенд.

## Проверка перед отправкой

- [ ] Открывается `https://ВАШ-ЛОГИН.github.io/NomadStay-Permit-AI/`.
- [ ] В шапке видна плашка «Демо · офлайн» (или «Облако», если подключён Worker).
- [ ] Работает кнопка «Сеть есть» и офлайн-бронь.
- [ ] Открывается `pitch.html`.
- [ ] На телефоне сайт добавляется на главный экран.

Контакты проекта: **nomadstay355@gmail.com**
