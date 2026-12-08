
# FinanceManager API Documentation

## 1. Описание проекта

FinanceManager — приложение для управления личными финансами,
учёта доходов и расходов, финансовых операций и категорий.

В рамках лабораторной работы №6 выполнено тестирование REST API
с использованием Postman и Mock Server.

## 2. Mock Server URL

https://af86e68e-0029-43aa-99f0-fdb558d63e73.mock.pstmn.io

Mock Server имитирует работу серверной части приложения
и возвращает заранее подготовленные JSON-ответы.

## 3. Endpoints

### Authentication

- POST /auth/login — авторизация пользователя.

### Transactions Management

- GET /transactions — получение списка финансовых операций.
- POST /transactions — создание финансовой операции.
- PATCH /transactions/{id} — редактирование операции.
- DELETE /transactions/{id} — удаление операции.

### Categories

- GET /categories — получение списка категорий.

## 4. Examples

### Login

- Success - Login — 200 OK.
- Error - Invalid credentials — 401 Unauthorized.

### Get All Transactions

- Success - With transactions — 200 OK.
- Success - Empty list — 200 OK.

### Create Transaction

- Success - Transaction created — 201 Created.
- Error - Validation failed — 400 Bad Request.
- Error - Transaction already exists — 409 Conflict.

### Update Transaction

- Success - Transaction updated — 200 OK.
- Error - Transaction not found — 404 Not Found.

### Delete Transaction

- Success - Transaction deleted — 200 OK.
- Error - Transaction not found — 404 Not Found.

### Get Categories

- Success - With categories — 200 OK.
- Success - Empty categories — 200 OK.

## 5. Переменные окружения

Окружение: FinanceManager Local.

| Variable | Назначение |
|---|---|
| base_url | Адрес Mock Server |
| auth_token | Тестовый токен авторизации |
| user_id | Идентификатор пользователя |
| transaction_id | Идентификатор существующей операции |
| created_transaction_id | Идентификатор созданной операции |

## 6. Автоматическое тестирование

Для автоматической проверки ответов используются JavaScript
и библиотека Postman pm.

Выполняется проверка:

- HTTP-статусов ответов.
- Структуры JSON.
- Наличия обязательных полей.
- Типов данных.
- Сохранения переменных окружения.

### Результаты основных тестов

| Запрос | Пройдено | Результат |
|---|---|---|
| Login | 3/3 | PASSED |
| Get All Transactions | 3/3 | PASSED |
| Create Transaction | 2/2 | PASSED |
| Update Transaction | 2/2 | PASSED |
| Delete Transaction | 2/2 | PASSED |
| Get Categories | 3/3 | PASSED |
| Итого | 15/15 | PASSED |

## 7. Файлы проекта

- FinanceManager_API_Collection.json — коллекция Postman.
- FinanceManager_Local_Environment.json — окружение Postman.
- README.md — документация API.

## 8. Инструкция по запуску

1. Импортировать коллекцию в Postman.
2. Импортировать окружение.
3. Выбрать FinanceManager Local.
4. Проверить значение переменной base_url.
5. Отправить запросы с помощью кнопки Send.
6. Проверить результаты во вкладке Test Results.

## 9. Используемые технологии

- Postman
- REST API
- JSON
- JavaScript
- Mock Server
- GitHub

## 10. Вывод

В ходе лабораторной работы создана коллекция из шести
API-запросов и тринадцати примеров ответов.

Настроен Mock Server и подготовлены автоматические тесты.
Все 15 основных автоматических проверок пройдены успешно.

Тестирование выполнено без подключения реального backend
и без изменения данных в базе SQLite.

