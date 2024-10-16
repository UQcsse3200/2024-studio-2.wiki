# 1. Overview/Description 
The Login/Register Menu is an essential feature that allows players to login to their existing account or create a new one to start using game services. It enhances user security while also providing an intuitive user experience.

<p align="center">
    <img src="https://github.com/user-attachments/assets/35a8788e-7ed4-422d-a6a1-00d1974a4c20">
    <br>
    <em> Figure 1: Login Menu </em>
</p>

<p align="center">
    <img src="https://github.com/user-attachments/assets/1be05a7a-973f-456a-af1b-88b414ac5d97">
    <br>
    <em> Figure 2: Register Menu </em>
</p>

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

Finally, implementing position, size and for these things we implemented before. The name of function is "updateUI()" because it clears the contents every time the function is called. The function checks if the application is in login mode to create the appropriate login UI, or otherwise generates the register UI.
```Java
private void updateUI() {
   table.clear();  // Clear the table to re-add elements

   // Update title
   if (isLoginMode) {
       title.setText("Login");
   } else {
       title.setText("Register");
   }

   topTable.top().padTop(10);
   topTable.add(title).expandX().center().padTop(5);
   topTable.row();
   topTable.add(closeButton).size(80, 80).right().expandX().padRight(-25).padTop(-110);

   // Add title, username, and password fields
   contentTable.add(new Label("Username:", skin)).padRight(10);
   contentTable.add(usernameField).width(200).padBottom(10);
   contentTable.row();
   contentTable.add(new Label("Password:", skin)).padRight(10);
   contentTable.add(passwordField).width(200).padBottom(10);
   contentTable.row();
   // If it's the register screen, add the confirm password field
   if (!isLoginMode) {
      contentTable.add(new Label("Confirm Password:", skin)).padRight(10);
      contentTable.add(confirmPasswordField).width(200).padBottom(10);
      contentTable.row();
   }


   // Add submit and switch buttons
   contentTable.add(submitButton).colspan(2).padBottom(10);
   contentTable.row();
   contentTable.add(switchButton).colspan(2);

   // Update switch button text
   switchButton.setText(isLoginMode ? "Switch to Register" : "Switch to Login");

   table.add(topTable).expandX().fillX(); // Top-right table
   table.row().padTop(30f);
   table.add(contentTable).expandX().expandY().padLeft(50);
   table.row().padTop(30f);
}
```

# 4. Functionality Implementation:
## 4.1 PlayFab
PlayFab will handle backend services for the Login/Register system. This includes user authentication, data storage, and account management. The integration will allow the application to store and retrieve user credentials securely.
## 4.2 PlayFab SDK Implementation
Using the PlayFab Client SDK, we will implement methods to register and log in users. The SDK provides a straightforward interface to communicate with PlayFab’s backend, handling tasks like account creation, password resets, and guest login (in development).
https://github.com/PlayFab/JavaSDK/tree/master/PlayFabSDK
## 4.3 Register Method
```Java
public static Response registerUser(String username, String email, String password) {
        RegisterPlayFabUserRequest request = new RegisterPlayFabUserRequest();
        request.Username = username;
        request.Email = email;
        request.Password = password;
        request.DisplayName = username;

        PlayFabResult<RegisterPlayFabUserResult> result = PlayFabClientAPI.RegisterPlayFabUser(request);

        if (result.Result != null) {
            String succeedMsg = result.Result.Username + " has successfully registered.";
            return new Response(succeedMsg, true);
        } else {
            String errorMsg = result.Error.errorMessage;
            System.out.println(errorMsg);
            return new Response(errorMsg, false);
        }
    }
```
## 4.4 Login Method
```Java
public static Response loginUser(String username, String password) {
        LoginWithPlayFabRequest request = new LoginWithPlayFabRequest();
        request.Username = username;
        request.Password = password;

        PlayFabResult<LoginResult> result = PlayFabClientAPI.LoginWithPlayFab(request);

        if (result.Result != null) {
            String succeedMsg = "Welcome " + request.Username + ".";
            System.out.println(succeedMsg);
            return new Response(succeedMsg, true);
        } else {
            String errorMsg = result.Error.errorMessage;
            System.out.println(result.Error.errorMessage);
            return new Response(errorMsg, false);
        }
    }
```
## 4.5 Guest Login
Indevelopment.

# 5. UML
The UML includes LoginRegisterDisplay.java, PlayFab.java and NotifManager.
<p align="center">
<img src="https://github.com/UQcsse3200/2024-studio-2/blob/main/assets/wiki/UML/login/LoginUML.png" width="800">
</p>

# 6. Testing
## 6.1 Register Unit Testing
### 6.1.1 Test User Register Success
```Java

    @Test
    public void testRegisterUserSuccess() {
        RegisterPlayFabUserRequest request = new RegisterPlayFabUserRequest();
        int random = ThreadLocalRandom.current().nextInt(10000000, 99999999);
        request.Username = "test" + random;
        System.out.println(request.Username);
        request.Email = "test" + random + "@gmail.com";
        request.Password = "123456";
        request.DisplayName = "test" + random;
        PlayFabResult<RegisterPlayFabUserResult> result = PlayFabClientAPI.RegisterPlayFabUser(request);

        // Assert that result.Result is not null
        assertNotNull(result.Result, "Result should not be null");

        assertEquals("test" + random, result.Result.Username);
    }
```

### 6.1.2 Test User Register Fail (Password Fail)
```Java 

    @Test
    public void testRegisterUserPasswordFail() {
        RegisterPlayFabUserRequest request = new RegisterPlayFabUserRequest();
        request.Username = "test123";
        System.out.println(request.Username);
        request.Email = "test123@gmail.com";
        request.Password = "1234";
        PlayFabResult<RegisterPlayFabUserResult> result = PlayFabClientAPI.RegisterPlayFabUser(request);

        // Assert that result.Result is not null
        assertNotNull(result.Error, "Result should not be null");
        assertEquals("Invalid input parameters", result.Error.errorMessage);
    }
```
### 6.1.3 Test User Register Fail (Email Fail)
```Java
    @Test
    public void testRegisterUserEmailFail() {
        RegisterPlayFabUserRequest request = new RegisterPlayFabUserRequest();
        request.Username = "test123";
        System.out.println(request.Username);
        request.Email = "test";
        request.Password = "123456";
        PlayFabResult<RegisterPlayFabUserResult> result = PlayFabClientAPI.RegisterPlayFabUser(request);

        // Assert that result.Result is not null
        assertNotNull(result.Error, "Result should not be null");
        assertEquals("Invalid input parameters", result.Error.errorMessage);
    }
```

### 6.1.4 Test User Register Fail (Both Password and Email Fail)
```Java
@Test
    public void testRegisterUserPasswordAndEmailFail() {
        RegisterPlayFabUserRequest request = new RegisterPlayFabUserRequest();
        request.Username = "test123";
        System.out.println(request.Username);
        request.Email = "test";
        request.Password = "1234";
        PlayFabResult<RegisterPlayFabUserResult> result = PlayFabClientAPI.RegisterPlayFabUser(request);

        // Assert that result.Result is not null
        assertNotNull(result.Error, "Result should not be null");
        assertEquals("Invalid input parameters", result.Error.errorMessage);
    }
```
### 6.1.5 Test User Register Fail (Email Exist)
```Java
@Test
    public void testRegisterUserEmailExistFail() {
        RegisterPlayFabUserRequest request = new RegisterPlayFabUserRequest();
        request.Username = "test123";
        System.out.println(request.Username);
        request.Email = "long11221@gmail.com";
        request.Password = "123456";
        PlayFabResult<RegisterPlayFabUserResult> result = PlayFabClientAPI.RegisterPlayFabUser(request);

        // Assert that result.Result is not null
        assertNotNull(result.Error, "Result should not be null");
        assertEquals("Email address not available", result.Error.errorMessage);
    }
```
### 6.1.6 Test User Register Fail (Email Exist and Password Fail)
```Java
@Test
    public void testRegisterUserEmailExistAndPasswordFail() {
        RegisterPlayFabUserRequest request = new RegisterPlayFabUserRequest();
        request.Username = "test123";
        System.out.println(request.Username);
        request.Email = "long11221@gmail.com";
        request.Password = "123456";
        PlayFabResult<RegisterPlayFabUserResult> result = PlayFabClientAPI.RegisterPlayFabUser(request);

        // Assert that result.Result is not null
        assertNotNull(result.Error, "Result should not be null");
        assertEquals("Email address not available", result.Error.errorMessage);
    }
```
## 6.2 Login Unit Testing
It could be implemented, but it will cause throttling, making other users unable to login.