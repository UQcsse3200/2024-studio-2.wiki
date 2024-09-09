## Items

THE items are subclasses of the **[Abstract Item](Abstract-Item)** class which manages the items properties and provides players special effects to improve their game performance i.e. improve their stats and restore their health and hunger when convenient for them. Items will represent in-game items a player can hold in their inventory or around the map. Here is an overview of the of how the Items is structures:
- **Abstract Items**: The abstract class with variables and methods to supply information about the items. This includes the item's `name`, `itemCode`, `limit` and `quantity`. These fields will beused to differentiate each item and categorise them in the [Inventory](Invenotry)
- **TimedUsedItem**
- **ItemProximityTask**
- 

Another important concept to understand when using items and implementing new items is the **[ItemUsageContext](Item-Usage-Context)** class (essentially a wrapper around all possible inputs required to use an item). Please read through that page before attempting to use/add any new concrete items.

Other **abstract** subclasses of [Abstract Item](Abstract-Item) include [Consumable Items](Consumable-Item)


**Concrete** subclasses (actual in-game items) include various Food classes, and the healing potion class.

## Player interaction
The expected interaction between the player and items is that when a user comes in a certain range (2.0f) of the item the functionality `@pickUpItem` can be activated which is also displayed as a pop-up dialogue using [ChatOverlay](ChatOverlay) to inform user can pick up the certain item in range using key command "P". This is all handled in `ItemProximityTask` and `ItemFactory`

![image](https://github.com/user-attachments/assets/96964670-4512-4577-8b1c-8d68f43eeb47)
