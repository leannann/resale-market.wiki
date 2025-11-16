# Документация контроллеров

Этот документ описывает REST-контроллеры проекта **Resale Market**.

## 1. AuthController — Авторизация
**POST /login** — вход пользователя  
Тело запроса:
```
{
  "username": "user@example.com",
  "password": "Pass1234"
}
```
Ответы: `200 OK`, `401 Unauthorized`

---

## 2. RegisterController — Регистрация
**POST /register** — создание пользователя  
Тело запроса:
```
{
  "username": "user1",
  "password": "Pass1234",
  "firstName": "Иван",
  "lastName": "Иванов",
  "phone": "+7 (999) 111-22-33",
  "role": "USER"
}
```
Ответы: `201 Created`, `400 Bad Request`

---

## 3. UsersController — Профиль пользователя
### GET /users/me  
Возвращает профиль текущего пользователя.

### POST /users/set_password  
Изменение пароля.

### PATCH /users/me  
Обновление профиля.

### PATCH /users/me/image  
Обновление аватара (Multipart).

---

## 4. AdsController — Объявления
### GET /ads  
Возвращает список всех объявлений.

### POST /ads (multipart/form-data)  
Создание объявления:  
- properties — JSON  
- image — файл

### GET /ads/{id}  
Получение расширенного объявления.

### DELETE /ads/{id}  
Удаление (владелец или админ).

### PATCH /ads/{id}  
Обновление.

### GET /ads/me  
Объявления текущего пользователя.

### PATCH /ads/{id}/image  
Обновление изображения.

---

## 5. CommentsController — Комментарии
### GET /ads/{id}/comments  
Список комментариев объявления.

### POST /ads/{id}/comments  
Добавить комментарий.

### PATCH /ads/{adId}/comments/{commentId}  
Обновить комментарий.

### DELETE /ads/{adId}/comments/{commentId}  
Удалить комментарий.

---

## 6. ImageController — Изображения
### GET /images/{subfolder}/{filename}  
Возвращает бинарное изображение.

---

## 7. DebugController — Служебные инструменты
### GET /debug/token-info  
Информация об аутентификации.

### POST /debug/reload-auth  
Перезагрузка Authentication.

### GET /debug/check-ad-permission  
Проверка ролей.