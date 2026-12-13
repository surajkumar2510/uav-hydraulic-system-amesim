# UAV Hydraulic System Model (Simcenter Amesim)

System-level model of a UAV hydraulic system, built in Simcenter Amesim for DRDO's Aeronautical Development Establishment (ADE) while I was a Project Associate at IIT Madras.

The paper from this work won the **Best Paper Award at IEEE SPACE 2026**, Bengaluru.

## Aircraft and actuators

<img src="uav-actuator-layout.png" alt="UAV with landing gear, door actuators, spoilers and elevons" width="560">

The hydraulic system drives the nose and main landing gear, the gear door actuators, and the flight control surfaces (spoilers and elevons).

## Simulation model

<img src="hydraulic-circuit-amesim.png" alt="Amesim hydraulic circuit" width="560">

- Two independent pump systems with bootstrap reservoirs and isolation valves
- **Undercarriage system:** nose and main landing gear actuators and door actuators, with gear and door selector valves and an emergency selector
- **Flight control system:** six tandem control surface actuators fed from both supplies

## PI tuning

<img src="pi-tuning-displacement-error.png" alt="Displacement error for different P and I gains" width="640">

Closed-loop position control of the actuators, tuned against the actuator load cycle. Raising P from 1 to 3 cuts the peak displacement error during the load step at about 35 s from around 7 mm to under 3 mm, and adding integral action (I = 50) removes the steady-state offset.

## Tools

Simcenter Amesim · hydraulic system modelling · PI/PID control

## Paper 
Link: https://ieeexplore.ieee.org/document/11741582
