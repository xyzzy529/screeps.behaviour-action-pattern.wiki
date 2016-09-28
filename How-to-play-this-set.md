# *Under construction*

There are many ways how you can play screeps.  
But one code can hardly cover all "styles" and "tastes". 

Code and play-style need to match to be successful. So if you want to use this repository in whole, you should at least know something about the background and ideas of how this pieces came together and the deeper sense in it. 

# Principles and ideas

Not all ideas are already fully implemented. The most important are:

* Minimalistic efficiency
* Automation
* Security

### Minimalistic efficiency

This is probably the most important and most underestimated point.  
When you start screeps, you possess nothing. The first goal is to get a stable economy.  
Stable within all room controller levels, and regardless of the amount of remote rooms (exploitation). 

To reach this goal everything needs to be thought of twice. *"Spawn another creep to build that road?"* That creep will cost energy. Once the road is built it will be superfluous and hang around idle, eventually. "Expansion" is not always the answer, as everything has its costs and income is limited. 

Creep numbers should always be as low as possible! 

Creeps cost energy! They take space (blocking other creeps way, every now and then) and require cpu to be driven. 
You need more of "it"? The first approach should be to make it bigger, instead of making more of them. At least as long as it is possible and makes sense. 

Roads cost energy! They need to be built, cost energy and need to be kept up, consuming even more energy. There is no need for a three lane highway. Not even two. Only at knot points or where creeps are supposed to stand there will be the need for some bypasses. 
Also: most creeps (from within this repository) don't require roads at all, as long as they don't carry any energy (at non-swamp terrain).

Containers cost energy! Same as with roads, with a little twist. Roads decay quite continuously. Containers decay by 5000 hits at once (every 500 or 100 loops). That is half an energy every loop in an owned room, when repaired by tower (at worst case range >= 20).  
When you are in the early levels of a room, this can be quite a lot. Not to speak about the costs of the container itself.

Balancing and spawn rules is the first more complex topic. Get the most out of it, don't waste your energy. 

### Automation


### Security


# RCL Build Guide