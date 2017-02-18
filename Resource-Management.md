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
Game.rooms['roomName'].placeRoomOrder(<structureId>, <resourceType>, <amount>);
```
This function creates a finite room order for a resource that other rooms will try to fulfill. This is a multistage process that can take some time.

First the order is placed which populates a data structure in room.memory.resources.orders. Then we wait for room tick which by default occurs every 500 ticks (or we get impatient and manually run room.updateRoomOrders()). At that point other rooms will be searched for the needed resource (currently only resources in storage and terminals are considered in rooms that have both) starting with the nearest room. If the room has the needed resource it will populate two data structures. One in the room with the original order in room.memory.resources.orders[orderIdx].offers and one for the room making the offer in offeringRoom.memory.resources.offers.

At that point the room tick will process the room.terminalBroker() function which has been extended to run room.fillARoomOrder() if it doesn't have anything else to do. This will see if any of the room's current offers are ready. If there is enough of the resource in the terminal it will send it right then. Otherwise it will place a finite structure order for the resource. At that point we have to wait for creeps to move the resource into the terminal and then for the next room tick.

### room.placeReactionOrder(...)
```javascript
Game.rooms['roomName'].placeReactionOrder(<labId>, <resourceType>, <amount>);
```
Here's where it gets fun. :)

This function will tell a lab to start creating a finite amount of a given resource (unless you use the totally valid javascript value Infinity for the amount of course). The chosen lab will become the master lab. The function will then attempt to find nearby labs to use as slave labs. This currently works reliably for single tier reactions. Automatic selection for multi tier reactions is very sketchy right now and will be improved. The current plan is to focus on the flower layout due to its versatility:

```
.......
..LL.L.
.LL.LL.
.L.LL..
.......
```

Data is stored in room.memory.resources[structureType][structureIdx] next to the structure orders.

_Logxen: This function is probably going to get an extra (optional) parameter to help control the labs. sometimes one wants to make several different compounds. sometimes one wants to use all 10 labs to make one compound as fast as possible._

## Notes

* Currently room orders are placed in action.reallocating when creeps cannot find a needed resource in their room. This should probably get moved into the room tick instead.
* Multi-tier lab reactions are currently really dumb when selecting slave labs. What happens is this: master lab finds all labs in range 2, then chooses the first 2 to have been constructed as the slave labs. the slaves then repeat this process as necessary. this is very naive and will _usually_ fail with a normal lab layout like flower.
