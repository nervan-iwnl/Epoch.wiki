Как вызвать метод сервиса руками. Connect отвечает и по gRPC, и по HTTP/JSON, поэтому хватает `curl`.

## Путь метода

```text
POST /<пакет>.<Сервис>/<Метод>
пример: /epoch.identity.v1.<Сервис>/<Метод>
```

Тело — JSON с полями сообщения запроса: имена в camelCase или как в proto.

## curl

```bash
curl -i -H 'Content-Type: application/json' -d '{}' \
  http://localhost:8080/epoch.identity.v1.<Сервис>/<Метод>
```

## buf curl

Берёт схему из `proto/`, поэтому проверяет JSON до отправки:

```bash
buf curl --schema proto --data '{}' \
  http://localhost:8080/epoch.identity.v1.<Сервис>/<Метод>
```

## Cookie

```bash
# посмотреть Set-Cookie в ответе
curl -i ... 

# отправить cookie
curl -H 'Cookie: <имя>=<токен>' ...
```

## Коды ошибок

Connect отдаёт ошибку JSON-ом с полем `code`: `unauthenticated`, `permission_denied`, `not_found`, `already_exists`, `invalid_argument`, `unimplemented`, `unavailable`, `deadline_exceeded`. HTTP-статус соответствует коду, например `unauthenticated` → 401.
