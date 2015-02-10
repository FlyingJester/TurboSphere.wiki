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

