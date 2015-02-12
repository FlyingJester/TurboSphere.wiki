This page provides a tutorial for using the Galileo API as implemented in TurboSphere. This includes example code, and notes when a certain feature is a TurboSphere extension of the Galileo specification. Ideally, a simple polyfill will be provided where convenient for TurboSphere extensions to the Galileo spec.

# Introduction to Galileo

Sphere 1.5 provided a large API of functions to draw primitive shapes, such as `Point(x, y, color)`, `Line(x1, y1, x2, y2, color)`, `FilledCircle(x, y, r, color)`, etc., as well as an API for drawing Images.

This allowed the developer to quickly set up a scene using these simple functions, but it also provided a very large API.

As part of the Sphere 2.0 specification, these primitive functions and Image drawing methods were no longer included in the Sphere API. Instead, a scenegraph-style API is defined that defines operations in terms of textures (Images), Shapes, Groups, and Shaders. Images no longer have `blit()` or associated methods, and the primitive functions have been removed.

An extension string for Pegasus is planned for when a Sphere 2.0 engine exposes a Sphere 1.x-compatible drawing API.

A key difference in how Galileo works compared to Sphere 1.x is how it treats a drawing operation. In Galileo, anything drawn to the screen is an object, which has a lifetime and state. In Sphere 1.x, drawing to the screen is a purely procedural operation. There is no persistence of state, and no persistence of any operation.

The Galileo API was directly influenced by OpenGL 4, although an implementation was created in terms of the Sphere 1.x API.

A Sphere 1.x-like drawing API, though incomplete, is implemented in the [[Turbo Runtime]].

# Key Objects

* Shape

A collection of Vertexes, each provided as any object with an `x` and `y` property, and an Image object to use as a texture.

* Group

A collection of Shapes and a single ShaderProgram. A Group also contains a set of parametric transformations to the Shapes, such as rotation and translation.

* Shader

Shaders are a TurboSphere extension to the Galileo specification, allowing OpenGL GLSL fragment and vertex shaders, and optionally a geometry shader, to be used to create a ShaderProgram.

* ShaderProgram

The program to draw the Group's Shapes. Galileo intentionally leaves the precise way to create a ShaderProgram undefined, but ensures that all implementations will have a `GetDefaultShaderProgram` function which will retrieve a basic ShaderProgram exists. This is the only pure-Pegasus way to create a ShaderProgram.

* Vertex

Any object that has an `x` and `y` property can be used when defining a Shape. Optionally, `u` and `v` properties may be defined to change how textures are applied to a Shape. A `color` may also optionally be present, which provides a color mask to the Vertex.

# Usage of Objects

A Group must be created using at least one Shape and exactly one ShaderProgram. A Shape is created using at least one Vertex and exactly one Image. An Image must be created using a Surface.

___

#### TurboSphere Extension

In TurboSphere, an Image can also be created directly using the same constructors as a Surface can:

- `Image(w, h, color);`

This is an extension of the Pegasus specification.

___

As an example, to draw an Image from a file:

    var image = new Image("some_image.png");
    var vertices = [
        {x:0, y:0},
        {x:image->width, y:0},
        {x:image->width, y:image->height},
        {x:0, y:image->height}
    ];
    var shape = new Shape(vertices, image);
    var group = new Group([shape], GetDefaultShaderProgram());
    while(true){
        group.draw();
        FlipScreen();
    }

This will draw the image in the upper-left corner. To change where on the screen it is drawn, it is best to move the Group rather than change the vertices in the shape. For example, moving the image to follow the mouse:

    while(true){
        group.x = GetMouseX();
        group.y = GetMouseY();
        group.draw();
        FlipScreen();
    }

This will translate all Shapes in `group`, adding the x and y (here equal to GetMouseX() and GetMouseY() respectively) to the vertices x and y.


