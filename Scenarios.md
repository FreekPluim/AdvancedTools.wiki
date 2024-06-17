For all these scenarios I will be running them with the camera pointed to and away from the objects and will be measuring the fps over 30 seconds to see what the impact of the number of objects is on the FPS and if rendering the objects has a meaningful impact.

## Scenario 1: Falling Blocks.
Cubes will be spawned. The cubes fall using gravity. 
The objects spawned will be increased with each iteration.

### Test data specifics
- Objects spawned: 500, 1.000, 5.000, 10.000, 50.000, 100.000
- Cubes have no collision with each other and gravity is applied.

## Scenario 2. Changing gravity
A combination of cubes and balls will be put inside a box. 
The gravity applied on these cubes will change in a counter-clockwise rotation using a sine and cosine wave applied on the up and right vector of the gravity.
The objects spawned will be increased with each iteration.

### Test data specifics
- Objects spawned: 100, 500, 1.000, 5.000, 10.000, 50.000
- Split 50/50 between spheres and cubes
- All objects have gravity applied and collision enabled.

## Scenario 3: bouncing balls
Balls will be spawned inside a box. These balls will get a velocity in a random direction and just bounce around the room. 
The objects spawned will be increased with each iteration.

### Test data specifics
- Objects spawned: 100, 500, 1.000, 5.000, 10.000, 50.000
- All objects are spheres with a bounciness of 1 with collidion enabled. 