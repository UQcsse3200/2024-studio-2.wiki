# Initial Design
![Logo1](https://github.com/user-attachments/assets/a8663b49-d49e-42d1-b0cd-fc0faf060ff4)

# Final Design
![Logo](https://github.com/user-attachments/assets/f47e359a-5181-43b3-be81-e2eadf3ac636)

# Implementation
```
public static void main(String[] arg) {
    Lwjgl3ApplicationConfiguration config = new Lwjgl3ApplicationConfiguration();
    config.setTitle("AttackOnAnimal");
    config.setWindowIcon("images/logo.png");
    new Lwjgl3Application(new GdxGame(), config);
 }
```