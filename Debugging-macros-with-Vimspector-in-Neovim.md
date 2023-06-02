1. In FreeCAD's Python console:

```Python
import debugpy
debugpy.configure(python="python")
debugpy.listen(5678)
```

2. Configure Neovim to use `python` as file type for `*.FCMacro` files:

In vimscript:
```vim
au BufNewFile,BufRead *.FCMacro setlocal filetype=python
```

In lua
```lua
vim.filetype.add({
  extension = {
    FCMacro = 'python',
  },
})
```

2. File `.vimspector.json` in a parent directory of the code to debug, for example `~/.local/share/FreeCAD/Macro`:

```json
{
  "configurations": {
    "Python: Remote Debug": {
      "adapter": "multi-session",
      "configuration": {
        "name": "Python: Remote Debug",
        "request": "attach",
        "pathMappings": [
          {
            "localRoot": "${workspaceFolder}",
            "remoteRoot": "${workspaceFolder}"
          }
        ]
      }
    }
  }
}
```

3. Launch Vimspector (<F5> with Vimspector's "Human" key bindings), set breakpoints and launch the macro in FreeCAD. When asked use `localhost` for the host and 5678 for the port. Answer other questions to your liking.
