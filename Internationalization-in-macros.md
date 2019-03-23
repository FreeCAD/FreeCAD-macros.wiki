To internationalize a macro:

Add the Python function
```Python
def tr(context, text):
    try:
        _encoding = QtGui.QApplication.UnicodeUTF8
        return QtGui.QApplication.translate(context, text, None, _encoding)
    except AttributeError:
        return QtGui.QApplication.translate(context, text, None)
```

The function can be named differently but it should have at least two arguments for `pyside-lupdate` to work. `context` must be the name of the macro.

Let's explain the steps with macro `DxfToSketch` as example.
- Use `tr()` for each of the macro string, e.g. `tr('DxfToSketch', 'Install now?')`
- Make a symbolink link or a copy of the macro. For example `ln -s Conversion/DxfToSketchLayers.FCMacro Conversion/DxfToSketchLayers.py`.
- `pyside-lupdate DxfToSketchLayers.py -ts DxfToSketchLayers.ts`
- Edit `DxfToSketchLayers.ts` with Qt's Linguist.
- Create`DxfToSketchLayers.qm` with menu `File/Release` in Qt Linguist.

UNFINISHED, HELP REQUIRED!

