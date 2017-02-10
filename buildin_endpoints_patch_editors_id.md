[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [PATCH] /api/editors(/{id})

# [PATCH] /api/editors(/{id})

Updates the content of an editor.

[canWrite](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.account.html#canwrite) property must be set to `(true)` for an user or guest in the settings to access the endpoint.

## Examples

### Update specific tab

Request:

```http
PATCH /api/editors/2

<html>
The new content for 3rd tab
</html>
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
        "content": "<html>\r\nThe new content for 3rd tab\r\n</html>",
        "file": {
            "mime": "text/html",
            "name": "test.html",
            "path": "/api/workspace/test.html"
        },
        "isDirty": true,
        "isUntitled": false,
        "lang": "html",
        "lines": 3,
        "id": 2,
        "path": "/api/editors/2"
    }
}
```


### Updates active tab

Request:

```http
PATCH /api/editors

<html>
The new content
</html>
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
        "content": "<html>\r\nThe new content\r\n</html>",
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

## Other responses:

| Code | Description |
| ---- | --------- |
| `403` | User has no right to update tab.  |
| `404` | No (matching) tab found.  |
