TimedUsedItems are the items with one timed use-only effect. For instance, if defence and attack potions (Combat use only items) are used in combat, the effects will last through the period of the combat, once finished it player will revert back to its original stats. Some of the items such as Defense and Attack potions can only be used during combat while items such as speed Potions is available only on map.

**Expected Behaviour:**
* To manage the effects of the function `useItem()` has been modified to apply the effects for each call. The effects for each consumable item will be later implemented in its subclasses. This 
* To update and revert the effects changes from `useItem()` the function `update()` is called in **`InventoryInterface`**
* Usage Tracking: The class tracks the number of uses left for the potion. Each use tracks the number of uses left for the potion. Each use decreases the available quantity, eventually rendering the potion useless once the quantity reaches zero.
* Items that are part of TimeusedItems are:
  - [Defense Potion](Defense_Potion)
  - [Attack Potion](Attack_Potion)
  - [Speed Potion](Speed_Potion)

## Code Details
### update()
The function `update()` is an abstract function that updates the stats back to the original state after the TimedUsedItens have been used. This function will be called in the `InventoryInterface` and the items used before will be updated in previous used potion list to keep track of them. 
```java
public abstract void update(ItemUsageContext context);
```

## Example Usage




