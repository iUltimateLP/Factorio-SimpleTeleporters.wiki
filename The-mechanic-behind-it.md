The mechanic behind it. I describe here how some of the mechanics inside the game are working, so you can understand my mess better :)

***
**Basic teleporting**

The whole system is running every tick, even tho thats some kind of resource eating, but currently there is no other choice. So every tick it checks, if the player is on a Teleporter of any tier. If yes, it checks whether that teleporter has the needed energy, and is linked. If yes, you are teleported. Then it introduces the cooldown for both teleporters.

**Linking**

The linking is somewhat easy. If you click with the telelinker somewhere, you actually place down a dummy entity. This fires the `builtEntity` event. Then it will be checked, if you created a Telelinker entity. If yes, it stores values like position inside variables and does a check if you clicked on a teleporter. If yes, it stores this teleporter to a temporary A variable and waits till you click on some other teleporter to store that inside a temporary B variable. Once both A and B teleporters are set, it will put inside the global links array, which is like `global.links[index] = {a=teleporter_a, b=teleporter_b}`

**Distance measuring**
The mod uses a function to calculate distance between two teleporters. The code of that function is this:

`function getDistance(teleporterA, teleporterB)`  
	`if teleporterA == nil or teleporterB == nil then`  
		`return nil`  
	`end`  
	`local dx = teleporterA.position.x - teleporterB.position.x`  
	`local dy = teleporterA.position.y - teleporterB.position.y`  
	`return math.sqrt(dx*dx + dy*dy)`  
`end`  

What this does it checks first if those two teleporters are valid. If yes, it substracts the X position of the B side from the X position of the A side. Same with the Y position. This sums up the variables dx and dx (DistanceX and DistanceY). With the x and the y distance, it will take the square root of DistanceX² + DistanceY². And that is the distance. The same thing is used at the Distance Measurement tool.