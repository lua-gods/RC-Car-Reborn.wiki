Its pretty Simple to mod the car, the modding API is made for linking or adding effects to the car with the car properties

## Getting Started
you get access to the API by requiring the `RCmain.lua` like so:
```lua
local RC = require("RCcar.RCmain")
```

## Built in mods
There are also built in mods for the car if you want to learn by tinkering with existing ones:

this example is the `RCcar/wheelApplier.lua`, its purpose is to set what model parts are the car wheels
```lua
local RC = require("RCcar.RCmain")

RC:registerWheel(models.RCcar.model.root.Wheel.FL,4,false,45)
RC:registerWheel(models.RCcar.model.root.Wheel.FR,4,false,45)
RC:registerWheel(models.RCcar.model.root.Wheel.BL,5,true)
RC:registerWheel(models.RCcar.model.root.Wheel.BR,5,true)
```