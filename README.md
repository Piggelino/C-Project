# The Sonic Square

**Group:** Group 11  
**Team members:** Sara Malmros, Abit Veseli, Marwan Warsame, Edvard Cedell  
**Repository:** https://github.com/Piggelino/C-Project.git

## Project Description

The Sonic Square is a marker-based interactive C++ application that uses OpenCV and a webcam to recognise a physical Hiro marker and control audio feedback. Moving the marker closer to or further from the camera changes how often a sound is played. Rotating the marker changes which of four audio files is selected.

## Requirements

- Git (if cloning the repository).
- CMake 3.16 or later.
- A C++17-compatible compiler, such as Apple Clang on macOS or MSVC on Windows.
- OpenCV installed with its CMake package configuration and GUI, camera and image-processing support. The project does not specify a minimum OpenCV version in CMake. OpenCV 4.x with the required modules is a suggested starting point; use the version verified by the team for the final demonstration.
- A working webcam, speakers or headphones, and a printed Hiro marker.
- macOS uses the built-in `afplay` command. Windows uses the Windows multimedia API (`winmm`). Linux has an `xdg-open` fallback, but its audio behaviour has not been verified here.

## Installation and Build Instructions

### macOS

Install the Xcode Command Line Tools if they are not already installed:

```bash
xcode-select --install
```

With Homebrew installed, install the dependencies:

```bash
brew install cmake opencv
```

Clone the repository (skip this if using the submitted ZIP or an existing checkout):

```bash
git clone https://github.com/Piggelino/C-Project.git
cd C-Project
```

Run the following commands from the project root, where `CMakeLists.txt` is located:

```bash
cmake -S . -B build
cmake --build build
./build/camera_grab
```

If CMake cannot locate OpenCV, try configuring with its Homebrew prefix:

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH="$(brew --prefix opencv)"
cmake --build build
./build/camera_grab
```

### Windows

Install Visual Studio Build Tools with Desktop development with C++, CMake, and OpenCV (for example through vcpkg). Run the following in a Developer PowerShell from the project root, assuming `VCPKG_ROOT` points to your vcpkg installation and OpenCV has been installed for `x64-windows`:

```powershell
& "$env:VCPKG_ROOT/vcpkg.exe" install opencv4:x64-windows
cmake -S . -B build -A x64 "-DCMAKE_TOOLCHAIN_FILE=$env:VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake" -DVCPKG_TARGET_TRIPLET=x64-windows
cmake --build build --config Release
.\build\Release\camera_grab.exe
```

These Windows commands assume a Visual Studio multi-configuration generator. Use a fresh build directory when changing the generator or toolchain. Ensure OpenCV DLLs are available at runtime.

## Camera and Resources

The application opens the default camera (index 0). Allow camera access if requested by the operating system. No manual camera calibration is required for the implemented relative proximity estimate; the application does not calculate physical distance in centimetres.

Print `resources/marker_0.png` and keep the white margin around the black frame visible. Keep the four corners in the camera frame and use even lighting.

The application expects these files under `resources/`:

- `marker_0.png`, `marker_90.png`, `marker_180.png`, `marker_270.png`
- `pipNoise1.mp3`, `pipNoise2.mp3`, `pipNoise3.mp3`, `pipNoise4.mp3`

Run the executable from the project root as shown above so the relative resource paths resolve correctly. CMake also copies the resources next to the application executable after building.

## How to Demonstrate the Application

1. Start the application and hold the printed Hiro marker in front of the webcam.
2. A recognised marker is outlined in green, with its proximity category and estimated rotation displayed.
3. Move the marker closer to the camera to increase the repetition rate of the sound. Move it further away to decrease the rate.
4. Rotate the marker in the image plane to demonstrate selection of different sound files.
5. Remove the marker from the camera view. No new audio playback should be triggered while the marker is not recognised; an already playing sound may finish.
6. Press `q` to exit or `s` to save diagnostic images to the current working directory. Select an OpenCV window before pressing the keys.

## Running the Tests

After building, run these component test executables from the project root on macOS:

```bash
./build/distance_estimator_test
./build/corner_detector_test
./build/marker_template_matcher_test
./build/audio_source_test
./build/audio_output_test
```

On Windows with the Release configuration, the equivalent executables are located in `build/Release/` and have the `.exe` extension. The current CMake configuration defines standalone test executables rather than registering them with CTest. Review each test's output and exit status; the audio test may play sounds. The tests also reference legacy resources `resources/marker2.png.webp` and `resources/pipNoise.mp3`, which must be present for those tests to work as intended.

## Known Limitations

- Recognition can be affected by lighting, motion blur, camera resolution and perspective distortion.
- Proximity is an area-based estimate, not a calibrated physical distance.
- Audio timing is frame-based and therefore depends on the processing frame rate.
- Audio playback uses operating-system-specific mechanisms rather than a dedicated cross-platform audio engine.
