@startuml
skinparam style strictuml
skinparam classAttributeIconSize 0
skinparam packageStyle rect
skinparam shadowing false

title Resale Market – UML диаграмма классов (основные слои)

' =======================
' Пакет сущностей (entity)
' =======================
package "entity" <<Folder>> {

  class User {
    - Integer id
    - String email
    - String firstName
    - String lastName
    - String phone
    - Role role
    - String image
    - String password
    - Boolean enabled
    --
    + getId()
    + getEmail()
    + getFirstName()
    + getLastName()
    + getPhone()
    + getRole()
    + getImage()
    + getPassword()
    + getEnabled()
  }

  class Ad {
    - Integer id
    - String title
    - Integer price
    - String description
    - String imageUrl
    --
    + getId()
    + getTitle()
    + getPrice()
    + getDescription()
    + getImageUrl()
  }

  class Comment {
    - Integer id
    - String text
    - Long createdAt
    --
    + getId()
    + getText()
    + getCreatedAt()
  }

  enum Role {
    USER
    ADMIN
  }

  User "1" o-- "*" Ad      : ads
  User "1" o-- "*" Comment : comments
  Ad   "1" o-- "*" Comment : comments
}

' =========================
' Пакет репозиториев (repo)
' =========================
package "repository" <<Folder>> {

  interface UserRepository {
    + Optional<User> findByEmail(String email)
    + User save(User user)
  }

  interface AdRepository {
    + List<Ad> findAll()
    + Optional<Ad> findById(Integer id)
    + List<Ad> findByAuthor(User author)
    + List<Ad> findByTitleContainingIgnoreCase(String keyword)
    + Ad save(Ad ad)
    + void delete(Ad ad)
  }

  interface CommentRepository {
    + List<Comment> findByAdId(Integer adId)
    + List<Comment> findByAuthorId(Integer authorId)
    + Optional<Comment> findById(Integer id)
    + Comment save(Comment comment)
    + void delete(Comment comment)
  }

  UserRepository ..> User
  AdRepository ..> Ad
  CommentRepository ..> Comment
}

' ==========================
' Пакет DTO и мапперов (dto)
' ==========================
package "dto" <<Folder>> {

  class UserDto {
    + Integer id
    + String email
    + String firstName
    + String lastName
    + String phone
    + Role role
    + String image
  }

  class UpdateUserDto {
    + String firstName
    + String lastName
    + String phone
  }

  class NewPasswordDto {
    + String currentPassword
    + String newPassword
  }

  class RegisterDto {
    + String username
    + String password
    + String firstName
    + String lastName
    + String phone
    + String role
  }

  class LoginDto {
    + String username
    + String password
  }

  class AdDto {
    + Integer pk
    + Integer author
    + String title
    + Integer price
    + String image
  }

  class ExtendedAdDto {
    + Integer pk
    + String title
    + Integer price
    + String description
    + String image
    + String email
    + String phone
    + String authorFirstName
    + String authorLastName
  }

  class CreateOrUpdateAdDto {
    + String title
    + Integer price
    + String description
  }

  class CommentDto {
    + Integer pk
    + Integer author
    + String authorImage
    + String authorFirstName
    + Long createdAt
    + String text
  }

  class CreateOrUpdateCommentDto {
    + String text
  }
}

package "mappers" <<Folder>> {

  interface UserMapper {
    + UserDto userToUserDto(User user)
    + User userDtoToUser(UserDto dto)
  }

  interface AdMapper {
    + AdDto adToAdDto(Ad ad)
    + Ad adDtoToAd(AdDto dto)
  }

  interface CommentMapper {
    + CommentDto commentToCommentDto(Comment comment)
    + Comment commentDtoToComment(CommentDto dto)
  }

  interface RegisterMapper {
    + User registerDtoToUser(RegisterDto dto)
  }

  UserMapper ..> User
  UserMapper ..> UserDto

  AdMapper ..> Ad
  AdMapper ..> AdDto

  CommentMapper ..> Comment
  CommentMapper ..> CommentDto

  RegisterMapper ..> RegisterDto
  RegisterMapper ..> User
}

' ======================
' Пакет сервисов (service)
' ======================
package "service.user" <<Folder>> {

  interface UserService {
    + UserDto getCurrentUser(String email)
    + void updatePassword(String email, NewPasswordDto dto)
    + UpdateUserDto updateUser(String email, UpdateUserDto dto)
    + void updateUserImage(String email, MultipartFile image)
  }

  class UserServiceImpl {
    - UserRepository userRepository
    - UserMapper userMapper
    - PasswordEncoder passwordEncoder
    - ImageService imageService
    --
    + getCurrentUser(email)
    + updatePassword(email, dto)
    + updateUser(email, dto)
    + updateUserImage(email, image)
  }

  UserServiceImpl ..|> UserService
  UserServiceImpl ..> UserRepository
  UserServiceImpl ..> UserMapper
  UserServiceImpl ..> "PasswordEncoder" 
  UserServiceImpl ..> "ImageService"
}

package "service.image" <<Folder>> {

  interface ImageService {
    + String saveImage(MultipartFile image, String subfolder)
    + byte[] loadImage(String path)
    + void deleteImage(String path)
    + MediaType determineMediaType(String imagePath)
    + MediaType determineMediaType(MultipartFile file)
    + String getFileExtension(MediaType mediaType)
  }

  class ImageServiceImpl {
    - String uploadDir
    - String baseUrl
    --
    + saveImage(...)
    + loadImage(...)
    + deleteImage(...)
    + determineMediaType(...)
    + getFileExtension(...)
  }

  class FileNameUtils {
    {static} + String generateFileName(String originalFilename)
    {static} + String getFileName(String filename)
  }

  ImageServiceImpl ..|> ImageService
  ImageServiceImpl ..> FileNameUtils
}

package "service.comment" <<Folder>> {

  interface CommentService {
    + List<CommentDto> getCommentsByAdId(Integer adId)
    + CommentDto addComment(Integer adId, CreateOrUpdateCommentDto dto, String username)
    + CommentDto updateComment(Integer commentId, CreateOrUpdateCommentDto dto, String username)
    + void deleteComment(Integer commentId, String username)
    + boolean isCommentAuthor(Integer commentId, String userEmail)
  }

  class CommentServiceImpl {
    - CommentRepository commentRepository
    - CommentMapper commentMapper
    - AdRepository adRepository
    - UserRepository userRepository
    --
    + getCommentsByAdId(...)
    + addComment(...)
    + updateComment(...)
    + deleteComment(...)
    + isCommentAuthor(...)
  }

  CommentServiceImpl ..|> CommentService
  CommentServiceImpl ..> CommentRepository
  CommentServiceImpl ..> CommentMapper
  CommentServiceImpl ..> AdRepository
  CommentServiceImpl ..> UserRepository
}

package "service.auth" <<Folder>> {

  interface AuthService {
    + boolean login(String userName, String password)
    + boolean register(RegisterDto registerDto)
  }

  class AuthServiceImpl {
    - UserDetailsService userDetailsService
    - PasswordEncoder encoder
    - UserRepository userRepository
    - RegisterMapper registerMapper
    --
    + login(email, password)
    + register(registerDto)
  }

  AuthServiceImpl ..|> AuthService
  AuthServiceImpl ..> UserDetailsService
  AuthServiceImpl ..> "PasswordEncoder"
  AuthServiceImpl ..> UserRepository
  AuthServiceImpl ..> RegisterMapper
}

package "service.add" <<Folder>> {

  interface AdService {
    + AdsDto getAllAds()
    + AdDto createAd(CreateOrUpdateAdDto dto, MultipartFile image, String username)
    + ExtendedAdDto getExtendedAdById(Integer id)
    + void deleteAd(Integer id, String username)
    + AdDto updateAd(Integer id, CreateOrUpdateAdDto dto, String username)
    + AdsDto getMyAds(String username)
    + void updateAdImage(Integer id, MultipartFile image, String username)
    + boolean isOwner(Integer adId, String userEmail)
    + String getAdImagePath(Integer id)
  }

  class AdServiceImpl {
    - AdRepository adRepository
    - AdMapper adMapper
    - UserRepository userRepository
    - ImageService imageService
    --
    + getAllAds()
    + createAd(...)
    + getExtendedAdById(...)
    + deleteAd(...)
    + updateAd(...)
    + getMyAds(...)
    + updateAdImage(...)
    + isOwner(...)
    + getAdImagePath(...)
  }

  AdServiceImpl ..|> AdService
  AdServiceImpl ..> AdRepository
  AdServiceImpl ..> AdMapper
  AdServiceImpl ..> UserRepository
  AdServiceImpl ..> ImageService
}

' ==========================
' Слой контроллеров (controller)
' ==========================
package "controller" <<Folder>> {

  class UsersController {
    + setPassword(...)
    + getUser(...)
    + updateUser(...)
    + updateUserImage(...)
  }

  class AdsController {
    + getAllAds()
    + addAd(...)
    + getAds(id)
    + removeAd(id)
    + updateAds(id, dto)
    + getAdsMe(...)
    + updateImage(id, image)
  }

  class CommentsController {
    + getComments(adId)
    + addComment(adId, dto)
    + deleteComment(adId, commentId)
    + updateComment(adId, commentId, dto)
  }

  class AuthController {
    + login(LoginDto)
  }

  class RegisterController {
    + register(RegisterDto)
  }

  class ImageController {
    + getImage(subfolder, filename)
  }

  UsersController ..> UserService
  AdsController   ..> AdService
  AdsController   ..> ImageService
  CommentsController ..> CommentService
  AuthController  ..> AuthService
  RegisterController ..> AuthService
  ImageController ..> ImageService
}

' ==========================
' Связи между пакетами
' ==========================
UserServiceImpl ..> UserDto
UserServiceImpl ..> UpdateUserDto
UserServiceImpl ..> NewPasswordDto

AdServiceImpl ..> AdDto
AdServiceImpl ..> AdsDto
AdServiceImpl ..> ExtendedAdDto
AdServiceImpl ..> CreateOrUpdateAdDto

CommentServiceImpl ..> CommentDto
CommentServiceImpl ..> CreateOrUpdateCommentDto

AuthServiceImpl ..> RegisterDto
AuthServiceImpl ..> LoginDto

@enduml
