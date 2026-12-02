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
