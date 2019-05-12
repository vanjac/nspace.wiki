## Objects

- Ball (Object)
    - Add properties
        - Size : 1/4, 1/2, or whole numbers

- Selection of meshes with skin choices

- Character (abstract Object)

- Selection of characters

- Tree (abstract Object) : procedural tree
    - Properties
        - [tree generation parameters]

- Passage (Object) : appears as an infinite hallway from one side only. Walking through can take the player to another world. Opens and closes based on sensor.
    - Properties
        - Color
        - Destination World : goes to passage with matching tag. If None, ends the game.

- Player (object)
    - Add properties
        - Start in passage

- Selection of trees

- Note (Object)
    - Properties
        - Text

## Behaviors

- Physics (Behavior for DynamicEntity)
    - Add properties
        - Can be picked up?

- Force (Behavior for DynamicEntity)
    - Add properties
        - Arc angle

- Alternate Gravity (Behavior for DynamicEntity)
    - Properties
        - Direction : TARGET
        - Strength

- MotionBehavior (abstract Behavior for DynamicEntity)
    - Add properties
        - Mode: Fly/Navigate : in Navigate mode, different objects will achieve motion in different ways. For example, characters will walk, balls will roll, and substances will slide along the ground

- Navigate (MotionBehavior)
    - Properties
        - Entity
        - Speed : negative to move away from entity

- Wander (MotionBehavior)
    - Properties
        - Speed
        - Change direction rate
        - Pause frequency (percentage)
        - Focus entity
        - Range

- Spin (MotionBehavior)
    - Add properties
        - Axis : 3 options
        - Center entity

- Face Toward (MotionBehavior)
    - Properties
        - TARGET
        - Yaw?
        - Pitch?

- Sound (Behavior for Entity)
    - Properties
        - Sound
        - Play mode: Once, Loop, Background
        - Volume
        - Pitch
        - Start fade distance
        - End fade distance
        - Fade in time
        - Fade out time

- Speech Bubble (Behavior for Entity)
    - Properties
        - Message

- Fire (Behavior for Entity)
    - Properties
        - Spread
        - Height

- Particles (Behavior for Entity)
    - Properties
        - Num particles
        - Color
        - Explosiveness
        - Continuous?
        - TARGET
        - Velocity
        - Arc angle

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

- Fog (Behavior for Volume) : volumetric fog
    - [properties]

- ParticleEffect (abstract Behavior for Volume)
    - Properties
        - Color
        - Size
        - Density

- Rain (ParticleEffect)

- Snow (ParticleEffect)

- Dust (ParticleEffect)

- Wind (Behavior for Volume with ParticleEffect) : only affects particles
    - Properties
        - Direction : 6 choices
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