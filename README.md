# Simple FPS OpenGL Project

This is a simple, easy-to-explain OpenGL project built from scratch using C++ and standard modern OpenGL (3.3 Core). It features a First Person camera, a 3D environment with a floor and multiple colored cubes, and basic Phong lighting (Ambient + Diffuse + Specular).

## How to Build and Run (Windows)

You need to have **CMake** and a C++ compiler installed (like **Visual Studio**).

1. Open a terminal or command prompt.
2. Navigate to this directory (`d:\PROJECTS\CGV\Fabulous Shooter\OpenGL_Version`).
3. Run the following commands to configure and build the project:
   ```bash
   mkdir build
   cd build
   cmake ..
   cmake --build . --config Release
   ```
4. After building, you will find the executable in `build\Release\Simple_FPS_OpenGL.exe`. 
5. Run the executable. Use the **Mouse** to look around, and **W/A/S/D** to move. Press **Escape** to close the window.

---

## Code Explanation for Viva

This project is organized into clear, separate parts so it's very easy to explain to your professor:

### 1. `main.cpp`
This is the core of the application. 
- **Window Setup:** It uses a library called `GLFW` to open a window and capture keyboard/mouse input.
- **Loading OpenGL:** It uses `GLAD` to load all the OpenGL functions that communicate with the Graphics Card (GPU).
- **Geometry:** It defines the 3D coordinates (vertices) and normals (which way the face is pointing, used for lighting) for a Cube and a Ground plane.
- **Game Loop (`while (!glfwWindowShouldClose)`):** This loop runs every frame. Inside, it clears the screen, updates the camera position based on your input, sends matrices to the shaders, and draws the floor and cubes.

### 2. `include/Camera.h`
This file contains the `Camera` class. It's responsible for the "First Person" math.
- It keeps track of where you are (`Position`) and which way you are looking (`Front`, `Yaw`, `Pitch`).
- When you move the mouse, it updates the `Yaw` (left/right look) and `Pitch` (up/down look).
- It calculates a `View Matrix` which `main.cpp` sends to the shader to simulate the world moving around the camera.

### 3. `include/Shader.h`
This is a helper class to load and compile Shaders.
- Shaders are small programs that run directly on your GPU.
- The `Shader` class reads `vertex_shader.glsl` and `fragment_shader.glsl` from your hard drive, compiles them, and provides easy functions (like `setVec3`, `setMat4`) to send data (like color, light position, or camera matrices) from C++ into the shader.

### 4. `shaders/vertex_shader.glsl`
This program runs for **every single 3D point (vertex)** of your objects.
- It takes the 3D position and normal.
- It multiplies the position by `model`, `view`, and `projection` matrices to convert the 3D world coordinate into a 2D screen coordinate.

### 5. `shaders/fragment_shader.glsl`
This program runs for **every single pixel (fragment)** drawn on the screen. It is responsible for the **Lighting and Color**.
It uses the **Phong Lighting Model**, which has 3 parts:
1. **Ambient Lighting:** A constant low light so nothing is completely black.
2. **Diffuse Lighting:** Calculates how directly the light is hitting a surface. Surfaces facing the light directly are brighter than angled surfaces.
3. **Specular Lighting:** Adds a bright white "shiny" spot reflecting directly into the camera.

All three are combined with the object's color to output the final pixel color on the screen.
