# WaterAnimalSoundPlayer

## Overview

The `WaterAnimalSoundPlayer` class is responsible for managing the playback of water-animal-related sounds. This class is primarily focused on handling the swimming sounds.

## Purpose

The `WaterAnimalSoundPlayer` is designed to:

- Play swimming sounds.
- Manage the looped playback of the swimming sound when the animal is in motion.
- Offer methods to control the volume and stop sounds as necessary.

## Structure

### Constructor

The constructor initializes the `WaterAnimalSoundPlayer` by accepting a `Sound` object for swimming. This sound is utilized to manage sound playback during the game.

```java
public WaterAnimalSoundPlayer(Sound swimmingSound) {
    this.swimmingSound = swimmingSound;
}
```
## Methods 

### playSwimmingSound(float volume)

Plays the swimming sound in a loop if it isn't already playing.
```java
public void playSwimmingSound(float volume) {
    if (swimmingSoundId == -1) {
        swimmingSoundId = swimmingSound.loop(volume);
        logger.info("Swimming sound started looping with volume: " + volume);
    }
}
```

### stopSwimmingSound()

Stops the swimming sound if it is currently playing.

```java
public void stopSwimmingSound() {
    if (swimmingSoundId != -1) {
        swimmingSound.stop(swimmingSoundId);
        swimmingSoundId = -1;
        logger.info("Swimming sound stopped.");
    }
}
```

### updateSwimmingSound(boolean isSwimming, float volume)

Updates the swimming sound's state based on whether the animal is swimming. Plays the swimming sound if the animal is swimming, otherwise stops it.

```java
public void updateSwimmingSound(boolean isSwimming, float volume) {
    if (isSwimming) {
        playSwimmingSound(volume);
    } else {
        stopSwimmingSound();
    }
}
```

## Usage 

To use the WaterAnimalSoundPlayer, instantiate it with a Sound object for swimming, and control the playback of this sound based on the game's logic.

```java
Sound swimmingSound = Gdx.audio.newSound(Gdx.files.internal("water_swimming.mp3"));
WaterAnimalSoundPlayer waterAnimalSoundPlayer = new WaterAnimalSoundPlayer(swimmingSound);

// Example usage:
waterAnimalSoundPlayer.updateSwimmingSound(isFishSwimming, volume);
```

## Testing

- [Future testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Future-dog-audio-test-plans)


[Back](https://github.com/UQcsse3200/2024-studio-2/wiki/Player)

