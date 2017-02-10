[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [DELETE] /api/editor

# [DELETE] /api/editor

Closes / hides the active editor (tab).

[canClose](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.account.html#canclose) property must be set to `(true)` for an user or guest in the settings to access the endpoint.

## Example

Request:

```http
DELETE /api/editor
```

Possible response:

```http
Content-type: application/json; charset=utf-8
Content-encoding: gzip
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 15:06:36 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0
}
```

## Other responses:

| Code | Description |
| ---- | --------- |
| `403` | User has no right to close tabs.  |
| `404` | No active tab found.  |
