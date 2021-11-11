# November 10, 2021

## Team Progress

The beginning of last week started with us planning the second and third levels of our game, as well as other features that we would add for the beta code. This included the design and attack pattern of new enemies and the layout/generation of the chambers that will be found in the penultimate and final level.

## My Contributions

Last week started with me coming up with the attack patterns and properties for the enemies found in the second level. The list is as follows:

* Corn: Lays kernels on the ground that explode and deal damage when stepped on, run away from the player
* Pea Pod: Moves towards the player and deals contact damage, spawns a swarm of peas once killed
* Pea: Moves towards the player and deals contact damage, has high speed and low health
* Tomato: Runs towards the player, once they are close enough, they will leap at the player and explode

![corn](https://cdn.discordapp.com/attachments/643930861414121507/908152702599577620/s2_corn_1.png)

Along with the design, I also made miscellaneous changes and additions to our game such as:

* Adding menu that displays the items the player currently has, and their effects
* Implementing some of the feedback we got from playtesters, such as:
  * Made it possible to attack while rolling
  * Coins can now be picked up using weapons
* Added some more items
* Wrote code and state machines for new enemies such as corn, pea pods, and peas

## Reflection

I made a very important realization this week, which I should have made a long time ago. It was that enemies could be implemented without explicitly having animations for them. As a result, I have been working hard at creating the state machines and code for the enemies, so we can add the animations once they are finished. Before, I thought that I needed the animations in order to start work on an enemy, which led to an unnecessary amount of waiting. With this in mind, I believe this will be an incredible boost to our team's throughput in terms of work done, and puts us in an even better position.