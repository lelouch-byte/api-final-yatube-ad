# Yatube API

## Описание

REST API для социальной сети **Yatube**. Проект позволяет программно взаимодействовать с публикациями, комментариями, сообществами и подписками пользователей, а также управлять аутентификацией через JWT-токены.

Основные возможности:
- Получение, создание, редактирование и удаление публикаций (`posts`) с поддержкой пагинации (`limit`, `offset`).
- Просмотр списка и детальной информации о сообществах (`groups`, только чтение).
- Получение, создание, редактирование и удаление комментариев к публикациям (`posts/{post_id}/comments`).
- Просмотр своих подписок с поиском по имени пользователя (`search`) и оформление новых подписок (`follow`).
- Аутентификация с помощью JWT-токенов (`jwt/create/`, `jwt/refresh/`, `jwt/verify/`).
- Разграничение прав доступа: неаутентифицированные пользователи могут только читать посты, группы и комментарии; изменять и удалять контент может только его автор; эндпоинт `/api/v1/follow/` доступен только аутентифицированным пользователям.

## Технологии

- Python 3.11
- Django 3.2.16
- Django REST Framework 3.12.4
- djangorestframework-simplejwt 4.7.2
- django-filter 2.4.0
- SQLite3

## Установка и запуск

1. Клонировать репозиторий и перейти в директорию проекта:
   ```bash
   git clone https://github.com/lelouch-byte/api-final-yatube-ad.git
   cd api-final-yatube-ad
   ```

2. Создать и активировать виртуальное окружение:
   - Linux / macOS:
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```
   - Windows (PowerShell):
     ```powershell
     python -m venv venv
     .\venv\Scripts\Activate.ps1
     ```

3. Установить зависимости:
   ```bash
   pip install -r requirements.txt
   ```

4. Выполнить миграции:
   ```bash
   cd yatube_api
   python manage.py migrate
   ```

5. Запустить сервер разработки:
   ```bash
   python manage.py runserver
   ```

## Документация API

После запуска сервера интерактивная документация в формате Redoc доступна по адресу:

```
http://127.0.0.1:8000/redoc/
```

## Примеры запросов к API

### Получение JWT-токена

`POST /api/v1/jwt/create/`

Тело запроса:
```json
{
  "username": "regular_user",
  "password": "your_password"
}
```

Ответ (`200 OK`):
```json
{
  "refresh": "<refresh_token>",
  "access": "<access_token>"
}
```

Для авторизованных запросов передавайте заголовок:
```
Authorization: Bearer <access_token>
```

### Получение списка публикаций (с пагинацией)

`GET /api/v1/posts/?limit=2&offset=0`

Ответ (`200 OK`):
```json
{
  "count": 10,
  "next": "http://127.0.0.1:8000/api/v1/posts/?limit=2&offset=2",
  "previous": null,
  "results": [
    {
      "id": 1,
      "author": "regular_user",
      "text": "Текст первой публикации",
      "pub_date": "2026-12-28T10:00:00Z",
      "image": null,
      "group": 1
    }
  ]
}
```

### Создание публикации

`POST /api/v1/posts/`

Тело запроса:
```json
{
  "text": "Новая публикация",
  "group": 1
}
```

Ответ (`201 Created`):
```json
{
  "id": 2,
  "author": "regular_user",
  "text": "Новая публикация",
  "pub_date": "2026-12-28T10:05:00Z",
  "image": null,
  "group": 1
}
```

### Добавление комментария к публикации

`POST /api/v1/posts/1/comments/`

Тело запроса:
```json
{
  "text": "Отличный пост!"
}
```

Ответ (`201 Created`):
```json
{
  "id": 1,
  "author": "regular_user",
  "text": "Отличный пост!",
  "created": "2026-12-28T10:10:00Z",
  "post": 1
}
```

### Получение списка сообществ

`GET /api/v1/groups/`

Ответ (`200 OK`):
```json
[
  {
    "id": 1,
    "title": "TestGroup",
    "slug": "test-group",
    "description": "Some text."
  }
]
```

### Подписка на пользователя и поиск по подпискам

`POST /api/v1/follow/`

Тело запроса:
```json
{
  "following": "root"
}
```

Ответ (`201 Created`):
```json
{
  "user": "regular_user",
  "following": "root"
}
```

Поиск по подпискам:
`GET /api/v1/follow/?search=root`

## Тестирование

Из корневой директории проекта с активированным виртуальным окружением:
```bash
pytest
```
