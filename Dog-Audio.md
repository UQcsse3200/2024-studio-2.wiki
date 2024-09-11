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

## Testing

- [Current testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Testing-Dog-Audio)
- [Future testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Future-dog-audio-test-plans)


[Back](https://github.com/UQcsse3200/2024-studio-2/wiki/Player)

