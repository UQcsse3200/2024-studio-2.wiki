# 1. Overview/Description 
The Login/Register Menu is an essential feature that allows players to login to their existing account or create a new one to start using game services. It enhances user security while also providing an intuitive user experience.

# 2. Features:
There's currently UI only, no functionality has been implemented yet. 
In the future, some features will be added, including:
* * Login as guest: Allows users to login without creating an account, creating an account based on their phones ip address.
* * Login via social media: Provides the option to sign in using social media accounts (e.g., Google, Facebook) for quick and easy access.
* * Register: Enables new users to create an account by providing necessary information, such as username, email, and password.
* * Password Reset: Offers users a way to reset their password if they forget it, ensuring account recovery.
* * User data storage: Username, email and password are stored online.

# 3. UI Implementation:
We firstly initialize the table and title:
``` Java
public void initializeTable() {
   table = new Table();
   topTable = new Table();
   contentTable = new Table();
   table.setBackground(new TextureRegionDrawable(new TextureRegion(backgroundTexture)));
   table.setSize(663, 405);
   title = new Label("Login", skin, "title-white");
}
```

Then, initializing the username, password and confirm password input field:
``` Java
private void addInputField() {
   title = new Label("Login", skin, "title-white");
   usernameField = new TextField("", skin);
   passwordField = new TextField("", skin);
   passwordField.setPasswordMode(true);
   passwordField.setPasswordCharacter('*');
   confirmPasswordField = new TextField("", skin);
   confirmPasswordField.setPasswordMode(true);
   confirmPasswordField.setPasswordCharacter('*');
}
```

Next, initializing buttons:
``` Java
private void addButtons() {
   closeButton = new Button(new TextureRegionDrawable(new TextureRegion(closeButtonTexture)));
   submitButton = new TextButton("Submit", skin);
   switchButton = new TextButton("Switch to Register", skin);
}
```

Finally, implementing position, size and for these things we implemented before.

# 4. Functionality Implementation:
In development.

# 5. Testing
Nothing to test currently
