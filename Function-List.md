This page lists script-side functions, objects, and types exposed by the core TurboSphere plugins and the engine proper.
Ideally, when you add or modify the script-side usage of a function, object, or type, you should update this page.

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

