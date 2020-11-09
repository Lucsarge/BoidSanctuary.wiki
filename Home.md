Welcome to the BoidSanctuary wiki!

# Boid Sanctuary

Adapted from the original ["Boids"](https://www.red3d.com/cwr/boids/) by Craig Reynolds. Essentially it is a way of implementing flocking patterns of animals in 2 or 3 dimensional space. This can be applied to the movement of sheep herds, or to the flight patterns of birds and other flying creatures. **I cannot stress enough how much this idea is originally from the mind of Craig Reynolds**

## Boid Anatomy
The individual boid consists of a simple mesh and mesh collider(I have yet to determine if the collider on boids is necessary since there is no collision detection to stop them from phasing through a wall or other boids). 

![BoidXray](https://github.com/Lucsarge/BoidSanctuary/blob/master/boidxray.png)

## Boid Movement
A boid moves by inching forward in space with (currently) no care for gravity or tangibility. The boid is constantly producing a forward ray of approximately 10 units. If this ray hits something it begins the process of sending out wider rays in order to discover a clear path. The boid then rotates to this direction until the forward ray is clear again. 

![ViewRay's]("https://github.com/Lucsarge/BoidSanctuary/blob/master/ViewRays.png") 