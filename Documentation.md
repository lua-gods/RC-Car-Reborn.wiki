
## Get Camera Transition
```
API:getCameraTransition()
``` 
returns number
* Returns a number ranging from 0 to 1, 0 being the camera is at the player head, 1 being the camera is at the RC car, this smoothly transitions. this can be used to add transitions to custom UI elements.
---
## Register Wheel
```
RC:registerWheel(model_part, wheel_diameter, is_wheel_engine, steer_angle)
``` 
Returns Void
* Registers the givem model part to be a wheel.

| Parameter       | Type      | Description                                                                                    |
| --------------- | --------- | ---------------------------------------------------------------------------------------------- |
| model_part      | modelPart | The model folder                                                                               |
| wheel_diameter  | Number    | how big the wheel is, in diameters (radius x 2)                                                |
| is_wheel_engine | Boolean   | if the wheel should rotate based on the engine throttle(true), or the distance traveled(false) |
| steer_angle     | Number    | how much the wheel should steer, in degrees                                                    |
---