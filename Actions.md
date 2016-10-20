An action is a particular activity or a task a creep gets assigned to work on. Most tasks also require a target.  
Additionally to the rules described below, most Actions limit target assignments to a certain amount of max creeps (e.g. only one creep per construction site).  
The creep will memorize which task and target it got assigned and will commonly resume working on it the next loop.  

**Contents:**  
[1. Building](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#1-building)  
[2. Charging](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#1-charging)  
[3. Claiming](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#3-claiming)  
[4. Defending](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#4-defending)  
[5. Dismantling](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#5-dismantling)  
[6. Feeding](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#6-feeding)  
[7. Fueling](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#7-fueling)  
[8. Guarding](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#8-guarding)  
[9. Harvesting](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#9-harvesting)  
[10. Healing](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#10-healing)  
[11. Idle](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#11-idle)  
[12. Invading](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#12-invading)  
[13. Picking](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#13-picking)  
[14. Repairing](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#14-repairing)  
[15. Reserving](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#15-reserving)  
[16. Robbing](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#16-robbing)  
[17. Storing](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#17-storing)  
[18. Travelling](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#18-travelling)  
[19. Uncharging](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#19-uncharging)  
[20. Upgrading](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#20-upgrading)  
[21. Withdrawing](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions#21-withdrawing)  


# 1. Building  

Completion of construction sites to build new structures. 

# 2. Charging  

Fill a link or container. 

Target assignment will evaluate link/container functions (determined by their position) and their level. 

# 3. Claiming  

Taking over an other controller to control another room. 

Initialized by placing a claim flag (white) into the desired room.  
The creep will move to the room with the claim flag. 
If the controller is already owned be an other player it will attack the controller.  
If the global control level (GCL) is insufficient the creep will reserve the controller, otherwise claim it. 

Once the controller is claimed, the claim flag will be replaced with an settle flag to call pioneers. 

# 4. Defending  

Attacking the closest hostile creep in the room. Hostile healers preferred.  

* If the defending creep is a melee:  
  * Move to the assigned hostile if the defending creep is not standing inside a rampart or would not leave a rampart with that move. 
  * Try to attack the target
  * If the target is out of range attack any adjacent enemy creep.

* If the defending creep is a ranger: 
  * if distance to target > 3 & next field is not a rampart approach target
  * if distance to target < 3 move away from target
  * if more than 2 creeps within 3 fields range do a mass attack
  * else if target is within range attack it
  * else if there is any other enemy in range attack it
   
# 5. Dismantling  

Deconstruction of structures. Requires a WORK part. 

May be initialized by placing a destroy.dismantle flag on top of a structure. 

# 6. Feeding  

Fill energy of Spawn and Extensions. 

# 7. Fueling  

Fill energy of towers (or nukers - not yet implemented). 

Target assignment will only assign towers with energy below a certain value if there are no enemy creeps in the room.  
Formula: `tower.energy < tower.energyCapacity * (1-(0.18/tower.room.towers.length))` 

> For comparison:   
> When there is no enemy creep, towers will only use up to `0.2/tower.room.towers.length` of their energy for repairs

# 8. Guarding  

Move to a defense flag and wait for entering hostile creeps. 

Flag assignment will first try to distribute creep types equally (same amount of melees at each flag etc.. ), then look for the nearest flag.

Code:  
```javascript
var flags = _.sortBy(_.filter(Game.flags, function(f){ return f.color == FLAG_COLOR.defense; }),
  function(o) {
    var occupation = ( o.creeps && o.creeps[creep.memory.setup] ? o.creeps[creep.memory.setup].length : 0);  
    var distance = creep.pos.getRangeTo(o); // = Infinity if in another room  
    return (occupation + (distance == Infinity ? 0.9 : distance/100));  
  }  
);  
if( flags && flags.length > 0 ) return flags[0];
```

# 9. Harvesting  

Harvest energy from a source. 

Target assignment will set the source with least amount of currently harvesting creeps and will never assign more than 1.5 times the amount of accessible fields (walkable fields next to the source). 

# 10. Healing  

Heal injured creeps. 

Move to assigned target creep. If the target is wounded & adjacent it will be healed. Otherwise, if its within 3 fields range a ranged heal will be executed.  

Target assignment will assign the creep with highest diffenerce to its max Hits.  
If there is no wounded creep a melee gets assigned, otherwise a ranger or finally any owned creep.

# 11. Idle  

It seems as if there is nothing the creep can actually do. So get out of the way of the busy creeps! 

The creep will move to the idle flag (green) of the current room, or of the creeps home room (spawning) if there is no idle flag in the current room. This Action will not get memorized but the creeps action memory gets erased (to force a retry in the next loop). 

# 12. Invading  

Attack every enemy and enemy structures in a room. 

If there are any destroy flags, those will be targeted first.  
Otherwise the creeps moves into the room with invade flag.  

Inside the room targets will be assigned using the following priority:  
* nearest hostile healer (creeps having a HEAL part)
* nearest hostile offensive (creeps having a ATTACK or RANGED_ATTACK part)
* nearest hostile tower
* nearest hostile creep
* nearest hostile spawn
* nearest hostile structure
* nearest hostile construction site

If there is no target in the room the flag will be removed. 

# 13. Picking  

Pick up some resources laying on the ground. 

Target assignment will prefer non-energy resources.

# 14. Repairing  

Repair damaged structures. 

Target assignment will only assign urgent cases with hits below a configurable threshold (`LIMIT_CREEP_REPAIRING = 1000`). 
> Towers do the common repairing beyond LIMIT_CREEP_REPAIRING . This creep action is only a fallback for urgent cases or for early levels.

# 15. Reserving  

Reserve a neutral controller. 

Initialized using a claim.reserve flag in the target room (white/gray). 

# 16. Robbing  

Take energy or minerals from foreign structures. 

Initialized using an invade.robbing flag in the target room. 

# 17. Storing  

Put energy into the storage. 

Is only possible, when there is at least one creep upgrading and the amount of energy is below a configurable limit (`LIMIT_STORAGE_ENERGY = 500000`).

# 18. Travelling  

Move to an other room. 

# 19. Uncharging  

Take energy or minerals from a container or link. 

# 20. Upgrading  

Upgrade the controller.

# 21. Withdrawing  

Draw energy out of the storage. 

Only allowed, when available energy (spawn + extensions) is below 100% or total missing energy in towers sums up to at least 500. 

Next Page: [Settings & Tuning](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Settings-&-Tuning)