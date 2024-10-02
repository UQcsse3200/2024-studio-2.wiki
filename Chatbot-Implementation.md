# ChatbotService Documentation

## Overview
The `ChatbotService` class provides a simple chatbot interface for your game. It offers predefined responses based on keywords in the player's message. The chatbot helps answer common gameplay-related queries, such as objectives, controls, and game features.

![image](https://github.com/user-attachments/assets/0299c4c0-372f-474d-8366-80e579d11cd2)

# Chatbot Feature

## Overview
The **Chatbot** feature in the main menu provides users with interactive assistance by responding to their in-game questions. It helps players quickly access information about controls, objectives, game progression, and other key features. This chatbot simplifies navigation and enhances the user experience by allowing players to interact with predefined questions or type their own queries.

## Features
- **Predefined Responses**: A set of predefined questions and answers to commonly asked queries.
- **User Input Processing**: Players can type their own questions to interact with the chatbot.
- **Dynamic Response Handling**: The chatbot responds to user input with predefined keyword-based responses.
- **Chatbot Icon**: An easily accessible icon in the bottom-right corner that opens the chatbot dialog.
- **Custom Dialog Design**: The chatbot dialog features a well-designed user interface with an interactive input field and response label.

## Implementation

### 1. **ChatbotService Class**

The `ChatbotService` class handles the chatbot's functionality. It stores a map of keyword-response pairs and processes user input to return appropriate responses.

```java
public class ChatbotService {
    private final Map<String, String> responses;

    public ChatbotService() {
        responses = new HashMap<>();
        initializeResponses();
    }

    private void initializeResponses() {
        responses.put("objective", "Your goal is to defeat all the animals in each kingdom and ultimately become the overlord.");
        responses.put("start", "Simply click the \"Start\" button on the main menu to begin your adventure!");
        // Add more predefined responses here
    }

    public String getResponse(String userMessage) {
        if (userMessage == null || userMessage.isEmpty()) {
            return "I didn't catch that. Can you say something?";
        }

        String lowerCaseMessage = userMessage.toLowerCase();

        for (Map.Entry<String, String> entry : responses.entrySet()) {
            if (lowerCaseMessage.contains(entry.getKey())) {
                return entry.getValue();
            }
        }

        return "I'm sorry, I don't understand. Can you ask something else?";
    }
}
