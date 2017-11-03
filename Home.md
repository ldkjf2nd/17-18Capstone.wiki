Welcome to the Mech-Apex Zero wiki!

## **How To Run V&V tests.** 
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
We are grouping our tests using which component they are testing. We have a player component, an enemy component, an menu component and game state component. 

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

 