<div align="center">

# 🕳️ black_hole

**A real-time gravitational lensing & black hole simulator in C++ / OpenGL**

![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-4.1%2F4.3-5586A4?logo=opengl&logoColor=white)
![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey)

![BlackHole3D running on macOS](screenshots/macos-lensing-wide.png)

</div>

---

## ✨ What this is

Black hole simulation project.

Here is the black hole raw code, everything will be inside a src bin incase you want to copy the files

I'm writing this as I'm beginning this project (hopefully I complete it ;D) here is what I plan to do:

1. 🌌 **Ray-tracing** — add ray tracing to the gravity simulation to simulate gravitational lensing
2. 💿 **Accretion disk** — simulate accreciate disk using the ray tracing + the halos
3. 🕸️ **Spacetime curvature** — demonstrate visually the "trapdoor in spacetime" that is black holes using spacetime grid
4. ⚡ *[optional]* try to make it run realtime ;D

I hope it works :/

*Edit: After completion of project —*

---

## 🧰 Building Requirements

| Requirement | Link |
|---|---|
| C++ compiler supporting C++17 or newer | — |
| CMake | [cmake.org](https://cmake.org/) |
| Vcpkg | [vcpkg.io](https://vcpkg.io/en/) |
| Git | [git-scm.com](https://git-scm.com/) |

## 🏗️ Build Instructions

1. Clone the repository:
	-  `git clone https://github.com/kavan010/black_hole.git`
2. CD into the newly cloned directory
	- `cd ./black_hole`
3. Install dependencies with Vcpkg
	- `vcpkg install`
4. Get the vcpkg cmake toolchain file path
	- `vcpkg integrate install`
	- This will output something like : `CMake projects should use: "-DCMAKE_TOOLCHAIN_FILE=/path/to/vcpkg/scripts/buildsystems/vcpkg.cmake"`
5. Create a build directory
	- `mkdir build`
6. Configure project with CMake
	-  `cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE=/path/to/vcpkg/scripts/buildsystems/vcpkg.cmake`
	- Use the vcpkg cmake toolchain path from above
7. Build the project
	- `cmake --build build`
8. Run the program
	- The executables will be located in the build folder

### 🐧 Alternative: Debian/Ubuntu apt workaround

If you don't want to use vcpkg, or you just need a quick way to install the native development packages on Debian/Ubuntu, install these packages and then run the normal CMake steps above:

```bash
sudo apt update
sudo apt install build-essential cmake \
	libglew-dev libglfw3-dev libglm-dev libgl1-mesa-dev
```

This provides the GLEW, GLFW, GLM and OpenGL development files so `find_package(...)` calls in `CMakeLists.txt` can locate the libraries. After installing, run the `cmake -B build -S .` and `cmake --build build` commands as shown in the Build Instructions.

---

## 🍎 Running on macOS (Apple Silicon)

### 📦 The original project

This is built on top of [kavan010/black_hole](https://github.com/kavan010/black_hole). All the physics, the 3D ray tracer, and the 2D lensing sim are its work.

### 🚧 Its shortcoming on macOS

The 3D ray tracer (`black_hole.cpp` + `geodesic.comp`) needs an OpenGL 4.3 compute shader to run. Apple never shipped OpenGL past 4.1 and never added compute shaders to its implementation, so `BlackHole3D` couldn't create its GL context at all on a Mac — it exited immediately on launch, regardless of hardware.

### 🛠️ What this fork adds

`black_hole.cpp` now checks for compute-shader support as soon as it starts, and if the GPU/driver can't provide it (i.e. on macOS), it falls back to running the exact same geodesic ray-tracing math as a fragment shader (`geodesic.frag`) instead. Windows and Linux aren't touched at all and keep using the original `geodesic.comp` compute shader. See [Key code changes](#-key-code-changes) below for the full list of fixes this took.

Commands I used to build and run it, from the repository root, with [Homebrew](https://brew.sh):

```bash
# install Homebrew if you don't already have it
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# install the dependencies and build
brew install cmake glfw glew glm
cmake -B build -S . -DCMAKE_PREFIX_PATH=/opt/homebrew
cmake --build build
cd build && ./BlackHole3D
```

> ⏱️ Tested on a MacBook Air (Apple M4, macOS Tahoe 26.5.2): about 90 ms per frame (~11 FPS) at the default 200x150 render resolution. The frame is drawn in tiles with adaptive integration steps to stay under the macOS GPU watchdog, which would otherwise terminate long-running GPU work.

<div align="center">

![BlackHole3D running on macOS](screenshots/macos-lensing-wide.png)
![BlackHole3D running on macOS, angled view](screenshots/macos-lensing-angled.png)
![BlackHole3D running on macOS, close up](screenshots/macos-lensing-closeup.png)

</div>

### 🔧 Key code changes

**3D**: compute shader falls back to a fragment-shader ray tracer (`geodesic.frag`, tiled to dodge the macOS GPU watchdog) when GL 4.3 isn't available; fixed the default camera angle so it doesn't start facing straight into the disk; fixed a std140 layout bug in the camera UBO; fixed the on-screen viewport for Retina displays; fixed zoom feeling laggy (scrolling wasn't triggering the fast-render path).

**2D** (`2D_lensing.cpp`): same Retina viewport fix, which also centers the black hole and fills the whole window; added a 20-ray bundle fired in from the left so the lensing bend is actually visible (previously no rays were spawned); slowed the ray speed down for a more readable animation.

---

## 📖 How the code works

**2D**: simple, just run `2D_lensing.cpp` with the nessesary dependencies installed.

**3D**: `black_hole.cpp` and `geodesic.comp` work together to run the simuation faster using GPU, essentially it sends over a UBO and `geodesic.comp` runs heavy calculations using that data.

should work with nessesary dependencies installed, however I have only run it on windows with my GPU so am not sure!

LMK if you would like an in-depth explanation of how the code works aswell :)
