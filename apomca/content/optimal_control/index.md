# Optimal Control

The best strategy that balances between cost & performance, subject to constraints. Sometimes, we can only rely on trial-and-error to drive the system, which is also known as "data-driven control".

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

```{tableofcontents}
```
