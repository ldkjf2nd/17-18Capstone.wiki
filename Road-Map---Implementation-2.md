
![Scenes with Scripts](https://s18.postimg.org/ph8792h9l/image.png)



### ShopManager.cs 
- Manages avatar's interaction with the shop. Purchase item, calculate cost and update status etc. 
- FR005 After picking up an item ensure that the attributes that the items modify are accurate.

### ShopTrigger.cs
- Detect avatar's position, triggers the shop within the certain range.
- FR008 The player is able to view the item's so they can purchase.

### Health.cs
- Keep track of the health value. Remove health when damaged, add health when using healing items.
- FR009 System must be able to calculate and display avatar's current attributes modified by the used items.
- F014, FR019 System must be able to calculate the damage from enemies and obstacles.

### Fading.cs
- 
-

### BossTrigger.cs
- Detects player's position and Boss position. Check if the entrance door is open or not, play the dialogues and etc.

### BossEntranceTrigger.cs

### BossDoor.cs


### ArmourTrigger.cs

### BossEntranceTrigger.cs

### cameraScript.cs

### DialogueManager.cs
### DialogueTrigger.cs
### EnemyController.cs
- Functions of enemy characters
- Controls enemy AI, 
### EnemyDummyController.cs
### Fading.cs
### fireDinoController.cs
### flameShot.cs
### GameManager.cs
### health.cs
### HomingShot.cs
### OptionsBehaviour.cs
- Functions of settings menu in pause menu: resolution change, full screen, and volume.
- FR025, FR026 Player can pause game to modify settings.

### PauseScript.cs
- Pause trigger and time scale functions to pause game and activate pause menu in levels.
- FR015, FR016 Must be able to pause and unpause game.
- FR022 able to return to main menu

### playerCanvas.cs
- Holder for player stat UI objects
- FR006, FR007, FR008, FR009, FR010 Must be able to see character status accurately in game

### PlayerController.cs
- Main script for functions regarding the player controlled character/avatar
- Contains function for taking input of keys and controlling character actions.
- Contains function for adjusting character stat upon interacting with items, enemies, or hazards
- Contains functions for controlling character animation.
- FR001, FR002, FR003, FR004, FR005, FR011, FR012, FR013, FR014, FR021, FR035

### RelativePositioning.cs

### RepairKit.cs
- Repair kit as an item
- contains collision detection function
- FR005, FR008, FR009, FR010

### repairTrigger.cs
- Repair kit as an item in shop menu
- Contains cost collision detection
- FR005, FR008, FR009, FR010

### RollingController.cs
### RollingDudeSpawnner.cs
### Shoot.cs
### ShopManager.cs
### shopTrigger.cs
### SoundManagerScript.cs
### Spike.cs
### sowrdTrigger.cs 
