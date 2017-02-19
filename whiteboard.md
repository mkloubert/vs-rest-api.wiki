[[Home]] >> Whiteboard

# Whiteboard

```json
{
    "rest.api": {
        // ...

        "whiteboard": {
            "dir": "./myWhiteBoardRevisionFiles"
        }
    }
}
```

| Name | Description |
| ---- | --------- |
| `dir` | The directory where all revision files should be stored. If not defined, all revisions will be stored in memory and will be lost, when the editor is closed. |
| `isActive` | Indicates if "whiteboard" feature is active or not. Default: `(true)` |
