[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [PATCH] /api/outputs/{id}

# [PATCH] /api/outputs/{id}

Overwrites the content of an output channel.

[canWrite](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.account.html#canwrite) property must be set to `(true)` for an user or guest in the settings to access the endpoint.

## Example

Request:

```http
PATCH /api/outputs/0

This is the new content.
```

Possible response:

```http
Content-type: application/json; charset=utf-8
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 18:04:04 GMT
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
| `403` | User has no right to write to channel.  |
| `404` | Channel not found.  |
