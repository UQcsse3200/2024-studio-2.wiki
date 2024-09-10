## Overview
This page documents the implementation process of the splash screen UI design, including progress photos and related code for formatting, and colour palates.


## Design Progress
### Initial Design
This is the initial concept for the splash screen. The design includes a sky blue background, an animated pixel text, pixel ground with bushes and clouds to fill the solid blue sky. Issues when testing this image were dimensions the image was warped to fit the size of the screen or window, and the title filled to much of screen and other components of game didn't fit correctly (such as Buttons).

Image Dimensions: 124 x 90

<img width="795" alt="Screenshot 2024-08-28 at 10 47 15 AM" src="https://github.com/user-attachments/assets/3521d8fc-eaa8-4d2a-925f-e8567444edcf">

### Design One
This is a progressed design for the splash screen. This design utilised a wider area and continued with similar UI design, this allowed other features to be implemented aesthetically.

Image Dimensions: 960 × 540

![BackgroundSplash](https://github.com/user-attachments/assets/66b661f7-1400-4589-a995-3fb9c3a09ef4)

### Design Two
This is an updated design with a more static clouds look.

Image Dimensions: 960 × 540

![Untitled](https://github.com/user-attachments/assets/edb9d1c8-2e5d-47a4-abf7-b1ded720d305)

### Other Implementation
A additional design was added to files where the title has been removed, this allows other sections of game to use the same UI to keep consistency across all areas.

Image Dimensions: 960 × 540

![BackgroundSplashBasic](https://github.com/user-attachments/assets/aa701fb1-a818-4508-9441-f524d4f298e9)

This is the updated back splash for design 2.

Image Dimensions: 960 × 540

![Untitled 3](https://github.com/user-attachments/assets/c5798186-c9fc-4e11-8961-9072ccd45a36)

### Colour Palate
Sky Blue - #4394CC

<img width="100" alt="image" src="https://github.com/user-attachments/assets/1f945e6a-f5ad-4f10-8663-c732fee333bd">


Cloud Colours - #8BB8D6, #ABC6D8, #D8DBDD

<img width="100" alt="image" src="https://github.com/user-attachments/assets/67c934b8-e6f9-44cc-925a-f6073e84ba5b">
<img width="100" alt="image" src="https://github.com/user-attachments/assets/c2026355-3d98-469e-9303-c59aada0cee9">
<img width="100" alt="image" src="https://github.com/user-attachments/assets/977f1dfa-8d7c-47c1-a92c-f74d2bf73887">


Title Colours - #F3E215, #D24606

<img width="100" alt="image" src="https://github.com/user-attachments/assets/7f4df079-6e8d-498b-851b-6985144d55d0">
<img width="100" alt="image" src="https://github.com/user-attachments/assets/725ded4b-6028-4734-a3b6-6a25015e538a">


Ground Colours - #322623, #4C3228, #5F4034, #327345, #94C973

<img width="100" alt="image" src="https://github.com/user-attachments/assets/90f790f7-afdb-4af2-8932-91ecc58a20e5">
<img width="100" alt="image" src="https://github.com/user-attachments/assets/ca11a308-84ca-4cd2-ae84-cba4b3b440c0">
<img width="100" alt="image" src="https://github.com/user-attachments/assets/6ab21ab8-494a-4ad4-b308-29afd7629e63">
<img width="100" alt="image" src="https://github.com/user-attachments/assets/39d5f2be-17a5-4920-a8ca-f3de5751d781">
<img width="100" alt="image" src="https://github.com/user-attachments/assets/ab267654-25ac-412c-8b5a-00717f326661">


Bush Colours - #1E380D, #739245, #356318, #CEE471, #357511

<img width="100" alt="image" src="https://github.com/user-attachments/assets/0df63522-5eae-41c0-a80a-b21ac0d93fc6">
<img width="100" alt="image" src="https://github.com/user-attachments/assets/438d9815-2a68-4680-a472-32ee39f871c2">
<img width="100" alt="image" src="https://github.com/user-attachments/assets/aa52ecc6-5f23-49dd-aef3-c54d600647dc">
<img width="100" alt="image" src="https://github.com/user-attachments/assets/58687671-a20d-403a-89f9-4d9f62fbcb2b">
<img width="100" alt="image" src="https://github.com/user-attachments/assets/cee5846a-5085-437f-8471-29eba978cb94">


Bush Flowers - #A083CD, #E3B2DC

<img width="100" alt="image" src="https://github.com/user-attachments/assets/06333102-5370-406f-83e0-bb000baf3556">
<img width="100" alt="image" src="https://github.com/user-attachments/assets/45f6c584-a06c-4bff-a333-a4304bcd5f07">


## Code Implementation
### Set to Back
This private variable was used to set a 'Texture' implemented for the background.
```
private Texture backgroundTexture;
```
```
backgroundTexture = new Texture("images/BackgroundSplash.png");
```

The draw method was used to set the backgroundTexture (the image) to the back.
```
@Override
    public void draw(SpriteBatch batch) {
    batch = new SpriteBatch();
    batch.begin();
    batch.draw(backgroundTexture, 0, 0, Gdx.graphics.getWidth(), Gdx.graphics.getHeight());
    batch.end();
}
```

### Formatting Buttons
New dimensions for buttons to fit with background.
```
table.setBounds(0,-190,200,1000);
        table.add(startBtn).padTop(15f).height(45f).width(180f);
        table.row();
        table.add(loadBtn).padTop(15f).height(45f).width(180f);
        table.row();
        table.add(minigamesBtn).padTop(15f).height(45f).width(180f);
        table.row();
        table.add(settingsBtn).padTop(15f).height(45f).width(180f);
        table.row();
        table.add(helpBtn).padTop(15f).height(45f).width(180f);
        table.row();
        table.add(exitBtn).padTop(15f).height(45f).width(180f);
        table.row();
        table.add(versionLabel).padTop(140f);
```

When the minimise screen was toggled the buttons were too high on the screen this function called when the minimise button was toggled or at the initialisation of buttons was called. 

```
sizeTable();
```
```
private void sizeTable() {
    if (Gdx.graphics.isFullscreen()) {
        // full screen sizing
        table.setBounds(0,-200,200,1000);
    } else {
        // small screen sizing
        table.setBounds(0,-230,200,1000);
    }
}
```

## Testing
Since this was a UI component testing was completed visually. Here is a video displaying all displays working correctly:


https://github.com/user-attachments/assets/a4113732-1d95-4df8-b0fa-8b62732fdb29

