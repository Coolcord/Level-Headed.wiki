# This Page is Still Under Construction!

_[SMB Utility](http://www.romhacking.net/utilities/178/) is a great level editor for SMB1 on the NES. It's far easier to use than editing scripts by hand. This tutorial exists for documentation purposes and for those who want to edit the files that the SMB1_Compliance Generator generates._

# SMB1_Compliance .LVL Header Section
### Attribute: Overworld
Attributes are the most important piece of the header, as they control a large amount about the level, including music, palette, types of objects and enemies that can spawn, etc.

_Possible Attributes: Overworld, Underground, Underwater, Castle_

### Brick_Pattern: Surface
The brick pattern setting controls which brick pattern the level will start with. To explain brick patterns in short, the SMB1 engine will infinitely generate “bricks” or blocks in a certain pattern as the player continues to move to the right. In the case of “Surface”, this will create the ground that the player walks on.

_Possible Brick_Patterns: No_Bricks, Surface, Surface_And_Ceiling, Surface_And_Ceiling_3, Surface_And_Ceiling_4, Surface_And_Ceiling_8, Surface_4_And_Ceiling, Surface_4_And_Ceiling_3, Surface_4_And_Ceiling_4, Surface_5_And_Ceiling, Ceiling, Surface_5_And_Ceiling_4, Surface_8_And_Ceiling, Surface_And_Ceiling_And_Middle_5, Surface_And_Ceiling_And_Middle_4, All_

### Background: Blank_Background
The background setting simply determines what the background is. As far as the SMB1 engine is concerned, this can affect the time of day as well as the palette.

_Possible Backgrounds: Blank_Background, In_Water, Castle_Wall, Over_Water, Night, Snow, Night_And_Snow, Night_And_Freeze_

### Scenery: Fences
Sceneries help compliment the background. As far as the SMB1 engine is concerned, normally only levels with the Attribute setting of “Overworld” use a scenery. It’s possible to use sceneries on levels with other attributes, but it may look rather silly.

_Possible Sceneries: No_Scenery, Only_Clouds, Mountains, Fences_

### Compliment: Trees
Compliments allow for certain items to be used in a level. For example, bullet bill turretsrequire the "Bullet_Bill_Turrets" compliment. Islands require either the “Trees” or “Mushrooms” compliment. As far as the SMB1 engine is concerned, the “Clouds” compliment will make the level look like a beanstalk bonus area.

_Possible Compliments: Trees, Mushrooms, Bullet_Bill_Turrets, Clouds_

### Time: 300
Time simply sets the time limit in a level. A value of 0 should only be set to bonus areas, as setting it to 0 on a normal level will be an instant kill. As of v0.3.0, this value is in seconds.

_Possible Times: 0, 100, 200, 300_

### Midpoint: 12
Midpoints determine at what page the player will spawn when they die. Keep in mind that 1 page = 16 blocks. It is also important to note that the player will spawn between 3 and 4 blocks into this page at y coordinate 10 (ground level). As of v0.2.0, midpoints have been dropped from the SMB1_Compliance Generator. However, you can still add them in by hand via this setting.

_Possible Midpoints: Any value from 0 to 15._

# SMB1_Compliance .LVL Object Section
The following are all possible objects that can be written in the object section of a level.
> **Key**
> * **x**: This is a relative coordinate from the previously spawned object. Any value from 0 to 16 is considered "safe." It’s technically valid for the x to be as high as 31, but the scripter must keep the absolute coordinates of each object in mind when using such a distance. In other words, each page (every 16 blocks) must have at least one object. Keep in mind that this coordinate is calculated separately from the enemies x coordinates.
> * **y**: A low value of 0 is at the top of the screen. Most objects cannot be spawned lower than y coordinate 11.
> * **length**: The size of the object, usually ranging from 1 to 16 unless otherwise specified.
> * **height**: The height of the object, usually ranging from 1 to 16 unless otherwise specified.

* **Question_Block_With_Mushroom x y**
* **Question_Block_With_Coin x y**
* **Hidden_Block_With_Coin x y**
* **Hidden_Block_With_1up x y**: In the SMB1 engine, if the level does not have the “Overworld” attribute, this object will behave exactly like the "Brick_With_1up".
* **Brick_With_Mushroom x y**
* **Brick_With_Vine x y**: For the vine to work properly, a pipe pointer will be necessary. Review the "Pipe_Pointer" enemy for more information.
* **Brick_With_Star x y**
* **Brick_With_10_Coins x y**: In the SMB1 engine, placing multiple 10 blocks within about 2 pages of distance will cause the timers on all 10 coin blocks in the area to be shared. This means that hitting a 10 coin block will cause the other 10 coin blocks in a short distance to be activated as well.
* **Brick_With_1up x y**
* **Underwater_Sideways_Pipe x y**: These pipes are always enterable, meaning that a pipe pointer will be necessary. Review the "Pipe_Pointer" enemy for more information.
* **Used_Block x y**
* **Trampoline x y**
* **Bullet_Bill_Turret x y length**: Bullet Bill turrets can only be spawned if the level compliment is set to "Bullet_Bill_Turrets".
* **Island x y length**: Islands will not work if the level compliment is set to "Bullet_Bill_Turrets".
* **Horizontal_Bricks x y length**: In order for any of these to contain items, a brick with some kind of item must be spawned on top of the horizontal brick at the desired x coordinate.
* **Horizontal_Blocks x y length**
* **Horizontal_Coins x y length**
* **Vertical_Bricks x y length**
* **Vertical_Blocks x y length**
* **Corral x y height**: In the SMB1 engine, these only work if the level has the "Underwater" attribute.
* **Pipe x y height**: This object must have a height that ranges from 2 to 8.
* **Enterable_Pipe x y height**: This object must have a height that range
s from 2 to 8. For these to function properly, a pipe pointer will be necessary. Review the "Pipe_Pointer" enemy for more information.
* **Hole x length**
* **Hole_With_Water x length**
* **Bridge x y length**: In the SMB1 engine, the y values of these are hard-coded. Consequently, they can only be spawned at the y coordinates 7, 8, and 10.This object cannot be spawned at absolute x coordinate 15.
* **Horizontal_Question_Blocks_With_Coins x y length**: In the SMB1 engine, the y values of these are hard-coded. Consequently, they can only be spawned at the y coordinates 3 and 7.In order for any of these to contain items, a question block with some kind of item must be spawned on top of the question blocks at the desired x coordinate.
* **Page_Change page**: This will jump to another page, allowing objects to be spawned at large distances away from each other. While it is possible to use this to go backwards, I would advise against it. The page value can be anywhere between 0 and 63. Keep in mind that 1 page =16 blocks.
* **Reverse_L_Pipe x**: These pipes behave differently from normal pipes. For these to function properly, a pipe pointer will be necessary. Review the “Pipe_Pointer” enemy for more information. In vanilla SMB1, these are only seen in the “cutscenes” where Mario is walking to a pipe between levels.This object cannot be spawned at absolute x coordinate 15.
* **Flagpole x**: These should be followed by either a “Castle” or “Big_Castle”, otherwise in the SMB1 engine, the player will lose control of Mario and Mario will infinitely walk forward. This object cannot be spawned at absolute x coordinate 15.
* **Castle x**
* **Big_Castle x**: In the SMB1 engine, the background should be changed to "Castle_Wall" 3 blocks before if this is used at the end of the level. If this castle is at the beginning of the level, set the background to "Castle_Wall" in the header and change the background to something else 6 blocks after the "Big_Castle". Review the "Change_Background" object to change the level’s background.
* **Axe x**: The y coordinate of axes is hard-coded to 6. This cannot be changed. This object cannot be spawned at absolute x coordinate 15.
* **Bowser_Bridge x**: The y coordinate of Bowser bridges is hard-coded to 8. This cannot be changed. Bowser bridges also have a hard-coded length of 13, which also cannot be changed. This object cannot be spawned at absolute x coordinate 15. In order for Bowser bridges to function like they did in vanilla SMB1(acting as an ending to a Castle level), they will need to be placed in a very specific manner. To make this work as an ending, spawn the "Bowser_Bridge" at the absolute coordinate 0 on an EVEN page (this is important!). Keep in mind that the level starts at absolute coordinate 0 on page 0, 16 blocks into a level is absolute coordinate 0 on page 1, 32 blocks into a level is absolute coordinate 0 on page 2, etc. An “Axe_Rope” will need to be spawned exactly 12 blocks away from the Bowser bridge. An "Axe" will need to be exactly 1 block after the axe rope. Finally, for the ending to work properly, a "Scroll_Stop" will need to be exactly 8 blocks after the axe.
* **Scroll_Stop x**: These objects prevent the screen from scrolling to the current page.This object cannot be spawned at absolute x coordinate 15.
* **Scroll_Stop_Warp_Zone x**: This is a special version of the scroll stop used to trigger the warp zone area. Keep in mind the screen will not move beyond the current page after placing this object.This object cannot be spawned at absolute x coordinate 15.
* **Flying_Cheep_Cheep_Spawner x**: This spawner will cause Cheep-Cheeps to leap from the bottom of the screen. This object cannot be spawned at absolute x coordinate 15.
* **Swimming_Cheep_Cheep_Spawner x**: This object only works if the level has the "Underwater" attribute. This object cannot be spawned at absolute x coordinate 15.
* **Bullet_Bill_Spawner x**: This object will not work if the level has the "Underwater" attribute. This object cannot be spawned at absolute x coordinate 15.
* **Cancel_Spawner x**: This will stop any of the spawner objects from spawning anything else. This object cannot be spawned at absolute x coordinate 15.
* **Change_Brick_And_Scenery x Brick_Pattern Scenery**: Review the header section for more information about possible brick patterns and sceneries.
* **Change_Background x Background**: Review the header section for more information about possible backgrounds.
* **Lift_Rope x**: These objects will create a vertical rope the spans from the bottom to the top of the screen. These are normally used with the "Lift_Spawner". Review the "Lift_Spawner" enemy for more information.
* **Balance_Lift_Vertical_Rope x length**: Use this with the "Balance_Lift_Horizontal_Rope". Review the "Balance_Lift_Horizontal_Rope" for more information.
* **Balance_Lift_Horizontal_Rope x length**: The length determines the amount of space between the two balance lifts. The length cannot be less than 3. For balance lifts to work properly, a “Balance_Lift_Vertical_Rope” should be placed on at least one end of the horizontal rope. Next, two “Balance_Lift” enemies should be placed one block before each end of the horizontal rope. Keep in mind that the “Balance_Lift” enemies will need to also be one block below the vertical rope. To find a proper y coordinate for the balance lift, simply take the length of the vertical rope and add 1. This means that if the length of the vertical rope is 1, the balance lift should be placed at y coordinate 2. 
* **Steps x length**: This object can only have a length from 1 to 8.
* **End_Steps x**: End Steps have a length of 9 and a height of 8. This is hard-coded and cannot be changed.
* **Tall_Reverse_L_Pipe x y**: This object's y coordinate is limited to a range from 1 to 10.For these to function properly, a pipe pointer will be necessary. Review the "Pipe_Pointer" enemy for more information.
* **Nothing x**: This is simply a blank object. It can be used to extend the distance between objects if desired, but I’d recommend using a "Page_Change" for large distances. Review the "Page_Change" object for more information.
