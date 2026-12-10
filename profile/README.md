<div align="center">

<img src="https://raw.githubusercontent.com/parmigiano/.github/main/profile/assets/banner.svg" alt="Parmigiano Chat: open-source messenger, built from the socket up" width="100%">

<br>
<br>

<img src="https://img.shields.io/badge/status-early%20development-3CBDFF?style=flat-square&labelColor=191A1C" alt="Status: early development">
<a href="https://buf.build/parmigiano/protocol"><img src="https://img.shields.io/badge/protocol-v1%20on%20buf.build-0672FB?style=flat-square&labelColor=191A1C" alt="Protocol v1 on buf.build"></a>
<img src="https://img.shields.io/badge/license-BSD--3%20%C2%B7%20MIT-3CBDFF?style=flat-square&labelColor=191A1C" alt="License: BSD-3-Clause and MIT">
<img src="https://img.shields.io/badge/interface-RU%20%C2%B7%20EN-0672FB?style=flat-square&labelColor=191A1C" alt="Interface: Russian and English">

English · [Русский](https://github.com/parmigiano/.github/blob/main/profile/README.ru.md)

</div>

Parmigiano Chat is a messenger we build from the socket up. The protocol is our own, the server is written in C, and the desktop app runs on Qt instead of Electron. The project is young, so it is a good time to look inside: all of the code is open and fits in a few repositories. And yes, it is named after the cheese.

<table>
<tr><td>Protocol</td><td>Our own: Protobuf frames over plain TCP. <a href="https://buf.build/parmigiano/protocol">Schema on Buf</a></td></tr>
<tr><td>Server</td><td>Written in C, works with PostgreSQL, Redis and RabbitMQ</td></tr>
<tr><td>Sign-in</td><td>A code by email, and before that the client solves a small SHA-256 puzzle, which makes mass sign-ups expensive</td></tr>
<tr><td>Moderation</td><td>Images go through an NSFW classifier, text through a profanity filter</td></tr>
<tr><td>Translation</td><td>Any chat can be translated by LibreTranslate running on our own server</td></tr>
<tr><td>Clients</td><td>A native Qt 6 app and a React web app, in Russian and English</td></tr>
</table>

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/parmigiano/.github/main/profile/assets/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/parmigiano/.github/main/profile/assets/architecture-light.svg">
  <img src="https://raw.githubusercontent.com/parmigiano/.github/main/profile/assets/architecture-light.svg" alt="Clients reach the Nginx gateway over HTTP and TCP. The gateway routes to the auth server, the HTTP API and the realtime TCP node. The API calls NSFW, profanity and translation sidecars. PostgreSQL, PgBouncer, Redis, RabbitMQ and S3 hold the data." width="100%">
</picture>

## Status

Sign-in, the REST API, moderation, chat translation and protocol v1 already work. Right now we are teaching the realtime server to process requests and deliver messages: it already accepts connections and reads frames. Next come the messenger screens in the desktop client and the first public release.

## Team

<a href="https://github.com/Flugih"><img src="https://github.com/Flugih.png?size=96" width="48" height="48" alt="Flugih"></a>
<a href="https://github.com/noneandundefined"><img src="https://github.com/noneandundefined.png?size=96" width="48" height="48" alt="noneandundefined"></a>

Found a bug or have an idea? Open an issue in the repository it concerns.

<div align="center">
<br>
<sub>Parmigiano · the best cheese</sub>
</div>
