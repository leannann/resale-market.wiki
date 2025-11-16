# Документация сервисов

## UserService
**Назначение:** управление профилем пользователя, изменение пароля, фото, имени и т.д.

### Методы
- `getCurrentUser(email)` — получить текущего пользователя.
- `updatePassword(email, newPasswordDto)` — обновить пароль.
- `updateUser(email, updateUserDto)` — обновить данные профиля.
- `updateUserImage(email, image)` — загрузить аватар.

---

## ImageService
**Назначение:** обработка изображений — сохранение, удаление, определение типа.

### Методы
- `saveImage(image, subfolder)` — сохранить изображение.
- `loadImage(path)` — загрузить изображение.
- `deleteImage(path)` — удалить.
- `determineMediaType(path/file)` — определить MIME-тип.
- `getFileExtension(mediaType)` — получить расширение.

---

## CommentService
**Назначение:** работа с комментариями объявлений.

### Методы
- `getCommentsByAdId(adId)` — получить комментарии объявления.
- `addComment(adId, dto, username)` — добавить комментарий.
- `updateComment(commentId, dto, username)` — обновить.
- `deleteComment(commentId, username)` — удалить.
- `isCommentAuthor(commentId, email)` — проверка прав автора.

---

## AuthService
**Назначение:** регистрация и авторизация пользователей.

### Методы
- `login(username, password)` — проверка пользователя.
- `register(registerDto)` — регистрация.

---

## AdService
**Назначение:** CRUD объявлений, обновление изображений.

### Методы
- `getAllAds()` — все объявления.
- `createAd(dto, image, username)` — создать объявление.
- `getExtendedAdById(id)` — получить расширенную карточку.
- `deleteAd(id, username)` — удалить.
- `updateAd(id, dto, username)` — обновить.
- `getMyAds(username)` — объявления текущего пользователя.
- `updateAdImage(id, image, username)` — обновить изображение.
- `isOwner(adId, email)` — проверка владения.
- `getAdImagePath(id)` — путь к изображению.