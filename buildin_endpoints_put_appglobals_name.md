[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [PUT] /api/appglobals/{name}

# [PUT] /api/appglobals/{name}

Saves a value.

[canWrite](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.account.html#canwrite) property must be set to `(true)` for an user or guest in the settings to access the endpoint.

## Example

Request:

```http
PUT /api/appglobals/myVar

"The new value"
```

Possible response:

```http
Content-type: application/json; charset=utf-8
Content-encoding: gzip
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 15:06:36 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0,
    "data": {
        "isNew": false,
        "old": "The old value",
        "new": "The new value"
    }
}
```

## Other responses

| Code | Description |
| ---- | --------- |
| `403` | User has no right to save values.  |
