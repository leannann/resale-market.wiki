# 🧩 API документация

Этот документ описывает REST API для проекта **Resale Market** — платформы для перепродажи вещей.

---

## 🔐 Авторизация и регистрация

### Регистрация пользователя
```bash
curl -i -X POST http://localhost:8080/register   -H "Content-Type: application/json"   -d '{
    "username":"user1",
    "password":"Pass1234",
    "firstName":"Ivan",
    "lastName":"Ivanov",
    "phone":"+7 (900) 111-22-33",
    "role":"USER"
  }'
```

### Авторизация (Basic Auth)
```bash
curl -i -u user1:Pass1234 http://localhost:8080/ads
```

---

## 📰 Объявления (Ads)

### Получить все объявления
```bash
curl -i -u user1:Pass1234 http://localhost:8080/ads
```

### Получить объявление по ID
```bash
curl -i -u user1:Pass1234 http://localhost:8080/ads/1
```

### Создать новое объявление
```bash
curl -i -u user1:Pass1234 -X POST http://localhost:8080/ads   -F 'properties={"title":"Велосипед","price":12000,"description":"Почти новый"};type=application/json'   -F 'image=@/Users/ivan/pictures/bike.jpg;type=image/jpeg'
```

### Обновить объявление
```bash
curl -i -u user1:Pass1234 -X PATCH http://localhost:8080/ads/1   -H "Content-Type: application/json"   -d '{"title":"Обновлённый велосипед","price":11000,"description":"В хорошем состоянии"}'
```

### Удалить объявление
```bash
curl -i -u user1:Pass1234 -X DELETE http://localhost:8080/ads/1
```

---

## 💬 Комментарии

### Добавить комментарий
```bash
curl -i -u user1:Pass1234 -X POST http://localhost:8080/ads/1/comments   -H "Content-Type: application/json"   -d '{"text":"Отличное объявление!"}'
```

### Получить комментарии к объявлению
```bash
curl -i -u user1:Pass1234 http://localhost:8080/ads/1/comments
```

---

## 👥 Пользователи

### Получить профиль текущего пользователя
```bash
curl -i -u user1:Pass1234 http://localhost:8080/users/me
```

### Обновить профиль пользователя
```bash
curl -i -u user1:Pass1234 -X PATCH http://localhost:8080/users/me   -H "Content-Type: application/json"   -d '{"firstName":"Alex","lastName":"Petrov","phone":"+7 (911) 222-33-44"}'
```

### Изменить пароль
```bash
curl -i -u user1:Pass1234 -X POST http://localhost:8080/users/set_password   -H "Content-Type: application/json"   -d '{"currentPassword":"Pass1234","newPassword":"Pass5678"}'
```

---

## 📘 Коды ответов

| Код | Описание |
|------|-----------|
| 200 | OK — запрос успешно выполнен |
| 201 | Created — ресурс успешно создан |
| 204 | No Content — ресурс удалён |
| 400 | Bad Request — ошибка запроса |
| 401 | Unauthorized — требуется авторизация |
| 403 | Forbidden — нет прав доступа |
| 404 | Not Found — ресурс не найден |
| 500 | Internal Server Error — ошибка сервера |

---

## 🧭 Примечания

- Все запросы защищены Basic Auth.  
- После регистрации можно сразу использовать логин и пароль.  
- Swagger UI доступен по адресу:  
  [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)

---

📘 [Назад к началу](#🧩-api-документация)