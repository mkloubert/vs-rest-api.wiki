[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [PATCH] /api/workspace/{path}

# [PATCH] /api/workspace/{path}

Updates an existing file inside the workspace.

If the file does not exists, an error is returned.

[canWrite](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.account.html#canwrite) property must be set to `(true)` for an user or guest in the settings to access the endpoint.

## Example

Request:

```http
PATCH /api/workspace/test.html

<html>
This is the new content of the file.
</html>
```

Possible response:

```http
Content-type: application/json; charset=utf-8
X-vscode-restapi-type: file
Content-encoding: gzip
X-Vscode-Restapi: 1.0.0
Date: Thu, 09 Feb 2017 21:11:57 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0,
    "data": {
        "creationTime": "2017-02-09T21:11:57.250Z",
        "lastChangeTime": "2017-02-09T21:11:57.251Z",
        "lastModifiedTime": "2017-02-09T21:11:57.251Z",
        "mime": "text/html",
        "name": "test.html",
        "path": "/api/workspace/test.html",
        "size": 51,
        "type": "file",
        "openPath": "/api/editor/test.html"
    }
}
```

### Other responses:

| Code | Description |
| ---- | --------- |
| `403` | User has no right to create a new file.  |
| `404` | User has no write access.  |
