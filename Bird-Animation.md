# Description

Create a seamless bird animation that gracefully flies across the main screen, integrating smoothly with the game's UI. The bird should continuously loop, flying from one side of the screen to the other, enhancing the visual appeal of the menu without disrupting the functionality of the UI elements. This will add a dynamic and engaging background effect to the main menu, maintaining an immersive user experience.

This can be done with other animals following the example below.

# Sprite Example 

Image Size: 384 × 112 pixels

![BirdMain](https://github.com/user-attachments/assets/7125858f-3520-46a6-ac9a-044cb9944452)

# Atlas File Example

In a file called: BirdMain.atlas it contains...

<img width="169" alt="image" src="https://github.com/user-attachments/assets/a2add376-6c2f-423b-bcfb-340406a765e2">

# Code Implementation

This is how the bird is initialised:
```
    //Add bird animation
    birdAniImage = new Image();
    birdAtlas = new TextureAtlas("spriteSheets/BirdMain.atlas");
    birdTextures = new Array<>(3);
    for (int frameBird = 1; frameBird <= 3; frameBird++) {
        birdTextures.add(birdAtlas.findRegion("fly" + frameBird));
    }
    TextureRegionDrawable drawable = new TextureRegionDrawable(birdTextures.get(0));
    birdAniImage.setDrawable(drawable);
    birdAniImage.setSize(128, 112);
    birdAniImage.setPosition(1500, 500);
    stage.addActor(birdAniImage);
```

In the update() method:
```
    timer += Gdx.graphics.getDeltaTime();
    if (timer >= 0.25) {
        timer = 0;
        TextureRegionDrawable drawable = new TextureRegionDrawable(birdTextures.get(birdCurrentFrame));
        birdCurrentFrame++;
        if (birdCurrentFrame >= 2) {
            birdCurrentFrame = 0;
        }
        birdAniImage.setDrawable(drawable);
    }

    // animate the bird left to right
    float birdX = birdAniImage.getX();
    if (birdX < -200 && birdDirection) {
        birdDirection = false;
        birdAniImage.setScale(-1, 1);
    } else if (birdX > 1500 && !birdDirection) {
        birdDirection = true;
        birdAniImage.setScale(1, 1);
    }
    if (birdDirection) {
        birdX = birdAniImage.getX() + Gdx.graphics.getDeltaTime() * -100;
    } else {
        birdX = birdAniImage.getX() + Gdx.graphics.getDeltaTime() * 100;
    }
    birdAniImage.setPosition(birdX, 500);
```

# Testing

Visual testing was completed:


https://github.com/user-attachments/assets/3b88a570-c899-42b5-9faf-8e1b6d962dac


https://github.com/user-attachments/assets/523428be-e107-4034-b358-600c9eaac6dd


note: minimise button refactoring issues are being dealt with in sprint 4 and the brid will increase and decrease in size accordingly.