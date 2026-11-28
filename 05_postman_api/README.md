# API-тестирование в Postman (DemoQA Account API)

В файле [`demoqa_auth.postman_collection.json`](demoqa_auth.postman_collection.json) находится коллекция запросов для проверки REST API регистрации и авторизации (`https://demoqa.com`).

## Покрытые эндпоинты и проверки
1. `POST /Account/v1/User` — создание пользователя с динамической генерацией уникального `userName` через `Pre-request Script` (`Date.now()`). Проверка статус-кода `201 Created` и сохранения `userID`.
2. `POST /Account/v1/GenerateToken` — генерация JWT-токена для созданного пользователя (`200 OK`, `status: "Success"`).
3. `POST /Account/v1/Authorized` — проверка валидности учётных данных (`200 OK`, тело ответа `true`).
4. `POST /Account/v1/GenerateToken` (негативный) — попытка авторизации с неверным паролем (`status: "Failed"`, `result: "User authorization failed."`).

## Как запустить
1. Скачать файл `demoqa_auth.postman_collection.json`.
2. В Postman нажать **Import** и выбрать скачанный файл.
3. Запустить коллекцию через **Collection Runner** (все переменные настроены на уровне коллекции).
