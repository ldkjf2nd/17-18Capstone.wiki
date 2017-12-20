## Dialogue Manager
* has all functions related to dialogue
* It allows us to easily create dialogue triggers and start conversations

We use a Queue of strings for sentences over other data structures such as an array,list,stack or sets because we want to be able to have FIFO paradigm, which is perfect for dialogue because dialogue is always sequenced chronologically. 

we created our own object Dialogue which will contain a public name and public array of sentences. This is beneficial to us because it allows us to use Unity's UI to create new Dialogues and Dialogues Triggers quickly. The name and sentences are public so we can set them using Unity's UI.

Our StartDialogue (Dialogue dialogue) passes in a Dialogue because it allows  us to start a dialogue simply by passing in a dialogue. It is a public function so all other scripts can start a Dialogue by calling startDialogue




## SoundManagerScript
* has all sound and bgm files stored in a array 
* Allows us to not have to attach the same sounds to every object and many different objects can access the same sounds 

## Game Manager 
* controls levels and re-spawn point 
* Allows us to update, change variables easily and take away player control
## PlayerController
* controls GW
 
## EnemyController
* controls GE
## fireDinoController
* controls mattrex
## RollingDudeController 
* controls rolling dude