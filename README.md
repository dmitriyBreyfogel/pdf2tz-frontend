# pdf2tz frontend

Интерфейс для загрузки PDF-инструкции и получения черновика ТЗ в DOCX со списком расходников. Это Git submodule backend-репозитория `pdf2tz`; рабочую версию обоих компонентов запускайте из корня backend через Docker Compose по `README.md` основного репозитория.

Стек: React, TypeScript, Vite, Nginx. Ключ RouterAI хранится только на backend. Выбранные фрагменты текста инструкции передаются через RouterAI модели, выбранной пользователем; PDF сначала загружается на backend. Готовый документ необходимо сверять с исходной инструкцией.

## Разработка на компьютере

Нужны Node.js 22+ и запущенный backend на `http://localhost:8081` (Java 21; его запуск описан в основном README). Из каталога `frontend`:

```bash
npm ci
npm run dev
```

Откройте адрес, который покажет Vite, обычно `http://localhost:5173`. Запросы браузера к `/api/*` Vite перенаправляет на backend. Если backend работает на другом адресе, создайте локальный `.env` на основе `.env.example` и укажите, например:

```dotenv
VITE_API_BASE_URL=
VITE_BACKEND_PROXY_TARGET=http://localhost:8081
```

`VITE_API_BASE_URL` оставляйте пустым для относительных запросов с того же origin. `VITE_BACKEND_PROXY_TARGET` нужен только серверу Vite при `dev` и `preview`; он не настраивает Nginx в Docker. Не записывайте `ROUTERAI_API_KEY` в frontend `.env` или `VITE_*` переменные: они не предназначены для секрета.

## Проверка production-сборки

```bash
npm run build
npm run preview
```

`npm run build` выполняет TypeScript-проверку и собирает `dist/`. `npm run preview` обычно доступен на `http://localhost:4173`; он также проксирует `/api/*` на адрес `VITE_BACKEND_PROXY_TARGET`. Для работающего сценария генерации backend должен быть запущен и иметь ключ RouterAI и доступ к BGE-M3.

Проверка API через Bash:

```bash
curl --fail http://localhost:4173/api/v1/maintenance/models
```

В Windows PowerShell используйте `curl.exe` или `Invoke-WebRequest -UseBasicParsing`.

## Запуск вместе с backend

Frontend Dockerfile собирает `dist/` и отдаёт его через Nginx. Отдельный контейнер frontend без backend не обеспечит работу `/api/*`: конфигурация Nginx направляет запросы на сервис `backend:8081` в общей сети Compose. Из **корня backend-репозитория** после настройки его `.env` и установки BGE-M3 выполните:

```bash
docker compose up -d --build
```

По умолчанию интерфейс откроется на `http://localhost:8080`. На сервере адрес будет `http://<IP_сервера>:8080`, если порт разрешён firewall; порт меняется через `PDF2TZ_FRONTEND_PORT` в корневом `.env`. Для домена и HTTPS требуется отдельный reverse proxy. Backend не публикуется напрямую на хосте. Перед открытием сервиса внешним тестировщикам настройте ограничение доступа: API не имеет встроенной авторизации, а вызовы модели платные.

## Контракт с backend

- `GET /api/v1/maintenance/models` возвращает доступные модели; до его ответа по умолчанию выбрана Terra. Загрузка списка не сбрасывает выбранную пользователем модель.
- `POST /api/v1/maintenance/document` принимает multipart-поля `file` (PDF) и `modelCode`, возвращает `multipart/mixed` с DOCX, планом и расходниками.
- Backend и Nginx ограничивают размер загрузки 200 МБ. Для сканов без текстового слоя OCR пока нет.

Если интерфейс открывается, но запросы не проходят, проверьте `VITE_BACKEND_PROXY_TARGET` в локальном режиме или `docker compose logs frontend backend` в Docker. Ошибка об отсутствии `ROUTERAI_API_KEY` исправляется в конфигурации backend, не frontend.

## Ветки

- `main` — стабильная база;
- `dev` — ветка активной разработки.
