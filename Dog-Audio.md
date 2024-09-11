# DogSoundPlayer

## Overview

The `DogSoundPlayer` class is responsible for managing the playback of dog-related sounds. This class focuses on handling the panting and other dog-specific sounds such as barking, using LibGDX's `Sound` interface.

## Purpose

The `DogSoundPlayer` is responsible for:

- Playing dog-specific sounds such as panting and barking.
- Managing the looped playback of panting sound during movement.
- Providing methods to control the volume and stop sounds as needed.

## Structure

### Constructor

The constructor initializes the `DogSoundPlayer` by passing in two `Sound` objects for panting and barking. These sounds are used to manage playback during gameplay.

```java
public DogSoundPlayer(Sound pantingSound, Sound barkingSound) {
    this.pantingSound = pantingSound;
    this.barkingSound = barkingSound;
}
```
## Methods 

### playPantingSound(float volume)

Plays the panting sound in a loop if it isn't already playing.
```java
public void playPantingSound(float volume) {
    if (pantingSoundId == -1) {
        pantingSoundId = pantingSound.loop(volume);
        logger.info("Panting sound started looping with volume: " + volume);
    }
}
```

### stopPantingSound()

Stops the panting sound if it is currently playing.

```java
public void stopPantingSound() {
    if (pantingSoundId != -1) {
        pantingSound.stop(pantingSoundId);
        pantingSoundId = -1;
        logger.info("Panting sound stopped.");
    }
}
```

### updatePantingSound(boolean isMoving, float volume)

Updates the panting sound's state based on whether the dog is moving. Plays the panting sound if the dog is moving, otherwise stops it.

```java
public void updatePantingSound(boolean isMoving, float volume) {
    if (isMoving) {
        playPantingSound(volume);
    } else {
        stopPantingSound();
    }
}
```

### playBarkingSound(float volume)

Plays the barking sound with the specified volume.

```java
public void playBarkingSound(float volume) {
    if (barkingSound != null) {
        barkingSound.play(volume);
        logger.info("Barking sound played with volume: " + volume);
    }
}
```

## Usage 

To use the DogSoundPlayer, instantiate it with two Sound objects for panting and barking, and control the playback of these sounds based on the game’s logic.

```java
Sound pantingSound = Gdx.audio.newSound(Gdx.files.internal("dog_panting.mp3"));
Sound barkingSound = Gdx.audio.newSound(Gdx.files.internal("dog_barking.mp3"));
DogSoundPlayer dogSoundPlayer = new DogSoundPlayer(pantingSound, barkingSound);

Example usage:
dogSoundPlayer.updatePantingSound(isDogMoving, volume);
dogSoundPlayer.playBarkingSound(volume);
```

## Unit Testing the DogSoundPlayer Class

To ensure that the `DogSoundPlayer` class functions as intended, a series of unit tests were created. These tests focus on the functionality of playing and stopping sounds, specifically for dog panting and barking sounds. Below is a detailed explanation of how these tests were developed.

### 1. Mocking Sound Objects
Since `DogSoundPlayer` depends on external sound files, Mockito was used to create mock objects for the panting and barking sounds. This allows simulation of sound behavior without needing the actual sound files. The `mock()` method is used to create these mock sound objects:
```java
mockPantingSound = Mockito.mock(Sound.class);
mockBarkingSound = Mockito.mock(Sound.class);
```

### 2. Setting Up the DogSoundPlayer
In the setUp() method, the DogSoundPlayer class is instantiated, passing the mocked sound objects as parameters. This isolates the unit tests from external dependencies, allowing the focus to remain on verifying the class behavior:
```java
dogSoundPlayer = new DogSoundPlayer(mockPantingSound, mockBarkingSound);
```

### 3. Testing Panting Sound Functionality
Several tests ensure that the panting sound behaves correctly in different situations.

### public void testPlayPantingSound()
Playing the Panting Sound: This test verifies that the panting sound is triggered correctly by calling the playPantingSound() method. The test mocks the return value of the loop() method to simulate the sound playing and checks that the method is called with the correct volume:

```java
@Test
public void testPlayPantingSound() {
    float volume = 0.5f;
    long mockPantingSoundId = 1L;
    when(mockPantingSound.loop(volume)).thenReturn(mockPantingSoundId);
    
    dogSoundPlayer.playPantingSound(volume);

    verify(mockPantingSound, times(1)).loop(volume);
}
```

### stopPantingSound()
Stopping the Panting Sound: A corresponding test ensures that the panting sound can be stopped using the stopPantingSound() method. This method stops the specific instance of the sound identified by its ID:

```java
@Test
public void testStopPantingSound() {
    float volume = 0.5f;
    long mockPantingSoundId = 1L;
    when(mockPantingSound.loop(volume)).thenReturn(mockPantingSoundId);

    dogSoundPlayer.playPantingSound(volume);
    dogSoundPlayer.stopPantingSound();

    verify(mockPantingSound, times(1)).stop(mockPantingSoundId);
}
```

### 4. Testing UpdatePantingSound Functionality
The updatePantingSound() method checks the dog's movement state and plays or stops the panting sound accordingly. Several tests were written to cover both possible states.

Playing Sound When Moving: This test ensures that the panting sound plays when the dog is moving. The loop() method is expected to be called only when the movement flag is set to true:

```java
@Test
public void testUpdatePantingSound_PlaySoundWhenMoving() {
    float volume = 0.5f;
    long mockPantingSoundId = 1L;
    when(mockPantingSound.loop(volume)).thenReturn(mockPantingSoundId);

    dogSoundPlayer.updatePantingSound(true, volume);

    verify(mockPantingSound, times(1)).loop(volume);
}
```
Stopping Sound When Not Moving: This test ensures that the panting sound is stopped when the dog is not moving. It verifies that the stop() method is called to halt the sound:

```java
@Test
public void testUpdatePantingSound_StopSoundWhenNotMoving() {
    float volume = 0.5f;
    long mockPantingSoundId = 1L;
    when(mockPantingSound.loop(volume)).thenReturn(mockPantingSoundId);

    dogSoundPlayer.playPantingSound(volume);
    dogSoundPlayer.updatePantingSound(false, volume);

    verify(mockPantingSound, times(1)).stop(mockPantingSoundId);
}
```

### 5. Testing Barking Sound Functionality 
Similar to the panting sound, a test was created to ensure that the barking sound is played correctly when the playBarkingSound() method is called. This method directly plays the sound using the play() method:

```java
@Test
public void testPlayBarkingSound() {
    float volume = 0.7f;
    dogSoundPlayer.playBarkingSound(volume);

    verify(mockBarkingSound, times(1)).play(volume);
}
```

### 6. Edge Cases for Panting Sound
Two additional tests cover edge cases for the panting sound:

Playing Panting Sound When Already Playing: This test ensures that the panting sound is not played multiple times if it is already looping. The sound should only be played once:

```java
@Test
public void testPlayPantingSound_AlreadyPlaying() {
    float volume = 0.5f;
    long mockPantingSoundId = 1L;
    when(mockPantingSound.loop(volume)).thenReturn(mockPantingSoundId);

    dogSoundPlayer.playPantingSound(volume);
    dogSoundPlayer.playPantingSound(volume);

    verify(mockPantingSound, times(1)).loop(volume);
}
```

Stopping Panting Sound When Not Playing: This test ensures that the stopPantingSound() method does nothing if the panting sound is not currently playing:
```java
@Test
public void testStopPantingSound_NotPlaying() {
    dogSoundPlayer.stopPantingSound();

    verify(mockPantingSound, times(0)).stop(anyLong());
}
```




[Back](https://github.com/UQcsse3200/2024-studio-2/wiki/Player)

