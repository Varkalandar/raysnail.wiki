# Supported PovRay SDL Elements

The Raysnail 0.1.3 supports the following PovRay SDL elements in scene files:

## Camera

```
camera {
	location <3.0, 0.9, 1.25>
	look_at <0, -0.6, 0>
	angle 50
}
```

## Lights

In Raysnail 0.1.3 the support for light sources is very limited. Only the point light type is supported and only the location of the light source and the color are supported. The color values can be greater than 1.0 if the light is too dim.

```
light {
	<200.0, 300.0, 300.0>,
	color rgb <1.2, 1.1, 0.9>
}
```

## Objects

PovRay has a huge set of object types. The rtaysnail 0.1.3 only supports a few of them, but the quadric object can emulate cylinders and cones, see https://github.com/Varkalandar/raysnail/blob/master/sdl/quadric.sdl

### Sphere

The first parameter is the location of the sphere, followed by a comma and the radius. Optionally a texture block and object transforms may follow.

```
sphere {
	<0, 1, 1>, 0.7
}
```

### Box

The first two parameters are vectors which  define two opposing corners of the box. They must be separated by a comma. Optionally a texture block and object transforms may follow.

```
box {
	<-2, -1, -4>,
	<2, -0.75, -3.5>
}
```

### Quadric

## CSG

### Intersection

### Difference

## Texture

### Pigments

### Finish

## Transformations

### Scale

### Translation

### Rotation
