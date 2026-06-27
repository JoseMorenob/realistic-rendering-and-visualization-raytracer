# Realistic Rendering and Visualization Raytracer

Ray tracing coursework for the Realistic Rendering and Visualization class, built on top of the `APIS_2024-VK-RTSDL` template.

This repository documents the implementation of a teaching-oriented ray tracer with:

- local illumination
- hard shadows
- recursive reflections
- recursive refractions
- photon mapping and caustics

## Overview

The project combines a provided rendering framework with student-side ray tracing logic.  
Most of the custom work lives in:

- [RayTracerImplementar.cpp](./RayTracerImplementar.cpp)

That file contains the core shading and light transport logic used throughout the coursework:

- base color evaluation
- Lambert-style direct lighting
- shadow visibility checks
- recursive reflection
- recursive refraction
- photon tracing and photon gathering

## Gallery

### Current Project Render Snapshot

![Current render](./docs/images/current-pr2a.png)

This screenshot shows the current state of the ray tracing pipeline in the repository.

## How It Works

### 1. Ray Casting

For every visible pixel, the renderer emits a primary ray from the camera into the scene.

If the ray hits geometry, the engine retrieves:

- hit position
- surface normal
- texture coordinates
- material pointer
- interpolated point color

The main trace entry point is:

- `SDLRayTrace::traceRay(...)`

### 2. Base Color

The first shading step is obtaining the surface color at the collision point.

In this framework, that is already prepared by the collision system and exposed through:

```cpp
coll.point.color
```

This means the base color can come from:

- a texture lookup
- a flat material color

### 3. Direct Illumination

Direct lighting is evaluated in:

- `SDLRayTrace::computeLambertLight(...)`

This stage computes:

- ambient term
- diffuse term
- specular term

The implementation follows the classroom model described in the practice sheets:

- diffuse contribution based on the angle between normal and light direction
- specular contribution based on the view direction and reflected light vector

### 4. Shadows

Shadow testing is performed through:

- `SDLRayTrace::isVisible(...)`

The idea is simple:

- if the hit point can see the light, it remains illuminated
- if another object blocks the path, the point is shadowed

This is the basis for the hard-shadow stage of Practice 1.

### 5. Reflection

Reflective materials spawn a secondary ray using:

```cpp
glm::reflect(...)
```

That new ray is recursively traced through the scene, and its returned radiance is blended with the current surface color.

This is implemented inside:

- `SDLRayTrace::computeColorLight(...)`

### 6. Refraction

Transparent materials spawn a refracted ray using:

```cpp
glm::refract(...)
```

The implementation distinguishes between:

- entering the object
- leaving the object

using the `inside` flag stored in the ray structure.

This is essential for glass-like materials such as Suzanne in Practice 2A.

### 7. Photon Mapping

For global illumination, the renderer emits photons from the light source, stores them in spatial grids, and later gathers nearby photons around visible hit points.

The relevant structures and methods are:

- `tracePhoton(...)`
- `photonMap`
- `causticMap`
- `CellGrid`

This stage is used for Practice 2B and enables:

- indirect light
- color bleeding
- caustics

## Repository Structure

### Main coursework files

- [RayTracerImplementar.cpp](./RayTracerImplementar.cpp): student-side implementation of shading and light transport
- [APIS3D_2024.cpp](./APIS3D_2024.cpp): application entry point
- [demos.cpp](./demos.cpp): scene presets and render setup
- [demos.h](./demos.h): demo declarations

### Framework internals

- [mapi/SDLRayTraceRender.cpp](./mapi/SDLRayTraceRender.cpp): main SDL ray tracing renderer
- [mapi/SDLRayTraceRender.h](./mapi/SDLRayTraceRender.h): renderer interface
- [mapi/AABB.cpp](./mapi/AABB.cpp): acceleration structure traversal and ray-triangle intersections
- [mapi/System.cpp](./mapi/System.cpp): global scene queries and collision collection
- [mapi/Material.h](./mapi/Material.h): material parameters
- [mapi/Light.h](./mapi/Light.h): light definition

### Scene data

- [data/](./data): meshes, materials, textures, shaders, and test scenes

## Scenes

The repository includes several demo scenes used throughout the coursework:

- `skybox1RT()` for direct lighting, reflection, and refraction
- `cornellBox1()` for photon mapping with metal and glass spheres
- `cornellBox2()` for glass teapot global illumination tests
- `cornellBox3()` for glass bunny global illumination tests

The active scene is selected in:

- [APIS3D_2024.cpp](./APIS3D_2024.cpp)

## Build and Run

### Visual Studio

1. Open [M_API3D.sln](./M_API3D.sln)
2. Select the desired configuration
3. Build and run the project

### Notes

- The project relies on the original coursework template and bundled dependencies.
- The repository ignores local build output, temporary images, and IDE-specific artifacts.

## Recommended Development Order

The cleanest way to progress through the coursework is:

1. base color
2. direct illumination
3. hard shadows
4. reflection
5. refraction
6. photon mapping

This order keeps the debugging surface small and makes visual validation much easier.

## Technical Highlights

- Recursive ray tracing with bounce limits
- Material-driven reflection and refraction
- Shadow visibility testing through ray queries
- Photon gathering for global illumination
- Scene-based validation with controlled demo setups

## Purpose

This repository is both:

- a coursework submission
- a development log of the ray tracing pipeline implemented during the class

It is designed to make the project easier to read, explain, extend, and compare against the expected reference renders.
