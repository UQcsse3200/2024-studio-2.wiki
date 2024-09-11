## Overview
The AudioManager is responsible for controlling all audio-related functionalities in the game. This includes playing, stopping, and managing sound and music assets, as well as controlling their volume and muting/unmuting them. The AudioManager interacts with the ResourceService to retrieve the necessary audio assets and handle them according to user preferences (e.g., volume adjustments, muting).

# Testing (jUnit) for AudioManager
## Purpose of Tests
The tests aim to ensure that the core functionalities of the AudioManager work as expected, including playing/stopping music and sounds, adjusting volumes (with quadratic scaling), and handling mute/unmute operations. The tests use Mockito to mock Sound and Music objects and their interactions with the ResourceService.
