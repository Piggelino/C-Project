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
bf73011
## How it was tested:
I moved the vectors outside the camera loop and used ‘.reserve()’ and ‘.clear()’. Now
the program reuses the same memory for every frame instead of constantly creating new memory

## Edvard Cedell
Assignment 1:
## What you have done:
## Which Files:
## PR/Commit
## How it was tested:

Assigntment 2:
## What you have done:
## Which Files:
## PR/Commit
## How it was tested:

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
## Which Files:
## PR/Commit
## How it was tested:

Assigntment 2:
## What you have done:
## Which Files:
## PR/Commit
## How it was tested: