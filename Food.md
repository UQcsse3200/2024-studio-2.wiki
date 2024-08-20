Food is a subclass of [Consumable Items](Consumable-Item). It represents the items that can resolve the hunger of the player's animal in the game. The actual items used will extend from this class while implementing their own texture.

* To manage the effects, the function useItem has been modified to apply the effects for each call. The effects for each consumable item will be later implemented in its subclasses.

* To apply the effects to hunger stats, the food apply effects will have to interact with (INSERT PLAYER STATS WIKI HERE)

Other subclasses of Food are:
* [Carrot](Carrot)
* [Steak](Steak)
* [Chicken leg](Chicken leg)
* [Apple](Apple)
* [Candy](Candy)