## Dialogue Manager
* has all functions related to dialogue
* It allows us to easily create dialogue triggers and start conversations

We use a Queue of strings for sentences over other data structures such as an array,list,stack or sets because we want to be able to have the FIFO paradigm, which is perfect for dialogue because dialogue is always sequenced chronologically. 

we created our own object Dialogue which will contain a public name and public array of sentences. This is beneficial to us because it allows us to use Unity's UI to create new Dialogues and Dialogues Triggers quickly. The name and sentences are public so we can set them using Unity's UI.

Our StartDialogue (Dialogue dialogue) passes in a Dialogue because it allows  us to start a dialogue simply by passing in a dialogue. It is a public function so all other scripts can start a Dialogue by calling startDialogue

## Sound Manager
* has a public array of sounds and array of bgm which allow us to use unity's UI to drag and drop sound and bgm music. It also allows adding and removing sounds easy. You don't have to edit your script and constantly change array sizes and setting a sound clip to a index within an array
* Allows us to not have to attach the same sounds to every object and many different objects can access the same sounds. 
*we use switch/case statements because it allows us to setup a soundboard so we don't have to pass in a sound clip but rather a string which lets us play the sound we want. This lets us not have to remember the Array index for sounds and to have all the sounds clips already attached to the script.

## Game Manager 
* controls levels and re-spawn point 
* Allows us to update, change variables easily and take away player control
* we make level, live, rKits and scrap static variables because their can only be one value of these variables. It saves us time and lines from having to get and set it from other scripts.
* We have all the in-game resources here so they can be accessed by all other classes and it's obvious where these resources are located. For instance, we could have included it in the player controller or enemy controller but after not working on the project for a long time it is not obvious that the resources would be in the player controller.

## PlayerController
* controls GW

I'll be honest there are some questionable design choices in here, this was the first script written and I've gotten much better since then. Our code here at the beginning was a lot cleaner but for unit testing we hacked our code and created many easily to read functions. The advantage here is ease of reading and debugging. I'm aware that you shouldn't have frame rate dependent physics and you should have all physic's related activity within fixed update. In order to negate and physics bugs the frame rate is capped at 60. The game doesn't have high cpu cost so constant 60 is likely. The upside to this is it makes debugging code a lot easier and we don't have to synchronize the the game frames and physics frames. However next time, I would not implement it this way and I would use less void functions so I can reuse code. 	

We use co-routines when we need to delay or when there are things that take time.

Most of the Controllers are very similar to this so I won't go in detail with the others.

I will re-implement/refactor many features. Next time I would create a object Character which will have all the public variables associated to a character (jumpForce, moveForce, Health) and their utility functions. The controller will than  create an instance of a character. So I don't have to duplicate code within the other controllers. 

## fireDinoController
* controls mattrex
each of his attacks are a co-routine because we require synchronization. 
We use an array to synchronize his moves and because order in this case matters. It allows us to loop through all his moves.

If I could change things now I would have probably used a switch/case for choosing moves so I can have one function choose move, there by only having one if statement within update. When going through I thought I would have multiple conditions for attack such as jumping and attacking therefore I had a separate Boolean for each attack, next time, I will only use one Boolean for inAction. I realized now that their are animations for each move so concurrent conditions aren't likely.


## Shop Manager
*allows any script to buy an Item by passing it the Object Item and calling buyItem(). 
*An item contains  a string name, int cost, string type, model and text. 
*this allows us to easily create new item triggers all which will use buyItem(). 
* very scalable 