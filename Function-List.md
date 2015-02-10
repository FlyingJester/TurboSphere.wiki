This page lists script-side functions, objects, and types exposed by the core TurboSphere plugins and the engine proper.
Ideally, when you add or modify the script-side usage of a function, object, or type, you should update this page.

This page is called the Function List, even though it also contains objects and types. It's because of how SphereDev terms things, which is because Sphere of yore was more procedurally oriented. Don't worry about it.

Do not put planned features here. It should reflect what TurboSphere is in the git repo.

# Functions

## Engine Functions

* **RequireScript**

    Usage: `RequireScript(script_filename);`

    Compiles and runs `script_filename` if it has not been RequireScript'd before. The base directory for this is `scripts` in the game root directory.

* **EvaluateScript**

    Usage: `EvaluateScript(script_filename);`

    Compiles and runs `script_filename` unconditionally. The base directory for this is `scripts` in the game root directory.

* **RequireSystemScript**

    Usage: `RequireSystemScript(script_filename);`

    Compiles and runs `script_filename` from the system script folder if it has not been RequireSystemScript'd before. The base directory for this is `system/scripts` in the TurboSphere root directory.

* **EvaluateSystemScript**

    Usage: `EvaluateSystemScript(script_filename);`

    Compiles and runs `script_filename` from the system script folder unconditionally. The base directory for this is `system/scripts` in the TurboSphere root directory.

## ScriptFS

* **IsFile**

    Usage: `IsFile(path);`

    Returns true if `path` is a file, and false otherwise. The path is relative to `other` in the game root directory.

* **IsDir**

    Usage: `IsDir(path);`

    Returns true if `path` is a directory, and false otherwise. The path is relative to `other` in the game root directory.

## Chrono

* **Delay**

    Usage: `Delay(milliseconds);`

    Causes the engine to sleep for `milliseconds`. This cedes CPU time from TurboSphere, allowing a game to use less than 100% of available CPU if it is not necessary. This may provide a hint to the JS engine to do garbage collection.

* **GetTime**

    Usage: `GetTime();`

    Returns the number of milliseconds (as an whole number) since some arbitrary point in time. This is intended to be a simpler alternative to GetSeconds().

* **GetSeconds**

    Usage: `GetSeconds();`

    Returns the number of seconds (as a floating point number) since some arbitrary point in time. This function is guaranteed to have at least microsecond accuracy, and is useful for more fine-grained timing than GetTime().

## Sapphire

* **FlipScreen**

    Usage: `FlipScreen();`

    Calling this function signals that an entire frame has been specified. Ordinarily, you will perform some drawing operations using one or more Group objects and call FlipScreen() at the end of one frame's worth of drawing.

* **SurfaceFromArrayBuffer**

    Usage: `SurfaceFromArrayBuffer(width, height, buffer);`

    Returns a Surface that uses `buffer` as its pixel data. Buffer must be at least `width` times `height` times 4 bytes long. The data is interpreted as big-endian (0xRRGGBBAA) RGBA data.

    Modifications to `buffer` after this call do not change the data of the constructed Surface.

* **ImageFromArrayBuffer**

    Usage: `ImageFromArrayBuffer(width, height, buffer);`

    Returns an Image that uses `buffer` as its pixel data. Buffer must be at least `width` times `height` times 4 bytes long. The data is interpreted as big-endian (0xRRGGBBAA) RGBA data.

    Modifications to `buffer` after this call do not change the data of the constructed Image.

* **GetDefaultShaderProgram**

    Usage: `GetDefaultShaderProgram();`

    Returns the default ShaderProgram. This is currently the only method for obtaining a ShaderProgram, which is required for creating a Group object.

* **GetScreenWidth**

    Usage: `GetScreenWidth();`

    Returns the width of the screen/window.

* **GetScreenHeight**

    Usage: `GetScreenHeight();`

    Returns the height of the screen/window.

## InputSDL2

* **IsKeyPressed**

    Usage: `IsKeyPressed(key);`

    Returns true if `key` is pressed and false otherwise. `key` should one of InputSDL2's Key Constants.

* **IsAnyKeyPressed**

    Usage: `IsAnyKeyPressed();`

    Returns true if any key is pressed and false otherwise.

* **GetKey**

    Usage: `GetKey();`

    Returns the Key Constant of the next key that is pressed. Keys can be queued up in between calls to GetKey. If no keys have been queued yet, this function will **block** until the next key is pressed.

* **GetClick**

    Usage: `GetClick();`

    Returns the Mouse Button Constant of the next mouse button that is pressed. Mouse buttons can be queued up in between calls to GetClick. If no mouse buttons have been queued yet, this function will **block** until the next mouse button is pressed.

* **GetNumMouseWheelEvents**

    Usage: `GetNumMouseWheelEvents();`

    Returns the number of pending Mouse Wheel events.

* **GetMouseWheelEvent**

    Usage: `GetMouseWheelEvent();`

    Returns the Mouse Wheel Constant of the next mouse button that is pressed. Wheel events can be queued up in between calls to GetMouseWheelEvent. If no mouse wheel events have been queued yet, this function will **block** until the next mouse wheel change happens.

* **AreKeysLeft**

    Usage: `AreKeysLeft();`

    Returns true if there are one or more pending keys for GetKey() and false otherwise.

* **AreClicksLeft**

    Usage: `AreClicksLeft();`

    Returns true if there are one or more pending mouse buttons for GetClicks() and false otherwise.

* **GetMouseX**

    Usage: `GetMouseX();`

    Returns the current X position of the mouse cursor.

* **GetMouseY**

    Usage: `GetMouseY();`

    Returns the current Y position of the mouse cursor.

* **IsMouseButtonPressed**

    Usage: `IsMouseButtonPressed(button);`

    Returns true if the Mouse Button Constant `button` is pressed and false otherwise.

* **GetNumJoysticks**

    Usage: `GetNumJoysticks();`

    Returns the number of joysticks usable for the game.

* **GetJoystickName**

    Usage: `GetJoystickName(joy_number);`

    Returns the name of joystick number `number`.

* **GetNumJoystickButtons**

    Usage: `GetNumJoystickButtons(joy_number);`

    Returns the number of buttons usable for joystick number `number`.

* **GetNumJoystickAxes**

    Usage: `GetNumJoystickAxes(joy_number);`

    Returns the number of axes (for instance: analog sticks, triggers, accelerometers) usable for joystick number `number`.

* **IsJoystickButtonPressed**

    Usage: `IsJoystickButtonPressed(joy_number, button_number);

    Returns true if the button number `button_number` is pressed on joystick number `joy_number`, and false if it is not.

* **GetJoystickAxis**

    Usage: `GetJoystickAxis(joy_number, axis_number);

    Returns a floating-point number between -1.0 and 1.0 representing the position of joystick axis number `axis_number` on joystick number `joy_number`.

    Note that it may be a good idea to allow calibration of joysticks, since it is not always possible to tell if a joystick axis can actually reach 1.0 or -1.0.

# Objects

## InputSDL2

* **Key Constants**

    The following key constants exist, representing keys on the keyboard:

    - KEY_ESCAPE
    - KEY_F1 
    - KEY_F2
    - KEY_F3
    - KEY_F4
    - KEY_F5
    - KEY_F6
    - KEY_F7
    - KEY_F8
    - KEY_F9
    - KEY_F10
    - KEY_F11
    - KEY_F12
    - KEY_TILDE
    - KEY_0 
    - KEY_1 
    - KEY_2 
    - KEY_3 
    - KEY_4 
    - KEY_5 
    - KEY_6 
    - KEY_7 
    - KEY_8 
    - KEY_9 
    - KEY_MINUS
    - KEY_EQUALS
    - KEY_BACKSPACE
    - KEY_TAB
    - KEY_A 
    - KEY_B 
    - KEY_C 
    - KEY_D 
    - KEY_E 
    - KEY_F 
    - KEY_G 
    - KEY_H 
    - KEY_I 
    - KEY_J 
    - KEY_K 
    - KEY_L 
    - KEY_M 
    - KEY_N 
    - KEY_O 
    - KEY_P 
    - KEY_Q 
    - KEY_R 
    - KEY_S 
    - KEY_T 
    - KEY_U 
    - KEY_V 
    - KEY_W 
    - KEY_X 
    - KEY_Y 
    - KEY_Z 
    - KEY_SHIFT
    - KEY_RSHIFT
    - KEY_CTRL
    - KEY_RCTRL
    - KEY_ALT
    - KEY_LALT
    - KEY_SPACE
    - KEY_OPENBRACE
    - KEY_CLOSEBRACE
    - KEY_SEMICOLON
    - KEY_APOSTROPHE
    - KEY_COMMA
    - KEY_PERIOD
    - KEY_SLASH
    - KEY_BACKSLASH
    - KEY_ENTER
    - KEY_RETURN
    - KEY_INSERT
    - KEY_DELETE
    - KEY_HOME
    - KEY_END
    - KEY_PAGEUP
    - KEY_PAGEDOWN
    - KEY_UP
    - KEY_RIGHT
    - KEY_DOWN
    - KEY_LEFT
    - KEY_NUM_0
    - KEY_NUM_1
    - KEY_NUM_2
    - KEY_NUM_3
    - KEY_NUM_4
    - KEY_NUM_5
    - KEY_NUM_6
    - KEY_NUM_7
    - KEY_NUM_8
    - KEY_NUM_9
    - KEY_CAPSLOCK
    - KEY_NUMLOCK
    - KEY_SCROLLOCK
    - KEY_SCROLLLOCK  

* **Mouse Button Constants**

    The following mouse button constants exist, representing buttons on the mouse:

    - MOUSE_LEFT
    - MOUSE_RIGHT
    - MOUSE_MIDDLE

* **Mouse Wheel Constants**

    The following mouse wheel constants exist, representing actions of the mouse wheel:

    - MOUSE_WHEEL_UP
    - MOUSE_WHEEL_DOWN
    - MOUSE_WHEEL_LEFT
    - MOUSE_WHEEL_RIGHT

