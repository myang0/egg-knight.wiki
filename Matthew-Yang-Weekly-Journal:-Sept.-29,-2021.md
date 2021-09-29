# September 29, 2021

## Team Progress

With the bulk of our mechanics more refined now, our team started to work on the GDD. This allowed us to expand on elements of our game we haven't touched on yet, including the core loop, smart depth, gameplay modes, interaction model, etc. Additionally, we were able to further develop visual aspects of our game, including special rooms the player would encounter during their playthroughs.

## My Contributions

In the last week, I continued to develop elements of our game. The main focus was on the enemies that the player would encounter on the first level of the game. Since our nearest goal is to have the first level playable, that is why we decided to flesh out just the enemies on that level. I focused on the behaviour, attacks, and properties of the enemies. For example, the strawberry, which stands still, fires 8 seed projectiles in cardinal and ordinal directions (1 per direction) at regular intervals, and is weak to piercing damage (fork class of weapons). Coming up with ideas for the boss, Brigand Broccoli, was more complicated, due to it having a wider arsenal of attacks at its disposal. Ultimately, I came up with the following list for its attacks:
* Slowly walks towards the player while swinging its swords in horizontal directions, one after the other
* Great Slash - If the player is within short distance, charges up briefly before slashing sword with a wide arc, in the direction of the player
* Cyclone Slash - rapidly spins sword around, while moving towards the player at a moderate speed (similar to the base speed of Sir Loin)
* Parry - assume a defensive position for a couple of seconds, the first attack to hit Brigand Broccoli during this time will have its damage blocked, while he uses an attack similar to Great Slash (but instant). Ranged attacks that are parried (such as yolk projectiles) will be reflected
* Boomerang Blade - throw a high-range spinning sword at player, which will return to Brigand Broccoli like a boomerang. Higher chance of being performed if player is within a greater distance

![boss.png](https://cdn.discordapp.com/attachments/643930861414121507/892676753917624360/image1.png)

## Reflection

The past week was another productive week for our group. With our GDD now complete and all the mechanics needed to create the first level, we are ready to finally begin the development of our game. Seeing that we did a great job of planning our game elements, I am confident that we will begin development with a strong sense of creative direction that will help us a lot in the long run. The challenges we face from now on will most likely be more technical, as we dive into the code of our game. I have looked into a few technical aspects such as how animations would be implemented, which hopefully mitigates some risks. A concern I now have is regarding the quality of the code that we will produce. Seeing as this would be a project that we work on for the rest of the semester, poor code may slow development to a crawl later on. Some more planning revolving around class design may be needed to ensure this quality.