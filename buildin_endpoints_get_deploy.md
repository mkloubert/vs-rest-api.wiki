[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [GET] /api/deploy

# [GET] /api/deploy

Returns all deploy targets.

This endpoint requires `extension.deploy.getTargets` command, as available in [vs-deploy](https://github.com/mkloubert/vs-deploy) extension, and [canDeploy](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.account.html#candeploy) property must be set to `(true)` for an user or guest in the settings to access the endpoint.

## Example

```http
GET /api/deploy
```

Possible response:

```http
{
    "code": 0,
    "data": [
        {
            "name": "My SFTP target",
            "type": "sftp",
            "description": "A description for this target"
        }
    ]
}
```

## Other responses:

| Code | Description |
| ---- | --------- |
| `403` | User has no right to deploy files.  |
| `410` | `extension.deploy.getTargets` command not found. s. [vs-deploy](https://github.com/mkloubert/vs-deploy)  |
