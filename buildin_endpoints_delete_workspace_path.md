[[Home]] >> [[Endpoints|Home#apiworkspace-]] >> [DELETE] /api/workspace/{path}

# [DELETE] /api/workspace/{path}

Deletes a file or folder inside the workspace.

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
| `404` | Item does not exist or user has no right to delete it.  |
