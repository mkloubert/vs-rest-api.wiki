[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [GET] /api/languages

# [GET] /api/languages

Lists all known languages.

## Example

Request:

```http
GET /api/languages
```

Possible response:

```http
Content-type: application/json; charset=utf-8
Content-encoding: gzip
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 21:38:24 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0,
    "data": [
        "bat",
        "c",
        "clojure",
        "coffeescript",
        "cpp",
        "css",
        "diff",
        "dockerfile",
        "fsharp",
        "git-commit",
        "git-rebase",
        "go",
        "groovy",
        "handlebars",
        "html",
        "ini",
        "jade",
        "java",
        "javascript",
        "javascriptreact",
        "json",
        "jsx-tags",
        "less",
        "Log",
        "lua",
        "makefile",
        "markdown",
        "objective-c",
        "perl",
        "perl6",
        "php",
        "plaintext",
        "powershell",
        "properties",
        "python",
        "r",
        "razor",
        "ruby",
        "rust",
        "scss",
        "shaderlab",
        "shellscript",
        "sql",
        "swift",
        "typescript",
        "typescriptreact",
        "vb",
        "xml",
        "xsl",
        "yaml"
    ]
}
```
