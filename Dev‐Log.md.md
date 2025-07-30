# Day 1 : Discovering tile map !

## 🗓️ July 9, 2025

### ✅ What I Did

- [x] Implemented some auto tiling, not perfect but it seems working.
- [x] Imported animation in Unity, need to switch between different animation by using codes.

### ❗ Problems Encountered

* Custom physic shapes are not working for my tile map collider ! But I think I know why : maybe I forgot to reset the tile map collider.
* Auto tiling does not chose every time the right blocks.

### 💡 What I Learned / Discovered

* Tile map, tile palette, tile rule, composite collider for merging each tile collider into one big if it's possible.

> [!NOTE] 
Almost gave up after passing 10 hours modifying physics shape but nothing was happening ???

### 🔜 Next Steps

***

# Day 2 : Coyote Time and Kinematic Body !

## 🗓️ July 10, 2025

### ✅ What I Did

- [x] Custom physics shape for each sprites ! And yup you need to click on reset when generation new physics shape.
- [x] Coyote timer, collision and jump !

### ❗ Problems Encountered

* Kinematic body are quite strange, had a little bit difficulty to implement simple jump x).

### 💡 What I Learned / Discovered

* Slide API and Slide results ! The API is kinda cool, it allows you to move freely with a kinematic body. Though I needed to code another gravity and jump management on top of it.
* The concept of Coyote timer and why it's feels better for a player.

> [!NOTE] 
My character was sliding even i was not pressing any button ? Just noticed that my custom shapes seems straight but they are not.

### 🔜 Next Steps

* Time to bind animation with movement.

### 📸 Screenshot of the Day

<img width="1280" height="720" alt="Image Sequence_001_0000" src="https://github.com/user-attachments/assets/fa1e5a90-c340-4ce9-86e8-38f79d62353f" />

***

# Day 3 : Short jump and wall jump 

## 🗓️ July 12, 2025

### ✅ What I Did

- [x] Implemented wall jump and short jump. Depends on when you released jump button.
- [x] Improve some physics shapes of tile map.
- [x] Smooth running
- [x] Smooth falling when hitting ceil or falling.

### ❗ Problems Encountered

* Player was falling too abrutly when hitting top : At first I have decided to use raycast to detect the ceil hit. Passed 2 hours to debug why my raycast was always return true, It was because the raycast was hitting my collider 2D. So I deactivated "Queries collider at start...".
* Later, I discovered that methods was not ideal because raycasting every time might be not efficient, so I have decided to use the normal since Slide API return what he hit, at fist i didn't know how to detect top collision since the API return when he slides. Key was to use the normal of the surface that he hit.
* Character was going through walls, since i have deactivated the querry collider at start and Slide API use also raycasting, it was causing this issue mainly.

### 💡 What I Learned / Discovered

* Using normals to detect which side i'm hitting. Useful for wall jump and ceil collision.
* How to handle better gravity with a Kinematic Body. Of course a kinematic body does not respond to add force etc but slide API can use some gravity. So modifying this gravity when jumping or wall jumping enhance the smoothness of jump.
* You can set some layer mask to only compute collision detection to certain object. In my case i have a layer ground so the kinematic body collision will be computed only with this object.

### 🔜 Next Steps

* [x] Animation

***

# Day 4 : Camera control and Player Animation

## 🗓️ July 15, 2025

### ✅ What I Did

- [x] All player animation works fine, from walking to dashing.
- [x] Camera follow the player smoothly.

### ❗ Problems Encountered

* Adding a simple offset to camera was not enough to make the follow smooth, so using Lerp between initial position and desired position was a good idea to smooth all transition.
* Animation switch between running to jump was delayed. It was because the option "has an exit time" was ticked. Unticking it make animation switch instantly without waiting to finish.

### 💡 What I Learned / Discovered

* Make smooth camera follow and transition.
* Switch between basic sprites animations.

### 🔜 Next Steps

* [x] Spells

### 📸 Screenshot of the Day

https://github.com/user-attachments/assets/c11c40e2-b547-4b25-8be7-a8e91b7303a1

***

# Day 5 : Object Pooling and spell casting.

## 🗓️ July 18, 2025

### ✅ What I Did

- [x] Spells are instanced one time and re used every time it's casted + caching component reference.
- [x] Trigger collision for setActive(false).
- [x] Animation for 2 spells.
- [x] Fix weird line on tilemap.

### ❗ Problems Encountered

* It was not a real problem in my case but I was calling GetComponent for each spells when i needed to use it, now i use caching system so the reference to component is already stored and i call access easily.
* Character is sliding sometimes, probably because of my custom physics shape which are not perfectly flat.

### 💡 What I Learned / Discovered

* Caching with a Dictionary.
* If you set the pixel count of a sprites by his pixel size - 1, Unity blend better each tiles so no weird line appears.
// https://discussions.unity.com/t/strange-lines-when-using-tilemap/641657/3
* You can call a function during an animation, it's called Animation event.

### 🔜 Next Steps

* [x] Spells mechanics, decreasing health or immune for a period.

### 📸 Screenshot of the Day

https://github.com/user-attachments/assets/738b4161-0b80-489a-a35b-ce1da21251ea

***

# Day 6 : There are some slime !

## 🗓️ July 19, 2025

### ✅ What I Did

- [x] Enemy are pooled like spell, so they are instanced one and can be re used. No garbage collection for them.
- [x] Basic Spawn Manager
- [x] Enemy can change direction if they hit a wall. They use a kinematic body 2D.

### ❗ Problems Encountered

* When i was calling getEnemyPooler from my Spawn Manager at his Start() method, the reference of enemy was always null. Took me 30 mins to guess it was because i should not call the getter so early. Moving it to Update() solved the issue of null reference. Problem might come from the fact that enemies are first set to active when they are instantiated even though i'm immediately setActive(false) in EnemyPooler.

### 💡 What I Learned / Discovered

* Dividing script by their use make my development easier for now, even though it's hard to design the architecture at beginning. For example, Spawn Pooler does not "invoke" enemy in scene, instead, it's Spawn Manager who calls Spawn Pooler and see if an enemy is available to be "invoked". Again, since it's pooling, the instantiating is done at the beginning of scene.

### 🔜 Next Steps

* [x] Collision between Player and Enemy.
* [x] Better spawn management, so enemy can roam freely by appearing randomly.
* [x] Improve the auto tiling and start to design the world.

### 📸 Screenshot of the Day

https://github.com/user-attachments/assets/96327a0e-1006-4883-a994-948e3fd64344

***

# Day 7 : Spawn point and little cool cave.

## 🗓️ July 21, 2025

### ✅ What I Did

- [x] Designed a little cave.
- [x] Improved auto tiling and works perfectly for now.
- [x] Spawn point mechanics : you can place a spawn point and a timer to make spawn a green slime.

### ❗ Problems Encountered

* Designing the architecture for the spawn mechanics was very hard to think about how it will works. I came to conclusion of detecting a safe area to make slime spawn. Safe area means no enemy entered in a X radius for Y passed time.

### 💡 What I Learned / Discovered

* Event Action, it allow me to not check every frame something. Spawn Manager does not check if each point needs an enemy. Instead, each Spawn Point subscribe to an event action and Spawn Manager just listen and ask to Spawn Pooler to give an enemy. Briefly : Spawn Point -> Spawn Manager -> Enemy Pooler.

### 🔜 Next Steps

* [x] Collision between Player and Enemy.

### 📸 Screenshot of the Day

https://github.com/user-attachments/assets/5874a0e2-3e4a-414d-8ab8-eb4486826266

***

# Day 8 : Very basic gameplay !

## 🗓️ July 30, 2025

### ✅ What I Did

- [x] Player can die if he is hit too much times.
- [x] Enemy can die if he took enough spells.
- [x] Spells come out from a portal.

### ❗ Problems Encountered

* No problems 😄

### 💡 What I Learned / Discovered

* OnEnable() is a good method to use when "resetting" a pooled object and want to use again. So for example, i update the health of a pooled enemy to max health in this method.

### 🔜 Next Steps

* [ ] Implement the first boss ?
* [ ] Think about game loop, some PNJ, exploration part.

### 📸 Screenshot of the Day

https://github.com/user-attachments/assets/eed37f22-0cd7-4398-ad86-c3f765fcaf61

***