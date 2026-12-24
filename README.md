# Taha Souhail Haddaoui

**[Research portfolio](https://tahahdsouhail.github.io/research/)** · [Academic CV (PDF)](https://tahahdsouhail.github.io/research/Haddaoui_Research_CV.pdf) · [Portfolio (PDF)](https://tahahdsouhail.github.io/research/Haddaoui_Research_Portfolio.pdf)

I’m an automation and control engineer in Oran, Algeria, with a master’s in Automation and Industrial Computing from USTO-MB. I’m looking for research opportunities in **adaptive learning, robotics and control**. My work asks how a system should respond when the measurements it receives tell only part of the story.

## [Multimodal Adaptive Intelligent Tutoring System](https://github.com/tahahdsouhail/multimodal-adaptive-intelligent-tutoring-system)

For my master’s thesis, I built a tutor that adapts its explanations and task difficulty as a lesson unfolds. It combines facial movement relative to a personal baseline with assessed answers, a concept map and a history of mastery. A sustained cue of confusion can request a clearer explanation. The learner’s next answer gives the tutor fresh evidence about understanding.

[Facial cues](https://github.com/tahahdsouhail/multimodal-adaptive-intelligent-tutoring-system/blob/main/src/lyssa_6_1.py#L611) · [How the lesson changes](https://github.com/tahahdsouhail/multimodal-adaptive-intelligent-tutoring-system/blob/main/src/kindergarden_6_1.py#L1742) · [Knowledge tracing](https://github.com/tahahdsouhail/multimodal-adaptive-intelligent-tutoring-system/blob/main/src/knowledge_tracing_6_1.py) · [System architecture](https://github.com/tahahdsouhail/multimodal-adaptive-intelligent-tutoring-system#system-architecture)

[![Original Fourier analysis curriculum with concepts and connections](https://raw.githubusercontent.com/tahahdsouhail/multimodal-adaptive-intelligent-tutoring-system/main/figures/map.png)](https://github.com/tahahdsouhail/multimodal-adaptive-intelligent-tutoring-system/blob/main/figures/map.png)

*The Fourier analysis curriculum in my tutor. Each node is a concept the learner can explore.*

| Learning tools I built | What to inspect |
| --- | --- |
| [Knowledge graph extraction](https://github.com/tahahdsouhail/knowledge-graph-extraction) | [Four concept networks](https://github.com/tahahdsouhail/knowledge-graph-extraction#four-original-exports) with named relations and similarity links, from a 12-node example to a 341-node graph. |
| [Worked-example extraction](https://github.com/tahahdsouhail/worked-example-extraction) | How problems, solution steps and practice items are tied to theory concepts and sources. |

## Robot control and perception

### [Furuta pendulum control](https://github.com/tahahdsouhail/furuta-gp-mpc)

**MATLAB · Simulink · Gaussian processes · Model predictive control**

I compared two input models for a rotary pendulum. On the same eight-second simulated trajectory, the direct-voltage controller reached the motor limit on **400 of 400 commands**. The gain-scaled controller stayed within the limit on every step and tracked the arm reference with **0.1753 rad RMSE**.

[Compare the controllers](https://github.com/tahahdsouhail/furuta-gp-mpc#what-changed-in-the-model) · [Original plots](https://github.com/tahahdsouhail/furuta-gp-mpc/tree/main/figures) · [Simulation records](https://github.com/tahahdsouhail/furuta-gp-mpc/tree/main/results)

### [Visual inverse kinematics for a soft arm](https://github.com/tahahdsouhail/soft-arm-visual-ik)

**MATLAB · Continuum robotics · Convolutional neural networks**

I built a six-input arm simulation and tested image-based feedback. Two poses with tip heights **90 mm apart** produced identical top views. The saved geometry and images show why a perfect pixel match can still leave a positioning error.

[Inspect the two poses](https://github.com/tahahdsouhail/soft-arm-visual-ik#what-the-camera-sees) · [Arm model](https://github.com/tahahdsouhail/soft-arm-visual-ik/blob/main/matlab/arm_static_forward_step2_tuned.m) · [Closed-loop experiments](https://github.com/tahahdsouhail/soft-arm-visual-ik/tree/main/matlab/step8_experiments)

These two studies reproduce published methods as coursework.

## Engineering projects

| Project | Focus |
| --- | --- |
| [PUMA 560 trajectory planning](https://github.com/tahahdsouhail/puma-560-trajectory-planning) | Joint and Cartesian interpolation for a six-axis robot. |
| [Hexapod kinematics](https://github.com/tahahdsouhail/hexapod-kinematics) | Leg Jacobians and body motion under three support contacts. |
| [Balance control in MuJoCo](https://github.com/tahahdsouhail/mujoco-balance-control) | Feedback prototypes for a biped, a bicycle robot and a pendulum. |
| [Gaussian process control in MuJoCo](https://github.com/tahahdsouhail/furuta-mujoco-gpmpc) | Python training pipeline and the time required to solve each control update. |
| [Embedded control and digital logic](https://github.com/tahahdsouhail/embedded-control-projects) | A six-servo circuit, Arduino firmware and a two-door Verilog model. |

My industrial experience includes steelmaking automation, instrumentation, Siemens PLCs and WinCC.
