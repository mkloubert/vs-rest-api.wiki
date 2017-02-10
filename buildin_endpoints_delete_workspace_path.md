[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [DELETE] /api/workspace/{path}

# [DELETE] /api/workspace/{path}

Deletes a file or folder inside the workspace.

[canDelete](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.account.html#candelete) property must be set to `(true)` for an user or guest in the settings to access the endpoint.

## Example

Request:

```http
DELETE /api/workspace/test.html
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
    "code": 0
}
```

### Other responses:

| Code | Description |
| ---- | --------- |
| `403` | User has no right to delete the item.  |
| `404` | Item does not exist.  |
