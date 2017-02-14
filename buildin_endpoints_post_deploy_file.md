[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [POST] /api/deploy/{file}

# [POST] /api/deploy/{file}

Deploys a file.

This endpoint requires `extension.deploy.filesTo` command, as available in [vs-deploy](https://github.com/mkloubert/vs-deploy) extension, and [canDeploy](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.account.html#candeploy) property must be set to `(true)` for an user or guest in the settings to access the endpoint.

## Example

```http
POST /api/deploy/test.html

[
   "The name of my FIRST target to deploy to",
   "The name of my 2nd target to deploy to"
]
```

Possible response:

```http
{
    "code": 0
}
```

## Other responses:

| Code | Description |
| ---- | --------- |
| `403` | User has no right to deploy files.  |
| `404` | File not found.  |
| `410` | `extension.deploy.filesTo` command not found. s. [vs-deploy](https://github.com/mkloubert/vs-deploy)  |
