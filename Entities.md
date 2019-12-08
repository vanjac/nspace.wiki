## Behaviors

- Paint (Behavior for Surface)
    - Properties
        - New material
        - New overlay
        - New orientation

- Portal (Behavior for Surface)
    - Properties
        - Target face entity
        - Allow movement through?

- Ladder (Behavior for Surface)

- Bouncy (Behavior for Surface or DynamicEntity)
    - Properties
        - Bounciness : Maximum combine mode

- Slippery (Behavior for Surface or DynamicEntity)
    - Properties
        - Friction : Minimum combine mode

- Conveyor (Behavior for Surface)
    - Properties
        - Direction : 4 choices
        - Speed

- Scroll (Behavior for Surface or Substance)
    - Properties
        - Direction : 4 choices
        - Speed

- Save Checkpoint (Behavior for Entity)

## Effects

- Effect (Behavior) : effects don't have a condition (they are always on) and can't be targeted

- Flat (Effect for Substance) : substance becomes a flat, double sided plane
    - Properties
        - Direction : 6 choices
        - Depth

- Pipe (Effect for Substance) : shape of substance is used to create a network of pipes
    - Properties
        - Width
        - Shape : circle/square

- DeathEffect (Effect for DynamicEntity) : affects the behavior of the object when it dies; these can be combined. Default is to disappear immediately.

- Disappear (DeathEffect)
    - Properties
        - Time
        - Fade out time

- Ragdoll (DeathEffect) : physics on
    - Properties
        - Density

- Shatter (DeathEffect)
    - Properties
        - Shards
        - Explosiveness

- Particles (DeathEffect)
    - Properties
        - Num particles
        - Color
        - Explosiveness

- Ghost (DeathEffect) : rising ghost animation
    - Properties
        - Transparency
        - Time
        - Speed