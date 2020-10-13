# [calc_conditional_avg](https://github.com/dlashua/pyscript-calc_conditional_avg)

Calculates an average, conditionally.

It takes the average of multiple sensors, but only includes that sensor in the average if a condition is met.

A use case for this would be to calculate the average temperature of any occupied rooms.

# [calc_setpoint](https://github.com/dlashua/pyscript-calc_setpoint)
Adjusts the setpoint of your `climate` device based on a custom temperature sensor.

Many thermostats are not positioned in an ideal location to sense the temperature of the rooms you care about. This adjusts the setpoint according to that measured temperature and its difference from the temperature measured at the Thermostat.

# [occupancy_manager](https://github.com/dlashua/pyscript-occupancy_manager)
Uses a variety of input sensors (motion sensors, door sensors, device power sensors, etc) as well as event triggers (a light turning on, a door opening, etc) to determine if a room is occupied.

This combines many complicated automations into one simple configuration.
