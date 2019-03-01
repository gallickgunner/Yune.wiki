Welcome to the Yune wiki!

Yune doesn't currently support a build system like Cmake. If you are still interested in compiling it, you'll have to compile Nanogui and FreeImage yourself and hook up everything inside an IDE. I've listed some steps down below, hope you'll find it useful.

1. Get nanogui from my [forked](https://github.com/gallickgunner/nanogui) repository. I have modified it a little to allow users initializing Glad from outside pass a parameter so nanogui doesn't initialize it again. I've also fixed `CmakeLists.txt` as it was crashing on 32-bit systems with MinGW. **Be sure to clone the repo recursively `git clone --recursive`, if you have github Desktop it does it automatically.**

2. Compile nanogui through Cmake and make sure to build shared library and set `NANOGUI_USE_GLAD` to true.

3. Get the original FreeImage library from [here](http://freeimage.sourceforge.net/download.html). FreeImage comes with a detailed description of how to build it for most compilers. It doesn't support Cmake so I had to build it through MSYS. You can try using the shipped binaries or try using the dll from my releases (if you are using MinGW). If you still can't get to compile FreeImage you can create an issue and I'll see if I can write a detailed step by step tutorial.

3. Get OpenCL headers either the ones that came with your GPU's SDK or from the original repo [here](https://github.com/KhronosGroup/OpenCL-Headers). The binaries are provided by the SDK though.

4. Now all you have to do is gather your libraries in your respective folders. Note that nanogui comes with GLFW, Glad and Eigen. Now open up your IDE and add the following paths in your include directory lists

* `.../nanogui/ext/eigen/`
* `.../nanogui/ext/glad/include`
* `.../nanogui/ext/glfw/include`
* `.../<Compiled-FreeImage-dir/<dir-that-contains-FreeImage.h>`
* `.../<OpenCL headers>/`

5. Also add the paths to `nanogui.dll`, `nanogui.dll.a`, `FreeImage.dll` and `OpenCL.lib` to your linker paths. And add `-lopengl32` to your linker options.

6. Make sure to add the following global defines. The OpenCL ones are optional (The project already defines both as `120`)

* `CL_MINIMUM_OPENCL_VERSION=xxx` ( Should be `110` or higher)
* `CL_TARGET_OPENCL_VERSION=xxx`  ( Should be `110` or higher)
* `EIGEN_DONT_ALIGN`

That's it you are done. The IDE should compile the project now.