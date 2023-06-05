**Welcome to the appa wiki!**



# Contents
* [Getting Started](#getting-started)
* [Basic Usage](#basic-usage)
* [Advanced Plotting](#advanced-plotting)
* [Advanced Trajectories](#advanced-trajectories)
* [Appa Toolbox](#appa-toolbox)

# Getting Started

* You can download appa from [PyPI](https://pypi.org/project/appa/)
* Use one of the [examples](https://github.com/coope248/appa/tree/main/examples) to see how appa is used and the kind of outputs to expect
* Read through the rest of the wiki for more detailed information on how to use appa
***
# Basic Usage

Appa has two basic classes that are used to calculate trajectories. The first is the **Propagator** class. Importing the class and creating a basic propagator (central body of Earth and no perturbations) can be seen in the following code:

```python
from appa import Propagator
basic_propagator = Propagator()
```

To use the propagator, there must be a **Spacecraft** object to use it with. This object holds the physical data and trajectory history. To import the class and create a spacecraft in a 500km altitude circular orbit see the code below that also introduces appa's built in dictionary of celestial bodies.

```python
import math
from appa import Spacecraft
from appa import bodies

earth_radius = bodies["EARTH"]["radius"]
earth_mu = bodies["EARTH"]["mu"]

parking_orbit_radius = earth_radius + 500
parking_orbit_velocity = math.sqrt(earth_mu/parking_orbit_radius)

initial_time = 0 #defined in seconds since J2000
initial_position = [parking_orbit_radius, 0, 0]  # [x, y, z]
initial_velocity = [0, parking_orbit_velocity, 0]  # [vx, vy, vz]
initial_state = initial_position + initial_velocity

sc = Spacecraft(initial_time, initial_state)
```

Finally, to propagate the spacecraft's trajectory use the propagate method of the spacecraft object. To see the trajectory plotted, use the plot method. A basic example is seen below

```python
final_time = initial_time + 6000
dt = 10
sc.propagate(basic_propagator,final_time,dt)
sc.plot()
```
![](https://github.com/coope248/appa/blob/main/images/Basic_Usage.png)
# Advanced Plotting

The simple example given is just the most basic way to plot a single trajectory. There are many ways to customize and improve the orbital visualizations.

## Plotting Multiple Trajectories
Multiple spacecraft trajectories can be added to a plot by using the plotly figure returned by the plot method. The code below creates two spacecrafts and plots them on the same figure.

```python
import math
from appa import Propagator
from appa import Spacecraft
from appa import bodies

basic_propagator = Propagator()


earth_radius = bodies["EARTH"]["radius"]
earth_mu = bodies["EARTH"]["mu"]

parking_orbit_radius = earth_radius + 500
parking_orbit_velocity = math.sqrt(earth_mu/parking_orbit_radius)

initial_time = 0 #defined in seconds since J2000
initial_position = [parking_orbit_radius, 0, 0]  # [x, y, z]
initial_velocity = [0, parking_orbit_velocity, 0]  # [vx, vy, vz]
initial_state = initial_position + initial_velocity

sc = Spacecraft(initial_time, initial_state)

initial_velocity = [0, parking_orbit_velocity + 0.2, 0]
initial_state = initial_position + initial_velocity

sc2 = Spacecraft(initial_time, initial_state)



final_time = initial_time + 6000
dt = 10
sc.propagate(basic_propagator, final_time, dt)
sc2.propagate(basic_propagator, final_time, dt)
figure = sc.plot(show=False)
sc2.add_plot(figure)

```
![](https://github.com/coope248/appa/blob/main/images/Plotting_Multiple_Trajectories.png)

## Trace Colors
It may be hard to tell the difference between two trajectories. You can change the plot color for a spacecraft by setting the color property of the spacecraft object or by passing the color via the keyword argument to either the `plot` or `add_plot` methods. The color property is a tuple of RGB values from 0 to 255. A snippet of the previous code is modified below to change the color of both traces.

```python
sc.color = (0,255,0)
figure = sc.plot(show=False)
sc2.add_plot(figure,color=(255,0,0))
```
![](https://github.com/coope248/appa/blob/main/images/Trace_color.png)

## Spacecraft Naming

It may be useful to give each spacecraft object a name that is more descriptive. This can be done by setting the name property of the spacecraft object or by passing the keyword argument to the `plot` or `add_plot` methods. The code snippet has been modified further to show an example of spacecraft naming.

```python
sc.color = (0,255,0)
sc.name = "Circular Orbit"
figure = sc.plot(show=False)
sc2.add_plot(figure,color=(255,0,0), name="Elliptical Orbit")

```
![](https://github.com/coope248/appa/blob/main/images/Spacecraft_Naming.png)
## Adding Celestial Bodies

Appa can use ephemeris data to plot celestial bodies from the years 1950 to 2050. This is done using the appa toolbox. The following code imports the toolbox with the ephemeris data and plots a few celestial bodies over a timeframe. These methods can be used almost interchangeably with the spacecraft `plot` and `add_plot` methods.

```python
from appa import toolbox as tb

tb.load_ephemeris()

initial_time = -1000000000
final_time = 1000000000
time_frame = (initial_time, final_time)

dt = 10000
frame = "ECLIPJ2000"
observer = "SUN"

fig = tb.plot_body("MERCURY BARYCENTER", time_frame, dt,frame, observer, show=False, color=(150,150,150))
tb.add_body_plot(fig,"VENUS BARYCENTER", time_frame, dt,frame, observer, show=False, color=(181,109,58))
tb.add_body_plot(fig,"EARTH BARYCENTER", time_frame, dt,frame, observer, show=False, color=(0,0,255))
tb.add_body_plot(fig,"MARS BARYCENTER", time_frame, dt,frame, observer, show=False, color=(255,0,0))
fig.show()
```
![](https://github.com/coope248/appa/blob/main/images/Celestial_Plotting.png)

# Advanced Trajectories

## Orbital Perturbations
So far, all of the propagators have been purely two-body orbits (Earth and the spacecraft). To add more fidelity to the simulated trajectory, we must add perturbations to the propagator. This can be done by passing the perturbations in a list to the Propagator object constructor or using the `add_perturbation` method. The currently supported perturbations and their string values are listed below.

* Low Thrust Maneuver (`"low_thrust"`) -- uses the spacecraft's thrust property to add to the acceleration calculated by the EOMs
![](https://github.com/coope248/appa/blob/main/images/low_thrust_screenshot.png)

* J2 (`"J2"`) -- takes into account the oblateness of Earth
![](https://github.com/coope248/appa/blob/main/images/J2.png)

* Atmospheric Drag (`"atmo_drag"`) -- uses the spacecraft's 'ballistic_coefficient' property to calculate the drag due to Earths atmosphere

## Multi-body System
You may also want to take the gravities of other bodies into consideration. To do this, set the propagator object's bodies property to a list of bodies to be included (using all caps, similar to using `plot_body` or `add_body_plot` from the toolbox) An example of two spacecraft with the same initial conditions, with one taking into account the moon's gravity and one using only a two-body propagator, is shown below.

![](https://github.com/coope248/appa/blob/main/images/Multibody_System.png)

## Stop Conditions
The `propagate` method also accepts a keyword argument called `stop_cond` which allows you to pass a list of functions that are in the form of `stop_bool = func(time,state)`. If **any** function in the list returns true, the propagation is stopped. The appa toolbox contains a set of built-in stop condition functions that can be used (along with the functools partial function) to create common stop conditions.

![](https://github.com/coope248/appa/blob/main/images/Stop_Conditions.png)

**Note:** the dt value used for the propagation can greatly affect how close to the actual stop condition it is possible to stop at.

# Appa Toolbox
Appa includes a toolbox with some useful functions for plotting or analyzing trajectories and orbital states. These are used frequently when creating specific orbits, creating stop condition functions, and plotting orbital information