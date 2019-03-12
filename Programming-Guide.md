These guide will teach you how to use the API to create your own abilities and classes or integrate items from your own mods with the systems found in MK Ultra.

# Starting Concepts
MK Ultra introduces a variety of new concepts, registries, combat mechanics and expanded projectile and potion systems. 
The following classes all have their own registries. The first few have to do with giving the player abilities and a class, and the remaining have to do with the MK Spawner System that allows us to give abilities to existing mobs.

Each of these classes will have a RegistryEvent.Register<T> event you can subscribe to and register your own objects through.

## PlayerAbility
PlayerAbility is the core of the MK Ultra system. These objects will implement the spells, attacks, and other abilities that the player will be able to use.

## PlayerClass
Players gain access to abilities through taking on a PlayerClass, currently classes are unlocked through the use of a class unlocking item that implements item.interfaces.IClassProvider. Every class consists of a set of 5 abilities and instructions on how the players stats should grow as the class levels up.





