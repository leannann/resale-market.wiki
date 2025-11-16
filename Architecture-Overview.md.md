# Architecture Overview

## 1. Общая архитектура проекта

Проект построен на классической **трёхслойной архитектуре**:

- **Контроллеры (Controller layer)**  
  Обрабатывают HTTP‑запросы, валидируют входные данные, вызывают сервисы и формируют HTTP‑ответы.

- **Сервисы (Service layer)**  
  Содержат бизнес‑логику, выполняют валидацию, проверку прав, обращаются к репозиториям и утилитам.

- **Репозитории (Repository layer)**  
  Отвечают за работу с базой данных через Spring Data JPA.

Дополнительно присутствуют:
- **ImageService** — универсальный сервис сохранения и загрузки изображений.
- **SecurityConfig** — настройка авторизации, CORS и доступа к эндпоинтам.
- **DTO + mappers** — слой передачи данных, изолирующий API от сущностей JPA.
- **Global Swagger/OpenAPI конфиг** — для автогенерации документации.

---

## 2. Уровни взаимодействия

```
[Client (React)]  
      ↓ HTTP/JSON  
[Controller Layer]  
      ↓  
[Service Layer]  
      ↓  
[Repository Layer]  
      ↓  
[PostgreSQL / H2 Database]
```

---

## 3. Используемые технологии

- Java 17+
- Spring Boot 2/3
- Spring Security
- Spring Data JPA (Hibernate)
- MapStruct
- Swagger (OpenAPI 3)
- Multipart File Upload
- PostgreSQL / H2
- Lombok

---

![UML](http://www.plantuml.com/plantuml/png/fLhDRXit4BxhAHOwIPKijDV042...gz7NJ6IGT5Bck5aSe9FvDfUhxl-bY9j4Ysz7vZIKIOfpGY-TVLUxpdO8F_ppty0)

