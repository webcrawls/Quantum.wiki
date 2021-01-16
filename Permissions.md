# QuantumAPI

```
permissions:
  quantum.api.command.rules:
    description: Gives access to /quantum rules.
    default: op
  quantum.api.command.stats:
    description: Gives access to /quantum rules.
    default: op
  quantum.api.command.rulesets:
    description: Gives access to /quantum rulesets.
    default: op
  quantum.api.command.reload:
    description: Gives access to /quantum reload.
    default: op
  quantum.api.command.queue:
    description: Gives access to /quantum queue.
    default: op
  quantum.api.command.validate:
    description: Gives access to /quantum validate.
    default: op
```

# QuantumWild

```
  quantum.wild.use:
    default: op
    description: access to /wild
  quantum.wild.world.<world>:
    default: op
    description: allows access to /wild <world> (replace world with whatever world you want to allow access to)
  quantum.wild.others:
    default: op
    description: access to /wild <player> [world]
  quantum.wild.cooldown.bypass:
    default: op
    description: bypasses /wild cooldown
  quantum.wild.warmup.bypass:
    default: op
    description: bypasses /wild warmup
```

# QuantumSpawn

QuantumSpawn has no permissions.