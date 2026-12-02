# Розгортання WordPress із використанням Docker Compose

Розрахунково-графічна робота з дисципліни **«Операційні системи»**  
НУ «Львівська політехніка», ІКНІТ, кафедра САП.

## Архітектура проєкту

Застосунок розгорнуто на базі стека **LEMP** у трьох ізольованих контейнерах, об'єднаних спільною `bridge`-мережею `app-network`:

- **`db-isidorov`** (`mysql:8.0`) — реляційна база даних MySQL зі збереженням даних в іменованому томі `dbdata`.
- **`wordpress-isidorov`** (`wordpress:5.1.1-fpm-alpine`) — бекенд WordPress із процесором PHP-FPM (порт `9000`) та спільним томом `wordpress`.
- **`webserver-isidorov`** (`nginx:1.15.12-alpine`) — вебсервер Nginx (порти `80` та `443`) із перенаправленням HTTP → HTTPS, проксуванням PHP через FastCGI та шифруванням OpenSSL.

## Швидкий запуск (Ubuntu / Windows)

1. **Створіть файл `.env`** у корені проєкту (виключений із репозиторію через `.gitignore`):
   ```env
   MYSQL_DATABASE=wordpress_isidorov
   MYSQL_ROOT_PASSWORD=your_root_password
   MYSQL_USER=your_db_user
   MYSQL_PASSWORD=your_db_password
   ```

2. **Згенеруйте приватний ключ і самопідписний SSL-сертифікат** у каталозі `nginx-conf/`:
   ```bash
   cd nginx-conf
   openssl genrsa -out serhii-isidorov.key 2048
   openssl req -new -x509 -key serhii-isidorov.key -out serhii-isidorov.crt -days 365
   cd ..
   ```

3. **Додайте локальний домен** у файл `hosts` (`/etc/hosts` в Ubuntu або `C:\Windows\System32\drivers\etc\hosts` у Windows):
   ```text
   127.0.0.1 serhii-isidorov.local www.serhii-isidorov.local
   ```

4. **Запустіть контейнери:**
   ```bash
   docker compose up -d
   ```
   Вебзастосунок буде доступний за адресою `[https://serhii-isidorov.local](https://serhii-isidorov.local)`.

## Структура репозиторію

- `docker-compose.yml` — опис сервісів, мережі `app-network` та томів `wordpress` і `dbdata`.
- `nginx-conf/nginx.conf` — конфігурація Nginx (SSL/TLS, FastCGI, захист `.ht`, кешування статики).
- `.gitignore` / `.dockerignore` — виключення конфіденційних файлів (`.env`, `*.key`, `*.crt`) із Git та контексту збірки Docker.
