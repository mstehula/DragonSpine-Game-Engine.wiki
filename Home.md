#Welcome to the DragonSpine-Game-Engine wiki!

The DragonSpine is a 3D Game Engine. Development is focused on getting a 3D MMORPG up and running. The eventual goal for this Engine will be to implement Virtual Reality into the MMORPG system, with an open sourced or licensed engine for development on independent, but maybe connected, VR MMORPG's. Scalability is important to this engine, as running it on the highest end system should be visually rewarding, but still be runnable on the lowest system minimum specs we can handle both consistently and attractively.

The next few pages describe the Data Oriented Design that goes along with the game engine. They describe systems implemented and how you can leverage use of components and scripts to get the most out of the engine.

##Entity-Component System

DragonSpine Game Engine uses the Entity-Component System to describe game objects. This means that any number of components can be used to describe the Entity. Several components are described but more and more ways to implement your own components are coming.

Currently, the game engine is written in C++, where all entities and components are written directly into the source code.

##Data Oriented Design

Data oriented design is the way that the engine processes data. It is nearly opposite of Object Oriented Programming - meaning that there is only data - not objects. Data Oriented Design works well with entity-component based design because components are easily broken into data. The engine then uses a set of predefined systems - with all the code in them to handle any of the components. Each of these systems run sequentially across all entities and their components, doing the math and calculations on the data of the components to update the game.

One of the last systems that will be implemented is the Game Logic system. This system will be a series of scripts, with the language undefined yet, to allow for the game and game components to be updated and help produce the game. 