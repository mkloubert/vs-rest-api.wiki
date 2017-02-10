[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [PUT] /api/outputs/{id}

# [PUT] /api/outputs/{id}

Appends content to an output channel.

[canWrite](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.account.html#canwrite) property must be set to `(true)` for an user or guest in the settings to access the endpoint.

## Example

Request:

```http
PUT /api/outputs/0

The content to append.
```

Possible response:

```http
Content-type: application/json; charset=utf-8
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 18:05:31 GMT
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
