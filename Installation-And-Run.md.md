# Установка и запуск

## 🚀 Запуск проекта локально (через docker-compose)

1.  Убедитесь, что установлены:

    -   **Java 17**
    -   **Maven 3.9+**
    -   **Docker**

2.  Клонируйте репозиторий:

    ``` bash
    git clone https://github.com/leannann/resale-market.git
    cd resale-market
    ```

3.  Поднимите инфраструктуру:

    ``` bash
    docker-compose up -d
    ```

4.  Соберите и запустите приложение:

    ``` bash
    mvn clean package
    ./mvnw spring-boot:run
    ```

5.  Приложение будет доступно по адресу: 👉 http://localhost:8080

6.  Чтобы запустить фронтенд с помощью установленного Docker, нужно открыть терминал и выполнить следующую команду:

docker run -p 3000:3000 --rm ghcr.io/bizinmitya/front-react-avito:v1.19

    ``` bash
    docker run -p 3000:3000 --rm ghcr.io/bizinmitya/front-react-avito:v1.19
    ```
