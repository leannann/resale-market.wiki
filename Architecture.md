# 🧱 Архитектура проекта

Проект **Resale Market** реализован по принципам **MVC (Model–View–Controller)** и разделён на логические слои.

---

## 📂 Структура пакетов

```
ru.skypro.homework
├── config         # Конфигурации Spring, Security, Swagger
├── controller     # REST API контроллеры
├── dto            # DTO-классы (Data Transfer Objects)
├── model          # Сущности базы данных (Entity)
├── repository     # Слой доступа к данным (Spring Data JPA)
├── service        # Бизнес-логика и обработка данных
└── HomeworkApplication.java  # Точка входа в приложение
```

---

## 🧩 Описание слоёв

| Слой | Назначение |
|------|-------------|
| **Controller** | Обрабатывает HTTP-запросы, возвращает DTO-объекты |
| **Service** | Содержит бизнес-логику, вызывает репозитории |
| **Repository** | Работает с базой данных через Spring Data JPA |
| **DTO** | Перенос данных между слоями (без бизнес-логики) |
| **Model (Entity)** | Отражает структуру таблиц базы данных |
| **Config** | Настройки безопасности, CORS, Swagger и т.п. |

---

## ⚙️ Конфигурация

- **SecurityConfig:** настройки базовой аутентификации (`Basic Auth`)
- **SwaggerConfig:** подключение Swagger UI (`/swagger-ui/index.html`)
- **H2 Database:** временная база данных для разработки (`jdbc:h2:mem:testdb`)

---

## 🔗 Связанные материалы
- [API эндпоинты](https://github.com/leannann/resale-market/wiki/API)
- [Руководство разработчика](https://github.com/leannann/resale-market/wiki/Dev-Guide)