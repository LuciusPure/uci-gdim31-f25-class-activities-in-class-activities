# in-class-activities

## Devlogs

### W1

it become a second person like game, camera no longer follow the cat, because camera are not related with cat.

https://luciusproduction.itch.io/luciuss-gdim31-first-workOpen-Source Assets

### W2

1/ because r, g, b, are the like double in java, not an integer, not true or false;

2/ Because there is no possibility that player or anyone get a half bounce;

3/ forgot to add ";", the easiest way to make the code didn't work;



### W3

Activity1

1;String friendResponce

2;float  sanLevel/ or void, it return nothing

3;boolean didHit



Activity2

1 class is a item which can shift a bread into a cake, and, components is the cake itself, member variables are the color of the cake, the size, the  taste of the cake, methods are what cakes can do, if it can choke someone or if it can be tasty.







devlog3

because the brightness \*1.5 each times, which make the number which represent color became greater and greater, if it is larger than 1, it is so bright.





W4
devlog
---
Table #7
##### 1, the cat after collide with then ball, fall upside down, the reason is we didn't add the freeze rotation, after the collide, the cat start to spin.

##### 

2, the cat's collision box is too big, the ball just be kicked away from thousands meters away. We smaller the collision of the cat, problem solved.

---

W5
1 I should use Start() because the deer need to know where it goes when the game starts, and only need it once, I cant use vector3 so I might need to use transform, I think the reason is we need it to store the vector of the gameobject, so I can move it,
I need to use serializefield
I need a code which auto make the deer move to the mushroom, it should not be able to see in the inspector
I think I don;t need update, the mushroom won't move


W7
https://docs.google.com/document/d/1crDX6_ljdbrT8OOdQbNwN7QxS_CrQY8VUW1fGK32XYQ/edit?tab=t.0

2
use _speed, float, _target, transform, _isChasing,bool, using update method, startchasing and stopchasing 

use startchasing to store target, stop to stop, update to switch the bats on
### W1


W8
1, step 2 wrong because the line was the world forward direction, not the player control's muskrat's forward, when pressing w, it will move it toward the world z direction instead of the front which player facing, by fixing it, change position to translate, works on the muskrat's own forward 



W9
https://docs.google.com/document/d/1nf-WykBj3SQlwVV4eMy5dAI3arJM2wRs22uJSYtblNM/edit?tab=t.0 (if you want to see my own drawn more closely)

https://docs.google.com/drawings/d/1-2IHIaQdiXLRiDRT_hTV2GmxWNk5YMZFsmzGb04frVw/edit?usp=sharing

Organized and find out what code I need to reach my goal 

create a new project and working on some part of the 3d terrain 


W10
https://docs.google.com/drawings/d/1-2IHIaQdiXLRiDRT_hTV2GmxWNk5YMZFsmzGb04frVw/edit

each items carry rarity, katamari collect them and transform them into score through formula, finally push them to three tmptext on canvas, removeitem rarity does the same in reverse, it make endgame computes common and uncommon and finlly write it to finalscoretext

In class:
finish the rarity breakdown drawing and cheak every collectable prefab instance has the correct _rarity, and verified the game over total matches what I have acturally collected.

* Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727
* Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153

