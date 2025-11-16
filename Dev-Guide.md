# Руководство разработчика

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

4.  Проверьте работу базы данных (опционально):

    ``` bash
    docker exec -it resale_market_db psql -U app_user -d resale_market -c "SELECT 1;"
    ```

5.  Соберите и запустите приложение:

    ``` bash
    mvn clean package
    ./mvnw spring-boot:run
    ```

6.  Приложение будет доступно по адресу: 👉 http://localhost:8080
