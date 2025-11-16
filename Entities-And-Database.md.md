# База данных

Данный документ описывает модель данных проекта **Resale Market**, структуру таблиц, связи между сущностями и основные ограничения.

Используемая СУБД: **PostgreSQL** (возможен запуск и на H2 в учебных целях).

---

## 1. Общая ER-диаграмма

Три основные сущности:

- `users` — пользователи системы
- `ads` — объявления
- `comments` — комментарии к объявлениям

Связи:

```text
users (1) ─── (N) ads
users (1) ─── (N) comments
ads   (1) ─── (N) comments
То есть:

Один пользователь может создать много объявлений;

Один пользователь может оставить много комментариев;

Одно объявление может иметь много комментариев.

2. Таблица USERS
Сущность: User
Таблица: users

Хранит данные о зарегистрированных пользователях.

2.1. Структура таблицы
Поле	Тип	Ограничения	Описание
id	SERIAL	PK, NOT NULL	Идентификатор пользователя
email	VARCHAR(30)	NOT NULL, UNIQUE	Логин (используется как username)
first_name	VARCHAR(30)	NOT NULL	Имя
last_name	VARCHAR(30)	NOT NULL	Фамилия
phone	VARCHAR(20)	NOT NULL	Телефон
role	VARCHAR(10)	NOT NULL (значения: USER, ADMIN)	Роль пользователя
image	VARCHAR(255)	NULLABLE	Путь к аватару пользователя
password	VARCHAR(255)	NOT NULL	Хэш пароля (BCrypt)
enabled	BOOLEAN	NOT NULL, DEFAULT TRUE	Флаг активности учетной записи

Примечание: имена колонок в БД могут быть firstName / lastName, если используется default-стратегия именования. В документации приняты snake_case для наглядности.

2.2. Индексы и ограничения
PRIMARY KEY (id)

UNIQUE (email) — уникальный логин

Рекомендуется добавить индекс:

CREATE INDEX idx_users_email ON users(email);

2.3. Пример DDL (PostgreSQL)
sql
Copy code
CREATE TABLE users (
    id          SERIAL PRIMARY KEY,
    email       VARCHAR(30)  NOT NULL UNIQUE,
    first_name  VARCHAR(30)  NOT NULL,
    last_name   VARCHAR(30)  NOT NULL,
    phone       VARCHAR(20)  NOT NULL,
    role        VARCHAR(10)  NOT NULL,
    image       VARCHAR(255),
    password    VARCHAR(255) NOT NULL,
    enabled     BOOLEAN      NOT NULL DEFAULT TRUE
);
3. Таблица ADS
Сущность: Ad
Таблица: ads

Хранит объявления пользователей.

3.1. Структура таблицы
Поле	Тип	Ограничения	Описание
id	SERIAL	PK, NOT NULL	Идентификатор объявления
author_id	INT	NOT NULL, FK → users(id)	Автор объявления
title	VARCHAR(90)	NOT NULL	Заголовок
price	INTEGER	NOT NULL	Цена
description	VARCHAR(255)	NOT NULL	Описание
image_url	VARCHAR(255)	NOT NULL	Путь к изображению объявления

3.2. Связи
author_id — внешний ключ на users.id

sql
Copy code
ALTER TABLE ads
ADD CONSTRAINT fk_ads_author
FOREIGN KEY (author_id) REFERENCES users(id);
3.3. Индексы
PRIMARY KEY (id)

Рекомендуется:

CREATE INDEX idx_ads_author_id ON ads(author_id);

CREATE INDEX idx_ads_title ON ads(LOWER(title)); — для поиска по названию (findByTitleContainingIgnoreCase).

3.4. Пример DDL
sql
Copy code
CREATE TABLE ads (
    id          SERIAL PRIMARY KEY,
    author_id   INT           NOT NULL,
    title       VARCHAR(90)   NOT NULL,
    price       INTEGER       NOT NULL,
    description VARCHAR(255)  NOT NULL,
    image_url   VARCHAR(255)  NOT NULL,
    CONSTRAINT fk_ads_author
        FOREIGN KEY (author_id) REFERENCES users(id)
);
4. Таблица COMMENTS
Сущность: Comment
Таблица: comments

Хранит комментарии пользователей к объявлениям.

4.1. Структура таблицы
Поле	Тип	Ограничения	Описание
id	SERIAL	PK, NOT NULL	Идентификатор комментария
ad_id	INT	NOT NULL, FK → ads(id)	Объявление, к которому относится коммент
author_id	INT	NOT NULL, FK → users(id)	Автор комментария
text	VARCHAR(255)	NOT NULL	Текст комментария
created_at	BIGINT	NOT NULL	Время создания (epoch millis)

В Java-коде поле называется createdAt, в БД может быть createdAt или created_at — зависит от стратегии именования.

4.2. Связи
ad_id — внешний ключ на ads.id

author_id — внешний ключ на users.id

sql
Copy code
ALTER TABLE comments
ADD CONSTRAINT fk_comments_ad
FOREIGN KEY (ad_id) REFERENCES ads(id);

ALTER TABLE comments
ADD CONSTRAINT fk_comments_author
FOREIGN KEY (author_id) REFERENCES users(id);
4.3. Индексы
PRIMARY KEY (id)

Рекомендуется:

CREATE INDEX idx_comments_ad_id ON comments(ad_id);

CREATE INDEX idx_comments_author_id ON comments(author_id);

CREATE INDEX idx_comments_created_at ON comments(created_at);

4.4. Пример DDL
sql
Copy code
CREATE TABLE comments (
    id          SERIAL PRIMARY KEY,
    ad_id       INT           NOT NULL,
    author_id   INT           NOT NULL,
    text        VARCHAR(255)  NOT NULL,
    created_at  BIGINT        NOT NULL,
    CONSTRAINT fk_comments_ad
        FOREIGN KEY (ad_id) REFERENCES ads(id),
    CONSTRAINT fk_comments_author
        FOREIGN KEY (author_id) REFERENCES users(id)
);
5. Связи между таблицами (обзор)
text
Copy code
users
  ├── (1)───(N) ads
  │           └── author_id → users.id
  │
  └── (1)───(N) comments
              └── author_id → users.id

ads
  └── (1)───(N) comments
              └── ad_id → ads.id
6. Особенности хранения файлов
Изображения не хранятся в базе данных.
В БД записывается только относительный путь к файлу (строка):

у пользователя: users.image
пример: "/images/avatars/img_1700000000000_123456789.jpg"

у объявления: ads.image_url
пример: "/images/ads/img_1700000005000_987654321.jpg"

Сами файлы хранятся в файловой системе:

text
Copy code
uploads/images/
   ├── avatars/   # аватары пользователей
   └── ads/       # изображения объявлений
7. Пример полной схемы (DDL)
Для наглядности — пример полного SQL-скрипта создания схемы (упрощённо, без индексов):

sql
Copy code
CREATE TABLE users (
    id          SERIAL PRIMARY KEY,
    email       VARCHAR(30)  NOT NULL UNIQUE,
    first_name  VARCHAR(30)  NOT NULL,
    last_name   VARCHAR(30)  NOT NULL,
    phone       VARCHAR(20)  NOT NULL,
    role        VARCHAR(10)  NOT NULL,
    image       VARCHAR(255),
    password    VARCHAR(255) NOT NULL,
    enabled     BOOLEAN      NOT NULL DEFAULT TRUE
);

CREATE TABLE ads (
    id          SERIAL PRIMARY KEY,
    author_id   INT           NOT NULL,
    title       VARCHAR(90)   NOT NULL,
    price       INTEGER       NOT NULL,
    description VARCHAR(255)  NOT NULL,
    image_url   VARCHAR(255)  NOT NULL,
    CONSTRAINT fk_ads_author
        FOREIGN KEY (author_id) REFERENCES users(id)
);

CREATE TABLE comments (
    id          SERIAL PRIMARY KEY,
    ad_id       INT           NOT NULL,
    author_id   INT           NOT NULL,
    text        VARCHAR(255)  NOT NULL,
    created_at  BIGINT        NOT NULL,
    CONSTRAINT fk_comments_ad
        FOREIGN KEY (ad_id) REFERENCES ads(id),
    CONSTRAINT fk_comments_author
        FOREIGN KEY (author_id) REFERENCES users(id)
);
8. Связь с кодом (Entity ↔ таблица)
ru.skypro.homework.entity.User ↔ users

ru.skypro.homework.entity.Ad ↔ ads

ru.skypro.homework.entity.Comment ↔ comments

Каждая сущность аннотирована @Entity и @Table(name = "..."), а поля — @Column(...), @ManyToOne, @OneToMany и т.д., что обеспечивает маппинг между Java-кодом и таблицами.

9. Возможные расширения БД
В дальнейшем схема может быть расширена за счёт:

добавления таблицы categories и связи ad → category;

добавления таблицы favorites (избранные объявления пользователей);

хранения логов действий пользователей в отдельной таблице;

введения статусов объявлений (ACTIVE, ARCHIVED, SOLD);

добавления геолокации/города и расширенного поиска по региону.

