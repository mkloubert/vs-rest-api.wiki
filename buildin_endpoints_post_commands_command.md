[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [POST] /api/commands/{command}

# [POST] /api/commands/{command}

Executes a command.

[canExecute](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.account.html#canexecute) property must be set to `(true)` for an user or guest in the settings to access the endpoint.

## Examples

### Without arguments

```http
POST /api/commands/editor.action.selectAll
```

Possible result:

```http
Content-type: application/json; charset=utf-8
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 00:26:21 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0
}
```

### With arguments

```http
POST /api/commands/mkloubert.myCommand

[
    "TM",
    5979,
    "mk",
    23.979,
    true,
    undefined,
    false,
    {
        "a": 1,
        "b": "2"
    },
    [1, 2, 3, 4]
]
```

Possible result:

```http
Content-type: application/json; charset=utf-8
X-Vscode-Restapi: 1.0.0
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
| `404` | Command not found.  |
