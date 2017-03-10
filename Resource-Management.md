# Resource Management

The resource management system allows one to control where creeps will store resources through a series of room functions. It is also capable of moving resources between rooms and enables lab reactions. The relevant data is stored in room.memory.resources.

## Room Functions

### room.placeOrder(...)
```javascript
Game.rooms['roomName'].placeOrder(<structureId>, <resourceType>, <amount>);
```
This function places a finite structure order for the given resource. Creeps will continue to fill the container until they have brought the specified amount.

Specifically this populates a data structure in room.memory.resources[structureType][structureIdx].orders that creeps will attempt to fulfill in action.reallocating.

_Logxen: I may change this function to placeStructureOrder(...) for clarity and to allow a later higher level function to be named placeOrder(...)._

### room.setStore(...)
```javascript
Game.rooms['roomName'].setStore(<structureId>, <resourceType>, <amount>);
```
This function creates a storage point for the given resource. Creeps will continue to fill the container up to the specified amount whenever it is depleted. This value stacks with any storage values in parameter as well as any finite structure orders. One could lower the storage value for a specific resource by using a negative amount.

Specifically this populates a data structure in room.memory.resources[structureType][structureIdx].orders that creeps will attempt to fulfill in action.reallocating.

### room.placeRoomOrder(...)
```javascript
Game.rooms['roomName'].placeRoomOrder(<orderId>, <resourceType>, <amount>);
```
This function creates a finite room order for a resource that other rooms will try to fulfill. This is a multistage process that can take some time.

First the order is placed which populates a data structure in room.memory.resources.orders. Then we wait for room tick which by default occurs every 500 ticks (or we get impatient and manually run room.updateRoomOrders()). At that point other rooms will be searched for the needed resource (currently only resources in storage and terminals are considered in rooms that have both) starting with the nearest room. If the room has the needed resource it will populate two data structures. One in the room with the original order in room.memory.resources.orders[orderIdx].offers and one for the room making the offer in offeringRoom.memory.resources.offers.

At that point the room tick will process the room.terminalBroker() function which has been extended to run room.fillARoomOrder() if it doesn't have anything else to do. This will see if any of the room's current offers are ready. If there is enough of the resource in the terminal it will send it right then. Otherwise it will place a finite structure order for the resource. At that point we have to wait for creeps to move the resource into the terminal and then for the next room tick.

### room.placeReactionOrder(...)
```javascript
Game.rooms['roomName'].placeReactionOrder(<orderId>, <resourceType>, <amount>);
```
Here's where it gets fun. :)

This function will tell a lab to start creating a finite amount of a given resource (unless you use the totally valid javascript value Infinity for the amount of course). If the orderId is the id of a lab then the chosen lab will become the master lab of a basic reaction. The function will then attempt to find nearby labs to use as slave labs.

Otherwise the reaction order will be placed at the room level and will be filled by "reactors" which are groups of labs working as a set. Reactors must first be registered using an appropriate command. The currently recommended layout is the flower reactor.

Data is stored in room.memory.resources[structureType][structureIdx] next to the structure orders for basic reactions and in room.memory.resources.reactions for room level reactor orders.

### room.registerReactorFlower(...)
```javascript
Game.rooms['roomName'].registerReactorFlower(<labId_a>, <labId_b>);
```
This will register the two identified labs as the "seed" labs of a burstable reactor. Technically this system should work for various lab layouts as long as the two seed labs are both within 2 squares of all other labs. The recommended flower layout is shown below. The two labs labeled 'S' should be given to this function as the seed labs. The quantity of 'L' reactors is not important ... 3 labs can be registered as a flower at RCL6.

```
......
..LL..
.LS.L.
.L.SL.
..LL..
......
```

## Notes

* Currently room orders are placed in action.reallocating when creeps cannot find a needed resource in their room. This should probably get moved into the room tick instead.
* Room orders will take all available resources without checking if the victim room actually needs the resource. So ... try not to place multiple room orders in nearby rooms for the same resource. :)
* Queued reactor reactions will get confused if the same resource is consecutively queued to the same seed lab. i.e. GO followed by GH will get stuck on the G of the GH order.
* Room prototype extensions for powerSpawn and nuker (possibly others) are currently broken.