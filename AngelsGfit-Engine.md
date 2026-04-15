
# Angels Gift
### DirectX 11 Game engine.

## Core Systems

### registration
This is a foundation to most systems in this engine. 
<UML>
this systems controls the registration and deregistration of each system.
by having objects in a collection hold ref to their position in their collection, we can get O(1) removal time. 
Furethremore, the regisrtration system handles removals and inserts using a command pattern since the registration may be changed during iteration of this system.  

### Update
This system manages a collection of objects that will get an update callback.
<image of uml>
Has O(1) insert and removal
Objects hold a reference

### Alarm
This system is a way to manage time events. 
<Image of uml>
This uses a command pattern to activate time based events.
It also used the registration system so it supports o(1) insert and remove.

### Collisions
This system handles collision pair procesing. It supports spheres, AABBs and OBBs. 
<Image Of UML> <Tired Test> 
This system uses templates to allow for user types to be processed and referenced by the system.
It also uses registration system so it supports o(1) insert and removal.
it has 2 levels of tired testing. Every pair has an AABB that gets testted first. each object has a Sphere that ets tested before its real volume. after the pair passes the first two, it does the real test depending on the collision volume. 

### Terrain
A simple terrain system that reads an image file and generates a terrain that fits it.
<UML><Terrain normal><Terrain wireframe>
This system also supports collisino proccessing through AABBs on each quad on the terrain. since the terrain is axis allinged, it has constant time access to any trinagle so it only uses naerby triangles for collision procesing.

### Particles
A system that can spawn particles as either emmiters or bursts. each one has a variety of different patterns.
<UML><Fire Particles><Tornado><TankFiring>
This system allows the user to easily spawn and activate a burst of particles that is managed internally with times removal.
this sytem supports up to 200,000 active particles on screen at 60FPS. the emitters are designed to allways remain active and will loop until the level changes or the user calls stop on a reference object.
