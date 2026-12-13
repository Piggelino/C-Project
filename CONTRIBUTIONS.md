## Contributions

## Abit Veseli
Assigntment 1:
## What you have done: 
Audio source and audio output. The purpose is to load an audio file configuration and execute
sound playback through the system speakers when the AR logic detects a valid marker, acting
as the foundation for the synthesizer’s sound.
## Which Files:
main.ccp
## PR/Commit
4d3952d
## How it was tested:
Component were tested via live webcam and terminal text. When OpenCV detects a valid
shape, the audioOutput component prints “Spelar ljud: pipNoise.mp3” to the terminal and
plays the sound.

Assigntment 2:
## What you have done:
Optimized real-time video processing performance by eliminating repeated 
dynamic memory allocations on the heap within the primary camera
frame loop (while(true)).
## Which Files:
main.cpp
## PR/Commit
PR #6
## How it was tested:
I moved the vectors outside the camera loop and used ‘.reserve()’ and ‘.clear()’. Now
the program reuses the same memory for every frame instead of constantly creating new memory

## Edvard Cedell
Assignment 1:
## What you have done:
Corner detection and conture detection. Corner cordinates are printed and detected new pipeline for finding rectangles 1. grayscale creats a difrent feed 2. find contures find connected areas 3. shapes are simplefied 4. rectangles are detected if it is a convex shape with 4 corners 5. cornersubprix simplefies the cordinates and the found is displayed in green with draw countours. 
The goal is to get a value of the area of the shape and that is still not implemented. The recognition for the marker has also not been implemented jet so there are still randome 4 cornor shapes that are marked.
## Which Files:
main.cpp
## PR/Commit
https://github.com/Piggelino/C-Project/pull/4
## How it was tested:
shapes are drawn out with green on the camera feed and the coordinates for each corner are printed.

Assigntment 2:
## What you have done:
Marker recognition. The camera now checks the png and compares it with convex shapes in the camera feed. The liometations now are that the camera still draws some shapes that are not the marker. 

## Which Files:
:Main.cpp and marker.png
## PR/Commit
https://github.com/Piggelino/C-Project/commit/58f56b6f092c3ab40e96dcf8f20bf222a8777481 
Commit 58f56b6

## How it was tested:
Tries recognize a square that was not the marker and compared it with the acctual marker to see if it only recognised the acctual marker.

## Sara Malmros
Assigntment 1:
## What you have done: 
Implemented the Audio Feedback Output component to provide dynamic audio feedback based on the number of black pixels inside a detected AR marker. Implemented a frame-based counter to control the audio playback interval and used afplay for asynchronous audio playback.
## Which Files: 
main.cpp
## PR/Commit
#2, #3, #5, #7, #8 
https://github.com/Piggelino/C-Project/compare/pixelToSound?expand=1

d73fc955b67dda3e9b1614de288d6c3559b322ca
## How it was tested:
Manual logic verification and structural code reviews were performed to verify that the frame-based counter triggered audio playback at the intended intervals. Full integration testing with dynamic pixel counts from the camera feed was not completed at the time of submission.

Assigntment 2:
## What you have done:
Improved the integration between OpenCV marker detection and the AudioOutput component. Implemented a masking mechanism using cv::bitwise_and() and cv::countNonZero() to isolate and count black pixels inside the detected marker. The pixel count was passed to AudioOutput::updateFrequency() to dynamically adjust the audio playback interval.
## Which Files: 
main.cpp
## PR/Commit
#10
https://github.com/Piggelino/C-Project/pull/7

https://github.com/Piggelino/C-Project/pull/8

a132f8ea68b194b026db465e1a9f91ab01930fa6
## How it was tested:
Visual debugging and before-and-after comparisons were performed. The Isolated Mask window was used to verify that black pixels inside the detected marker were correctly isolated. Screenshots of the original detection and the isolated mask were provided as evidence of the improvement.

## Marwan Warsame
Assigntment 1:
## What you have done:
Implemented the DistanceEstimator component to estimate the relative proximity of a detected marker based on its pixel area. The square root of the area is used to calculate a proximity value between 0.0 and 1.0, categorized as FAR, MEDIUM or CLOSE. Integrated the component into the camera pipeline and displayed the measurements on the camera feed.

Further implemented horizontal marker position estimation, terminal debugging output and initial automated tests for the DistanceEstimator component.
## Which Files:
DistanceEstimator.hpp, main.cpp, test_distance.cpp
## PR/Commit
d0d0707, f1622b6, 84dfd81, 39df46c
## How it was tested:
The project was built using CMake and tested by moving a square marker closer to and farther from the webcam and observing the proximity and pixel area. Automated assertions were also implemented to test proximity calculations, boundary values, distance categories and horizontal center calculation.

Assigntment 2:
## What you have done:
Implemented the original MarkerTemplateMatcher component to improve Hiro marker recognition using template matching, perspective correction, image normalization and rotation handling. Integrated pattern verification into the camera pipeline to reduce incorrect marker detections.

Also implemented 33 automated test cases for DistanceEstimator, CornerDetector, MarkerTemplateMatcher, AudioSource and AudioOutput, and configured CMake to build separate test executables. Identified a corner-ordering bug affecting markers rotated by 45 degrees.

## Which Files:
MarkerTemplateMatcher.hpp, main.cpp, CMakeLists.txt, tests/DistanceEstimatorTest.cpp, tests/CornerDetectorTest.cpp, tests/MarkerTemplateMatcherTest.cpp, tests/AudioSourceTest.cpp, tests/AudioOutputTest.cpp
## PR/Commit
f33469a, a847867, a058efb, d4b66f8, efc5d4f, 91d1c9b, e6de525

Tests integrated into main through commit 37c622b.
## How it was tested:
Marker recognition was tested using the webcam by comparing the Hiro marker against other objects. Recognition improved after adjusting the cropping of the reference image.

All five component test executables were built and executed separately. During the original testing phase, 32 out of 33 test cases passed, with the failing test identifying the 45-degree corner-ordering bug. Audio playback was also manually verified.