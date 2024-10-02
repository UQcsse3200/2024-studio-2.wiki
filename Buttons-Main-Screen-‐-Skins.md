# Design Overview
All buttons followed the same UI. Two button sizes were created and each used from colours on the main screen UI.

# Button Skin

### Plain no text large button
This was used on main buttons, and can be combined with the labels like in examples below.

![Untitled 14](https://github.com/user-attachments/assets/d353f9e5-69cb-4d7e-970c-f4da8286a693)


### Plain no text small button
Small buttons were used for the minimise and maximise.

![Untitled 52](https://github.com/user-attachments/assets/b89ce0e8-6902-45bf-816d-25d6fedfc8a6)


### User Button
This was the button skin used on the login button. This was created separately not using empty buttons.

![User](https://github.com/user-attachments/assets/95a07946-c2b1-4eae-b365-c53378a02dc1)


### Sound Button
These skins were used over the mute and unmute buttons. This was created separately not using empty buttons.

![sound_on](https://github.com/user-attachments/assets/703f0929-8b3a-4cae-86ea-7466cd4c8679)

![sound_off](https://github.com/user-attachments/assets/1813ca36-0cc0-4924-ad67-6459c9fe2729)


# Button Text
This is the style of writing used on each button. Colours for buttons were changed depending on use. 

![Writing UI](https://github.com/user-attachments/assets/139a809b-0d10-4655-933e-6cb0d7b7ef50)

# Creation
The button skins were all created on an app called 'pixaki' this is only available on iPad but would highly recommend for simple pixel art and implementing this style. images can be easily pasted and sections can be cut and pasted anywhere. Using layers means mistakes can be reverted and other uses for same image can be used. Adobe illustrator would also work.

# Initialisation
```
# This will initialise the start label
startLabel = new Label("Start", skin, "button-red");

# This will initialise the start button skin
startBtn = new Button(new TextureRegionDrawable(new TextureRegion(new Texture("images/ButtonsMain/BlankLarge.png"))));

# set the style
startLabel.setStyle(skin.get(style, Label.LabelStyle.class));
```
How to add a button, to a table.
```
menuButtonTable.add(startBtn).size(buttonWidth, buttonHeight).padTop(padTopSpacing);
```
