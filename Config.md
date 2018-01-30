[Header](https://github.com/johnathontheriot/Edge/blob/master/OGL%20-%20EGE/engine/system/WindowConfig.hpp)

[Implementation](https://github.com/johnathontheriot/Edge/blob/master/OGL%20-%20EGE/engine/system/WindowConfig.cpp)

The engine is configurable through `JSON`.

```json
{
    "width": 800,
    "height": 450,
    "title": "Engine Demo",
    "name": "main",
    "fullScreen": false
}
```

For now, it accepts the parameters for creating a single window. 

 - width: of the window
 - height: of the window
 - title: of the window
 - name: name of the window for the window manager - main is a special case and is used as the entry point for the application for now.
 - fullScreen: If true, the view will take up the entire screen

This is not much yet, but in the future, multiple windows will be configurable through the config.