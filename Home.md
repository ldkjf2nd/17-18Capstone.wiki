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

## Enemy Component 
### Scripts: BaseEnemy.cs, RobotEnemy.cs
### Test File: BaseEnemyTests.cs
* **Test 1**: EnemyTakesDamage_PositiveAmount_HealthUpdated()

This test is derived from FR0012, FR0013, FR0014 because the player must be able to damage the enemy and the enemy should lose health when its hit.


