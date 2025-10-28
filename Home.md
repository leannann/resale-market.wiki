# 🏷️ Resale Market — Backend Documentation

Добро пожаловать в документацию проекта **Resale Market** — платформы для перепродажи вещей.

---

## 🧭 О проекте

**Resale Market** — это учебный проект, который реализует функционал онлайн-платформы для размещения, покупки и продажи объявлений.

Проект состоит из двух частей:
- **Frontend** — React-приложение (Docker-образ `ghcr.io/dmitry-bizin/front-react-avito:v1.21`)
- **Backend** — Java/Spring Boot приложение (этот репозиторий)

---

## ⚙️ Основной функционал (этап 1)

✅ Авторизация и регистрация пользователей  
✅ CRUD-операции для объявлений и комментариев  
✅ Роли пользователей (USER / ADMIN)  
✅ Работа с изображениями и аватарками  
✅ Поддержка CORS для фронтенда  

---

## 🧩 Архитектура

Проект реализует слоистую архитектуру:

- **controller** — REST API эндпоинты  
- **service** — бизнес-логика  
- **repository** — работа с базой данных  
- **dto** — объекты передачи данных  
- **config** — настройки Spring, Security и Swagger  

Подробнее см. раздел [Architecture](https://github.com/leannann/resale-market/wiki/Architecture).

---

## 📚 Полезные ссылки

- 🔗 [API документация (Swagger UI)](http://localhost:8080/swagger-ui/index.html)
- 🧱 [Архитектура проекта](https://github.com/leannann/resale-market/wiki/Architecture)
- ⚙️ [Руководство разработчика](https://github.com/leannann/resale-market/wiki/Dev-Guide)
- 📖 [Глоссарий терминов](https://github.com/leannann/resale-market/wiki/Glossary)

---

## 🧪 Технологии

| Категория | Технологии |
|------------|-------------|
| Backend | Java 17, Spring Boot, Spring Security, Spring Data JPA |
| База данных | H2 (in-memory) |
| Документация | Swagger / OpenAPI |
| Тестирование | JUnit 5, Spring Boot Test (WebMvcTest) |
| Сборка | Maven Wrapper |
| Frontend | React (через Docker-контейнер) |

---

## 🚀 Как запустить проект локально

1. Установи **Java 17** и **Maven**  
2. Клонируй репозиторий  
3. Запусти:
   ```bash
   ./mvnw spring-boot:run
   ```
4. Приложение будет доступно на  
   👉 http://localhost:8080  

---

📘 Для подробной информации переходи в разделы Wiki:
- [Architecture](https://github.com/leannann/resale-market/wiki/Architecture)
- [API](https://github.com/leannann/resale-market/wiki/API)
- [Dev-Guide](https://github.com/leannann/resale-market/wiki/Dev-Guide)
- [Glossary](https://github.com/leannann/resale-market/wiki/Glossary)
