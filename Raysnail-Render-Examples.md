# Raysnail Render Examples

## The balls scene from "Raytracing in one Weekend"

Rendered with the raysnail 0.1.1, using 122 samples per pixel.

![balls_scene](https://github.com/user-attachments/assets/9c690441-a308-4edb-91c5-59a062c92279)

## 3D fractal rendering test

The code is crude and lacking the precision I'd like in the surfac calculations, but this can serve as proof of concept that the raysnail code can also trace 3D fractals.

Rendered with the raysnail 0.1.1, using 122 samples per pixel.

![raymarching](https://github.com/user-attachments/assets/35c1d929-880b-4279-9f7a-54cde3ee2a7e)

## OBJ File loading test

The sample dragon, loaded as triangle mesh from an *.obj file.

Rendered with the raysnail 0.1.1, using 122 samples per pixel.

![sample_dragon](https://github.com/user-attachments/assets/f1ec2f4a-ce8c-4879-a16b-459b3faff654)

## CSG intersection test

The raysnail 0.1.2 got a fist CSG operation, the intersection of two objects. Here, the intersection of sphere and a cube.

Rendered with the raysnail 0.1.2, using 64 samples per pixel.

![csg_intersection](https://github.com/user-attachments/assets/a6f8bbb3-f9e6-4224-9787-1d2350091dba)

## PovRay SDL parsing example

Support for PovRay SDL is still very limited but a few basic features like boxes and sphere, also simple pigments, already work.

Rendered with the raysnail 0.1.2, using 122 samples per pixel.

![sdl_sample_scene](https://github.com/user-attachments/assets/9f71c44f-4ace-4cfe-9995-5bac344a0b52)

The SDL file used to create this scene: https://github.com/Varkalandar/raysnail/blob/e34a42adcdcc4f299d517f04938d33e91d93d766/sdl/example.sdl

## CSG intersections and differences

The raysnail 0.1.3 can calculate and display the volumes of object intersections and differences, and apply translations and rotatation to all object types, including CSG objects.

Rendered with the raysnail 0.1.3, using 257 samples per pixel.
 
![csg_sample_scene](https://github.com/user-attachments/assets/f8705149-593e-4c8b-b6eb-ddc0fd4dc77b)

The SDL file used to create this scene: 
https://github.com/Varkalandar/raysnail/blob/d612db2f9e8fb5257baa6f0ff2ce61a974c1bf6b/sdl/csg.sdl

## SDL Quadric rendering test

One ring, erm, one formula to rule them all! Quadrics can create planes, sphere, cones, cylinders, saddle shapes and some more. While eachg of these can be calculated more efficiently with specially tailored code, I'm happy to be able to offer a whole set of shapes with one new object type, the quadric surface. Here a quadric cone as example.

Rendered with the raysnail 0.1.3, using 257 samples per pixel.

![sdl_quadrics](https://github.com/user-attachments/assets/cac220bd-3b68-492d-93ce-3f6e6f21d414)

The SDL file used to create this scene: 
https://github.com/Varkalandar/raysnail/blob/6735a68518927e5543a2c069588a444ba8fbc6ca/sdl/quadric.sdl

## SDL declare directives and while loops

Since version 0.1.5, the raysnail support SDL declare directives for objects, also float and vector values. Only the while loop is supported currently, but it can be used to place objects in calculated patterns, like the fan blades in this example.

Rendered with the raysnail 0.1.5, using 257 samples per pixel.

![declares_and_loop](https://github.com/user-attachments/assets/06f8027e-0e30-4293-b9e9-a7216d99ac11)

The SDL file used to create this scene: 
https://github.com/Varkalandar/raysnail/blob/33cdd1576772695b66425f1bc5f426f2eb763c5a/sdl/declares.sdl
