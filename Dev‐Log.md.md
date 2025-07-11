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
