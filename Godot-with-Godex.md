Godex is a module that allow to create games using ECS in Godot. However, it’s an expansion of the Godot engine which mean you can still use Godot as usual.

The idea is to create the gameplay mechanics using Godex, but still use Godot to perform one time operations:
- Load a new level.
- Compose and handle the UI.
- Manage the animations.
- etc...
Of course, the more Godex expands the more things you can handle with ECS and so benefit from it; for now the combination of Godot and Godex gives a really good set of features that otherwise is not yet available on other engines. See bevy for example, it doesn’t have an editor, while here in Godex we have it and we can already focus on things that matter more.

# Setup Godex to work with Godot.
The aim of Godex is give a really deep and good ECS support, without any compromise; but still give to the developers the choice to use Godot workflow as usual or with more control.

To achieve this, some parts of the engine processing were moved to a System. 

For example:
- `CallPhysicsProcess` is a `System` that calls the function `_physics_process`.
- `StepSystemPhysics3D` is a `System` that steps the `PhysicsServer`
- `PhysicsDispatcher` is a `

