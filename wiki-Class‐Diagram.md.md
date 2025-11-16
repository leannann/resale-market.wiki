# UML Class Diagram

```plantuml
@startuml

skinparam classAttributeIconSize 0

class User {
  + Integer id
  + String email
  + String firstName
  + String lastName
  + String phone
  + Role role
  + String image
  + String password
  + Boolean enabled
}

class Ad {
  + Integer id
  + String title
  + Integer price
  + String description
  + String imageUrl
}

class Comment {
  + Integer id
  + String text
  + Long createdAt
}

class UserService
class AdService
class CommentService
class AuthService

User "1" --> "*" Ad
User "1" --> "*" Comment
Ad "1" --> "*" Comment

UserService --> User
AdService --> Ad
CommentService --> Comment
AuthService --> User

@enduml
```
