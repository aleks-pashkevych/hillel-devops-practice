# shopі замініть усе в кутових дужках . Усе потрібне — у конспекті заняття 1, слайди про shop.Перевірка: make check HW=02. -->

Наскрізний застосунок курсу «DevOps Engineer with AI». Поки що shop — лише опис
і структура репозиторію; кодом він стане на занятті 8.

## Що це

Shop - web application for selling goods. It introduce the process of creating
and managing application.

## Компоненти


|Компонент|Що це|Порт|Що вміє|
|-|-|-|-|
|web|internet shop|8000|nginx returns web-page|
|api|Pithon 3|8000|/api/health, api/products, /version|
|Postgres|Kubernetes|5432|DATABASE_URL|

## Як іде запит

Користувач (браузер або curl) → web → api: transfers to api:8000 / і з запитом
на /api/products sends request to DATABASE_URL


