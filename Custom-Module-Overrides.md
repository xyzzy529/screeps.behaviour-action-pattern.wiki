It is possible to have you own custom changes without touching the original files.  
Let's take a common case and assume you want to make individual changes on the parameter file. 

## Option 1: Full file override 

You can create a custom module. To do this, copy file `parameter.js` and rename it to `custom.parameter.js`. 
Make changes to your new file and deploy to screeps. 
To save some cpu, the program will not look for new custom overrides automatically. To tell it to do so call `getPath('parameter', true)` from the console. The response should be `custom.parameter`. 

You can do this for every file, except main.js. 

If you push commits to the repository you custom override files will be ignored.

## Option 2: Partial override

