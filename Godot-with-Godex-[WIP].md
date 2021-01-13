Godex is a module that allow to create games using ECS in Godot. However, it’s an expansion of the Godot engine which mean you can still use Godot as usual.

The idea is to create the gameplay mechanics using Godex, but still use Godot to perform one time operations:
- Load a new level.
- Compose and handle the UI.
- Manage the animations.
- etc...
Of course, the more Godex expands the more things you can handle with ECS and so benefit from it; for now the combination of Godot and Godex gives a big set of features that otherwise is not yet available on other engines. See bevy for example, it doesn’t have an editor while Godex has it: so we can already focus on things that matter more.

# Setup Godex to work with Godot.
The aim of Godex is give a really deep and good ECS support, without any compromise; but still give to the developers the choice to use Godot workflow, as usual _(or with more control)_.

To achieve this, some parts of the engine were moved to a `System`:
- `CallPhysicsProcess` is a `System` that calls the function `_physics_process`. Add it if you need that `_physics_process` is called.
- `StepPhysicsServer3D` is a `System` that steps the `PhysicsServer`. Add it if you need the physics in your game. 
- `PhysicsSystemDispatcher` is a `DispatcherSystem`. It's a special system that contains a sub pipeline and dispatches it with a fixed delta.

WIP

