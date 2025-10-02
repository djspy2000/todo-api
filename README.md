# ToDo API (Laravel)

Простой REST API для управления списком задач (ToDo List),
на PHP с использованием Laravel.

## Возможности
- Создание задачи
- Просмотр всех задач
- Просмотр одной задачи
- Обновление задачи
- Удаление задачи

## Требования
- PHP >= 8.1
- Composer
- Laravel 8+
- SQLite или MySQL
- (опционально) Postman или curl для тестирования API

## Установка и запуск
1. Клонируйте проект:
```bash
git clone https://github.com/your-username/todo-api.git
cd todo-api
```
2. Установите зависимости:
```bash
composer install
```

3. Скопируйте файл окружения и настройте базу данных:
```bash
.env
.env.example
```
  для SQLite: в .env укажите параметры базы данных:
```bash
DB_CONNECTION=sqlite
DB_DATABASE=/absolute/path/to/database.sqlite
```
 для MySQL:
```bash
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=todo_api
DB_USERNAME=root
DB_PASSWORD=
```
4. Запустите миграции:
```bash
php artisan migrate
```
5. Запустите локальный сервер, cервер будет доступен по адресу: 
```bash
http://127.0.0.1:8000
```

6. Взаимодействие с проектом:
```bash
GET http://127.0.0.1:8000/api/tasks
POST /api/tasks
PUT /api/tasks/{id}
DELETE /api/tasks/{id}
```

## Автор
Разработчик: Solodov Konstantin
