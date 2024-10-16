# 1. Overview/Description 
The Notification Manager will help you to create a pop-up notification on the top of the screen, including 3 types: Normal, Error and Success Notification.
<p align="center">
    <img src="https://github.com/user-attachments/assets/05da39db-9f3e-46c9-9ab9-5495195b0295">
    <br>
    <em> Figure 1: Success Notification </em>
</p>

<p align="center">
    <img src="https://github.com/user-attachments/assets/b704fd0b-2350-4e79-b850-3060ed801d6a">
    <br>
    <em> Figure 2: Success Notification </em>
</p>


# 2. Implementation:
## 2.1 Normal Notifcation: 
```Java

    public static void displayNotif(String contents, Boolean isSucceed) {
        if (isSucceed) {
            notifTable.setBackground(new TextureRegionDrawable(new TextureRegion(notifSuccessBackground)));
        } else {
            notifTable.setBackground(new TextureRegionDrawable(new TextureRegion(notifErrorBackground)));
        }
        notifTable.setVisible(true);
        notifLabel.setText(contents);
        notifTable.addAction(Actions.moveTo(
                (Gdx.graphics.getWidth()- notifTable.getWidth())/2,
                Gdx.graphics.getHeight() / 2 + 300,
                dropDuration
        ));
        // Schedule the notification to disappear after 2 seconds
        Timer.schedule(new Timer.Task() {
            @Override
            public void run() {
                hideNotif();
            }
        }, dropDuration + 2);  // +2 seconds after the drop
    }
```
## 2.2 Success and Error Notification (Overload method)
```Java
public static void displayNotif(String contents) {
        notifTable.setBackground(new TextureRegionDrawable(new TextureRegion(notifNormalBackground)));
        notifTable.setVisible(true);
        notifLabel.setText(contents);
        notifTable.addAction(Actions.moveTo(
                (Gdx.graphics.getWidth()- notifTable.getWidth())/2,
                Gdx.graphics.getHeight() / 2 + 300,
                dropDuration
        ));
        // Schedule the notification to disappear after 2 seconds
        Timer.schedule(new Timer.Task() {
            @Override
            public void run() {
                hideNotif();
            }
        }, dropDuration + 2);  // +2 seconds after the drop
    }
```