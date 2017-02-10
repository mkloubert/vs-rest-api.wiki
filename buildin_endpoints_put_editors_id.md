[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [PUT] /api/editors(/{id})

# [PUT] /api/editors(/{id})

Saves the "dirty" / unsaved content of an editor (tab).

[canWrite](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.account.html#canwrite) property must be set to `(true)` for an user or guest in the settings to access the endpoint.

## Examples

### Save active tab

Request:

```http
PUT /api/editors
```

Possible response:

```http
Content-type: application/json; charset=utf-8
Content-encoding: gzip
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 15:37:21 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0
}
```

### Save specific tab

Request:

```http
PUT /api/editors/5
```

Possible response:

```http
Content-type: application/json; charset=utf-8
Content-encoding: gzip
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 15:39:10 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0,
    "data": {
        "content": "<html>\r\nTest file in 6th tab\r\n</html>",
        "file": {
            "mime": "text/html",
            "name": "test.html",
            "path": "/api/workspace/test.html"
        },
        "isDirty": false,
        "isUntitled": false,
        "lang": "html",
        "lines": 3,
        "id": 5,
        "path": "/api/editors/5"
    }
}
```

### Other responses:

| Code | Description |
| ---- | --------- |
| `403` | User has no right to save the content of a tab.  |
| `404` | No (matching) tab found.  |
