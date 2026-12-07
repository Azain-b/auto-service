# АвтоМастер.РФ - портал онлайн-записи в автосервис

## Требования:
- PHP 8.3+
- MySQL 8.0+
- Composer 2
- Node.js 20+ & npm

## Установка:
1. Склонируйтк репозиторий 
2. Установите зависимости с помощью Composer:
```
composer install 
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
npm install
npm run dev
```
Во втором терминале: php artisan serve

## Журнал этапов

- [x] 1. Окружение: проект создан, dev-сервер и Vite запускается
