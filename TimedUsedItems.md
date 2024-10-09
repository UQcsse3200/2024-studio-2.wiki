TimedUsedItems are the items with one timed use-only effect. For instance, if defence and attack potions (Combat use only items) are used in combat, the effects will last through the period of the combat, once finished it player will revert back to its original stats. Some of the items such as Defense and Attack potions can only be used during combat while items such as speed Potions is available only on map.

** Expected Behaviour: **
* To manage the effects of the function `useItem()` has been modified to apply the effects for each call. The effects for each consumable item will be later implemented in its subclasses. This 
* To update and revert the effects changes from `useItem()` the function `update()` is called in ** `InventoryInterface` **




