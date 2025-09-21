# Rotating 3D Cube (OpenGL/GLUT)

## Overview
This project is a simple computer graphics program written in **C with OpenGL/GLUT**.  
It renders a **3D colored cube** that:
- Rotates continuously around a chosen axis.  
- Changes size dynamically with a scaling effect.  
- Displays different colors on each face of the cube.  

It demonstrates fundamental concepts of **3D graphics programming**, including transformations, perspective projection, and real-time rendering.

---

## Technologies
- **C / C++**
- **OpenGL**
- **GLUT** (OpenGL Utility Toolkit)

---

## How to Run

### 1. Compile
On Linux / macOS:
```bash
gcc cube.c -o cube -lGL -lGLU -lglut
./cube
On Windows (with MinGW and freeglut installed):
gcc cube.c -o cube -lfreeglut -lopengl32 -lglu32
cube.exe

When executed, a window opens and displays the rotating cube. The cube automatically animates without user input, applying both rotation and scaling effects in real time.

This project demonstrates practical skills in C/C++ programming, 3D rendering with OpenGL, perspective handling using gluPerspective, real-time updates with GLUT’s timer functions, and working with vertices and colors to build simple 3D objects. If desired, a precompiled .exe can be provided through GitHub Releases, but the recommended approach is to compile from source. A screenshot of the running program can be added to the repository for quick preview.
