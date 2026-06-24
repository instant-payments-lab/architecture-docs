# Безопасность

## Identity Provider

В качестве централизованного провайдера идентификации используется Keycloak.

Keycloak отвечает за:

- аутентификацию пользователей;
- выпуск JWT токенов;
- управление ролями;
- управление клиентами OAuth2;
- федерацию пользователей.

---

## Authentication

Используется:

- OAuth2 Authorization Server
- OpenID Connect
- JWT Access Tokens

---

## API Gateway

Gateway выполняет:

- проверку JWT подписи;
- проверку issuer;
- проверку audience;
- проверку срока жизни токена.

---

## Service Authorization

Каждый сервис самостоятельно выполняет авторизацию.

Сервисы не доверяют gateway в вопросах бизнес-доступов.

Проверяются:

- роли;
- scopes;
- бизнес-разрешения.

Примеры:

payment:create
payment:read
ledger:read
settlement:execute

---

## Transport Security

Все внешние и внутренние соединения:

TLS 1.3+

---

## Secrets Management

Запрещено хранение секретов:

- в Git;
- в Docker образах;
- в application.yml.

В production используется Vault.