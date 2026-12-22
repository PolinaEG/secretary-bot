# Помощник секретаря в Slack

Бот отвечает в личных сообщениях только тем, кто указан в `ALLOWED_USERS`. Он читает каналы Slack, куда его добавили, и файлы Google Drive, которые ему открыли. Писать другим людям и менять документы он не может.

Ключи и токены вставляйте только в Railway. Не отправляйте их в чат и не загружайте на GitHub.

## 1. Slack

1. Откройте https://api.slack.com/apps и нажмите **Create New App → From a manifest**.
2. Выберите рабочее пространство, вкладку JSON и вставьте содержимое `manifest.json`.
3. Нажмите **Create**, затем **Install App → Install to Workspace**. Если Slack просит одобрения, его даёт администратор.
4. Скопируйте **Bot User OAuth Token** (начинается с `xoxb-`). Это `SLACK_BOT_TOKEN`.
5. В **Basic Information → App-Level Tokens** нажмите **Generate Token and Scopes**, добавьте `connections:write` и создайте токен (начинается с `xapp-`). Это `SLACK_APP_TOKEN`.

## 2. Railway

1. Создайте на GitHub **приватный** репозиторий и загрузите `main.py`, `requirements.txt`, `railway.json`.
2. В Railway: **New Project → Deploy from GitHub repo**. Нужен новый проект, не тот, где бот для родителей.
3. В **Variables** добавьте:

| Переменная | Что вставить |
|---|---|
| `SLACK_BOT_TOKEN` | токен `xoxb-` |
| `SLACK_APP_TOKEN` | токен `xapp-` |
| `ANTHROPIC_API_KEY` | новый ключ из console.anthropic.com |
| `ALLOWED_USERS` | пока оставьте пустым |

4. Нажмите **Deploy**. В **Deploy Logs** должно появиться «Бот запущен».

## 3. Доступ

1. Напишите боту в Slack. Он пришлёт ваш ID. Пусть секретарь сделает то же самое.
2. Впишите оба ID через запятую в `ALLOWED_USERS` и снова нажмите **Deploy**.
3. В каждом нужном канале напишите `/invite` и выберите бота.

Всё, что видит бот, может узнать любой человек из `ALLOWED_USERS`, даже если сам он не состоит в этом канале.

## 4. Google Drive

1. Откройте https://console.cloud.google.com и создайте проект.
2. Найдите **Google Drive API** и нажмите **Enable**.
3. **IAM & Admin → Service Accounts → Create service account**. Роли не нужны.
4. Откройте созданный аккаунт: **Keys → Add key → Create new key → JSON**. Скачается файл.
5. Вставьте весь текст файла в Railway в переменную `GOOGLE_SERVICE_ACCOUNT_JSON` и нажмите **Deploy**.
6. Откройте нужные папки в Google Drive для адреса сервисного аккаунта (`...iam.gserviceaccount.com`) с правом **Читатель**.

В логах должно появиться «Google Drive: OK».

## Если не работает

| Что видно | Что проверить |
|---|---|
| Бот молчит | В Deploy Logs есть «Бот запущен»? Верный ли `SLACK_APP_TOKEN`? |
| «У вас пока нет доступа» | Добавьте ID в `ALLOWED_USERS` |
| `invalid_auth` в логах | Неверный `SLACK_BOT_TOKEN` |
| Не находит сообщения | Добавлен ли бот в этот канал |
| Не находит файлы | Открыта ли папка для сервисного аккаунта |
| Google не даёт создать ключ | Создание ключей запрещено политикой организации, нужен администратор Google Workspace |
