### Methods which are called outside main.exports.loop

`Memory` may be unavailable at this point in the execution cycle. Other restrictions? (TODO, discover & document!)

* global.load
* global.getPath
* global.tryRequire
* global.infect
* Extensions.extend
* Creep.extend
* Room.extend
* Spawn.extend
* FlagDir.extend
* global.mainInjection.extend

TODO: diagram