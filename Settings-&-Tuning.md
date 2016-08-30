**Contents:**  
[1. Global Parameters](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Settings-&-Tuning#1-global-parameters)  
[2. How to adjust Population?](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Settings-&-Tuning#2-how-to-adjust-population)

# 1. Global Parameters

Global Parameters can be found in file *parameter.js*.  

* CHATTY  
  Creeps will say their current Action

* SAY_PUBLIC  
  Creeps talk public

* DEBUG  
  Logs more details to console

* LIMIT_URGENT_REPAIRING  
  Structures whose hits go below this value are treated as urgent repair, which will allow creeps to repair them (not only towers). 

* LIMIT_STORAGE_ENERGY  
  Max amount of energy in storage

* TIME_REPORT  
  Loops between room reports. 

* HIVE_ENERGY_URGENT  
  Relative amount of energy in spawn & extensions. If the available energy goes below this limit, withdawing energy will be preferred over harvesting (for new assignments only) and more creeps are allowed for feeding. 

* TOWER_REPAIR_LIMITS  
  Mapping between room controller level (RCL) and a max limit for towers to repair structures (e.g. walls can be repaired quite high which is not necessary in lower levels)

* TIME_ZONE  
  Times in notifications use server time. To display local time, a timeshift is required. This is the zone offset in hours (-12 through +12) from UTC.

* USE_SUMMERTIME  
  Boolean to define if you also want to calculate your local time regarding summertime. Please change isSummerTime in global.js to define the timerange when it is summertime in your zone. 

* SPAWN_INTERVAL  
  Loops between regular spawn probe

* MEMORY_RESYNC_INTERVAL  
  Interval to reload spawns & towers present in a room (will be cached)

* GAP_REPAIR_DECAYABLE  
  Defines the missing hit points required before decaying structures get repaired

* REPORT_MAX_LENGTH  
  Max length (in characters) of a message to be send via notify. Statistic reports use this to truncate messages. 

* REPORTS_PER_LOOP  
  Maximum amount of statistic notifications per loop. Messages will get cached until finally sent. 

# 2. How to adjust Population?

Population, the amount of each creep type present, is controlled by adjusting spawning rules.  
Spawning rules are defined in the Setup files for each creep type. 

The spawn will always try to build as many and as big creeps as possible. Thus each *Setup* contains limitations how big or how many creeps it is allowed to produce. 
Those limits may get exceeded: If the current value is below a threshold it will be assumed to be valid to produce, but the new creep may finally exceed the threshold.  

A regular probe of the spawn will occur every 10 loops. It will then check if it's possible to produce a new creep using this order:   
 1. Worker  
 2. Melee  
 3. Ranger  
 4. Healer  
 5. Claimer  
 6. Pioneer  
 7. Privateer  
 
The spawn will probe Setup.isValidSetup(spawn) for each type to determine, if a creep of this type should be build (where *Setup* is refered to as the creep types Setup object).  

There are 2 options to modify spawning rates:  
 1. overriding *isValidSetup* in the creep types Setup file to define a completely custom rule  
 2. adjusting some certain other values which will be combined using the standard *isValidSetup*  

For option 1 it's quite simple. Return true when a creep should be built.  
For option 2 I'm going to describe the parameters.  

__Parameters to adjust spawning rates__  
* Setup.globalMeasurement  
  This boolean value defines, if comparisons with the existing population should be made room wide or globally. e.g. maxCount may define the maximum amount of creeps in the room or globally existing.

* Setup.minControllerLevel  
  Defines the minimum level the room controller must have to allow spawning of the creep type. 

* Setup.minAbsEnergyAvailable  
  The minimal absolute amount of energy that must be available (contained in spawn or extensions) to allow spawning. May also be used to set/raise min. multiplicator level for part counts. 

* Setup.minEnergyAvailable(spawn)  
  The minimal relative amount of energy that must be available (contained in spawn or extensions) to allow spawning. A number between 0 and 1.  
0 = empty/allow always, 1 = 100%/only when full

* Setup.maxCount(spawn)  
  The maximal amount of creeps of that type, which is allowed at a time. May refer to room or game population (Setup.globalMeasurement). 

* Setup.maxWeight(spawn)  
  Population is not only profiled using creep counts, but also using their weight, which is their price of energy. This function defines the maximal sum of weight from all creeps of that type, which is allowed at a time. May refer to room or game population (Setup.globalMeasurement). 

Back to [Wiki Home](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki)