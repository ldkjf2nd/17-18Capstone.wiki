### This page is the road map for the implementation of the project that displays the relevance between code and requrements.

### Asset Locations:
- Animatino Clips & controllers: Assets/Animations. Animations for specific characters within respective folders.
- Music: Assets/Music. Music used for background music of menus and levels.
- Prefabs: Assets/Prefabs. Containing sub folders of Characters, Effects, Environment, Essentials, Hazards, Items, Shots, Text, UI. Each containing prefabs of respective types.
- Scenes: Asset/Scenes. Containing sub folders of Levels, Menu, Trial, Tutorial, each containing scenes for respective purpose. (Trial for testing new mechanics before implementation.)
- Scripts: Asset/Scripts. Contains scripts used by objects.
- Sound Effects: Asset/SoundEffects. Contains sound affects of character interactions and UI.
- Sprites: Asset/Sprites. Contains sprite sheets to be used for this project.
- Textures: Asset/Textures. Contains texture files for UI.


### Health.cs
- Keep track of the health value. Remove health when damaged, add health when using healing items.
- FR009 System must be able to calculate and display avatar's current attributes modified by the used items.
- F014, FR019 System must be able to calculate the damage from enemies and obstacles.

### BossTrigger.cs
- Detects player's position and Boss position. Check if the entrance door is open or not, play the dialogues and etc.

### BossEntranceTrigger.cs
- This script is attached to the first door in the boss walkway it creates a respawn point and silences the background music in the script.

### BossDoor.cs
- This script opens a regular door within the level and creates a re spawn point.

### ArmourTrigger.cs
- Armour upgrade as an item
- contains collision detection function
- FR005, FR008, FR009, FR010

### cameraScript.cs
- Script for camera movement and offset.

### DialogueManager.cs
-Manages all dialogue within the game 
### DialogueTrigger.cs
-A script attached to object to start dialogues 
### EnemyController.cs
- Functions of enemy characters
- Controls enemy AI, 

### fireDinoController.cs
- Main script regarding the behaviour of "fireDino" boss
- Contains move patterns, hitbox/collision detection, animation control of the enemy.
- FR017, FR019, FR021, FR028, FR030, FR031, FR032, FR035, FR036

### flameShot.cs
- Functions of collision detection and behaviour of "flameShot" projectile attack of "fireDino" boss.

### GameManager.cs
- Main controller of player character functions, camera, UI canvas, and sound manager
- Holds separate abstract components under one object.
- Contains functions for activation of player control, player death, player revive, etc.

### HomingShot.cs
-A script attached to one any projectile that will follow the player's position.
-Fire Dino when attached to the wall shoots projectiles that require it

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

### RepairKit.cs
- Repair kit as an item
- contains collision detection function
- FR005, FR008, FR009, FR010

### repairTrigger.cs
- Repair kit as an item in shop menu
- Contains cost collision detection
- FR005, FR008, FR009, FR010

### RollingController.cs
- Functions for AI of Rolling enemy

### RollingDudeSpawnner.cs
- Functions for the spawn source of Rolling enemy

### Shoot.cs
- Functions for instantiating bullets for ranged attacks
- Contains prefab instantiating offsets, and destruction of prefab
- FR012 Perform ranged attacks

### ShopManager.cs
- Functions for the shop UI and menu items
- Controls the transition of panels in shop UI
- FR005 After picking up an item ensure that the attributes that the items modify are accurate.

### shopTrigger.cs
- Activation trigger for shop UI. Activates when player's distance to the shop is within threshold.
- FR008 The player is able to view the item's so they can purchase.

### SoundManagerScript.cs
- Script for controlling the playing of in game sounds.
- Controls the playback of different sound effects from actions and interactions.
- Controls the transition of different sound tracks between each scene.

### Spike.cs
- Functions of collision detection and behaviour of spike environmental hazard

### swordTrigger.cs 
- Attack upgrade as an item
- contains collision detection function
- FR005, FR008, FR009, FR010