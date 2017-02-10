[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [POST] /api/editor(/{file})

# [POST] /api/editor(/{file})

Opens an empty tab or a tab for a file inside the workspace.

[canOpen](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.account.html#canopen) property must be set to `(true)` for an user or guest in the settings to access the endpoint.

## Examples

### Open file

![Demo Open file tab](https://raw.githubusercontent.com/mkloubert/vs-rest-api/master/demos/demo1.gif)

```http
POST /api/editor/test.html
```

Possible response:

```http
{
    "code": 0,
    "data": {
        "content": "<html>\r\n    \r\nHello, guys!\r\n\r\nThis file opened via the API ;-)\r\n\r\n</html>",
        "file": {
            "mime": "text/html",
            "name": "test.html",
            "path": "/api/workspace/test.html"
        },
        "isDirty": false,
        "isUntitled": false,
        "lang": "html",
        "lines": 7,
        "openPath": "/api/editor/test.html"
    }
}
```

### Open empty tab

```http
POST /api/editor
```

Possible response:

```http
Content-type: application/json; charset=utf-8
Content-encoding: gzip
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 00:09:26 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0,
    "data": {
        "content": "",
        "file": {
            "name": "Untitled-1"
        },
        "isDirty": true,
        "isUntitled": true,
        "lang": "plaintext",
        "lines": 1
    }
}
```

## Other responses:

| Code | Description |
| ---- | --------- |
| `403` | User has no right to open tab.  |
| `404` | File not found.  |
