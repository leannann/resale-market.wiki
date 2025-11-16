# ⚙️ Руководство разработчика

## 🚀 Запуск проекта локально

1. Убедитесь, что установлены:
   - **Java 17**
   - **Maven 3.9+**
   - **Docker**
2. Клонируйте репозиторий:
   ```bash
   git clone https://github.com/leannann/resale-market.git
   ```
3. Перейдите в папку проекта:
   ```bash
   cd resale-market
   ```
4. Настройте контейнер и установите права доступа:
    ```bash
docker-compose up -d
mvn clean package
docker run -d --name my_postgres_container -e POSTGRES_PASSWORD=123 -p 5433:5432 postgres
docker exec -it my_postgres_container psql -U postgres
CREATE DATABASE resale_market;
CREATE USER app_user1 WITH PASSWORD '12345';
GRANT ALL PRIVILEGES ON DATABASE resale_market TO app_user1;
docker exec -it my_postgres_container psql -U postgres -d db_resale_market
\q
docker ps
docker exec -it my_postgres_container psql -U app_user -d db_resale_market
\du
\l
SELECT * FROM pg_roles WHERE rolname='app_user';
SELECT n.nspname AS schema_name,
       has_schema_privilege('app_user', n.nspname, 'USAGE') AS has_usage,
       has_schema_privilege('app_user', n.nspname, 'CREATE') AS has_create
FROM pg_namespace n;

GRANT CREATE ON SCHEMA public TO app_user;

GRANT ALL ON SCHEMA public TO app_user;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO app_user;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO app_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO app_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON SEQUENCES TO app_user;

docker exec -it 83605dddd972907137aed33d29d6e6604d3d42cf6cccb251d5db59ef477a9958 psql -U postgres -c "SELECT datname FROM pg_database WHERE datistemplate = false;"
docker exec -it 83605dddd972907137aed33d29d6e6604d3d42cf6cccb251d5db59ef477a9958 psql -U postgres
docker exec -it 83605dddd972907137aed33d29d6e6604d3d42cf6cccb251d5db59ef477a9958 psql -U app_user1 -d resale_market -c "
SELECT
schemaname,
tablename,
tableowner
FROM
pg_tables
WHERE
schemaname = 'public';"
 ```

5. Запустите приложение:
   ```bash
   ./mvnw spring-boot:run
   ```
6. Приложение будет доступно по адресу:
   👉 [http://localhost:8080](http://localhost:8080)