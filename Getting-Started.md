Like all CMake projects, we can build on Windows like so:

    git clone https://github.com/sashashin/Myo-Intelligesture
    cd Myo-Intelligesture
    git submodule update --init        # pull submodules
    mkdir build && cd build
    cmake .. -DMyo_LIBRARY=... -DMyo_INCLUDE_DIR=...
    cmake --build .                    # pulls myosim, builds
    cmake --build . --target RUN_TESTS # runs all tests

`Myo_LIBRARY` references `C:\path\to\myo-sdk\lib`, and `Myo_INCLUDE_DIR` is analagous. Also make sure that you are building with an up to date version of MSVC++, and not MinGW (untested) or earlier versions of MSVC++ (will not build AKA will not fix).

Note that building on OSX is analagous. Building on Linux is not possible because of the unavailability of linux binaries for the proprietary myo sdk.