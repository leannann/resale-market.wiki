🏗 Architecture Overview

Данный документ описывает архитектуру проекта Resale Market, основные модули, принципы построения и взаимодействие слоёв приложения.

📌 Общая структура проекта

Проект построен по принципам чистой архитектуры и базе Spring Boot:
src/main/java/ru/skypro/homework
│
├── config/           → Конфигурации приложения (Security, Swagger, CORS)
├── controller/       → REST-контроллеры (API слой)
├── service/          → Бизнес-логика приложения
│   ├── add/          → Логика для объявлений
│   ├── auth/         → Аутентификация и регистрация
│   ├── comment/      → Логика комментариев
│   └── user/         → Профиль пользователя
│
├── repository/       → Spring Data JPA репозитории
├── entity/           → JPA-сущности (модели базы данных)
├── dto/              → DTO-модели для API
├── mappers/          → MapStruct-мапперы между Entity и DTO
├── filter/           → Кастомные фильтры (CORS/BasicAuth)
└── exception/        → Кастомные исключения

🧩 Основные архитектурные слои
1. Контроллеры (controller/)

Отвечают за:

прием HTTP-запросов

валидацию входных данных

вызов сервисов

возврат DTO клиенту

обработку ошибок уровня API

Основные контроллеры:
<html><head></head><body>
Контроллер | Отвечает за
-- | --
AdsController | CRUD для объявлений
CommentsController | работа с комментариями
UsersController | профиль пользователя
AuthController | login
RegisterController | регистрация
ImageController | выдача изображений
DebugController | технические эндпоинты

</body></html>
2. Сервисный слой (service/)

Содержит бизнес-логику приложения.

Структура:
service/
├── add/       → AdService: создание, обновление, удаление объявлений
├── auth/      → AuthService: логин, регистрация
├── comment/   → CommentService: работа с комментариями
└── user/      → UserService: профиль и аватар пользователя
Принципы:

сервисы не возвращают сущности, только DTO

сервисы не работают напрямую с HTTP (только контроллеры)

сервисы используют репозитории и мапперы

3. Репозитории (repository/)

Используют Spring Data JPA, предоставляя CRUD-операции:
<html><head></head><body>
Репозиторий | Сущность
-- | --
UserRepository | User
AdRepository | Ad
CommentRepository | Comment

</body></html>
Расширяют JpaRepository, предоставляя поиск по ID + свои методы, например:

findByEmail

findByAuthor

findByAdId

4. Модели базы данных (entity/)

Реализованы как JPA-сущности.

Основные сущности:
🧍 User

id

email

firstName

lastName

phone

role

image

password

Связи:

@OneToMany ads

@OneToMany comments

📢 Ad

id

title

description

price

imageUrl

author_id

Связи:

@ManyToOne author

@OneToMany comments

💬 Comment

id

text

createdAt

ad_id

author_id

5. DTO-объекты (dto/)

Используются для:

раздельных моделей input/output

сокрытия полей сущностей (пароли, служебные поля)

минимизации логики в контроллерах

Категории DTO:

UserDto, UpdateUserDto, NewPasswordDto

AdDto, ExtendedAdDto, CreateOrUpdateAdDto

CommentDto, CreateOrUpdateCommentDto

RegisterDto, LoginDto

6. MapStruct-мапперы (mappers/)

Назначение:

переводить Entity ↔ DTO

снижать код дублирования

Примеры:

AdMapper

CommentMapper

UserMapper

RegisterMapper

Все мапперы объявлены через:

@Mapper(componentModel = "spring")

7. Security Layer (config/WebSecurityConfig)

Использует:

HTTP Basic Auth

Method Security (@PreAuthorize)

кастомный UserDetailsService

Особенности:

доступ к /ads/** и /users/** только авторизованным

CORS разрешён для фронта localhost:3000

Swagger открыт для всех

8. Работа с изображениями

Сервис ImageService:

сохраняет изображения в файловую систему

выдаёт их через ImageController

определяет MIME-тип

Фронт получает ссылки вида:

/images/ads/12345.jpg

9. Обработка ошибок

Используются кастомные исключения:

AdNotFoundException

AdAccessDeniedException

CommentNotFoundException

Ошибки обрабатываются на уровне контроллеров.

🔄 Основной поток данных
Пример: создание объявления
[Client] → POST /ads
    multipart: properties + image
        ↓
[AdsController]
        ↓
[AdService]
    - валидация
    - сохранение изображения
    - сохранение Ad в БД
        ↓
[AdRepository] save()
        ↓
[AdMapper] → AdDto
        ↓
[Response] → 201 + JSON🧱 
Принципы архитектуры

Separation of Concerns – каждый слой отвечает за своё

DTO everywhere – сущности не выходят наружу

Thin Controllers / Fat Services – логика находится в сервисах

Dependency Injection – через Spring IOC контейнер

Mappers over manual conversion – чистота кода

RESTful API – чёткие методы и статус-коды
🧭 Диаграмма слоёв
┌────────────────────────────────────┐
│             Controller             │
└────────────────────────────────────┘
                │
                ▼
┌────────────────────────────────────┐
│               Service              │
└────────────────────────────────────┘
                │
                ▼
┌────────────────────────────────────┐
│             Repository             │
└────────────────────────────────────┘
                │
                ▼
┌────────────────────────────────────┐
│               Entity               │
└────────────────────────────────────┘


