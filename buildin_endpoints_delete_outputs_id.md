[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [DELETE] /api/outputs/{id}

# [DELETE] /api/outputs/{id}

Deletes an output channel.

[canDelete](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.account.html#candelete) property must be set to `(true)` for an user or guest in the settings to access the endpoint.

## Example

Request:

```http
DELETE /api/outputs/0
```

Possible response:

```http
Content-type: application/json; charset=utf-8
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 18:01:17 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0
}
```

### Other responses:

| Code | Description |
| ---- | --------- |
| `403` | User has no right to delete channel.  |
| `404` | Channel not found.  |
