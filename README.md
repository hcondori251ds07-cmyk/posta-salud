# Sistema web de la Posta de Salud Comunitaria

Proyecto integrador de DS1406 Tecnología Backend (Laravel + PostgreSQL).

## Requisitos
- PHP 8.3 o superior con pdo_pgsql
- Composer 2 y PostgreSQL

## Instalación
<<<<<<< HEAD
1. git clone https://github.com/hcondori251ds07-cmyk/posta-salud
=======
1. git clone(https://github.com/hcondori251ds07-cmyk/posta-salud)
>>>>>>> a9326b6b06adb86a7ce129e413d4e07114c9df9f
2. cd posta-salud
3. composer install
4. copy .env.example .env
5. php artisan key:generate (y completar DB_PASSWORD)
6. Crear la base de datos posta_salud en PostgreSQL
7. php artisan migrate
8. php artisan serve

<<<<<<< HEAD
Autor: Henry deyvis condori villa
=======
Autor: HERNY DEYVIS CONDORI VILLA
>>>>>>> a9326b6b06adb86a7ce129e413d4e07114c9df9f
## Datos de prueba
Comando: php artisan migrate:fresh --seed

| Usuario              | Rol             | Contraseña |
|----------------------|-----------------|------------|
| admin@posta.test     | administrador   | password   |
| medico@posta.test    | personal_medico | password   |
| recepcion@posta.test | recepcion       | password   |
