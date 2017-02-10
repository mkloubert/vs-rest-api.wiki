[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [POST] /api/outputs/{name}

# [POST] /api/outputs/{name}

Creates a new output channel.

[canCreate](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.account.html#cancreate) property must be set to `(true)` for an user or guest in the settings to access the endpoint.

## Example

Request:

```http
POST /api/outputs/My%20output%20channel
```

Possible response:

```http
Content-type: application/json; charset=utf-8
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 17:57:59 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0,
    "data": {
        "name": "My output channel",
        "id": 0,
        "path": "/api/outputs/0"
    }
}
```

### Other responses:

| Code | Description |
| ---- | --------- |
| `403` | User has no right to create channels.  |
