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

# UML Diagram (PlantUML)

```plantuml
@startuml

package "Controllers" {
    class AdsController
    class UsersController
    class CommentsController
    class AuthController
    class RegisterController
}

package "Services" {
    interface AdService
    class AdServiceImpl
    interface UserService
    class UserServiceImpl
    interface CommentService
    class CommentServiceImpl
    interface AuthService
    class AuthServiceImpl
    class ImageService
}

package "Repositories" {
    interface AdRepository
    interface UserRepository
    interface CommentRepository
}

package "Entities" {
    class User {
        Integer id
        String email
        String firstName
        String lastName
        String phone
        Role role
        String password
        Boolean enabled
    }

    class Ad {
        Integer id
        String title
        Integer price
        String description
        String imageUrl
    }

    class Comment {
        Integer id
        Long createdAt
        String text
    }

    enum Role {
        USER
        ADMIN
    }
}

package "DTO" {
    class AdDto
    class ExtendedAdDto
    class CreateOrUpdateAdDto
    class CommentDto
    class CreateOrUpdateCommentDto
    class UserDto
    class UpdateUserDto
    class NewPasswordDto
    class LoginDto
    class RegisterDto
}

package "Security" {
    class WebSecurityConfig
}

package "Mappers" {
    class AdMapper
    class UserMapper
    class CommentMapper
    class RegisterMapper
}

AdsController --> AdService
UsersController --> UserService
CommentsController --> CommentService
AuthController --> AuthService
RegisterController --> AuthService

AdServiceImpl --> AdRepository
AdServiceImpl --> ImageService
AdServiceImpl --> UserRepository

CommentServiceImpl --> CommentRepository
CommentServiceImpl --> UserRepository
CommentServiceImpl --> AdRepository

UserServiceImpl --> UserRepository
UserServiceImpl --> ImageService

AuthServiceImpl --> UserRepository

Ad --> User
Comment --> User
Comment --> Ad

@enduml
```

---