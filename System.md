### [Header](https://github.com/johnathontheriot/Edge/blob/master/OGL%20-%20EGE/engine/system/System.hpp)
### [Implementation](https://github.com/johnathontheriot/Edge/blob/master/OGL%20-%20EGE/engine/system/System.cpp)

# Purpose

The core of the engine. This class will control windows, managers, and engine processes. The user will be given full control of these processes in the final release, but for now, we'll bootstrap some of it to keep things working as expected. The main use for this class will be:

```c++
    System * system = System::getInstance();
    // create objects, scripts, scenes, etc
    system.start();
```

Of course this is a very basic use case.

---

# Public Functions

## static System * getInstance();

Get the instance of the `System`.

__Output__:
 - The `Singleton` instance of the `System` object.

---

## static std::string readFile(std::string path);

Read a file into a string.

__Input__: 
 - path: _string_; The absolute path to the file to read.

__Output__:
 - a _string_ buffer of the contents of the file.

---

## bool shouldClose();

The function for deciding whether or not the engine should kill or close. This will become an assignable lambda where the user will be able to decide their kill parameters. Currently kills when all windows are closed.

__Output__:
 - a _bool_, `true` when the system should close, `false` otherwise.

---

## GLFWwindow * addWindow(WindowConfig * config);

A function for adding a new window to the system.

__Input__: 
 - config: _WindowConfig*_; A [WindowConfig](https://github.com/johnathontheriot/Edge/wiki/WindowConfig) instance with specifications on the new window to add.

__Output__:
 - a _WindowConfig_ pointer for the new window.

---

## GLFWwindow * getActiveWindow();

A function for getting the active window.

__Output__:
 - a _GLFWwindow*_ to the current active window.

---

## void setActiveWindow(std::string name);

A function for activating a created window.

__Input__:
 - name: _string_; The name of the window to activate.

---

## void setActiveWindow(GLFWwindow * window);

A function for activating a created window.

__Input__:
 - window: _GLFWwindow_; The window to activate.

---

## void start();

Start the engine. This will start all three portions of the system, `Rendering`, `Physics`, and `Scripting` in the following order:

1. Render
2. Update frame buffer
3. Update Scripts
4. Update Physics
5. Poll events with [GLFW](http://www.glfw.org/)

Note that some of this is not currently implemented, specifically the `Physics` portion, but it gives a general idea as to what will happen here. All tasks after updating the frame will be simulated "simultaneously".

All engines will stop when `shouldClose()` returns `true`.