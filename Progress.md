## 2020

### September 1
![](https://i.imgur.com/kUNR7vj.gif)
![](https://i.imgur.com/ZLxNSOS.png)


Second attempt at dungeon generation. For this version, we wanted to explore what our game would look and feel like if we used an open world approach to world generation rather than a room-by-room dungeon layout. This method of generation uses "chunks" which are large empty boxes filled with spawn points where random structures can spawn. First, the world is filled with large structures such as houses in order to prevent overlap with smaller, less important structures. After all large structures are randomly spawned, more decorative structures like trees or rocks are scattered across the map. Every spawn point also has a collider surrounding it which detects if a structure has already been placed over it to prevent structures from overlapping the same space.


### August 26
![](https://i.imgur.com/2obCdv1.gif)


First attempt at dungeon generation. This generation uses a 2D array to represent the dungeon, with each cell representing a room. At start, all cells are marked as filled, which means that they are just walls. A random cell is chosen to be the starting room, and the player is placed in it. The drunken walker method is then used to create the rooms. A "drunken walker" starts at the starting room, and repeatedly moves in a random direction, marking each cell to be a random prefabricated room it stores in a list as it walks by. After an X number of times, they stop. In the above gif, the dungeons are generated with 2 drunken walkers, each with a lifespan of 4 rooms. 


After the rooms are marked, the generator iterates through each cell. The prefabricated rooms are stored as sprites. The generator iterates through each pixel, placing down a wall tile if the pixel is black, or a ground tile if the pixel is white. 


![](https://i.imgur.com/XoU0Mg4.png)


This is an example of a sprite that would be used. Other colors can easily be used to represent things like items or enemies.


Finally, each room is checked for adjacent rooms and if there is one, a connection is made between them.


This method has a lot of problems that we weren't happy with. Every room had to fit in a cell, which meant that they all had to be roughly the same size and shape, and the rooms all had to fit in the grid. Additionally, the simplicity of the drunken walkers meant that it would be hard to implement more dynamic designs into the system (To guarantee that a room is accessible, rooms always connect to all adjacent rooms, which can be boring). 


Because of these two factors, we are going to try a different generation method that can solve this problems.


![](https://i.imgur.com/8zrJko6.gif)


On a side note, these rule tiles will dynamically see what is around them and change their sprite to match. There are still some problems, but nothing that can't be fixed.


### August 21
![](https://i.imgur.com/ntkBxjd.gif)


The sprout is a passive item that increases the size of your melee attacks. This is the first trinket that modifies a stat, which we plan to have a lot of. The stat is correctly added and removed as the sprout item is moved around.

### August 19
After pursuing the Scriptable Object route, we realized that both Scriptable Objects and prefabs had their pros and cons. While it may be true that Scriptable Objects may make adding new content much easier down the road through scripting, all of the work instead goes to the initial development of the system. Using Scriptable Objects also could eventually lead to some potential problems that we weren't certain we could solve. We have decided to use a more balanced combination of Scriptable Objects and prefabs.


![](https://i.imgur.com/4AUsGyl.gif)


Aside from the time spent on Scriptable Objects, we have added a target dummy enemy that can be knocked back, a basic inventory, and a system for passive effects (Picking up the lobster claw causes a target dummy to spawn at the player's location every second!), buffs, and debuffs.

### August 14
It's been a long time since our last update! We had decided to take a break from Project X and try something new: join some game jams. We thought that this would be a fun experience and there was a lot we could learn about releasing a full game. Our first game, [Skelascent](https://bootleben.itch.io/skelascent), was made for the ScoreSpace Jam 9 in 72 hours. We ended up 4th highest rated game overall and #1 in aesthetics in around 120 participants. Our second game, [Blast to the Past](https://project-games.itch.io/blast-to-the-past), was made for the Brackeys Jam 2020.2 in 7 days (although we started late so we really only had about 4-5 days). The voting process for Blast to the Past is still ongoing. 

Now we can talk about Project X. The experience we got from the game jams and break from the project opened our eyes and made us rethink a lot of the code structure. We realized that a lot of our old code was inefficient and there were many deep rooted problems that would be difficult to change without a complete refactor of many systems. A lot of problems were caused by our lack of experience with Unity and game development, which we can now see after completing some games. After a discussion, we decided that the best action to take would be to rewrite the entire game from scratch.


![](https://i.imgur.com/tLGT1EF.gif)

So here is Project X V2! We dropped the old art style because it was difficult to animate, as well as some other problems. Our new art style is inspired by Enter the Gungeon and Archvale. We are working on re-implementing the old features, this time using features like Unity's Scriptable Objects, which should make adding new content much easier (Previously, everything from abilities to status effects were monobehaviours).


![](https://i.imgur.com/ttI7lAA.gif)


So far, we have implemented basic item and ability functionality.

### July 20

We added a lot of new UI in the past few days. There is now a health bar and a better ability interface. In addition, we have smoother attack animations and more items.

[![Gif](https://i.imgur.com/GGsBj71.gif)](https://i.imgur.com/GGsBj71.gif)

In the above gif, there is no screen shake when you attack. After adding screen shake, you can see a noticeable difference in game feel. The game feels satisfying and combat in general feels more responsive.

[![Gif](https://i.imgur.com/Aqe5luT.gif)](https://i.imgur.com/Aqe5luT.gif)


### July 17

Some new graphical shader updates and new sprites. Most items have been implemented and our inventory and ability systems are fully functional. In addition, players and enemies have on hit animations and can die now. 

[![Gif](https://i.imgur.com/fmJdX44.gif)](https://i.imgur.com/fmJdX44.gif)


### July 8


There is now a basic goblin enemy AI that will follow the player around and attack if they are close enough. 


[![Gif](https://i.imgur.com/h4c3vvf.gif)](https://i.imgur.com/h4c3vvf.gif)


Additionally, a lot of work has been done on the backend parts of the game. Once procedural generation is done and combat is finalized, we should be able to work more on content.


### July 4

We now have an ability HUD, better animations, and less buggy abilities overall. Players now have to pick up abilities to use them.

The combat system is now looking very slick. We added directional hitboxes and smoother, more robust animations. In addition, the player mini-dashes while attacking as long as the left mouse button is being held down. 

We've also added a new ability: Blink Dagger. The player can throw a dagger and teleport to it within 5 seconds. Additionally, we have a basic inventory HUD functional and more items are being created.

![Gif](https://i.imgur.com/K5KPGuV.gif)


### June 28

Today, we added a melee combat system and a basic dash ability for our player character.
The feather and the clock are prototype objects that give the player buffs. The feather provides extra movement speed and the clock provides cooldown reduction. We have implemented an Item class and Inventory system so adding items is very easy and intuitive as a result of our code's modularity.
![Gif](https://i.imgur.com/TM9csAu.gif)




### June 27


More exploration:


[![Image from Gyazo](https://i.gyazo.com/f4c9a0f1337370d9a82e9bdc8588e9b6.gif)](https://gyazo.com/f4c9a0f1337370d9a82e9bdc8588e9b6)


Not too much work can be shown off here, but a lot of infrastructure code has been finished in preparation for adding in enemies and other NPCs.


### June 26
**NEW PLAN** We have decided that we wanted to make a "real", commercial game. We concluded that any multiplayer game would need a lot of concurrent players, content, and replayability to be playable. This would only be possible with good game design (This is our first game), time, and money for servers that we were not willing to spend. Because of this, we decided to use the progress we've made so far and steer course to make a singleplayer, top down roguelite. We discussed the potential inclusion of a P2P cooperative multiplayer mode as well using Mirror. Since we wanted to make this a real game, we could use Steam's own API to bypass the port forwarding that was previously required (If we can't do this, it wouldn't be too much of a loss as our game would be designed for singleplayer anyways. Some games like Risk of Rain were commercial successes even with the port forwarding requirement).


We also decided to shift the sprite sizes back to a more manageable 16x16 as the one purple hero sprite took much too long to create!


Early exploration for art style and sprites:


[![Image from Gyazo](https://i.gyazo.com/0206a31ee3507ad9706bc8a1b040a2ec.gif)](https://gyazo.com/0206a31ee3507ad9706bc8a1b040a2ec)


[![Image from Gyazo](https://i.gyazo.com/86c231661b1111286d782943ac9c5d9c.gif)](https://gyazo.com/86c231661b1111286d782943ac9c5d9c)


[![Image from Gyazo](https://i.gyazo.com/8a9b41a3c589644eb185c8dd46cc54ee.gif)](https://gyazo.com/8a9b41a3c589644eb185c8dd46cc54ee)



### June 25
Our original knight has now been completely replaced. The shooting mechanic is back once again in the form of a magic attack.

As for the multiplayer aspect of things, a problem was realized. Mirror supports P2P multiplayer, meaning that two users can connect to each others network in order to play together, as opposed to using dedicated servers that both users would connect to. With Mirror, one player would be required to forward their port which to most people, is a complicated task and definitely not something you would want from a mainly multiplayer game (There are other methods but they require an understanding of networking that we do not have). Dedicated servers on the other hand, would cost money to upkeep and could be slower that P2P connection. Since our game's main mode was going to be multiplayer, we made the soft decision to use dedicated servers with Photon Unity Networking 2's free 20 concurrent player server. They would be limited, but would provide players with an easy way to connect to games. I was personally OK with this heavy restriction, as to me (Jerry), this project was going to be more of a learning experience than an attempt at success.


[![Image from Gyazo](https://i.gyazo.com/e0b9d51e03e8ec8ea6ab7b50ef02e5a8.gif)](https://gyazo.com/e0b9d51e03e8ec8ea6ab7b50ef02e5a8)


### June 24
Work began for a sprite for a hero, who would fire magic projectiles. We also decided that our game would use a 32x32 sprite size for most things (Which is why the sword was scrapped).


[![Image from Gyazo](https://i.gyazo.com/2b4eec9cbd44d069aaa3217a7d86d7a8.gif)](https://gyazo.com/2b4eec9cbd44d069aaa3217a7d86d7a8)


### June 23
Using premade assets, it was surprisingly easy to transition to this "true top-down" to more of a 3/4 view top down. Note the animated player character, the collision with tiles, and the player moving behind and in front of objects.


[![Image from Gyazo](https://i.gyazo.com/ca02ad0c22f672a9adc9ba3a72648af2.gif)](https://gyazo.com/ca02ad0c22f672a9adc9ba3a72648af2)


A very basic menu was created that sent the user to the level when they clicked Play Game.


[![Image from Gyazo](https://i.gyazo.com/e90ddc6287d42ecf972eff1337640419.gif)](https://gyazo.com/e90ddc6287d42ecf972eff1337640419)


We had decided that we wanted our game to have some form of multiplayer. At this stage, ProjectX was going to be a fast-paced hero-based 1v1 PvP game (Similar to Battlerite). This basic multiplayer prototype was achieved using Mirror. 


[![Image from Gyazo](https://i.gyazo.com/0630864784ae0d07fcba672b998ac866.gif)](https://gyazo.com/0630864784ae0d07fcba672b998ac866)


### June 21
In the very early exploration of Unity, a very basic prototype was created of a top-down shooter. There were walls, a movable player, and a working gun (but nothing to shoot).


[![Image from Gyazo](https://i.gyazo.com/32691cfeb4e93794ab2f15a3d05105c6.gif)](https://gyazo.com/32691cfeb4e93794ab2f15a3d05105c6)