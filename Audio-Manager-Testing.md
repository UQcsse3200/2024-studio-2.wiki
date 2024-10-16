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
* **_Purpose_**: This test checks whether a sound can be stopped after being played.

* **_What it does_**: Mocks the `Sound` object, simulates playing a sound, then calls `AudioManager.stopSound()` with a sound path. It verifies that the correct sound instance is stopped using its sound ID.

* **_Why This Test_**: Ensures that sound effects can be halted mid-play, which is important for dynamic game behavior. For instance, sound effects may need to stop when switching scenes or triggering certain in-game events.

### shouldPlayMusic
* **_Purpose_**: Verifies that a music track is played with the correct settings, including volume and looping, when requested by `AudioManager`.

* **_What it does_**: Mocks the Music object retrieved from `ResourceService`, then calls the `playMusic` method with a specified path and looping option. It verifies that the music is set to the correct volume, set to loop if necessary, and then played.

* **_Why This Test_**: Ensures that background music or any continuous music track starts correctly with the desired volume and looping settings. This is vital for creating a smooth auditory environment in the game.

### shouldStopMusic
* **_Purpose_**: This test checks that a playing music track can be stopped by the `AudioManager`.

* **_What it does_**: Mocks the `Music` object, simulates playing a track, and calls `AudioManager.stopMusic()`. It verifies that the music stops correctly.

* **_Why This Test_**: Ensures that music tracks can be stopped, which is essential for handling transitions between game scenes or when stopping audio altogether (e.g., during a pause or game over).

### shouldSetMusicVolume
* **_Purpose_**: Ensures that the volume of the currently playing music can be adjusted by the `AudioManager` using quadratic scaling.

* **_What it does_**: Mocks the `Music` object, simulates playing a music track, then calls `AudioManager.setMusicVolume()` with a specific volume level. It verifies that the volume is scaled quadratically and applied to the music.

* **_Why This Test_**: Ensures that players can control the volume of background music, and verifies that the quadratic scaling (which smooths the volume progression) is working correctly. This improves user experience with more intuitive volume control.

### shouldSetSoundVolume
* **_Purpose_**: Verifies that the volume of playing sounds can be adjusted dynamically by the `AudioManager` using quadratic scaling.

* **_What it does_**: Mocks the `Sound` object, simulates playing a sound, and then calls `AudioManager.setSoundVolume()` with a specific volume level. It checks that the quadratic scaling is correctly applied to the sound's volume.

* **_Why This Test_**: Ensures that sound effects are affected by volume adjustments during gameplay, and verifies that the quadratic scaling is applied, making the volume change smoother for a more natural listening experience.

### shouldMuteAndUnmuteAudio
* **_Purpose_**: Tests that the `AudioManager` can mute and unmute both music and sounds, ensuring that the volume behaves as expected when toggled.

* **_What it does_**: Mocks both `Music` and `Sound` objects, simulates playing both, then calls `AudioManager.muteAudio()` to mute and `AudioManager.unmuteAudio()` to unmute. Verifies that the volumes are set to zero when muted and revert to their previous levels when unmuted.

* **_Why This Test_**: Ensures that the mute functionality works correctly for both music and sound effects. This is important for players who need to quickly mute/unmute the game audio.

### shouldScaleVolume
* **_Purpose_**: Verifies that the `AudioManager` applies quadratic scaling when setting music and sound volumes.

* **_What it does_**: Sets music and sound volumes using `AudioManager.setMusicVolume()` and `AudioManager.setSoundVolume()`. It then verifies that the volumes are correctly scaled **quadratically** (i.e., `volume^2`).

* **_Why This Test_**: Ensures that the quadratic scaling for volume adjustments works correctly, providing a more natural change in perceived loudness as players adjust volume settings.

### shouldReturnCorrectVolumeWhenMuted
* **_Purpose_**: Verifies that after muting and unmuting, the music and sound volumes are restored to their previous levels.

* **_What it does_**: Sets the music and sound volumes, mutes the audio using `AudioManager.muteAudio()`, and checks that the volume is set to 0 while muted. After unmuting with `AudioManager.unmuteAudio()`, it verifies that the volume returns to the pre-mute levels.

* **_Why This Test_**: Ensures that the system remembers the previous volume levels when audio is muted and correctly restores them when unmuted, which is important for a smooth audio control experience.

### shouldHandleMissingSoundAsset
* **_Purpose_**: Tests that missing or null sound assets are gracefully handled without crashing the system.

* **_What it does_**: Simulates the ResourceService returning a null sound asset, then calls `AudioManager.playSound()` and verifies that no crashes occur and no further interactions are made with the null asset.

* **_Why This Test_**: Ensures that missing sound assets do not cause errors or crashes in the game, providing a robust audio management system.

### shouldHandleMissingMusicAsset
* **_Purpose_**: Tests that missing or null music assets are gracefully handled without crashing the system.

* **_What it does_**: Simulates the ResourceService returning a null music asset, then calls `AudioManager.playMusic()` and verifies that no crashes occur and no further interactions are made with the null asset.

* **_Why This Test_**: Ensures that missing music assets do not cause errors or crashes in the game, providing a robust audio management system.

### shouldScaleMusicVolumeCorrectlyAtLowVolume
* **_Purpose_**: Verifies that low music volumes are correctly scaled using the quadratic scaling system.

* **_What it does_**: Simulates playing music, then calls `AudioManager.setMusicVolume()` with a low value (e.g., 0.1). Uses `ArgumentCaptor` to verify that the scaled volume is correctly applied (e.g., `0.1^2 = 0.01`).

* **_Why This Test_**: Ensures that even at low volume levels, the quadratic scaling system applies the correct volume, providing accurate audio control for players.

### shouldScaleSoundVolumeCorrectlyAtHighVolume
* **_Purpose_**: Verifies that high sound volumes are correctly scaled using the quadratic scaling system.

* **_What it does_**: Simulates playing a sound, then calls `AudioManager.setSoundVolume()` with a high value (e.g., 0.9). Uses `ArgumentCaptor` to verify that the scaled volume is correctly applied (e.g., `0.9^2 = 0.81`).

* **_Why This Test_**: Ensures that at higher volume levels, the quadratic scaling system applies the correct volume, preventing abrupt jumps in loudness for players.

### shouldNotSetVolumeWhenMuted
* **_Purpose_**: Verifies that volume changes do not occur when audio is muted.

* **_What it does_**: Mutes the audio, then attempts to change the volume using `AudioManager.setMusicVolume()` and `AudioManager.setSoundVolume()`. Verifies that the volume changes are ignored while muted.

* **_Why This Test_**: Ensures that muting the audio prevents any further volume changes until the audio is unmuted, providing consistency in the mute functionality.

### shouldReturnDesiredVolumeWhenMuted
* **_Purpose_**: Verifies that the desired volume remains unchanged even when the audio is muted.

* **_What it does_**: Sets the desired volumes for music and sound, then mutes the audio. It checks that the internal desired volume remains the same while the actual volume is set to 0.

* **_Why This Test_**: Ensures that the `AudioManager` maintains the correct desired volume levels while the audio is muted, so they can be restored correctly when unmuted.

### shouldHandleMaxVolumeScaling
* **_Purpose_**: Verifies that the `AudioManager` correctly handles maximum volume (1.0) when setting both music and sound volumes.

* **_What it does_**: Simulates playing both music and sound, then sets the volume to the maximum (1.0). Verifies that the scaled volume remains 1.0 after applying the quadratic scaling.

* **_Why This Test_**: Ensures that the audio system can handle maximum volume values correctly, preventing distortion or clipping in the audio output.

### shouldReturnCorrectDesiredVolumesWhenMuted
* **_Purpose_**: Verifies that the desired music and sound volumes are correctly remembered when audio is muted and restored after unmuting.

* **_What it does_**: Sets music and sound volumes, mutes the audio, and verifies that the actual playing volume becomes 0, but the desired volumes remain unchanged. After unmuting, it checks that the volumes return to their original levels.

* **_Why This Test_**: Ensures that muting and unmuting functions do not affect the internal desired volume settings, allowing players to restore their previous volume levels accurately after muting.

### shouldCorrectlyPlayLoopingMusic
* **_Purpose_**: Verifies that the `AudioManager` can correctly set a music track to loop.

* **_What it does_**: Simulates playing a music track with looping enabled, and verifies that the music is set to loop and then played.

* **_Why This Test_**: Ensures that looping background music or ambient tracks can be correctly played without interruption, creating a seamless audio experience.

### shouldNotCrashOnStopMissingSound
* **_Purpose_**: Ensures that attempting to stop a sound that doesn't exist (or was not loaded) doesn't crash the system.

* **_What it does_**: Simulates trying to stop a sound for which no asset exists and verifies that the system does not crash or throw errors.

* **_Why This Test_**: Ensures robustness of the audio system when handling missing sound assets, preventing crashes or unexpected behavior.

### shouldNotCrashOnStopMissingMusic
* **_Purpose_**: Ensures that attempting to stop music that doesn't exist (or was not loaded) doesn't crash the system.

* **_What it does_**: Simulates trying to stop music for which no asset exists and verifies that the system does not crash or throw errors.

* **_Why This Test_**: Ensures robustness of the audio system when handling missing music assets, preventing crashes or unexpected behavior.

### shouldReturnMutedState
* **_Purpose_**: Verifies that the system correctly returns whether the audio is muted.

* **_What it does_**: Initially checks that the audio is not muted, mutes the audio using `AudioManager.muteAudio()`, and verifies that the muted state is correctly reported. After unmuting, it checks that the muted state is reset.

* **_Why This Test_**: Ensures that the system correctly tracks the muted state of the audio and can return this state when queried.

### shouldReturnDesiredMusicVolume
* **_Purpose_**: Verifies that the correct desired music volume is returned by the `AudioManager`.

* **_What it does_**: Sets the music volume to a specific value using `AudioManager.setMusicVolume()`, then retrieves the desired volume and verifies that it matches the set value.

* **_Why This Test_**: Ensures that the `AudioManager` properly tracks the desired music volume, which is important for accurately restoring volume after muting or changing volume levels.

### shouldReturnDesiredSoundVolume
* **_Purpose_**: Verifies that the correct desired sound volume is returned by the `AudioManager`.

* **_What it does_**: Sets the sound volume to a specific value using `AudioManager.setSoundVolume()`, then retrieves the desired volume and verifies that it matches the set value.

* **_Why This Test_**: Ensures that the `AudioManager` properly tracks the desired sound volume, which is important for accurately restoring volume after muting or changing volume levels.

### shouldHandleNullSoundAsset
* **_Purpose_**: Verifies that the system can gracefully handle a `null` sound asset without crashing.

* **_What it does_**: Simulates the `ResourceService` returning `null` for a sound asset, then attempts to play the sound and verifies that the system handles it gracefully without attempting further interactions.

* **_Why This Test_**: Ensures that missing or invalid sound assets are handled gracefully, preventing crashes or errors when assets are missing or unloaded.

### shouldHandleNullMusicAsset
* **_Purpose_**: Verifies that the system can gracefully handle a `null` music asset without crashing.

* **_What it does_**: Simulates the `ResourceService` returning `null` for a music asset, then attempts to play the music and verifies that the system handles it gracefully without attempting further interactions.

* **_Why This Test_**: Ensures that missing or invalid music assets are handled gracefully, preventing crashes or errors when assets are missing or unloaded.

### shouldNotCrashOnStopNullSound
* **_Purpose_**: Verifies that attempting to stop a `null` sound asset doesn't crash the system.

* **_What it does_**: Simulates trying to stop a sound where the asset is `null` and verifies that the system does not crash or throw exceptions.

* **_Why This Test_**: Ensures the robustness of the audio system when handling invalid or unloaded sound assets.

### shouldNotCrashOnStopNullMusic
* **_Purpose_**: Verifies that attempting to stop a `null` music asset doesn't crash the system.

* **_What it does_**: Simulates trying to stop music where the asset is `null` and verifies that the system does not crash or throw exceptions.

* **_Why This Test_**: Ensures the robustness of the audio system when handling invalid or unloaded music assets.
