# Welcome to APOMCA

:::{admonition} DISCLAIMER
:class: attention

The code found in this blog is intended for pedagogical purposes, DO NOT use them in production. My blog is under active development, so readers are encouraged to examine, leave comments, contribute content, or suggest errata via GitHub issues.
:::

All machines around our daily lives, from cars to dryers, need to be controlled. Thus, understanding control engineering is essential for building systems that are stable, efficient, and safe. *A Primer On Modern Control Algorithms* provides everyone easy access to this fascinating field. Here, *modern* refers to the latest evolution stage (1960s until now) since which people have expanded their scope from frequency-domain and single-input-single-output (SISO) to time-domain and multi-input-multi-output (MIMO).

## Blog Structure

This blog does not have any numbered chapters. Instead, it is a Wiki of pages with links between them. Each page is tagged with keywords. Pages sharing the same topic are organized in a chapter, for example,

- System Analysis
  - How to model a system using transfer function, state space, ordinary differential equations (ODE), state machine, etc.
  - Analyze stability, frequency response, linearity, controllability, observability, etc.
- Signal Processing
  - Signal character: analog, digital, conversion between analog & digital, frequency, amplitude, noise, etc.
  - Processing tool: filter, linearization, anti-aliasing, etc.
- Optimal Control
  - Best strategy that balances between cost & performance
  - Resolve constraints
  - Reinforcement learning and data-driven methods
- Fault-tolerant Control
  - System behaviors in erroneous conditions
  - Fault diagnosis & recovery
  - Safety standard and failure mode analysis

To make the best use of this blog, please refer to the [reader guide](./reader_guide). As well as {doc}`host instruction <readthedocs:automation-rules>`.

## Target Audiences

First and foremost, my future self. Then to the students and industry practitioners. Materials are borrowed from my Master's degree in Mechatronics at the University of Southern Denmark back in 2022-2024. Instead of copying rigorous mathematic proofs from textbooks, I choose a pragmatic "given-when-then-example" style so that anyone can quickly grasp the idea how an algorithm works and when to use it.

```{tableofcontents}
```
