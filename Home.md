Welcome to the Mech-Apex Zero wiki!

## **How To Run V&V tests (Unit Test)** 
1. Clone this repository to your local machine.
2. Open Unity and on the launch screen navigate to 'In the Cloud'.
2. Open 'Chicken and Sausage Capstone Project'.
3. Navigate to the 'Project' Tab and click 'All Scripts'.
4. Open Any script that ends with the keyword Tests e.g 'BaseEnemyTests.cs'.
5. This will open the file in MonoDevelop.
6. Press the play button on the top left to compile all files. 
7. On the top menu click 'Run' and click the last item 'Run All Tests'.
8. If by any chance that item is greyed out in the 'BaseEnemyTests.cs', or any test file, make a small change (e.g put a whitespace) and save the file. This should allow you to run the tests now.

## Tests and Requirements.
We are grouping our tests using which component they are testing. We have a player component, an enemy component, a menu component and game state component. 

* ## Enemy Component 
### Scripts: BaseEnemy.cs, RobotEnemy.cs
### Test File: BaseEnemyTests.cs
### Attached Scene: RobotEnemy.unity
* **Test 1**: EnemyTakesDamage_PositiveAmount_HealthUpdated()

Derived from FR0012, FR0013, FR0014 because the player must be able to damage the enemy and the enemy should lose health when its hit.

* **Test 2**: EnemyHasBaseArmorRating_TakesPositiveDamage_ShouldOnlyTakeHalfTheAmountOfDamageDealt() 

Derived from FR0030. The player will feel more challenged as they progress in the game, while compensating for them having better gear (so they don't kill end game bosses to easily.)

* **Test 3**: PlayerAppearsOnScreen_EnemyShouldSuccessfullyFindThemOnScreen()

Derived from FR0029. Enemies trying to kill the players avatar will provide a fun challenge to the player. 

* **Test 4**: PlayerAppearsOnScreen_EnemyShouldStartUsingBasicAttack()

Derived from FR0029, FR0020, FR0021, FR0036, and FR0037. In order for the player's avatar to die or damaged the enemy has to attack them.

* **Test 5**: EnemyFallsBelow30PercentHP_StartUsingSpecialAttack() 

Derived from FR0029, FR0020, FR0021, FR0036, and FR0037. In order for the player's avatar to die or damaged the enemy has to attack them and adding a special attack makes the combat more thrilling. 

* **Test 6**: PlayerReachesCertainArea_ShouldSpawnEnemy()

Derived from FR0018. 

* **Test 7**: EnemyReaches0HP_ShouldShowDeathAnimation()

Derived from FR0030 and FR0031. Death animations are crucial feedback to the player for them to know that an enemy has been defeated.

* **Test 8**: EnemyReaches0HP_ShouldDropScrap_IfThereIsAChance()

Derived from FR0031 and FR0032. Rewarding a player for defeating an enemy is a good way to keep them interested. 

* **Test 9**: RobotEnemyShouldFireProjectileEverySecond()

Derived from FR0029. This was to test how the pattern of a robot enemy should look like when they are attacking a player's avatar.

* **Test 10**: enemySpawnTesting()

Derived from FR0026. This was to test if the enemies can spawn so that they will try to attack the player.

* ## Player Component 
### Scripts: Player.cs, PlayerController.cs, Controller.cs
### Test File: PlayerTest.cs, ControllerTest.cs
### Attached Scene: Level1.unity

* **Test 11**: PlayerTakesDamage_PositiveAmount_HealthUpdated()

Derived from FR015, FR020, and FR021. This was to test if Player health will be updated correctly when player takes damage.

* **Test 12**: PlayerTakesFatalDamage_isPlayerDeadBoolSetToTrue()

Derived from FR026. This was to test if the player takes damage that results in health being 0, the player will be set to dead.

* **Test 13**: PlayerTakesDamage_NegativeAmount_HealthShouldNotUpdate()

Derive from FR015, FR020, and FR021. This was to test if Player health will not update if damage values are not valid.

* **Test 14**: 
PlayerTakesDamage_PostitiveAmount_GreaterThanCurrentHealth_HealthShouldNotGoBelow0()

Derive from FR015, FR020, and FR021. This was to test if player health will force update to 0 if the damage will result in a health below 0.

* **Test 15**:  PlayerPicksUpNewWeapon_EquipPickpedUpWeapon()

Derive from FR005, FR007, FR010, and FR027.  This was to test if player equips the same weapon that was picked up.

* **Test 16**: PlayerInteractsWithItem_GiveFeedback_ApplyItemsModifiers()

Derive from FR005, FR007, FR010, and FR027. This was to test if player interacts with a certain item, feedback and item effects are produced.

* **Test 17**: PlayerDrinksHealthPotion_AlreadyAtMaxHealth_HealthShouldNotGoAboveMax()

Derive from FR005, FR007, FR010, and FR027. This was to test if player use item that recover health while at max health, the health should stay at maximum value.

* **Test 18**: PlayerDrinksHealthPotion_IncreasePlayerHealthBySetAmount()

Derive from FR005, FR007, FR010, and FR027. This was to test if player use item that recover health while at low health, the health should increase by amount set by item.

* **Test 19**: PlayerPressesButtonToViewPlayerStatus_ShowPlayerStatus()

Derive from FR006, FR007, and FR008. This was to test if Player can view status menu when button is pressed.

* **Test 20**: PlayerPressesButtonToViewItems_ShowItemsScreen()
Derived from FR006, FR007, and FR008. This was to test if Player can view item menu when button is pressed.

* **Test 21**: PlayerPressesButtonToPerformRangedAttack_PerformRangedAttack()

Derived from  FR 0013. This was to test if Player can perform ranged attack when the button is pressed.

* **Test 22**:PlayerPressesButtonsToPerformComboAttack_PerformComboAttack()

Derived from FR 0014. This was to test if Player can perform combination attack when the series of button is pressed.

* **Test 23**: PlayerReaches0HP_ShowDeathAnimation()

Derived from FR021, FR020

***Test24**:PlayerPressesButtonToInteractWithGundamGear_ShowAppropraiteAnimation_AssocatiatedWithInteraction()

Derived from FR005, FR007, FR010, and FR027.

* **Test 25**:AddPlayerHorizontalMovement() 

Derived from FR001, FR002. The player should be able to move in either direction on the x axis

* **Test 26**: AddPlayerHorizontalMovementBoundaryTest()

Derived from FR001, FR002. 

* **Test 27**:AddPlayerHorizontalMovementSpeedLimitTest()

Derived from FR001, FR002. This tests if the player is within the speed limit

* **Test 28**:AddPlayerHorizontalMovementOverSpeedLimitTest()

Derived from FR001, FR002. This tests if the player is over the speed limit
 
* **Test 29**:AddPlayerHorizontalMovementSpeedLimitBoundaryTest()

Derived from FR001, FR002. This tests if overflow affects the results 

* **Test 30**:PlayerFlipInitiate()

Derived from FR001, FR002. The player should be able to flip the direction his character is facing

* **Test 31**:characterJumpInitiate()

Derived from FR003. This will test if the player can jump

* **Test 32**:dashTest()

Derived from FR007. This will test if the player can dash 

* **Test 33**:checkIfDoubleAttack()

Derived from FR022 FR014. This will test if the player can double attack

* **Test 34**:isDead(). This will test if the player is dead

Derived from FR021, FR020

* **Test 35**:boostJump()

Derived from FR008 FR003. This will test if the player can boost jump

* **Test 36**:canTripleAtk()

Derived from FR006 FR014. This will test if the player can triple attack

* **Test 37**:isCombo()

Derived from FR014

* ## ItemMenu
### Scripts: ItemMenu.cs
### Test File: ItemMenuTest.cs
### Attached Scene: N/A

* **Test 38**: ItemMenu_open()

Derived from FR008. In order to view the item menu.

* **Test 39**: ItemMenu_close()

Derived from FR008. In order to close the item menu

* **Test 40**: showItems_on()

Derived from FR008 and FR009. This was to test if the player can highlight the item and check the details of the item.

* **Test 41**: showItems_off()

Derived from FR008 and FR009. This was to test if the player close the details page of the item.

* **Test 42**: ItemMenuPressed_ShowGearStatus()

Derived from FR007. In order to display gear status.

* **Test 43**: ItemMenuPressed_ShowAvatarStatus()

Derived from FR006. In order to display avatar’s status.


## **How To Run V&V tests (Unit Test)** 
Game must be tested using the unity play game function. 
1. Double click Level1.unity in Assets/Scenes/ to load scene.
2. Click play button of Unity client to play scenario
3. Click play button again to exit scenario.
4. Repeat 2 and 3 to rest scenario for other tests.
