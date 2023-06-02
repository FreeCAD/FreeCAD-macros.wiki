1. In FreeCAD's Python console:

```python
import ptvsd
ptvsd.enable_attach(address=('localhost', 5678))
```

2. In Visual Studio Code, "Run and Debug (Ctrl+Shift+D)", "Add Configuration...", "Python", "Attach". The configuration should look like this:

```json
{
    "configurations": [
        {
            "name": "Python: Remote Attach",
            "type": "python",
            "request": "attach",
            "connect": {
                "host": "localhost",
                "port": 5678
            },
            "pathMappings": [
                {
                    "localRoot": "${workspaceFolder}",
                    "remoteRoot": "${workspaceFolder}"
                }
            ],
            "justMyCode": true
        }
    ]
}
```

Note the port 5678 that is used in both applications.

More details on [FreeCAD's wiki](https://wiki.freecad.org/Debugging#Visual_Studio_Code_(VS_Code)) but the `remoteRoot` there doesn't work and setting it to a hard-coded path is not practical.

Alternatively, you can use `debugpy` in FreeCAD:
```Python
import debugpy
debugpy.configure(python="python")
debugpy.listen(5678)
```
