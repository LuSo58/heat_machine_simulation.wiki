The heat machine simulation program is supposed to calculate the power a heat machine (only diesel 4-stroke for now) using discrete calculations on the PV diagram of the machine.

# Dependecies
* JRE >= 1.8.0
* JavaFX >= 8.0 (Bundled with oracle JRE >= 1.8.0)

# Support
* Cross-platform (it's Java, man)

# Usage
## As a program
Fill out all the fields and press start. The program will calculate all the milestones of a thermodynamic cycle, show how the thermodynamic variables will change over time and animate the 4-stroke diesel engine and it's diagram synced all together. You can press pause or stop (to pause or stop the animation). The program recalculates the simulation after stop and then start is pressed (not if pause is pressed).

## As a library
The program is very "single purpose" for now. In the future, it will provide an API for calculating isothermic, isobaric, isochoric and adiabatic curves (as an array of points), combining these curves to make a cycle and calculating the work and power. 