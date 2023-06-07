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

**the function parameters goes like this:**

## registerWheel
`RC:registerWheel(model_part, wheel_diameter, is_wheel_engine, steer_angle)`
| Parameter       | Type      | Description                                                                                    |
| --------------- | --------- | ---------------------------------------------------------------------------------------------- |
| model_part      | modelPart | The model folder                                                                               |
| wheel_diameter  | Number    | how big the wheel is, in diameters (radius x 2)                                                |
| is_wheel_engine | Boolean   | if the wheel should rotate based on the engine throttle(true), or the distance traveled(false) |
| steer_angle     | Number    | how much the wheel should steer, in degrees                                                    |
