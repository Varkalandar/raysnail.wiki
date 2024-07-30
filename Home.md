Welcome to the raysnail wiki!

# Raysnail

The Raysail is a Monte Carlo type raytracer based on the [learn *Ray Tracing in One Weekend* series][book-series] using Rust. It was forked from the [Remda] project, which implements the features from first two books of the series. I've tried to add the features of the third, but I have doubts that my code is actually correct, even that the resulting images look alright.

Furthermore the Raysnail incorporates code from the [QBVH-Rust-Ray-Tracer], namely the triangle mesh module, OBJ file loading and the Blinn-Phong material code.

## Planned Additions

Beyond the ongoing work to incorporate all the improvements layed out in the third book of the series, fittingly named "The rest of your life", there are some features which I want to add to the Raysnail next.

### A preview window

There is a very crude implementation of a preview window right now in the example "preview_sdl2", but it needs to become more separated from the scene examples and command line paramaters to trace some scene with given height and width using the preview.

### Support for the PovRay SDL

I want to implement at least partial support for the [PovRay] scene definition language (SDL). Sadly, PovRay's material definitions are very different from the materials in the Raysnail, and it might be hard or even impossible to emulate PovRay materials properly, past trivial examples. At the time of writing this, I've implemented a very rudimentary SDL parser which can read PovRay camera and sphere definitions (see sdl/example.sdl). I want to expand this for more geometry and material definitons, but likely it will only support a subset of the PovRay SDL features.

See also: [Supported PovRay SDL Elements](https://github.com/Varkalandar/raysnail/wiki/Supported-PovRay-SDL-Elements)

### 3D Fractal rendering capabilities

As a fan of 3D fractals I'd like to implement some fractal rendering code. At the moment there is a crude implmentation of the mandelbulb, which renders only very low quality, but it can serve as a proof of concept that iut is possible to use the raysnail code to render 3D fractals. Maybe it requires a different frontend though.

### Support for CSG operations

CSG (constructive solid geometry) means to create new shapes from calculating the union, intersection and difference of existing objects. E.g. subtracting a cylinder from a sphere is like drilling a hole through it. From version 0.1.3, the raysnail supports intersections and differences of two objects each, and implicitely unions of objects. An explicit union statement to manipulate groups of objects as one will be added too.

## Render Examples

[https://github.com/Varkalandar/raysnail/wiki/Raysnail-Render-Examples](https://github.com/Varkalandar/raysnail/wiki/Raysnail-Render-Examples)