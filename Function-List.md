This page lists script-side functions, objects, and types exposed by the core TurboSphere plugins and the engine proper.
Ideally, when you add or modify the script-side usage of a function, object, or type, you should update this page.

Do not put planned features here. It should reflect what TurboSphere is in the git repo.

# Functions

## Engine Functions

* **RequireScript**
    Usage: `RequireScript(Script);`
    Compiles and runs `script` if it has not been RequireScript'd before. The base directory for this is `scripts` in the game root directory.

* **EvaluateScript**

    Usage: `EvaluateScript(Script);`

    Compiles and runs `script` unconditionally. The base directory for this is `scripts` in the game root directory.

* **RequireSystemScript**

    Usage: `RequireSystemScript(Script);`

    Compiles and runs `script` from the system script folder if it has not been RequireSystemScript'd before. The base directory for this is `system/scripts` in the TurboSphere root directory.

* **EvaluateSystemScript**

    Usage: `EvaluateSystemScript(Script);`

    Compiles and runs `script` from the system script folder unconditionally. The base directory for this is `system/scripts` in the TurboSphere root directory.

