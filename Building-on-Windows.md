higan is only compatible with
the GCC and Clang compilers,
not with Visual Studio.
The easiest and most reliable way
to get a compatible toolchain
is using the MSYS2 environment.

Setup
-----

 1. Go to https://www.msys2.org/
    and download the installer
      - There's an "Installation" heading on the front page
        with a link to `msys2-x86_64-whatever.exe` which is the thing you want
 1. When the download is complete,
    run the installer
 1. Hit "Next" all the way through,
    the defaults are fine
 1. At the end,
    you'll be given the option
    to "Run MSYS2 64bit now" —
    do it
 1. When the MSYS2 terminal appears,
    update all the installed packages to the latest versions:

        pacman -Syu

 1. Close the MSYS2 MSYS window,
    run it again from the Start menu,
    and run the update command again
      - Repeat until there's no updates left to install
 1. Install the GCC toolchain compatible with Windows:

        pacman -S mingw-w64-x86_64-toolchain

 1. (Optional) If you want to keep up-to-date with development,
    or even contribute,
    you'll want to install the Git version control system too:

        pacman -S git

Building
--------

 1. From the Start menu,
    open the "MSYS2 MinGW 64-bit" terminal
    (not the "MSYS2 MSYS" terminal used for installing/updating packages)
 1. Change to the directory where you've put the higan source code
      - Hint: You can type `cd` in the terminal,
        then hit space,
        then drag and drop
        the folder containing the higan source code
        onto the terminal (which types in the correct path),
        then hit Enter in the terminal to change to that directory
 1. To build the simplified UI:

        # Delete previous build results
        rm -rf build 
        # A fresh directory for a fresh build
        mkdir -p build
        # Build the executable
        mingw-make -C byuu
        # Stage everything in the build directory
        mkdir -p build/Firmware
        cp -ar byuu/out/* build/
        cp -ar extras/byuu/* build/
        cp -ar extras/both/* build/

    ...and then run `build\byuu.exe` to try it out.
 1. To build the complex UI:

        # Delete previous build results
        rm -rf build 
        # A fresh directory for a fresh build
        mkdir -p build
        # Build the executables
        mingw-make -C icarus
        mingw-make -C higan-ui
        # Stage everything into the build directory
        mkdir -p build/Systems
        cp -ar higan-ui/out/* build/
        cp -ar icarus/out/* build/
        cp -a higan/System build/Templates
        cp -a icarus/Database build/
        cp -a icarus/Firmware build/
        cp -ar extras/higan/* build/
        cp -ar extras/both/* build/

    ...and then run `build\higan-ui.exe` to try it out.
