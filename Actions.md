An action is a particular activity or a task a creep gets assigned to work on. Most tasks also require a target.  
The creep will memorize which task and target it got assigned and commonly resume working on it the next loop. 

**Contents:**  
1. Building  
2. Claiming  
3. Defending  
4. Feeding  
5. Fueling  
6. Guarding  
7. Harvesting  
8. Healing  
9. Idle  
10. Invading  
11. Picking  
12. Repairing  
13. Settling  
14. Storing  
15. Upgrading  
16. Withdrawing  


# 1. Building  

Completion of construction sites to build new structures. 

# 2. Claiming  

Taking over an other controller to control another room. 

Initialized by placing a claim flag (white) into the desired room.  
The creep will move to the room with the claim flag. 
If the controller is already owned be an other player it will attack the controller.  
If the global control level (GCL) is insufficient the creep will reserve the controller, otherwise claim it. 

Once the controller is claimed, the claim flag will be replaced with an settle flag to call pioneers. 

# 3. Defending  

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
   
# 4. Feeding  


# 5. Fueling  


# 6. Guarding  


# 7. Harvesting  


# 8. Healing  


# 9. Idle  


# 10. Invading  


# 11. Picking  


# 12. Repairing  


# 13. Settling  


# 14. Storing  


# 15. Upgrading  


# 16. Withdrawing  


