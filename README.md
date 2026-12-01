# in-class-activities

## W1
If I move the Camera out of the CatObject in the Hierarchy, the camera will stay fixed in the place and won't move with the cat. This happens because the camera is no longer the child object of cat, so it won't move together with the cat object. When I tried to build the webGL package and upload to itch.io. I met one problem that is my unity doesn't have the WebGL build module installed.

## W2
We use float for r, g, and b because RGB color values range from 0 to 1 and need decimals to create smooth color changes. Ints only store whole numbers, bools are just true or false, and strings hold text, so they are not suitable. The _bounces variable is an int because bounce counts are whole numbers; there is no such thing as half a bounce, and other types do not work for counting. The errors I encountered taught me that plain decimal numbers in C# are double by default, so I need to add an "f" after the number when assigning it to a float variable. I also found many lines missing semicolons, and these syntax mistakes stop the code from compiling.

## W3
### Activity 1: methods discussion
1. 'GetResponse'
    - input: `int friendshipLevel`, `bool knowsSecret`;
    - output: `string`, the character's dialogue response.
2. 'SetLightDimness'
    - input: `float sanityLevel` (0 – 100)
    - output: `void`, because the method changes the light directly.
3. 'DidPlayerHitBeat'
    - input: `float keyPressTime`
    - output: `bool`
### Activity 2:Components & classes metaphor
 A class is like a blueprint for a house. The blueprint describes what a house can have and do, but it is not itself a house in the scene. A Component is like one actual house built from that blueprint. Member variables are the house’s traits, such as its color or number of floors. Methods are the actions it can perform, such as opening a door or turning on a light. Multiple houses can be built from the same blueprint, just as multiple Components can be created from one class.
### Activity 3: methods coding activity
Every time the fast ball bounces, we multiply its color by 1.5. This value stacks on each collision. Repeated multiplication pushes the RGB color values far above 1, so the ball becomes extremely bright after many bounces.

## W4
1. I added Rigidbody to SoccerBall and Cat because they are moving physics objects. Only the Goal collider uses Is Trigger. Unity trigger events require one trigger collider and one non-trigger collider with a Rigidbody. Ground and walls use normal colliders without Is Trigger for physical collision and bouncing.

2. Initial testing had multiple issues: missing collider on walls and ground, Is Trigger not enabled on Goal, missing inspector references for UI/particles, null reference errors on Cat’s animator and rigidbody. I added colliders to static objects, enabled IsTrigger on Goal, fixed object tags, and assigned all required references in the inspector. After fixes, the debug message only prints on goal detection, walls bounce the ball and cat, score and timer update correctly on scoring.

### DeerW5 — Design Notes

## 1. Member variables

The class needs a `Transform` for the target and a `NavMeshAgent` for the deer. I will use `[SerializeField]` so I can assign the target in the Inspector.

## 2. Methods

I only need `Start()` because the deer only needs to set its destination once when the game starts. `Update()` is not needed.

## 3. What the method does

`Start()` gets the NavMeshAgent using `GetComponent<NavMeshAgent>()` and uses `SetDestination()` to make the deer walk toward the target.

**Testing plan:**

Attach the script to Deer, drag the red mushroom into the Target field, and press Play to see if the deer moves toward it.

## W7

### Activity 1: Class Resource Guide

I was responsible for the Math category.

Group Google Doc: 
https://docs.google.com/document/d/1aeLK5I-99IDjuatIuVXIrAsnugJpk2Gnpb_A2gVelQQ/edit?usp=sharing

### Activity 2: BatW6 Design Notes

The class needs a speed variable, a Transform for the cat, and a bool to track whether the bat is chasing.

Update() moves the bat toward the cat using Vector3.MoveTowards() when chasing is active. The public methods StartChasing() and StopChasing() change the bool so BatManager can control each bat based on its distance from the cat.

## W8

The code in Step 2 used `Vector3.forward`, which always points forward in world space. Because of this, the Muskrat did not move in the direction it was facing after rotating. I replaced it with `transform.forward` so the movement follows the Muskrat’s local forward direction.

## W9

Today in class, I chose the 2D platformer for my final project and created a bubble diagram to plan the relationships between different GameObjects and Components. I opened the project in Unity, explored the provided assets, and started designing an indoor environment. I created a Grid, set up Tilemaps for the background, platforms, and decorations, and learned how to use the Tile Palette to paint walls. I also encountered some problems with sprite sizes and slicing, so I experimented with different settings to understand how Tilemaps work. My next step is to finish the room design and implement player movement and jumping.

## W10

- I read the Milestone 2 rubric and made a list of the features I still need to add to my 2D cat game.
- I updated my plan for item rarity. I want common, uncommon, and rare items to have different point values, with the UI showing how many of each type the player kicks.
- I worked on my level by arranging the platforms and kickable items in the pink room.
- I checked how the cat moves, jumps, and kicks so I know what to work on next.


## Open-Source Assets
### W1
- Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727 
- Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153 