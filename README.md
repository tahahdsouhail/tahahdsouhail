# Taha Souhail Haddaoui

**[Research portfolio](https://tahahdsouhail.github.io/research/)** · [Academic CV (PDF)](https://tahahdsouhail.github.io/research/Haddaoui_Research_CV.pdf) · [Portfolio (PDF)](https://tahahdsouhail.github.io/research/Haddaoui_Research_Portfolio.pdf)

I’m an automation and control engineer in Oran, Algeria, with a master’s in Automation and Industrial Computing from USTO-MB. I’m seeking research positions in **robot control and perception**.

My industrial background includes equipment troubleshooting, Siemens PLCs and WinCC. My research asks how a controller should respond when an actuator reaches its limit or a camera cannot distinguish two different states.

## Selected research projects

### [Furuta pendulum control](https://github.com/tahahdsouhail/furuta-gp-mpc)

**MATLAB · Simulink · Gaussian processes · Model predictive control**

I compared two input models for a rotary pendulum. On the same eight-second simulated trajectory, the direct-voltage controller reached the motor limit on **400 of 400 commands**. The gain-scaled controller stayed within the limit on every step and tracked the arm reference with **0.1753 rad RMSE**.

[Compare the controllers](https://github.com/tahahdsouhail/furuta-gp-mpc#what-changed-in-the-model) · [Original plots](https://github.com/tahahdsouhail/furuta-gp-mpc/tree/main/figures) · [Simulation records](https://github.com/tahahdsouhail/furuta-gp-mpc/tree/main/results)

### [Visual inverse kinematics for a soft arm](https://github.com/tahahdsouhail/soft-arm-visual-ik)

**MATLAB · Continuum robotics · Convolutional neural networks**

I built a six-input arm simulation and tested image-based feedback. Two poses with tip heights **90 mm apart** produced identical top views. The saved geometry and images show why a perfect pixel match can still leave a positioning error.

[Inspect the two poses](https://github.com/tahahdsouhail/soft-arm-visual-ik#what-the-camera-sees) · [Arm model](https://github.com/tahahdsouhail/soft-arm-visual-ik/blob/main/matlab/arm_static_forward_step2_tuned.m) · [Closed-loop experiments](https://github.com/tahahdsouhail/soft-arm-visual-ik/tree/main/matlab/step8_experiments)

### [Multimodal intelligent tutoring system](https://github.com/tahahdsouhail/zeus-adaptive-tutoring)

**Python · Knowledge tracing · Sequential decision-making**

For my master’s project, I built an adaptive tutor and compared five task-selection policies. Across five simulation seeds, consistently assigning harder tasks yielded the most checkpoint passes. Consistently assigning easier tasks yielded the largest simulated mastery gain.

[Task selection](https://github.com/tahahdsouhail/zeus-adaptive-tutoring/blob/main/src/bloom_policy_6_1.py#L147) · [System diagram](https://github.com/tahahdsouhail/zeus-adaptive-tutoring/blob/main/figures/high%20level%20architecture.png) · [Benchmark results](https://github.com/tahahdsouhail/zeus-adaptive-tutoring#what-the-recorded-runs-show)

---

The robotics projects reproduce published methods as coursework. Each repository includes the implementation, original figures, saved results and limitations of the simulation.
