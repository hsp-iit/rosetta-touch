# Rosetta Touch

**A force-matched tactile dataset across sensors:** the same contacts, recorded on different tactile sensors with the
applied force matched across them.

Tactile models and policies trained on one sensor rarely survive a change of sensor, or even a change of unit of the
same sensor model, because each device turns the same contact into a different signal. Rosetta Touch records the same
contacts on several tactile sensors: an admittance-controlled robot presses indenters into each sensor along identical,
seeded force trajectories, so force, contact location, indenter geometry and contact phase are shared across sensors,
while each gel's own response is not. Every frame of one sensor can then be paired with the frames of every other
sensor that recorded the same physical state.

![The same press recorded on three sensors](assets/same_press_three_sensors.png)

*One press recorded on DIGIT, GelSight Mini and Daimon: the same trial of the ring indenter at the centre of the contact
area (4.3 N normal, 0.7 N tangential force), and the force measured in the three recordings of that trial.*

## Status

Collection is ongoing. Recorded so far:

| Sensor | Unit | Indenters | Trials |
|---|---|---|---|
| DIGIT | 2 | 23 | 21,735 |
| GelSight Mini | 1 | 23 | 21,735 |
| Daimon (DM-Tac WM) | 1 | 23 | 21,735 |
| DIGIT | 1, 3 | 3 | 150 each |
| GelSight Mini | 2 | 3 | 150 |
| Daimon | 2 | 3 | 150 |
| **Total** | **7 units** | | **65,805** |

On the main unit of each sensor, every indenter has 945 trials: 63 contact points on a 2 mm grid × 15 force
trajectories. The further units were recorded on three indenters (5 contact points × 10 trajectories) as a test set
for transfer to new units.

Under way:

- **A fourth sensor family:** XELA uSkin, a magnetic three-axis taxel sensor.
- **Two units of every sensor family.** DIGIT needs them most, since its units are known to generalise poorly to one
  another; for GelSight Mini and Daimon, whose units are much more consistent, the second unit is mainly a check.
- **About 50 indenters.**
- **Force trajectories modelled on manipulation:** grip force followed by load force, tangential force changing direction at constant grip, grip-force cycling, faster loading and release, and long holds.

## What is recorded

![The 23 indenters, each imprinted on GelSight Mini](assets/indenters.png)

*The 23 indenters recorded so far, each as imprinted on GelSight Mini.*

- **Rig.** An omega.3 delta robot (Force Dimension) moves the indenter under admittance control. An ATI Nano17
  force/torque sensor between the robot and the indenter measures the applied force at about 770 Hz.
- **Sensors.**
  - **DIGIT and GelSight Mini:** RGB images (320 × 240) at 30 and 20 Hz.
  - **Daimon:** an in-plane deformation field and depth, in micrometres, at 30 Hz.
- **Force plans.** Each trial loads from a 0.2 N home force to a target force, holds it for 1 s and unloads.
  - **Targets:** sampled inside a force envelope that no sensor slips under, at normal forces up to 8 N, with ramp rates of 0.2–1.5 N/s.
  - **Shared plan:** every sensor executes the same seeded plan.
- **Per run** (one sensor unit, one indenter):
  - the force plan and run configuration;
  - the force/torque stream, with the applied force in the sensor frame and the trial phase;
  - the robot state;
  - the tactile frames with their timestamps.
  - Every trial also records a no-contact reference frame during the approach.
- **Labels per frame:**
  - applied force (Fx, Fy, Fz);
  - contact point, in the sensor frame and in a frame common to all sensors;
  - indenter;
  - phase: loading, hold or unloading.
- **Pairing.** Frames of two sensors are paired within a trial by nearest measured force in the same phase, never
  across loading and unloading. Across the 1.6 million pairs built so far, paired frames differ by a median of about
  0.01 N in normal force and 0.02–0.03 N in tangential force.

## Access

**Partial dataset:** the data recorded so far are available on request. Email **Gabriele M. Caddeo**
(gabriele.caddeo@iit.it) with your name, affiliation and intended use.

**Complete dataset:** it will be released in this repository under a
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) licence once collection ends. It will come with:

- the calibration;
- the pairing manifests;
- data loaders;
- an encoder trained on the data.

## Paper

J. Hou, G. M. Caddeo, P. Marra, F. Donato, R. Camoriano and L. Natale, *Rosetta Touch: a force-matched tactile dataset across sensors*, preprint, 2026. The link will be added here once the preprint is online.

```bibtex
@misc{hou2026rosettatouch,
  author = {Hou, Jingchao and Caddeo, Gabriele M. and Marra, Pasquale and Donato, Francesco and Camoriano, Raffaello and Natale, Lorenzo},
  title  = {Rosetta Touch: a force-matched tactile dataset across sensors},
  year   = {2026},
  note   = {Preprint}
}
```

## Authors

Jingchao Hou<sup>1,2</sup>, Gabriele M. Caddeo<sup>1</sup>, Pasquale Marra<sup>1</sup>, Francesco Donato<sup>1</sup>,
Raffaello Camoriano<sup>2</sup> and Lorenzo Natale<sup>1</sup>

<sup>1</sup> Humanoid Sensing and Perception, Istituto Italiano di Tecnologia, Genova, Italy
<sup>2</sup> Politecnico di Torino, Torino, Italy

## Acknowledgements

We thank Daimon Robotics for their support.
