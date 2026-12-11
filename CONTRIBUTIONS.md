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
## Which Files:
## PR/Commit
## How it was tested:

Assigntment 2:
## What you have done:
## Which Files:
## PR/Commit
## How it was tested:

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