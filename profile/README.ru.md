<div align="center">

<img src="https://raw.githubusercontent.com/parmigiano/.github/main/profile/assets/banner.svg" alt="Parmigiano Chat: мессенджер с открытым кодом" width="100%">

<br>
<br>

<img src="https://img.shields.io/badge/%D1%81%D1%82%D0%B0%D1%82%D1%83%D1%81-%D1%80%D0%B0%D0%BD%D0%BD%D1%8F%D1%8F%20%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B0-3CBDFF?style=flat-square&labelColor=191A1C" alt="Статус: ранняя разработка">
<a href="https://buf.build/parmigiano/protocol"><img src="https://img.shields.io/badge/protocol-v1%20on%20buf.build-0672FB?style=flat-square&labelColor=191A1C" alt="Протокол v1 на buf.build"></a>
<img src="https://img.shields.io/badge/license-BSD--3%20%C2%B7%20MIT-3CBDFF?style=flat-square&labelColor=191A1C" alt="Лицензии: BSD-3-Clause и MIT">
<img src="https://img.shields.io/badge/%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81-RU%20%C2%B7%20EN-0672FB?style=flat-square&labelColor=191A1C" alt="Интерфейс: русский и английский">

[English](https://github.com/parmigiano) · Русский

</div>

Parmigiano Chat — мессенджер, который мы собираем с самого низа, от TCP-сокета. Протокол у нас свой, сервер написан на C, а десктопное приложение работает на Qt, без Electron. Проект молодой, так что сейчас удобно заглянуть внутрь: весь код открыт и умещается в несколько репозиториев. И да, назван он в честь сыра.

<table>
<tr><td>Протокол</td><td>Свой: Protobuf-пакеты поверх обычного TCP. <a href="https://buf.build/parmigiano/protocol">Схема в Buf</a></td></tr>
<tr><td>Сервер</td><td>Написан на C, работает с PostgreSQL, Redis и RabbitMQ</td></tr>
<tr><td>Вход</td><td>Код на почту, а перед этим клиент решает небольшую задачу на SHA-256, и массовые регистрации становятся дорогими</td></tr>
<tr><td>Модерация</td><td>Картинки проверяет NSFW-классификатор, текст проверяет фильтр мата</td></tr>
<tr><td>Перевод</td><td>Любой чат можно перевести, LibreTranslate стоит на нашем сервере</td></tr>
<tr><td>Клиенты</td><td>Нативное приложение на Qt 6 и веб на React, на русском и английском</td></tr>
</table>

## Архитектура

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/parmigiano/.github/main/profile/assets/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/parmigiano/.github/main/profile/assets/architecture-light.svg">
  <img src="https://raw.githubusercontent.com/parmigiano/.github/main/profile/assets/architecture-light.svg" alt="Клиенты подключаются к шлюзу Nginx по HTTP и TCP. Шлюз направляет запросы на сервер авторизации, HTTP API и realtime-сервер. API обращается к сервисам NSFW, фильтра мата и перевода. Данные хранятся в PostgreSQL, PgBouncer, Redis, RabbitMQ и S3." width="100%">
</picture>

У каждого клиента два соединения через Nginx: HTTP для аккаунтов и данных и TCP для событий в реальном времени.

## Статус

Вход, REST API, модерация, перевод чатов и протокол v1 уже работают. Сейчас мы учим realtime-сервер обрабатывать запросы и доставлять сообщения: соединения он уже принимает и пакеты читает. Дальше экраны мессенджера в десктопном клиенте и первый публичный релиз.

## Команда

<a href="https://github.com/Flugih"><img src="https://github.com/Flugih.png?size=96" width="48" height="48" alt="Flugih"></a>
<a href="https://github.com/noneandundefined"><img src="https://github.com/noneandundefined.png?size=96" width="48" height="48" alt="noneandundefined"></a>

Нашли ошибку или есть идея? Откройте issue в том репозитории, к которому она относится.

<div align="center">
<br>
<sub>Parmigiano · лучший сыр</sub>
</div>
