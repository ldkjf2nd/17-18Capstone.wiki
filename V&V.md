Welcome to the Mech-Apex Zero wiki!

## **How To Run V&V tests (Unit Test)** 
1. Clone this repository to your local machine.
2. Open Unity and on the launch screen navigate to 'In the Cloud'.
2. Open 'Chicken and Sausage Capstone Project'.
3. Open up Test Runner using Windows-> Test-runner 
4. Within Test Runner select EditMode and click Run All.

## Tests and Requirements.
The tests that have been created are to verify the correctness and behaviours of our program with regards to the requirement document. We are grouping our tests using which component they are testing. We have a player component, an enemy component and a menu component. 

* ## Enemy Component 
### Scripts: BaseEnemy.cs, RobotEnemy.cs
### Test File: BaseEnemyTests.cs
### Attached Scene: RobotEnemy.unity

* **Test 1**: EnemyTakesDamage_PositiveAmount_HealthUpdated()

Derived from FR0012, FR0013, FR0014 because the player must be able to damage the enemy and the enemy should lose health when it is hit.

* **Test 2**: EnemyHasBaseArmorRating_TakesPositiveDamage_ShouldOnlyTakeHalfTheAmountOfDamageDealt() 

Derived from FR0030. The player will feel more challenged as they progress in the game, while compensating for them having better gear (so they don't kill end game bosses to easily.)

* **Test 3**: PlayerAppearsOnScreen_EnemyShouldSuccessfullyFindThemOnScreen()

Derived from FR0029. Enemies trying to kill the players avatar will provide a fun challenge to the player. 

* **Test 4**: PlayerAppearsOnScreen_EnemyShouldStartUsingBasicAttack()

Derived from FR0029, FR0020, FR0021, FR0036, and FR0037. In order for the player's avatar to die or damaged the enemy has to attack them.

* **Test 5**: EnemyFallsBelow30PercentHP_StartUsingSpecialAttack() 

Derived from FR0029, FR0020, FR0021, FR0036, and FR0037. In order for the player's avatar to die or damaged the enemy has to attack them and adding a special attack makes the combat more thrilling. 

* **Test 6**: PlayerReachesCertainArea_ShouldSpawnEnemy()

Derived from FR0018. Enemies are spawned within player's avatar vision range.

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

Derived from FR015, FR0020, and FR021. This was to test if Player health will be updated correctly when the player takes damage.

* **Test 12**: PlayerTakesFatalDamage_isPlayerDeadBoolSetToTrue()

Derived from FR0026. This was to test if the player takes damage that results in health being 0, the player's avatar will be set to die.

* **Test 13**: PlayerTakesDamage_NegativeAmount_HealthShouldNotUpdate()

Derive from FR0015, FR0020, and FR0021. This was to test if Player health will not update if damage values are not valid.

* **Test 14**: 
PlayerTakesDamage_PostitiveAmount_GreaterThanCurrentHealth_HealthShouldNotGoBelow0()

Derive from FR0015, FR0020, and FR0021. This was to test if player health will force an update to 0 if the damage will result in a health below 0.

* **Test 15**:  PlayerPicksUpNewWeapon_EquipPickpedUpWeapon()

Derive from FR005, FR007, FR010, and FR0027.  This was to test if the player equips the same weapon that was picked up.

* **Test 16**: PlayerInteractsWithItem_GiveFeedback_ApplyItemsModifiers()

Derive from FR005, FR007, FR010, and FR027. This was to test if player interacts with a certain item, feedback and item effects are produced.

* **Test 17**: PlayerDrinksHealthPotion_AlreadyAtMaxHealth_HealthShouldNotGoAboveMax()

Derive from FR005, FR007, FR010, and FR027. This was to test if the player uses item that recovers health while at max health, the health should stay at the maximum value.

* **Test 18**: PlayerDrinksHealthPotion_IncreasePlayerHealthBySetAmount()

Derive from FR005, FR007, FR010, and FR027. This was to test if the player uses item that recovers health while at low health, the health should increase by the amount set by item.

* **Test 19**: PlayerPressesButtonToViewPlayerStatus_ShowPlayerStatus()

Derive from FR006, FR007, and FR008. This was to test if Player can view status menu when the button is pressed.

* **Test 20**: PlayerPressesButtonToViewItems_ShowItemsScreen()
Derived from FR006, FR007, and FR008. This was to test if Player can view item menu when the button is pressed.

* **Test 21**: PlayerPressesButtonToPerformRangedAttack_PerformRangedAttack()

Derived from  FR 0013. This was to test if Player can perform ranged attack when the button is pressed.

* **Test 22**:PlayerPressesButtonsToPerformComboAttack_PerformComboAttack()

Derived from FR 0014. This was to test if Player can perform combination attack when the series of the button is pressed.

* **Test 23**: PlayerReaches0HP_ShowDeathAnimation()

Derived from FR0021, FR0020. Death animation is played when avatar's health reaches to 0.

***Test24**:PlayerPressesButtonToInteractWithGundamGear_ShowAppropraiteAnimation_AssocatiatedWithInteraction()

Derived from FR0005, FR0007, FR0010, and FR0027. The player should be able to purchase store item when performing a jump in the game.

* **Test 25**:AddPlayerHorizontalMovement() 

Derived from FR0001, FR0002. The player should be able to move in either direction on the x-axis.

* **Test 26**: AddPlayerHorizontalMovementBoundaryTest()

Derived from FR0001, FR0002. The player should not be able to move out of the boundary (level wall).

* **Test 27**:AddPlayerHorizontalMovementSpeedLimitTest()

Derived from FR0001, FR0002. This tests if the player is within the speed limit

* **Test 28**:AddPlayerHorizontalMovementOverSpeedLimitTest()

Derived from FR0001, FR0002. This tests if the player is over the speed limit
 
* **Test 29**:AddPlayerHorizontalMovementSpeedLimitBoundaryTest()

Derived from FR0001, FR0002. This tests if overflow affects the results 

* **Test 30**:PlayerFlipInitiate()

Derived from FR0001, FR0002. The player should be able to flip the direction his character is facing

* **Test 31**:characterJumpInitiate()

Derived from FR0003. This will test if the player can jump

* **Test 32**:dashTest()

Derived from FR0007. This will test if the player can dash 

* **Test 33**:checkIfDoubleAttack()

Derived from FR0022 FR0014. This will test if the player can double attack

* **Test 34**:isDead(). 

Derived from FR0021, FR0020, FR0035, FR0036. This will test if the player is dead

* **Test 35**:boostJump()

Derived from FR0008, FR0003. This will test if the player can boost jump

* **Test 36**:canTripleAtk()

Derived from FR0006 FR0014. This will test if the player can triple attack

* **Test 37**:isCombo()

Derived from FR0014. This will calculate the damage for enemies according to the player's selected attack performed.

* **Test 38**:playerAttackTest()
Derived from FR0011. This will test if the player can perform melee attack

* **Test 39**:rangeAttackTest()
Derived from FR0012. This will test if the player can perform ranged attack

* **Test 40**:useItemTest()
Derived from FR0005, FR0009, FR0010. This will test if the player can interact with items.

* ## Item Component
### Scripts: ItemMenu.cs
### Test File: ItemMenuTest.cs
### Attached Scene: N/A

* **Test 41**: ItemMenu_open()

Derived from FR0008. In order to view the item menu.

* **Test 42**: ItemMenu_close()

Derived from FR0008. In order to close the item menu

* **Test 43**: showItems_on()

Derived from FR0008 and FR009. This was to test if the player can highlight the item and check the details of the item.

* **Test 44**: showItems_off()

Derived from FR0008 and FR0009. This was to test if the player closes the details page of the item.

* **Test 45**: ItemMenuPressed_ShowGearStatus()

Derived from FR0007. In order to display gear status.

* **Test 46**: ItemMenuPressed_ShowAvatarStatus()

Derived from FR0006. In order to display avatar’s status.

* ## Enemy Component
### Scripts: EnemyController.cs
### Test File: EnemyControllerTest.cs
### Attached Scene: N/A

* **Test 47**: flipTest()

Derived from FR0028. Test to display change of orientation when horizontal direction changes.

* **Test 48**: enemyMoveRightTest()

Derived from FR0028. Test to move the position of the enemy(positive x-direction).

* **Test 49**: enemyMoveLeftTest()

Derived from FR0028. Test to move the position of the enemy(negative x-direction).

* **Test 50**: deathTest()

Derived from FR0030, FR0031, FR0032, FR0033. Test enemy death.

* **Test 51**: OnColissionEnter2DTest()

Derived from FR0028, FR0030, FR0031. Test for collision property with the player.

* **Test 52**: waitForHitstunTest()

Derived from FR0028, FR0030, FR0031. Test for hit property against the player.

* **Test 53**: waitForHitstunLTest()

Derived from FR0028, FR0030, FR0031. Test for hit property against the player.

* **Test 54**: AttackTest()

Derived from FR0028. Test for attack player.

* ## Other Unit Testing Components
### Scripts: ApplicationManager.cs, ArmourTrigger.cs, AttackDetection.cs, BossDoor.cs, BossTrigger.cs, cameraScript.cs, Controller.cs, DeathTrigger.cs, DialogueManager.cs
### Test File: LogicTest.cs
### Attached Scene: N/A

* **Test 55**: quit() (test of ApplicationManager.Quit())

Derived from FR0025. Test for method to close application.

* **Test 56**: AmrOTE2DTest() (ArmourTrigger.OnTriggerEnter2D())

Derived from FR0005, FR0008, FR0009, FR0010. Test for method of interacting with items.

* **Test 57**: Att0TE2DTest() (AttackDetection.OnTriggerEnter2D())

Derived from FR0028. Test for raising flag when attacking.

* **Test 58**: BDFixedUpdateTest() (BossDoor.FixedUpdate())

Derived from FR0028, FR0030, FR0031, FR0032. Test update method for boss door.

* **Test 59**: BDOnCollisionEnter2DTest() (BossDoor.OnCollisionEnter2D())

Derived from FR0028, FR0030, FR0031, FR0032. Test for detection method if the player is at boss door.

* **Test 60**: BTFixedUpdateTest() (BossTrigger.FixedUpdateTest())

Derived from FR0028, FR0030, FR0031, FR0032. Test for boss fight trigger method.

* **Test 61**: cSLateUpdateTest() (cameraScript.LateUpdateTest())

Test for camera position updates.

* **Test 62**: DTOTE2DTest() (DeathTrigger.OnTriggerEnter2D())

Derived from FR0028. Test for death trigger.

* **Test 63**: DialogueManagerTest() (DialogueManager.UpDate())

Test for dialogue story display methods.

## **How To Run V&V tests (Scenario Tests)** 
Game must be tested using the unity play game function. 
1. Double click Level1.unity in Assets/Scenes/ to load scene.
2. Click play button of Unity client to play scenario
3. Click play button again to exit scenario.
4. Repeat 2 and 3 to rest scenario for other tests.

Note: Please expect scenario tests are expected to fail due we are not able to inherit behaviours from MonoBehaviour. 

* **STest1**: Menu navigation Test
Derived from FR0012, FR0013, FR0014 to test the in-game functionality of the menus.

Play scenario in unity, press ESC key to open pause menu. 
Click on item menu to view items. 
Click back menu to pause menu. 
Click status menu to view status.
Return to pause, hit ESC key again to unpause.
(Expect Fail, Not implemented)

* **STest2**: Main Menu Navigation Test
Derived from FR0012, FR0013, FR0014, FR0016, FR0017 to test the in game functionality of the menus.

Play scenario in unity, press ESC key to open pause menu. 
Click return to main menu to transition to main menu.
(Expect Fail, Not implemented)

* **STest3**: Main Menu Exit Game Test
Derived from FR0023 to test the function of Exit Games.

Play scenario in unity, press ESC key to open pause menu. 
Click return to main menu to transition to main menu.
Click Exit Game to terminate session.
(Expect Fail, Not implemented)

* **STest4**: Player Movement Test
Derived from FR0001, FR0002 to test the player’s horizontal movement.

Play scenario in unity.
Press A and D key, or Left and Right key to move in the left or right direction respectively. 
Observe the player avatar move positions on the screen in response to the directional input.
Observe the avatar animation and facing direction changes while moving.

* **STest5**: Player Jump Test
Derived from FR0003, FR0004 to test the player’s jump.

Play scenario in unity.
Press Spacebar to jump.
Observe that the avatar moves upward.
Observe that the avatar slowly falls back down.
Observe the avatar animation changes accordingly from idle.

* **STest6**: Player Free Motion Test
Derived from FR0001, FR0002, FR0003, FR0004 to test the player’s movement and ensure that different movement systems work properly together.

Play Scenario in unity.
Press Spacebar to jump.
Press any combination of direction keys and spacebar.
Observe that the avatar does animation remains as jump while in air. (Fail, constraint not implemented)
Observes that the avatar can change facing direction and position while in air.

* **STest7**: Player Melee Attack Test
Derived from FR0012, FR0014 to test the player attack capabilities.

Play Scenario in unity.
Press left mouse button(control subject to change) and observe the attack animation.
Press left mouse button in three quick succession and observe basic combination attack. (Expect fail, not implemented)

* **STest8**: Player Ranged Attack Test
Derived from FR0013 to test the player attack capabilities.

Play Scenario in unity.
Press right mouse button(control subject to change) and observe the attack animation.
(Expect fail, not implemented)

* **STest9**: Player Level Test
Derived from FR0018, FR0019, FR0024, FR0025 to test the player can play a game level.

Play Scenario in unity.
Progress the level by heading towards the right.
Defeat enemies.
Defeat the boss by the end of level.
Observe level complete.
Observe loading new level.
(Expect fail, not implemented)

* **STest10**: Player Level Test
Derived from FR0018, FR0019 to test the player can play a game level.

Play Scenario in unity.
Enter the main menu. (not implemented)
Click select level.
Choose any available level and complete.
(Expect fail, not implemented)


* **STest11**: EnemyTakesDamage_PositiveAmount_HealthUpdated()


Derived from FR0014, FR0019. The system is able to calculate the damage and updates the health accordingly. Expect pass. 

* **STest12**: Character_Health_recovery()

Derived from FR005. The health recovery item is used when key 'Q' is pressed. Expect pass. 

* **STest13**: Character_Fire_Bullet()

Derived from FR0012. The player performs a ranged attack (fires bullet) when key 'O' is pressed. Expect pass. 

* **STest14**: Character_Combo_Attack()

Derived from FR0013. The player performs selected combo attack accordingly. 

* **STest15**: Character_Flip()

Derived from FR001, FR002. The avatar's sprite is flipped facing different directions. 

* **STest16**: Character_Walk_Right_Facing_Right()

Derived from FR001, FR002. The avatar's sprite is facing different right towards right directions. 

* **STest17**: Character_Walk_Left_Facing_Right() 

Derived from FR001, FR002.The avatar's sprite is facing different right towards right directions. Expect fail. 

* **STest18**:  Character_Walk_Right_Facing_Left()

Derived from FR001, FR002.The avatar's sprite is facing different left towards right directions. Expect fail. 

* **STest19**:  Character_Walk_Left_Facing_left() 

Derived from FR001, FR002. The avatar's sprite is facing different left towards right directions.

* **STest20**:  Character_Jump()

Derived from FR003. The player's avatar is jumped when key 'space' is pressed.

* **STest21**: walkPlayer_Test() 

Derived from FR001, FR002. The player is being able to walk right and left pressing' and 'a' accordingly.

* **STest22**:  death_Test() 

Derived from FR006, FR028, FR030, FR031, FR035, FR036. The player's death animation is being played when health reaches 0.

* **STest23**:   waitForHitstun_Test()

Derived from FR0035, FR0036. The player’s avatar performs hit animation when they get hit by enemies attacks.

* **STest24**:  doubleDashRight_Test()

Derived from FR007. The player performs dashing facing right when key 'd' is pressed twice simultaneously

* **STest25**:  doubleDashLeft_Test()

Derived from FR007. The player performs dashing facing left when key 'a' is pressed twice simultaneously
