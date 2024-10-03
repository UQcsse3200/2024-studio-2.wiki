# AirAnimalSoundPlayer

## Overview

The `AirAnimalSoundPlayer` class is responsible for managing the playback of air-animal-related sounds. This class focuses on handling the wings flapping and screech sounds for birds or other air animals.

## Purpose

The `AirAnimalSoundPlayer` is designed to:

- Play specific sounds like wings flapping and bird screeches.
- Manage the looped playback of flapping sound when the animal is in motion.
- Offer methods to control the volume and stop sounds as necessary.

## Structure

### Constructor

The constructor initializes the `AirAnimalSoundPlayer` by accepting `Sound` objects for flapping and screeching. These sounds are utilized to manage sound playback during the game.

```java
public AirAnimalSoundPlayer(Sound flappingSound, Sound screechSound) {
    this.flappingSound = flappingSound;
    this.screechSound = screechSound;
}
```
## Methods 

### playFlappingSound(float volume)

Plays the wings flapping sound in a loop if it isn't already playing.
```java
public void playFlappingSound(float volume) {
    if (flappingSoundId == -1) {
        flappingSoundId = flappingSound.loop(volume);
        logger.info("Wings flapping sound started looping with volume: " + volume);
    }
}
```

### stopFlappingSound()

Stops the flapping sound if it is currently playing.

```java
public void stopFlappingSound() {
    if (flappingSoundId != -1) {
        flappingSound.stop(flappingSoundId);
        flappingSoundId = -1;
        logger.info("Wings flapping sound stopped.");
    }
}
```

### updateFlappingSound(boolean isFlying, float volume)

Updates the flapping sound's state based on whether the animal is flying. Plays the flapping sound if the animal is flying, otherwise stops it.

```java
public void updateFlappingSound(boolean isFlying, float volume) {
    if (isFlying) {
        playFlappingSound(volume);
    } else {
        stopFlappingSound();
    }
}
```

### playScreechSound(float volume)

Plays the bird screech sound with the specified volume.

```java
public void playScreechSound(float volume) {
    if (screechSound != null) {
        screechSound.play(volume);
        logger.info("Bird screech sound played with volume: " + volume);
    }
}
```

## Usage 

To use the AirAnimalSoundPlayer, instantiate it with two Sound objects for flapping and screeching, and control the playback of these sounds based on the game's logic.

```java
Sound flappingSound = Gdx.audio.newSound(Gdx.files.internal("wings_flapping.mp3"));
Sound screechSound = Gdx.audio.newSound(Gdx.files.internal("bird_screech.mp3"));
AirAnimalSoundPlayer airAnimalSoundPlayer = new AirAnimalSoundPlayer(flappingSound, screechSound);

// Example usage:
airAnimalSoundPlayer.updateFlappingSound(isBirdFlying, volume);
airAnimalSoundPlayer.playScreechSound(volume);
```

## Testing

- [Current testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Testing-Dog-Audio)
- [Future testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Future-dog-audio-test-plans)


[Back](https://github.com/UQcsse3200/2024-studio-2/wiki/Player)

