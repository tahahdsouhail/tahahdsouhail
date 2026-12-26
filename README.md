# Taha Souhail Haddaoui

**[Research portfolio](https://tahahdsouhail.github.io/research/)** · [Academic CV (PDF)](https://tahahdsouhail.github.io/research/Haddaoui_Research_CV.pdf) · [Portfolio (PDF)](https://tahahdsouhail.github.io/research/Haddaoui_Research_Portfolio.pdf)

I’m an automation and control engineer in Oran, Algeria, with a master’s in Automation and Industrial Computing from USTO-MB. I’m looking for research opportunities in **adaptive learning, robotics and control**. My work asks how a system should respond when the measurements it receives tell only part of the story.

## [Multimodal Adaptive Intelligent Tutoring System](https://github.com/tahahdsouhail/multimodal-adaptive-intelligent-tutoring-system)

For my master’s thesis, I connected a computer vision pipeline to an adaptive tutor. The tutor measures changes in **30 facial movement channels** against each learner’s baseline. It checks how long a cue persists before requesting a change in the lesson. A sustained sign of confusion can prompt two turns of clearer explanation. When a learner appears stuck, the tutor also requests an easier task.

The learner’s answers drive **Bayesian knowledge tracing** for each concept. A policy based on Bloom’s taxonomy selects the next task, and spaced review brings earlier material back. In a [separate learning-cycle prototype](https://github.com/tahahdsouhail/multimodal-adaptive-intelligent-tutoring-system/tree/main/learning-cycle), I ranked teaching strategies and paired each intervention with a follow-up question on the same concept.

[Facial cues](https://github.com/tahahdsouhail/multimodal-adaptive-intelligent-tutoring-system/blob/main/src/lyssa_6_1.py#L611) · [How the lesson changes](https://github.com/tahahdsouhail/multimodal-adaptive-intelligent-tutoring-system/blob/main/src/kindergarden_6_1.py#L1742) · [Knowledge tracing](https://github.com/tahahdsouhail/multimodal-adaptive-intelligent-tutoring-system/blob/main/src/knowledge_tracing_6_1.py) · [System architecture](https://github.com/tahahdsouhail/multimodal-adaptive-intelligent-tutoring-system#system-architecture)

[![Original Fourier analysis curriculum with concepts and connections](https://raw.githubusercontent.com/tahahdsouhail/multimodal-adaptive-intelligent-tutoring-system/main/figures/map.png)](https://github.com/tahahdsouhail/multimodal-adaptive-intelligent-tutoring-system/blob/main/figures/map.png)

*The Fourier analysis curriculum in my tutor. Each node is a concept the learner can explore.*

| Learning tools I built | What to inspect |
| --- | --- |
| [Knowledge graph extraction](https://github.com/tahahdsouhail/knowledge-graph-extraction) | [A map of a control paper](https://github.com/tahahdsouhail/knowledge-graph-extraction#a-control-paper-as-a-graph-of-arguments) with 30 labelled connections, four extraction runs with 12–341 nodes and an OCR stage for equations. |
| [Worked-example extraction](https://github.com/tahahdsouhail/worked-example-extraction) | How problems, solution steps and practice items are tied to theory concepts and sources. |

## Robot control and perception

### [Furuta pendulum control](https://github.com/tahahdsouhail/furuta-gp-mpc)

**MATLAB · Simulink · Gaussian processes · Model predictive control**

I built a nonlinear Simulink plant and implemented Gaussian process predictive control in MATLAB. I traced a saturation problem to the way the model combined voltage and angular acceleration, rescaled the command using the motor gain and revised the arm model input. On the same eight-second simulated trajectory, the direct-voltage controller reached the motor limit on **400 of 400 commands**. The gain-scaled controller stayed within the limit on every step and tracked the arm reference with **0.1753 rad RMSE**.

[Compare the controllers](https://github.com/tahahdsouhail/furuta-gp-mpc#what-changed-in-the-model) · [Original plots](https://github.com/tahahdsouhail/furuta-gp-mpc/tree/main/figures) · [Simulation records](https://github.com/tahahdsouhail/furuta-gp-mpc/tree/main/results)

### [Visual inverse kinematics for a soft arm](https://github.com/tahahdsouhail/soft-arm-visual-ik)

**MATLAB · Continuum robotics · Convolutional neural networks**

I modelled the arm’s geometry, generated a reference library and trained a convolutional network to predict six force commands from the target, current pose and current forces. I studied how image shifts, occlusion and stiffness affect the feedback loop across **65 recorded trials**. Two poses with tip heights **90 mm apart** produced identical top views. The saved geometry and images show why a perfect pixel match can still leave a positioning error.

[Inspect the two poses](https://github.com/tahahdsouhail/soft-arm-visual-ik#what-the-camera-sees) · [Arm model](https://github.com/tahahdsouhail/soft-arm-visual-ik/blob/main/matlab/arm_static_forward_step2_tuned.m) · [Closed-loop experiments](https://github.com/tahahdsouhail/soft-arm-visual-ik/tree/main/matlab/step8_experiments)

These two studies reproduce published methods as coursework.

## Hardware and experimentation

### [Twin-rotor drone rig](https://github.com/tahahdsouhail/drone-rig-control)

I contributed to the Arduino firmware and bench experiments on a three-degree-of-freedom helicopter rig. The vertical loop reads a quadrature encoder, estimates angular rate and combines state feedback with integral action. [Trace the nominal 100 Hz controller](https://github.com/tahahdsouhail/drone-rig-control/blob/main/firmware/drone/drone.ino#L84-L156).

### [Vending machine electronics](https://github.com/tahahdsouhail/vending-machine-electronics)

As a co-founder of AVM Electronics, I designed the inventory circuits, programmed the main microcontroller in C++ and presented the project to our university incubator. The drawings show how six shelves can share a sensor input. A separate Arduino test controls six servos through an I²C driver.

[Select a shelf](https://github.com/tahahdsouhail/vending-machine-electronics/blob/main/figures/shelf-selection.png) · [Read a sensor](https://github.com/tahahdsouhail/vending-machine-electronics/blob/main/figures/sensor-readout.png) · [Drive the servos](https://github.com/tahahdsouhail/vending-machine-electronics/blob/main/figures/servo-circuit.png)

## Modelling, motion and embedded systems

| Project | Engineering question |
| --- | --- |
| [Furuta system identification](https://github.com/tahahdsouhail/furuta-system-identification) | How can a local ARX model fitted near upright inform an RST controller? Compare the 1,427-row log, saved parameters and MATLAB and Python implementations. |
| [PUMA 560 trajectory planning](https://github.com/tahahdsouhail/puma-560-trajectory-planning) | How does a prescribed Cartesian path change the inverse kinematics problem during a 0.4 m translation and a 90° rotation? |
| [Hexapod kinematics](https://github.com/tahahdsouhail/hexapod-kinematics) | How do the joint rates of three supporting legs determine body motion? |
| [Balance control in MuJoCo](https://github.com/tahahdsouhail/mujoco-balance-control) | How do state feedback and actuator interfaces differ for a biped, a bicycle robot and an inverted pendulum? |
| [Gaussian process control in MuJoCo](https://github.com/tahahdsouhail/furuta-mujoco-gpmpc) | Can online optimisation meet a 20 ms deadline? I examined 100 solver updates in a Python implementation. |
| [Embedded control and digital logic](https://github.com/tahahdsouhail/embedded-control-projects) | How do two clocked door controllers handle competing access requests? Includes a Verilog testbench. |

My bachelor’s project was a **four-input electronic coin counter**. I also contributed to proposals for a water-quality robot and an automated Azolla growing system. [Project roles and industrial experience](https://tahahdsouhail.github.io/research/#projects).
