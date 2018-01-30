[Header](https://github.com/johnathontheriot/Edge/blob/master/OGL%20-%20EGE/engine/system/InputManager.hpp)

[Implementation](https://github.com/johnathontheriot/Edge/blob/master/OGL%20-%20EGE/engine/system/InputManager.cpp)

# Purpose

This class handles all keyboard and mouse events, and in the future, will handle all controller input. You will most likely use this class singleton in your `Scripts` for triggering movement, value changes, etc.

## bool keyDown(std::string key);

This function allows users to poll when a key is pressed. If the button is held down, the function will return true only on the first poll, until the button is released, then the status is reset.

__Input__: 
 - key: `string`; The mapped key value for the keyboard button.

__Output__: 

Returns `true` if the key was pressed, non-repeating, otherwise, returns `false`.

---

## static InputManager * getInstance();

__Output__: Returns the `Singleton` instance of the `InputManager`.

---

## bool isKeyPressed(std::string key);

Returns whether or not the key's state is currently `Down`, repeating.

__Input__: 
 - key: `string`; The mapped key value for the keyboard button.

__Output__: 

Returns `true` if the key is pressed, otherwise, returns `false`. Returns false if key does not exist in mapping.

---

## bool isMouseDown(std::string button);

Used to check whether a mouse button is `Down` or `Pressed` state.

__Input__: 
 - button: `string`; The mapped key value for the mouse button.

__Output__: 

Returns `true` if the key was pressed, repeating, otherwise, returns `false`. Returns false if key does not exist in mapping.

---

## void addScrollEvent(std::string key, std::function<void(double, double)> callback);

This function will add a scroll event to the manager. These events are triggered on scroll in order of addition to the manager.

__Input__:
 - key: `string`; The name of the binding. This will be used for access and deletion.

 - callback: `void function(double, double)`; This is the actual callback function for the scroll event. The two double parameters are the deltas for x and y for the scroll event. This can be a lambda or function<>.

---

## void removeScrollEvent(std::string key)

Remove the scroll function from the manager.

__Input__:
 - key: `string`; The name of the binding to remove.

---

## void mouseDelta(GLfloat & deltaX, GLfloat & deltaY)

Used to get the delta in mouse x and y coordinates from the previous poll. Will always be 0, 0 on first call.

__Input__:

 - deltaX: `GLfloat` reference; Will result in change in mouse x coordinate from last poll of this event.
 - deltaY: `GLfloat` reference; Will result in change in mouse y coordinate from last poll of this event.

__Output__: Reference parameters.

---

## void mousePosition(double & deltaX, double & deltaY)

Use to get the current mouse position.

 - deltaX: `GLfloat` reference; Will result in mouse x coordinate.
 - deltaY: `GLfloat` reference; Will result in mouse y coordinate.

__Output__: Reference parameters.