# Dynamical Systems Modeling

Given a system, the first thing we must know is how it behaves. This can be done by describing its dynamics using a {term}`model`. Important questions that need to be answered include:

- Where are the equilibrium points? Are they stable?
- What would it look like if we apply a unit step input?
- Can this setup be controlled?
- Is our desired target reachable?
- How do we estimate the value of some internal states, given just the input and output, without directly measuring them?
- etc.

Please refer to {prf:ref}`this theorem <orthogonal-projection-theorem>`.

Also read from Sphinx's {term}`sphinx:environment` for better understanding.

## System Identification

If that mathematical model cannot be derived from physics (aka. _first-principle techniques_, because it's too complicated), we can instead estimate it using _system identification_. A typical system identification process usually involves four steps:

1. Ideate some equations that resemble most closely with our system
2. Apply an input and collect corresponding output
3. Estimate those equations' parameters
4. Validate the results and pick the most accurate option

Only then can we start designing a (model-based) controller.

## Model-based vs. Model-free Control

Nowadays, there are some control algorithms that depend purely on IO data, no physical model at all. I am not a big fan of model-free, by the way.

| Aspect | Model-Based Control | Model-Free Control |
|---|---|---|
| Core idea | Uses an explicit mathematical model of plant dynamics to design the controller. | Learns or tunes a control policy directly from data, without a plant model. |
| Required knowledge | Accurate dynamics, parameters, and cost/constraint formulation. | Input-output data or a reward/task signal; equations optional. |
| Representative algorithms | MPC, LQR/LQG, robust control, feedback linearization, optimal control. | Reinforcement learning, imitation learning, data-driven control, adaptive/neural control, PID tuning. |
| Data efficiency | Often sample-efficient; little trial-and-error needed when the model is accurate. | Often requires many samples/episodes, though sim-to-real and offline data help. |
| Stability/robustness | Stronger analytical guarantees when model uncertainty is bounded. | Weaker, more empirical guarantees; can be improved with safe RL or Lyapunov-style constraints. |
| Constraint handling | Naturally handled via constrained optimization or synthesis. | Harder; needs reward shaping, barrier functions, or repair mechanisms. |
| Strengths | Strong with limited data, constraint-aware, easier to certify. | Flexible for unknown/complex dynamics, can discover non-intuitive policies. |
| Weaknesses | Modeling effort is costly; degrades under unmodeled dynamics. | Sample inefficiency, safety concerns during exploration, harder verification. |
| Good fit when | Accurate physics available, constraints/safety critical, or data is scarce. | Modeling impractical, dynamics unknown, or large datasets/simulators exist. |

:::{admonition} Scope of Work
:class: note

Model-free is often interchangeable with "data-driven", i.e., workflows that __don't__ involve a model. In this chapter, we only talk about those __with__ a model.
:::

```{tableofcontents}
```
