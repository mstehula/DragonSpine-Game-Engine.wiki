#Systems
There are several different systems that work within the DragonSpine Game Engine. The most notable are the Graphics and Physics systems. They together handle most of the movement of the entities and the drawing of said entities. Note that because these are components, they can either be rendered, moved, both or neither, depending on the components necessary. 

##Graphics System
The graphics system on itself handles all of the data that is rendered to the screen. It also is in charge of deciding which shader to use based on the components and component data given. 

##Physics System
The physics system handles most of the components that need to be moved around the world. This system may also handle collisions. 

##Script System
The script system is being substituted in for the Game Logic System. There may eventually be a need for a Game Logic system.

##Network System
The network system is in charge of handling all network components that need to be shared between the server and the client. 