To internationalize a macro:

Add the Python function
```Python
try:
  _encoding = QtGui.QApplication.UnicodeUTF8
  def tr(context, text):
    return QtGui.QApplication.translate(context, text, None, _encoding)
except AttributeError:
  def tr(context, text):
    return QtGui.QApplication.translate(context, text, None)
```

The function can be named differently but it should have at least two arguments for `pyside-lupdate` to work. `context` must be the name of the macro.

