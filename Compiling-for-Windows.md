### Linux Prerequisites
Cross-compiling using mingw toolchain on Linux

 1. Fetch `mingw64` (... or `mingw32`, the two can co-exist; adjust as needed.)

   ```bash
   sudo apt-get install mingw64-x-gcc mingw64-x-pkgconfig
                       # ^--  or mingw32-x-gcc mingw32-x-pkgconfig, or both
   ```

### Windows Prerequisites
Compiling directly on windows using the msys2 POSIX style build environment

 1. Fetch [`msys2` installer](https://msys2.github.io/)
 2. Update msys2

   ```bash
   pacman -Sy; pacman --needed -S bash pacman pacman-mirrors msys2-runtime
   ```
 3. Important: Restart msys2 and update the rest of your packages, then install `mingw64` (or `mingw32`, the two can co-exist; adjust as needed.)

   ```bash
   pacman -Su; pacman -S mingw-w64-x86_64-gcc
                        # ^--  or mingw-w64-i686-gcc, or both
   ```

 4. Add required packages, and some useful packages:

   ```bash
   pacman -S  make cmake pkgconfig
   pacman -S  p7zip gzip tar wget vim
             # ^-- optional, may come in handy :)
   ```

 5. Important: Close out `msys2` console and fire up the newly installed `Mingw64` console launcher.

### Cloning Source

 1. Clone the source code, as you'd any GitHub project

   ```bash
   git clone -b master https://andrewrk/libsoundio
   ```

### Build

 1. First, configure the project

   ```bash
   cd libsoundio; mkdir build out; cd build;
   cmake .. -DCMAKE_TOOLCHAIN_FILE=../cmake/MingwToolchain.cmake -DCMAKE_INSTALL_PREFIX=../out
   ```

 2. Compile

   ```bash
   make install
   ```

 3. The build will install `lib/*.dll` files, `bin/*.exe` as you'd expect on a Linux environment which can be used in a Windows application.

### Debug

 1. To create a debug binary, simply define `CMAKE_BUILD_TYPE` as `Debug` in your `cmake` command

   ```bash
   make clean; rm CMakeCache.txt # cleanup previous builds
   ```

   ```diff
   - cmake .. -DCMAKE_TOOLCHAIN_FILE=../cmake/MingwToolchain.cmake -DCMAKE_INSTALL_PREFIX=../out
   + cmake .. -DCMAKE_BUILD_TYPE=Debug -DCMAKE_TOOLCHAIN_FILE=../cmake/MingwToolchain.cmake -DCMAKE_INSTALL_PREFIX=../out
   ```