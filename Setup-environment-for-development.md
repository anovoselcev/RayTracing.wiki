1. Download [cmake](https://cmake.org/download/)
2. Download [MSVC 17.x.x](https://visualstudio.microsoft.com/ru/vs/) with c++ support development.
3. Download latest Vulkan SDK and Vulkan runtime from [lunarg](https://vulkan.lunarg.com/)
4. Setup [vcpkg](https://github.com/microsoft/vcpkg) following the [guide](https://github.com/microsoft/vcpkg#quick-start-windows)
5. Install SDL2 for vulkan:`vcpkg.exe install sdl2[core,vulkan]:x64-windows`
6. Install Eigen3: `vcpkg.exe install eigen3:x64-windows`
7. Add `VCPKG_HOME\installed\x64-windows\bin` and `VCPKG_HOME\installed\x64-windows\debug\bin` to your PATH
8. Download [Visual Studio Code](https://code.visualstudio.com/)
9. Setup VScode extensions:
    * [C/C++ Microsoft Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack)
    * [CMake Intergration](https://marketplace.visualstudio.com/items?itemName=go2sh.cmake-integration-vscode)
    * [Hex Editor](https://marketplace.visualstudio.com/items?itemName=ms-vscode.hexeditor)