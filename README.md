# Урок 56 — Авторизация: JWT-токены и права доступа

API блога: регистрация, вход по JWT, посты с правами доступа.

## Запуск

```bash
cd blog_project
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Эндпоинты

| Запрос | Доступ | Что делает |
|---|---|---|
| `POST /api/register/` | все | регистрация (пароль от 8 символов) |
| `POST /api/token/` | все | получить access и refresh |
| `POST /api/token/refresh/` | все | новый access по refresh |
| `POST /api/logout/` | с токеном | отозвать refresh (blacklist) |
| `GET /api/me/` | с токеном | данные текущего пользователя |
| `GET /api/posts/` | все | список постов |
| `POST /api/posts/` | с токеном | создать пост, автор ставится сам |
| `GET /api/posts/<id>/` | все | один пост |
| `PUT / PATCH /api/posts/<id>/` | автор | изменить пост |
| `DELETE /api/posts/<id>/` | автор или модератор | удалить пост |

Токен передаётся в заголовке:

```
Authorization: Bearer <access>
```

## Права

- По умолчанию `IsAuthenticatedOrReadOnly`: без токена можно только читать.
- `IsOwnerOrReadOnly` — менять и удалять пост может только его автор.
- `IsModerator` — пользователь из группы `Moderators` может удалить любой пост, но не менять его.
- Группа `Moderators` создаётся миграцией. Пользователя в неё добавляют через админку.

## Токены

- access живёт 15 минут, refresh — 7 дней.
- `ROTATE_REFRESH_TOKENS` — при обновлении выдаётся новый refresh.
- `BLACKLIST_AFTER_ROTATION` — старый refresh сразу попадает в чёрный список.
- `/api/logout/` заносит refresh в чёрный список, после этого обновить токен им нельзя.

## Postman

Коллекция: `postman/blog_jwt_api.postman_collection.json`.
Postman → Import → выбрать файл. Токены и id постов сохраняются в переменные коллекции автоматически.
Перед запросом «Moder удаляет чужой пост» пользователя `moder` нужно добавить в группу `Moderators` в админке.
