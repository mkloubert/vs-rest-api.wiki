[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [POST] /api/editors(/{id})

# [POST] /api/editors(/{id})

Sets an editor (tab) on focus.

[canOpen](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.account.html#canopen) property must be set to `(true)` for an user or guest in the settings to access the endpoint.

## Examples

### Open specific tab

Request:

```http
POST /api/editors/4
```

Possible response:

```http
Content-type: application/json; charset=utf-8
Content-encoding: gzip
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 15:33:25 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0,
    "data": {
        "content": "<html>\r\nTest HTML file in 5th tab\r\n</html>",
        "file": {
            "mime": "text/html",
            "name": "test.html",
            "path": "/api/workspace/test.html"
        },
        "isDirty": true,
        "isUntitled": false,
        "lang": "html",
        "lines": 3,
        "id": 4,
        "path": "/api/editors/4"
    }
}
```

### Open active tab

Request:

```http
POST /api/editors
```

Possible response:

```http
Content-type: application/json; charset=utf-8
Content-encoding: gzip
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 15:24:33 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0,
    "data": {
        "content": "<html>\r\nTest HTML file\r\n</html>",
        "file": {
            "mime": "text/html",
            "name": "test.html",
            "path": "/api/workspace/test.html"
        },
        "isDirty": true,
        "isUntitled": false,
        "lang": "html",
        "lines": 3
    }
}
```

### Other responses:

| Code | Description |
| ---- | --------- |
| `403` | User has no right to open tabs.  |
| `404` | No (matching) tab found.  |
