# 1. Overview/Description 
The Leaderboard feature provides players with a visual representation of their scores and the scores of other players in the minigame. It allows players to see their current ranking and compare their performance with others. This feature enhances the competitive aspect of the game by motivating players to improve their scores. The leaderboard displays three different types of rankings: Bird, Snake, and Fish, each representing distinct score categories or game modes.

# 2. Features:
There are some features of mini map, including:
* Real-Time Updating: Player scores are updated dynamically as the game progresses, reflecting changes immediately on the leaderboard.
* Rank Sorting: The scores are sorted from highest to lowest, displaying the top-ranked players first.
* Highlighting: The top players' scores are highlighted.
* Refresh Button: Allows users to manually refresh the leaderboard to ensure the latest scores are displayed.


# 3. Implementation:
## 3.1 PlayFab Leaderboard set up
In order to save and load players' scores to the leaderboard, we will create 2 functions in the PlayFab class. Check it here: 

## 3.2 Initialize the minigame leaderboard
We need to instantiate playFab with the titleId then set the current index of the leaderboard to 0.
``` Java
public MinigameLeaderboard() {
        super();
        playFab = new PlayFab("DBB26");
        gameName = new ArrayList<>();
        gameName.add("Snake");
        gameName.add("Bird");
        gameName.add("Fish");
        currentIdx = 0;
}
```
## 3.3 Refresh leaderboard
The leaderboard will refresh when you click to the refresh button. If the given string is "current", it won't update the index and update the leaderboard based on current index. Otherwise, if the given string is "Bird", "Snake" and "Fish" it will update current index and update the leaderboard.
```Java
    public void refreshLeaderboard(String name) {
        if (!name.equals("Current")) {
            currentIdx = gameName.indexOf(name);
        }
        PlayFab.submitScore(gameName.get(currentIdx), 0);
        PlayFab.getLeaderboard(gameName.get(currentIdx));
        updateLeaderboard();
        updateUI();
    }
```

# 4. UML
//</p align="center">
//<img src="https://github.com/UQcsse3200/2024-studio-2/blob/main/assets/wiki/UML/gamearea/MiniMap.png" width="800">
//</p>

# 5. Test Cases
