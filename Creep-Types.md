The list of creep types reflects only the current state of development and is not complete. On the other hand it's also a matter of strategy, taste, valuation, experience or opinion which and how or how many different creep types are needed. So this list may never be complete (or you may want to add your own types). 

**Contents:**  
[1. Worker](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Creep-Types#1-worker)  
[2. Melee](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Creep-Types#2-melee)  
[3. Ranger](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Creep-Types#3-ranger)  
[4. Healer](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Creep-Types#4-healer)  
[5. Claimer](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Creep-Types#5-claimer)  
[6. Pioneer](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Creep-Types#6-pioneer)  
[7. Privateer](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Creep-Types#7-privateer)  

# 1. Worker

  The worker is the most important unit, which is able to do most of the work to establish your base and infrastructure.

  * __Setup__

    *Body:* An equal amount of CARRY, WORK & MOVE parts. Currently limited to up to 6 of each part.

    *Spawning:*
      * The total amount is limited to a count wich is calculated considering the number of sources and their "accessible fields", which is the number of walkable fields next to a source.   
        Max count formula: `(spawn.room.sourceAccessibleFields * 1.2) + (spawn.room.sources.length * 2)` 
      * The total weight (energy cost of all workers in the room) is also limited considering the amount of sources.  
        Max weight formula: `spawn.room.sources.length * 3600`
      * Will not spawn if available energy (spawn + extensions) is below 30%

  * __Behaviour__

    The creep will always check if it has a memorized action and if its target is still valid. Otherwise it will demand a new order.
    To assigning a new action, a certain order of possible actions will be probed and the first valid action will be assigned.
     
    Action priorization depends on 2 questions:
    * Does the creep carry any energy?
    * Are there any enemy creeps in the same room  

    Also, withdrawing will be preferred over harvesting, when total available energy falls below a configurable level (HIVE_ENERGY_URGENT by default 0.4 = 40%).

    __Action priority__
      * _Carrying no energy & no enemy creeps present_
        * Picking
        * Harvesting
        * Withdrawing
        * Idle
      * _Carrying no energy & enemy creeps present_
        * Withdrawing
        * Harvesting
        * Idle
      * _Carrying some energy & no creeps present_
        * Picking
        * Feeding
        * Repairing (urgents)
        * Building
        * Fueling
        * Storing
        * Upgrading
        * Idle
      * _Carrying some energy & enemy creeps present_
        * Fueling
        * Feeding
        * Repairing (urgents)
        * Building
        * Storing
        * Upgrading
        * Idle  

    > To differenciate beyond the flat list of priorities, each Action has its own limitations when it is valid.  
    > e.g. storing is only valid when there is at least one creep already upgrading etc.
 
# 2. Melee

  The melee is a tough short range soldier. 

  * __Setup__

    *Body:* 2 TOUGH, 1 ATTACK, 3 MOVE and multiplications of this mixture, currently up to 4 multiplications. 

    *Spawning:*
      * The total amount is limited to the number of defense flags (yellow) in the game.  
      * Will not spawn if available energy (spawn + extensions) is below 80% or controller level below 2.

  * __Behaviour__

    If the melee creep is in one of your rooms and there are enemy creeps it will start *defending* (approach enemy and attack, but will not leave ramparts once entered).  
    If there are destroy (orange) or invade (red) flags in the game it will start *invading* (destroy flagged structure / clean room).  
    Otherwise it will move to a nearby defense flag and start *guarding* (wait for enemies). 

# 3. Ranger

  The ranger is a long range soldier. 

  * __Setup__

    *Body:* An equal amount of RANGED_ATTACK & MOVE, currently limited to up to 5 parts each.

    *Spawning:*
      * The total amount is limited to the number of defense flags (yellow) in the game.  
      * Will not spawn if available energy (spawn + extensions) is below 80% or controller level below 5.

  * __Behaviour__

    If the ranger creep is in one of your rooms and there are enemy creeps it will start *defending* (approach enemy and attack, but will not enter ramparts and try to stay at a range of 3 fields to the enemy).  
    If there are destroy (orange) or invade (red) flags in the game it will start *invading* (destroy flagged structure / clean room).  
    Otherwise it will move to a nearby defense flag and start *guarding* (wait for enemies). 

# 4. Healer

  The healer will cure wounded creeps. 

  * __Setup__

    *Body:* 1 HEAL, 1 MOVE

    *Spawning:*
      * The total amount is limited to the number of defense flags (yellow) in the game.  
      * Will not spawn if available energy (spawn + extensions) is below 80% or controller level below 7.

  * __Behaviour__

    If the healer creep is in one of your rooms and there are enemy creeps it will start *healing* (cure wounded or approach friendly creeps).   
    Otherwise it will move to a nearby defense flag and start *guarding* (wait for enemies). 

# 5. Claimer

  The claimer is required to reserve or claim an other room.

  * __Setup__

    *Body:* 2 CLAIM & 2 MOVE parts. 

    *Spawning:*
      * The total amount is limited to the number of claim flags (white) in the game.  
      * Will not spawn if available energy (spawn + extensions) is below 75% or controller level below 3.

  * __Behaviour__

    The creep will move to the room with the claim flag and start claiming (which means claim or reserve (when GCL not sufficient) or attack (when owned by another player) the controller). Will replace the claim flag with a claim.spawn flag once the controller is claimed. 

# 6. Pioneer

  The pioneer is a worker with a different behaviour and other spawning rules. It is used to set up the first structures in newly claimed rooms. Or build structures in neutral rooms.

  * __Setup__

    *Body:* An equal amount of CARRY, WORK & MOVE parts. At least two of each and currently limited to up to 6 of each part.

    *Spawning:*
      * The total amount is limited to four times the number of claim.spawn flags (white/green) in the game plus the number of claim.pioneer flags (white/red).  
      * Will not spawn if available energy (spawn + extensions) is below 75% or controller level below 3.

  * __Behaviour__

    The creep will move to the room with the claim.spawn flag and behave like a normal worker. Removes the claim.spawn flag once the first spawn is constructed. 

# 7. Privateer

  The privateer is used to draw energy from nearby neutral rooms and bring it to its home room (behaving like a worker).

  * __Setup__

    *Body:* An equal amount of CARRY, WORK & MOVE parts. At least two of each and currently limited to up to 6 of each part.

    *Spawning:*
      * The total amount is limited by weight, which is equal to the energy sum of energy used to produce the creeps. Tha maximum weight is 3000 * the number of invade.exploit flags (gred/green) in the game.  
      * Will not spawn if available energy (spawn + extensions) is below 80% or controller level below 3.

  * __Behaviour__

    The creep will move to the room with the exploit flag and pickup or harvest resources. It will bring that energy to its home room and use it like a worker. 

Next Page: [Actions](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Actions)