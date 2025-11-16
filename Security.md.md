# Безопасность

Данный документ описывает механизм безопасности в проекте **Resale Market**.

---

## 1. Общий подход

Проект использует **Spring Security** и реализует:

- аутентификацию через **HTTP Basic Auth**;
- авторизацию на основе ролей (`USER`, `ADMIN`);
- проверку прав на уровне HTTP-маршрутов и методов (`@PreAuthorize`);
- CORS-конфигурацию для взаимодействия с фронтендом;
- шифрование паролей с помощью `BCryptPasswordEncoder`.

Главная конфигурация расположена в классе:

```java
ru.skypro.homework.config.WebSecurityConfig
```

---

## 2. Аутентификация

### 2.1. UserDetailsService

В `WebSecurityConfig` определён бин:

```java
@Bean
public UserDetailsService userDetailsService(UserRepository userRepository) {
    return username -> userRepository.findByEmail(username)
        .map(user -> org.springframework.security.core.userdetails.User.builder()
            .username(user.getEmail())
            .password(user.getPassword())
            .roles(user.getRole().name())
            .build())
        .orElseThrow(() -> new UsernameNotFoundException("Пользователь не найден"));
}
```

- в качестве логина используется поле `email` (`User.email`);
- роли берутся из поля `User.role` (enum `Role`).

### 2.2. Формат аутентификации

Используется **HTTP Basic**:

```http
Authorization: Basic base64(email:password)
```

Аутентификация требуется для всех защищённых эндпоинтов, кроме явно разрешённых (см. ниже).

---

## 3. Авторизация

### 3.1. Глобальная конфигурация

В `SecurityFilterChain`:

- разрешённые без авторизации маршруты:

  - `/login`
  - `/register`
  - `/`
  - `/error`
  - `/v3/api-docs/**`
  - `/swagger-ui/**`
  - `/swagger-resources/**`
  - `/webjars/**`
  - `/debug/**` (служебные, только для разработки)

- защищённые:

  - `/ads/**`
  - `/users/**`
  - остальные запросы по умолчанию требуют аутентификации.

### 3.2. Роли

Используется enum:

```java
public enum Role {
    USER,
    ADMIN
}
```

- роль попадает в `GrantedAuthority` как `ROLE_USER` или `ROLE_ADMIN`;
- хранится в таблице `users` в поле `role`.

---

## 4. Методная безопасность

Включена через:

```java
@EnableMethodSecurity(prePostEnabled = true)
```

В коде используются выражения `@PreAuthorize`.

### 4.1. Примеры

#### Удаление объявления:

```java
@DeleteMapping("/ads/{id}")
@PreAuthorize("hasRole('ADMIN') or @adService.isOwner(#id, authentication.name)")
public ResponseEntity<Void> removeAd(...)
```

- доступно владельцу объявления или админу.

#### Обновление комментария:

```java
@PatchMapping("/ads/{adId}/comments/{commentId}")
@PreAuthorize("hasRole('ADMIN') or @commentService.isCommentAuthor(#commentId, authentication.name)")
public ResponseEntity<CommentDto> updateComment(...)
```

- доступно автору комментария или админу.

---

## 5. Шифрование паролей

В `WebSecurityConfig`:

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

Пароли:

- никогда не хранятся в открытом виде;
- шифруются при регистрации (`AuthServiceImpl.register`);
- при логине сверяются через `encoder.matches(raw, encoded)`.

---

## 6. CORS

В `corsConfigurationSource()`:

- разрешённые origins:

  - `http://localhost:3000`
  - `http://127.0.0.1:3000`
  - `http://localhost:3001`

- разрешённые методы: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`;
- разрешены все заголовки (`*`);
- `setAllowCredentials(true)` — разрешены cookie/авторизационные заголовки.

Дополнительно фильтр:

```java
BasicAuthCorsFilter extends OncePerRequestFilter
```

добавляет к каждому ответу заголовок:

```http
Access-Control-Allow-Credentials: true
```

что необходимо для корректной работы Basic Auth и фронтенда.

---

## 7. Проверка прав доступа на уровне сервиса

Помимо `@PreAuthorize`, сервисы дополнительно проверяют владельца/роль.

### 7.1. AdService

Метод `isOwner(adId, userEmail)`:

- загружает объявление;
- сравнивает email автора объявления с email текущего пользователя;
- возвращает `true/false`.

При обновлении/удалении объявления:

```java
boolean isOwner = isOwner(id, username);
boolean isAdmin = user.getRole() == Role.ADMIN;
if (!isOwner && !isAdmin) {
    throw new AdAccessDeniedException("Нет прав для обновления/удаления объявления");
}
```

### 7.2. CommentService

Метод `isCommentAuthor(commentId, userEmail)`:

- загружает комментарий;
- сравнивает email автора комментария с текущим пользователем.

Используется в `@PreAuthorize`.

---

## 8. Обработка ошибок безопасности

Типичные сценарии:

- `401 Unauthorized` — нет/неверная аутентификация;
- `403 Forbidden` — пользователь аутентифицирован, но не имеет прав (другая роль или не владелец);
- `404 Not Found` — ресурс отсутствует (объявление/комментарий).

Дополнительно используются кастомные исключения:

- `AdAccessDeniedException` — для объявлений;
- `AdNotFoundException`, `CommentNotFoundException` — ресурсы не найдены.

---

## 9. Отладочные эндпоинты (DebugController)

Используются только на время разработки.

- `GET /debug/token-info` — показывает текущего пользователя и его роли;
- `POST /debug/reload-auth` — перечитывает пользователя из БД и обновляет `Authentication`;
- `GET /debug/check-ad-permission` — диагностирует наличие ролей и право на создание объявления.

---