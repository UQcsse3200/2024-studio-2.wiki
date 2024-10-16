# 1. Overview
The PlayFab class handles user registration, login, and leaderboard management via PlayFab's client API. It allows for initializing the PlayFab client with a Title ID, and provides methods for user registration, login, updating leaderboards, andsubmitting scores.

# 2. Test Cases
## 2.1 Initial Set Up
As almost the functions in PlayFab are using APIs, it could cause throttling when users call these functions multiple times within a short period. Therefore, the leaderboard tests will mainly use mockito to test.
Firstly, we need to initialize 3 different leadboards and assign some values to them. Then we need to mock that when the PlayFabClientAPI.GetLeaderboard() is called, it will return one of the leaderboards that we defined before based on the given leaderboardName.
```Java
        mockedAPI = mockStatic(PlayFabClientAPI.class);
        mockedAPI.when(() -> PlayFabClientAPI.GetLeaderboard(any(GetLeaderboardRequest.class)))
                .thenAnswer(invocation -> {
                    String leaderboardName = ((GetLeaderboardRequest) invocation.getArgument(0)).StatisticName;
                    switch (leaderboardName) {
                        case "Snake":
                            return mockSnakeLeaderboardResult;
                        case "Bird":
                            return mockBirdLeaderboardResult;
                        case "Fish":
                            return mockFishLeaderboardResult;
                        default:
                            throw new IllegalArgumentException("Unknown leaderboard: " + leaderboardName);
                    }
                });
``` 

### shouldStopSound