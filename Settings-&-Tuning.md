**Contents:**  
[1. Global Parameters](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Settings-&-Tuning#1-global-parameters)  
[2. How to adjust Population?](https://github.com/cyberblast/screeps.behaviour-action-pattern/wiki/Settings-&-Tuning#2-how-to-adjust-population)

# 1. Global Parameters

Global Parameters can be found in file *global.js*.  

* CHATTY  
  Creeps will say their current Action

* SAY_PUBLIC  
  Creeps talk public

* DEBUG  
  Logs more details to console

* LIMIT_CREEP_REPAIRING  
  Structures whose hits go below this value are treated as urgent repair, which will allow creeps to repair them (not only towers). 

* LIMIT_STORAGE_ENERGY  
  Max amount of energy in storage

* TIME_REPORT  
  Loops between room reports. Will be evaluated using `Game.time % TIME_REPORT == 0`.

* INTRUDER_REPORT_DELAY  
  Time range (minutes) to collect intruder reports. Will be evaluated using `Game.notify(message, INTRUDER_REPORT_DELAY)`.


# 2. How to adjust Population?


