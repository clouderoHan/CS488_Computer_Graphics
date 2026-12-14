# CS488 Computer Graphics

Coursework and a ray tracer written in C++ for CS488 (Computer Graphics).

![Ray tracer output](Ray%20Tracer/screenshot.png)

## Ray Tracer

The main project lives in [`Ray Tracer/`](Ray%20Tracer/): a ray tracer with a
scene-graph based renderer.

- Scene graph: `SceneNode`, `GeometryNode`, `JointNode`
- Geometry and materials: `Primitive`, `Mesh`, `Material`, `PhongMaterial`
- Lighting and shading: `Light`, `Perlin` noise, `polyroots` for
  ray–primitive intersection
- Scenes are described in Lua (`scene_lua.cpp`, `lua488.hpp`) and rendered
  to an image via `Image.cpp`

Build files (`Makefile`, `premake4.lua`) and sample assets are in the same
directory.

## Assignments

Earlier course assignments are under [`Assignments/`](Assignments/).
