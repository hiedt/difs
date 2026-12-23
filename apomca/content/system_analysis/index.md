# System Analysis

Given a system, the first thing we must know is how it behaves. This can be done by analyzing its {term}`model`. Important questions that need to be answered include:

- Where are the equilibrium points? Are they stable?
- What would it look like if we apply a unit step input?
- Can this setup be controlled?
- Is our desired target reachable?
- How do we estimate the value of some internal states, given just the input and output, without directly measuring them?
- etc.

This chapter has five sections. First, we derive a system's model directly from classical physics—a process known as _first-principle modeling_. Since physics is vast, we focus only on solid mechanisms here. Others requiring for example electromagnetics or thermo dynamics will be mentioned just briefly. We then introduce _system identification_ as an alternative when a model cannot be formulated precisely, covering four steps: ideation, data collection, _parameter estimation_, and validation. Finally, we discuss how the resulted model enables a good controller design.

A common workflow in real life looks like this.

```{mermaid}
flowchart TD
    A([Given a system]) --> B{Physics-based<br/>modeling possible?}

    B -->|No| C[Propose<br/>models]
    B -->|Yes| D{Unknown<br/>parameters?}

    C --> E[Apply input &<br/>collect output data]
    D -->|Yes| E
    D -->|No| G

    E --> F[Estimate<br/>parameters]
    F --> G([Evaluate<br/>model])
```

```{tableofcontents}
```
