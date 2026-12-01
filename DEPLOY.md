# Деплой «Кулинарного трекера» в облако

Архитектура: **Vercel** (бэкенд, Hobby — бесплатно) + **Netlify** (прокси
`/api/*`, бесплатно) + **Turso** (БД, бесплатно) + **GitHub Pages** (фронт).

Зачем прокси: у некоторых провайдеров заблокированы edge-подсети, которые
DNS отдаёт для `*.vercel.app` (и `*.onrender.com`). Домен `*.netlify.app`
такие сети открывают, а запрос к Vercel уходит уже с серверов Netlify.
Браузер общается только с `https://<сайт>.netlify.app`.

Все сервисы бесплатны и не требуют карты.

## 0. Предварительно

- Аккаунт GitHub с этим репозиторием.
- Аккаунт Vercel (регистрация по e-mail или через GitHub) — https://vercel.com
- Аккаунт Netlify (регистрация через GitHub) — https://netlify.com
- Аккаунт Turso — https://turso.tech (регистрация через GitHub, карта не нужна).
- Turso CLI (для Windows — в WSL или Git Bash):

  ```bash
  curl -sSfL https://get.tur.so/install.sh | bash
  turso auth signup
  ```

## 1. Создать БД в Turso

```bash
turso db create kulinar
turso db show kulinar --url          # -> libsql://kulinar-<...>.turso.io
turso db tokens create kulinar       # -> токен доступа
```

Сохраните оба значения: это будущие `DATABASE_URL` и `TURSO_AUTH_TOKEN`.

## 2. Секреты локально

В `backend/.env.local` (файл в `.gitignore`, в репозиторий не попадает):

```
DATABASE_URL=libsql://kulinar-<...>.turso.io
TURSO_AUTH_TOKEN=<токен из шага 1>
ADMIN_PASSWORD=<пароль админа>
ALLOWED_ORIGIN=https://<username>.github.io,http://localhost:5500,http://127.0.0.1:5500
```

Локальные origins нужны только для тестов на ПК, их можно не указывать.

## 3. Задеплоить бэкенд на Vercel

Конфиг уже в репозитории: `backend/vercel.json` (регион `fra1`, лимит 60 с),
`backend/.python-version` (Python 3.12), `backend/.vercelignore`.

```bash
npm i -g vercel          # один раз
cd backend
vercel login             # откроется браузер
vercel link --yes --project kulinar-backend
```

Переменные окружения (Production) — четыре штуки:

```bash
vercel env add DATABASE_URL production --value "<...>" --type config --yes --force
vercel env add ALLOWED_ORIGIN production --value "<...>" --type config --yes --force
vercel env add TURSO_AUTH_TOKEN production --value "<...>" --type secret --yes --force
vercel env add ADMIN_PASSWORD production --value "<...>" --type secret --yes --force
```

Внимание: `vercel env add --value` сохраняет значение в истории командной
оболочки. Если это смущает — добавляйте через дашборд: Project → Settings →
Environment Variables.

Деплой и проверка:

```bash
vercel deploy --prod --yes
curl https://kulinar-backend.vercel.app/api/health   # {"status":"ok"}
```

При первом старте бэкенд создаст таблицы в Turso и зальёт «Супы: Борщ, Харчо,
Гаспачо».

> Автодеплой по `git push` включается в дашборде Vercel (Project → Settings →
> Git), но требует, чтобы к аккаунту Vercel был привязан вход через GitHub.
> Без этого после каждого изменения кода нужно запускать `vercel deploy --prod`.

## 4. Поднять прокси на Netlify

Каталог `deploy/netlify` — статический сайт из двух файлов:
`_redirects` (проксирование `/api/*` на Vercel) и `index.html` (заглушка для
корня). Заголовок `Cache-Control: no-store` для API присылает сам бэкенд
(см. `no_store` в `app.py`), поэтому меню не залипает в edge-кэше Netlify.

```bash
npm i -g netlify-cli     # один раз
netlify login            # откроется браузер
netlify sites:create --name kulinar-api
netlify deploy --dir deploy/netlify --prod --site <site-id из вывода>
```

Если имя `kulinar-api` занято, Netlify предложит свободное — используйте его
и обновите `deploy/netlify/_redirects`, если меняли адрес Vercel.

**Важно:** новый проект Netlify по умолчанию приватный (team login
protection) и отдаёт 401 на все запросы. В дашборде: Project configuration →
General → Visitor access → Project visibility → **Public** → Save.

Проверка:

```bash
curl https://kulinar-api.netlify.app/api/health        # {"status":"ok"}
curl -i -X OPTIONS https://kulinar-api.netlify.app/api/categories \
  -H "Origin: https://<username>.github.io" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: content-type,authorization"
# 200 и Access-Control-Allow-Origin: https://<username>.github.io
```

## 5. Обновить фронтенд

В `docs/index.html` адрес бэкенда — это адрес Netlify-прокси:

```js
const BACKEND_URL = "https://kulinar-api.netlify.app";
```

## 6. Включить GitHub Pages

1. Запушить `docs/index.html` в репозиторий.
2. Repository → Settings → Pages → Source: `Deploy from a branch`,
   Branch: `main`, папка `/docs`. Сохранить.
3. Через пару минут сайт откроется по адресу
   `https://<username>.github.io/<repo>/`.

## 7. Проверка

```bash
ADMIN_PASSWORD='<пароль>' bash backend/smoke_test.sh https://kulinar-api.netlify.app
# Пройдено: 66, провалено: 0
```

Ручные проверки в браузере — по чек-листу из `tz.txt` (п.12): вход админа,
добавление/переименование/удаление, режим гостя, мобильная вёрстка.

## Обновление кода

- Фронт: `git push` в `main` — GitHub Pages обновится сам (кэш браузера может
  задержать на пару минут).
- Бэкенд: `cd backend && vercel deploy --prod --yes` (или автодеплой, если
  подключён Git). Прокси на Netlify трогать не нужно — он проксирует по пути.
- Если изменился каталог `deploy/netlify`: `netlify deploy --dir deploy/netlify
  --prod --site <site-id>`.

## Полезное

- Логи Vercel: `vercel logs https://kulinar-backend.vercel.app` или дашборд
  проекта → Deployments → Functions.
- «Не удалось подключиться к серверу»: проверить `/api/health` через прокси;
  убедиться, что origin сайта есть в `ALLOWED_ORIGIN` (протокол и домен должны
  совпадать точно); при необходимости передеплоить бэкенд после правки env.
- `*.vercel.app` может быть недоступен из некоторых сетей — для этого и нужен
  прокси. Напрямую ходить на Vercel из браузера не нужно.
- Локальная разработка без облака:

  ```bash
  cd backend
  DATABASE_URL="file:local.db" ALLOWED_ORIGIN="http://localhost:5500,http://127.0.0.1:5500" \
      uvicorn app:app --host 127.0.0.1 --port 8000
  ```

  `local.db` создастся рядом с `app.py` и не попадёт в git.

  Фронт для локального теста: `python -m http.server 5500` в каталоге `docs`,
  открыть `http://localhost:5500`.
- `render.yaml` оставлен как исторический резерв: Render больше не используется
  (его адрес `*.onrender.com` тоже блокируется в проблемных сетях).
