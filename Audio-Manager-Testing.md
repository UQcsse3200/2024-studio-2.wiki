## Overview
The AudioManager is responsible for controlling all audio-related functionalities in the game. This includes playing, stopping, and managing sound and music assets, as well as controlling their volume and muting/unmuting them. The AudioManager interacts with the ResourceService to retrieve the necessary audio assets and handle them according to user preferences (e.g., volume adjustments, muting).

# Testing (jUnit) for AudioManager
## Purpose of Tests
The tests aim to ensure that the core functionalities of the AudioManager work as expected, including playing/stopping music and sounds, adjusting volumes (with quadratic scaling), and handling mute/unmute operations. The tests use Mockito to mock Sound and Music objects and their interactions with the ResourceService.

## Test Descriptions
### shouldPlaySound
* **_Purpose_**: This test verifies that a sound is correctly played when requested by `AudioManager`.

* **_What it does_**: Mocks the `Sound` object retrieved from ResourceService, and calls the playSound method with a sample sound path. Verifies that the sound is played with the correct volume.

* **_Why This Test_**: Ensures that sounds are played correctly using the `AudioManager` and that the system interacts properly with the `ResourceService` and the sound asset.

### shouldStopSound
* _**Purpose**_: This test checks whether a sound can be stopped after being played.

* _**What it does**_: Mocks the `Sound` object, simulates playing a sound, then calls `AudioManager.stopSound()` with a sound path. It verifies that the correct sound instance is stopped using its sound ID.

* _**Why This Test**_: Ensures that sound effects can be halted mid-play, which is important for dynamic game behavior. For instance, sound effects may need to stop when switching scenes or triggering certain in-game events.

### shouldPlayMusic
* _**Purpose**_: Verifies that a music track is played with the correct settings, including volume and looping, when requested by `AudioManager`.

* _**What it does**_: Mocks the Music object retrieved from `ResourceService`, then calls the `playMusic` method with a specified path and looping option. It verifies that the music is set to the correct volume, set to loop if necessary, and then played.

* _**Why This Test**_: Ensures that background music or any continuous music track starts correctly with the desired volume and looping settings. This is vital for creating a smooth auditory environment in the game.


### shouldStopMusic
* _**Purpose**_: This test checks that a playing music track can be stopped by the `AudioManager`.

* _**What it does**_: Mocks the `Music` object, simulates playing a track, and calls `AudioManager.stopMusic()`. It verifies that the music stops correctly.

* _**Why This Test**_: Ensures that music tracks can be stopped, which is essential for handling transitions between game scenes or when stopping audio altogether (e.g., during a pause or game over).


### shouldSetMusicVolume
* _**Purpose**_:Ensures that the volume of the currently playing music can be adjusted by the `AudioManager` using quadratic scaling.

* _**What it does**_: Mocks the `Music` object, simulates playing a music track, then calls `AudioManager.setMusicVolume()` with a specific volume level. It verifies that the volume is scaled quadratically and applied to the music.

* _**Why This Test**_: Ensures that players can control the volume of background music, and verifies that the quadratic scaling (which smooths the volume progression) is working correctly. This improves user experience with more intuitive volume control.


### shouldSetSoundVolume
* _**Purpose**_: Verifies that the volume of playing sounds can be adjusted dynamically by the `AudioManager` using quadratic scaling.

* _**What it does**_: Mocks the `Sound` object, simulates playing a sound, and then calls `AudioManager.setSoundVolume()` with a specific volume level. It checks that the quadratic scaling is correctly applied to the sound's volume.

* _**Why This Test**_: Ensures that sound effects are affected by volume adjustments during gameplay, and verifies that the quadratic scaling is applied, making the volume change smoother for a more natural listening experience.


### shouldMuteAndUnmuteAudio
* _**Purpose**_: Tests that the `AudioManager` can mute and unmute both music and sounds, ensuring that the volume behaves as expected when toggled.

* _**What it does**_: Mocks both `Music` and `Sound` objects, simulates playing both, then calls `AudioManager.muteAudio()` to mute and `AudioManager.unmuteAudio()` to unmute. Verifies that the volumes are set to zero when muted and revert to their previous levels when unmuted.

* _**Why This Test**_: Ensures that the mute functionality works correctly for both music and sound effects. This is important for players who need to quickly mute/unmute the game audio.

### shouldScaleVolume
* _**Purpose**_: Verifies that the `AudioManager` applies quadratic scaling when setting music and sound volumes.

* _**What it does**_: Sets music and sound volumes using `AudioManager.setMusicVolume()` and `AudioManager.setSoundVolume()`. It then verifies that the volumes are correctly scaled _**quadratically **_(i.e., `volume^2`).

* _**Why This Test**_: Ensures that the quadratic scaling for volume adjustments works correctly, providing a more natural change in perceived loudness as players adjust volume settings.

### shouldReturnCorrectVolumeWhenMuted
* _**Purpose**_: Verifies that after muting and unmuting, the music and sound volumes are restored to their previous levels.

* **_What it does_**: Sets the music and sound volumes, mutes the audio using `AudioManager.muteAudio()`, and checks that the volume is set to 0 while muted. After unmuting with `AudioManager.unmuteAudio()`, it verifies that the volume returns to the pre-mute levels.

* _**Why This Test**_: Ensures that the system remembers the previous volume levels when audio is muted and correctly restores them when unmuted, which is important for a smooth audio control experience.




