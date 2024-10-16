## **Overview**
The `PopupDialogBox` is a customizable dialog box designed to display animal information, including images and stats, with options for users to navigate through multiple pages of content. Recently, formatting changes were made to improve the layout and alignment of UI elements, particularly focusing on button positioning and dialog box presentation.

---
## **Changes to Button Alignment**

The two main buttons—**Confirm** (`nextButton`) and **Back** (`backButton`)—have been modified for better alignment and consistent user interaction.

- **Back Button**: Positioned on the left-hand side of the dialog.
- **Confirm Button**: Positioned on the right-hand side, beside the back button.
  
A new `buttonTable` has been introduced to horizontally align these buttons within the dialog.

- **Original Button Layout**: Buttons were stacked vertically and misaligned with other elements.
  
- **Updated Button Layout**: Buttons are now arranged horizontally in the `buttonTable` and aligned at the bottom of the dialog.

```java
Table buttonTable = new Table();
buttonTable.add(backButton).width(200).height(50).padRight(10);  // Add back button first
buttonTable.add(nextButton).width(200).height(50);  // Add next button
```

The `padRight(10)` on the back button ensures a gap between the two buttons for a cleaner appearance.

---

## **Dialog Box Layout and Positioning**

The dialog box itself has been adjusted to ensure a more balanced and centered layout.

- **Dialog Size**: The width and height have been slightly increased by **200px** and **150px** respectively, providing additional space for content and making the dialog less cramped.
  
  ```java
  this.dialogWidth = dialogWidth + 200;
  this.dialogHeight = dialogHeight + 150;
  ```

- **Content Layout**: A new `innerTable` structure has been introduced to separate the image and text/stats sections. The left side contains the animal image, and the right side holds the text and stats in a two-column layout.

  ```java
  innerTable.add(animalImage).width(dialogWidth * 0.4f).height(dialogHeight * 0.8f).padRight(20);
  innerTable.add(rightTable).width(dialogWidth * 0.6f).expandY().top();
  ```

  This ensures that the image and text/stats are clearly separated and visually balanced.

---

## **Centering the Dialog**

To ensure the dialog appears centered on the screen, the position is dynamically calculated based on the screen dimensions and dialog size:

```java
setPosition((Gdx.graphics.getWidth() - getWidth()) / 2f, (Gdx.graphics.getHeight() - getHeight()) / 2f);
```

This centers the dialog both horizontally and vertically on any screen size, improving the user experience.

---

## New Formatted Dialog Box
<img width="1512" alt="Screenshot 2024-10-15 at 12 16 38 AM" src="https://github.com/user-attachments/assets/4d323779-cf52-44df-b06d-7d76c81b1d95">

