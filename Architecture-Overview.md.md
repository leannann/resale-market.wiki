# Architecture Overview

## 1. Назначение документа

Данный документ описывает архитектуру серверного приложения **Resale Market**, реализованного на базе **Spring Boot**.  
Сервис представляет собой онлайн-площадку для размещения и перепродажи товаров между пользователями.

Документ предназначен для:

- разработчиков, поддерживающих и развивающих проект;
- проверяющих/менторов, оценивающих качество архитектуры;
- любых участников команды, которым нужно понять, как устроен бэкенд приложения.

---

## 2. Общая архитектура системы

Приложение построено по многослойной архитектуре:

- **Frontend (React)** — клиентское приложение (не входит в данный репозиторий).
- **Backend (Spring Boot)** — REST API, бизнес-логика, работа с БД и файловой системой.
- **Database** — реляционная база данных (PostgreSQL / H2).
- **File Storage** — хранение изображений на локальном диске.

Общая схема:

```text
┌─────────────────────────────┐
│       Frontend (React)      │
│    (http://localhost:3000)  │
└──────────────▲──────────────┘
               │ HTTP / JSON (REST API)
┌──────────────┴──────────────┐
│       Spring Boot App       │
│      (Resale Market API)    │
├─────────────────────────────┤
│         Controllers         │   ← REST-эндпоинты
├─────────────────────────────┤
│          Services           │   ← бизнес-логика
├─────────────────────────────┤
│         Repositories        │   ← доступ к БД (JPA)
├─────────────────────────────┤
│          Entities           │   ← JPA-сущности
├─────────────────────────────┤
│      Security / Config      │   ← Spring Security, CORS, OpenAPI
└──────────────┬──────────────┘
               │ JPA / JDBC
┌──────────────▼──────────────┐
│         Database            │  (PostgreSQL / H2)
└─────────────────────────────┘

┌─────────────────────────────┐
│   File System (uploads/)    │  (images/ads, images/avatars)
└─────────────────────────────┘
3. Структура проекта
Корневая структура Java-пакетов:

text
Copy code
src/main/java/ru/skypro/homework
│
├── config/           # Конфигурации (Security, OpenAPI, CORS)
├── controller/       # REST-контроллеры (API слой)
├── dto/              # DTO для обмена с фронтендом
├── entity/           # JPA-сущности (таблицы базы данных)
├── exception/        # Пользовательские исключения
├── filter/           # Дополнительные фильтры (CORS и пр.)
├── mappers/          # MapStruct-мапперы Entity ↔ DTO
├── repository/       # Spring Data JPA репозитории
└── service/          # Бизнес-логика и вспомогательные сервисы
    ├── add/          # Работа с объявлениями (AdService)
    ├── auth/         # Авторизация и регистрация (AuthService)
    ├── comment/      # Работа с комментариями (CommentService)
    ├── image/        # Работа с изображениями (ImageService)
    └── user/         # Профиль пользователя (UserService)
4. Описание слоёв
4.1. Слой контроллеров (controller)
Контроллеры:

принимают HTTP-запросы;

вызывают методы сервисного слоя;

возвращают DTO и корректные HTTP-статусы;

не содержат бизнес-логики и не работают напрямую с БД.

Основные контроллеры:

AuthController — авторизация пользователей (/login);

RegisterController — регистрация новых пользователей (/register);

UsersController — операции с текущим авторизованным пользователем (/users/...);

AdsController — CRUD-операции с объявлениями, работа с их изображениями (/ads/...);

CommentsController — добавление, изменение, удаление и получение комментариев (/ads/{id}/comments/...);

ImageController — чтение изображений по URL (/images/...);

DebugController — вспомогательные отладочные эндпоинты (/debug/...).

Примеры задач контроллеров:

Разбор входных параметров (@PathVariable, @RequestBody, @RequestPart).

Обработка аутентификации через Authentication.

Возврат ResponseEntity<T> с нужным статусом (200, 201, 204, 400, 401, 403, 404 и т.д.).

4.2. Сервисный слой (service)
Сервисы инкапсулируют всю бизнес-логику приложения:

проверка прав доступа;

валидация данных;

взаимодействие с репозиториями;

взаимодействие с файловой системой;

преобразование сущностей в DTO (через мапперы).

Основные сервисы:

AuthService / AuthServiceImpl

логика логина и регистрации;

проверка существования пользователя по email;

шифрование пароля через PasswordEncoder.

UserService / UserServiceImpl

получение текущего пользователя по email;

обновление имени, фамилии, телефона;

смена пароля с проверкой текущего пароля;

загрузка и обновление аватара.

AdService / AdServiceImpl

создание нового объявления с изображением;

получение всех объявлений;

получение расширенной информации по объявлению;

обновление и удаление объявлений с проверкой роли/владельца;

получение объявлений текущего пользователя;

обновление изображения объявления.

CommentService / CommentServiceImpl

добавление комментария к объявлению;

получение комментариев по объявлению;

обновление/удаление комментариев с проверкой авторства/роли;

проверка, является ли пользователь автором комментария.

ImageService / ImageServiceImpl

сохранение изображений в файловую систему;

загрузка байтов изображения по пути;

удаление изображений;

определение MediaType по расширению файла или MultipartFile.

Принцип: тонкие контроллеры — "толстые" сервисы (бизнес-логика в сервисах, а не в контроллерах).

4.3. Репозитории (repository)
Репозитории абстрагируют доступ к базе данных через Spring Data JPA.

Используемые репозитории:

UserRepository extends JpaRepository<User, Integer>

Optional<User> findByEmail(String email);

AdRepository extends JpaRepository<Ad, Integer>

List<Ad> findByAuthor(User author);

List<Ad> findByTitleContainingIgnoreCase(String keyword);

CommentRepository extends JpaRepository<Comment, Integer>

List<Comment> findByAdId(Integer adId);

List<Comment> findByAuthorId(Integer authorId);

Все кастомные запросы строятся по имени метода (без нативных SQL-запросов).

4.4. DTO и мапперы (dto, mappers)
DTO скрывают внутреннее представление сущностей и задают удобный формат для фронтенда.

Основные DTO:

Пользователи:

UserDto — профиль пользователя;

UpdateUserDto — данные для обновления профиля;

NewPasswordDto — текущий и новый пароль;

RegisterDto — регистрационные данные;

LoginDto — данные для входа;

Role — перечисление ролей (USER, ADMIN).

Объявления:

AdDto — краткая карточка объявления;

ExtendedAdDto — расширенные данные по объявлению + автор;

CreateOrUpdateAdDto — создание/обновление объявления;

AdsDto — список объявлений (count + results).

Комментарии:

CommentDto — комментарий в ответе;

CreateOrUpdateCommentDto — данные для создания/обновления комментария;

CommentsDto — список комментариев (count + results).

Мапперы (MapStruct):

UserMapper — User ↔ UserDto;

AdMapper — Ad ↔ AdDto;

CommentMapper — Comment ↔ CommentDto;

RegisterMapper — RegisterDto → User (при регистрации).

Все мапперы помечены @Mapper(componentModel = "spring"), что позволяет инжектить их как Spring-бины.

4.5. Сущности (entity)
Сущности описывают таблицы и связи в базе данных.

User
Хранит данные зарегистрированных пользователей.

Поля (основные):

id : Integer — первичный ключ;

email : String — уникальный логин (используется как username);

firstName : String, lastName : String;

phone : String;

role : Role — USER или ADMIN;

image : String — путь к аватару;

password : String — хэш пароля;

enabled : Boolean.

Связи:

@OneToMany(mappedBy = "author") с Ad (объявления пользователя);

@OneToMany(mappedBy = "author") с Comment (комментарии пользователя).

Ad
Описание объявления:

id : Integer;

author : User — автор объявления (@ManyToOne);

title : String;

price : Integer;

description : String;

imageUrl : String — URL картинки;

comments : List<Comment>.

Связи:

@ManyToOne(fetch = FetchType.LAZY) на User;

@OneToMany(mappedBy = "ad") на Comment.

Comment
Описание комментария:

id : Integer;

ad : Ad — комментируемое объявление;

author : User — автор комментария;

text : String — текст комментария;

createdAt : Long — время создания (epoch millis).

Связи:

@ManyToOne на Ad;

@ManyToOne на User.

4.6. Конфигурации (config)
Важные конфигурации:

WebSecurityConfig

настраивает:

UserDetailsService (загрузка пользователя из UserRepository по email);

PasswordEncoder (BCryptPasswordEncoder);

CORS-конфигурацию (corsConfigurationSource);

SecurityFilterChain (набор защищённых/открытых эндпоинтов);

включает методную безопасность @EnableMethodSecurity(prePostEnabled = true).

OpenApiConfig

определяет метаданные API:

title: Resale Market API;

version: 1.0.0;

сервер: http://localhost:8080;

теги для группировки контроллеров в Swagger UI.

4.7. Фильтры (filter)
BasicAuthCorsFilter (наследуется от OncePerRequestFilter):

добавляет заголовок Access-Control-Allow-Credentials: true ко всем ответам;

помогает корректной работе фронтенда с cookie/BasicAuth и CORS.

4.8. Работа с изображениями (service.image, ImageController)
Файлы изображений сохраняются на диск в корень, указанный в application.properties (по умолчанию):

properties
Copy code
app.image.upload-dir=uploads/images/
app.image.base-url=http://localhost:8080
Директории:

uploads/images/avatars — аватары пользователей;

uploads/images/ads — изображения объявлений.

Сервис ImageServiceImpl:

создаёт директории при старте (@PostConstruct);

генерирует имя файла через FileNameUtils.generateFileName(...);

сохраняет файл через Files.copy(...);

возвращает относительный путь /images/{subfolder}/{fileName};

загружает байты файла по пути;

определяет MediaType (jpeg, png, gif, webp и т.д.).

ImageController предоставляет эндпоинт:

text
Copy code
GET /images/{subfolder}/{filename}
который:

читает байты файла из файловой системы;

выставляет корректный Content-Type;

отдаёт ResponseEntity<byte[]>.

4.9. Исключения (exception)
Кастомные исключения:

AdNotFoundException — выбрасывается, если объявление не найдено;

AdAccessDeniedException — если пользователь не имеет права изменять/удалять объявление;

CommentNotFoundException — если комментарий не найден.

В сервисах эти исключения, как правило, трансформируются в ResponseStatusException с нужным HTTP-статусом.

5. Основные бизнес-процессы
5.1. Регистрация пользователя
Маршрут:
POST /register

Поток:

RegisterController.register() принимает RegisterDto с полями:

username (email),

password,

firstName,

lastName,

phone,

role (опционально, по умолчанию USER).

Контроллер вызывает AuthService.register(RegisterDto).

AuthServiceImpl:

проверяет, что пользователь с таким email ещё не существует (UserRepository.findByEmail);

валидирует обязательные поля (имя, фамилия, телефон);

определяет роль (по умолчанию USER);

через RegisterMapper создаёт User;

шифрует пароль через PasswordEncoder;

сохраняет пользователя в БД.

В случае успеха возвращается статус 201 Created, при ошибке — 400 Bad Request.

5.2. Авторизация пользователя
Маршрут:
POST /login

Поток:

AuthController.login() принимает LoginDto (username, password).

Вызывает AuthService.login(email, password).

AuthServiceImpl.login():

загружает UserDetails через UserDetailsService (использует email);

сравнивает переданный пароль и хэш через PasswordEncoder.matches(...);

возвращает true/false.

При успешной авторизации — 200 OK, иначе 401 Unauthorized.

Для защиты остальных эндпоинтов используется Basic Auth (логин/пароль в заголовке Authorization).

5.3. Профиль пользователя
Маршруты:

GET /users/me — получить профиль;

PATCH /users/me — обновить имя/фамилию/телефон;

PATCH /users/me/image — обновить аватар;

POST /users/set_password — смена пароля.

Потоки:

getUser:

по Authentication.getName() определяется email текущего пользователя;

UserService.getCurrentUser(email) возвращает UserDto;

контроллер возвращает JSON с профилем.

updateUser:

принимается UpdateUserDto;

UserService.updateUser(email, dto) меняет поля firstName, lastName, phone, если они заданы;

сохраняется User, возвращается обновлённый UpdateUserDto.

updateUserImage:

принимается MultipartFile image;

ImageService.saveImage(image, "avatars") сохраняет файл, возвращает путь;

у пользователя обновляется поле image.

setPassword:

проверяется, что текущий пароль верный (через PasswordEncoder.matches);

проверяется, что новый пароль отличается от старого;

пароль шифруется и сохраняется.

5.4. CRUD объявлений
Маршруты:

GET /ads — все объявления;

POST /ads (multipart/form-data: properties + image) — создать объявление;

GET /ads/{id} — получить расширенную информацию по объявлению;

PATCH /ads/{id} — обновить объявление;

DELETE /ads/{id} — удалить объявление;

GET /ads/me — объявления текущего пользователя;

PATCH /ads/{id}/image — обновить картинку объявления.

Права доступа:

создание (POST /ads) — ROLE_USER;

обновление и удаление — владелец объявления или ROLE_ADMIN (через @PreAuthorize и AdService.isOwner(...)).

5.5. Работа с изображениями объявлений
Маршрут:
PATCH /ads/{id}/image (multipart/form-data: image)

Поток:

AdsController.updateImage() принимает файл и проверяет права (владелец/админ).

AdService.updateAdImage():

валидирует, что файл не пуст и является изображением;

вызывает ImageService.saveImage(image, "ads");

обновляет поле imageUrl в сущности Ad.

AdsController возвращает массив с одним элементом — строкой пути к изображению.

5.6. Комментарии к объявлениям
Маршруты:

GET /ads/{id}/comments — список комментариев к объявлению;

POST /ads/{id}/comments — добавить комментарий;

PATCH /ads/{adId}/comments/{commentId} — обновить комментарий;

DELETE /ads/{adId}/comments/{commentId} — удалить комментарий.

Права доступа:

добавление комментария — авторизованный пользователь;

обновление и удаление — автор комментария или админ (@PreAuthorize("hasRole('ADMIN') or @commentService.isCommentAuthor(#commentId, authentication.name)")).

6. Модель данных
6.1. ER-диаграмма (текстовая)
text
Copy code
User (1) ─── (N) Ad (1) ─── (N) Comment
Один пользователь может создать много объявлений.

Одно объявление может иметь много комментариев.

Один пользователь может оставить много комментариев.

6.2. Таблица USERS (entity: User)
Поле	Тип	Описание
id	INT (PK)	идентификатор пользователя
email	VARCHAR	логин (уникальный)
firstName	VARCHAR	имя
lastName	VARCHAR	фамилия
phone	VARCHAR	телефон
role	VARCHAR	роль (USER/ADMIN)
image	VARCHAR	путь к аватару
password	VARCHAR	хэш пароля
enabled	BOOLEAN	активен/нет

6.3. Таблица ADS (entity: Ad)
Поле	Тип	Описание
id	INT (PK)	идентификатор объявления
author_id	INT (FK)	ссылка на пользователя (User.id)
title	VARCHAR	заголовок объявления
price	INT	цена
description	VARCHAR	описание
imageUrl	VARCHAR	путь к изображению объявления

6.4. Таблица COMMENTS (entity: Comment)
Поле	Тип	Описание
id	INT (PK)	идентификатор комментария
ad_id	INT (FK)	ссылка на объявление (Ad.id)
author_id	INT (FK)	ссылка на пользователя (User.id)
text	VARCHAR	текст комментария
createdAt	BIGINT	время создания (epoch millis)

7. Безопасность и управление доступом
В проекте используется Spring Security:

Аутентификация:

Basic Auth;

UserDetailsService загружает пользователя по email (UserRepository.findByEmail).

Авторизация:

Глобальная конфигурация в WebSecurityConfig.filterChain():

открытые эндпоинты: /login, /register, корневой /, /error, Swagger, /debug/**;

защищённые эндпоинты: /ads/**, /users/** и прочие.

Методная безопасность через @PreAuthorize, например:

@PreAuthorize("hasRole('ADMIN') or @adService.isOwner(#id, authentication.name)");

@PreAuthorize("hasRole('ADMIN') or @commentService.isCommentAuthor(#commentId, authentication.name)").

Пароли:

шифруются через BCryptPasswordEncoder перед сохранением в БД.

CORS:

явно разрешены http://localhost:3000, http://127.0.0.1:3000, http://localhost:3001;

разрешены методы GET, POST, PUT, PATCH, DELETE, OPTIONS;

Allow-Credentials = true.

8. Нефункциональные аспекты
Расширяемость:

легко добавить новые сущности/контроллеры;

мапперы и DTO позволяют изменять API без изменения сущностей.

Поддерживаемость:

чёткое разделение слоёв;

наличие JavaDoc и Swagger-аннотаций;

понятные имена классов и методов.

Тестируемость:

сервисы можно тестировать отдельно от веб-слоя;

контроллеры можно покрывать интеграционными тестами.

Производительность:

использование JPA и ленивой загрузки (FetchType.LAZY) там, где это уместно;

логирование помогает диагностировать узкие места.

9. Возможные направления развития архитектуры
переход с Basic Auth на JWT токены;

добавление пагинации для списков объявлений и комментариев;

вынесение статики и изображений в отдельный сервис/облако (S3, MinIO и др.);

добавление слоёв кэширования (например, Redis) для часто запрашиваемых данных;

расширение модели поиска объявлений (фильтры по категориям, цене, локации);

разделение проекта на микросервисы при росте нагрузки.