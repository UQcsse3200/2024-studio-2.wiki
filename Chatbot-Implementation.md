# ChatbotService Documentation

## Overview
The `ChatbotService` class provides a simple chatbot interface for your game. It offers predefined responses based on keywords in the player's message. The chatbot helps answer common gameplay-related queries, such as objectives, controls, and game features.

### Features
- Keyword-based response system
- Predefined responses for common queries related to the game
- Case-insensitive matching for user input
- A default response when no keyword is matched

![image](https://github.com/user-attachments/assets/0299c4c0-372f-474d-8366-80e579d11cd2)

## Usage
You can instantiate and use `ChatbotService` in your game’s main menu to provide players with useful tips or gameplay information.

### Example
```java
ChatbotService chatbot = new ChatbotService();
String response = chatbot.getResponse("What are the game controls?");
System.out.println(response);
