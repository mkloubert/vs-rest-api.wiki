[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [POST] /api/commands/{command}

# [POST] /api/commands/{command}

Executes a command.

## Example

```http
POST /api/commands/editor.action.selectAll
```

Possible result:

```http
Content-type: application/json; charset=utf-8
X-Vscode-Restapi: 0.11.0
Date: Fri, 10 Feb 2017 00:26:21 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0
}
```

## Other responses:

| Code | Description |
| ---- | --------- |
| `403` | User has no right to execute commands.  |
| `404` | File not found.  |
