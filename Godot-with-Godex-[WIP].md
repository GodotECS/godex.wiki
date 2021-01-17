Godex is a module that allow to create games using ECS in Godot. However, it’s an expansion of the Godot engine which mean you can still use Godot as usual.

The idea is to create the gameplay mechanics using Godex, but still use Godot to perform one time operations:
- Load a new level.
- Compose and handle the UI.
- Manage the animations.
- etc...
Of course, the more Godex expands the more things you can handle with ECS and so benefit from it; for now the combination of Godot and Godex gives a big set of features that otherwise is not yet available on other engines. See bevy for example, it doesn’t have an editor while Godex has it: so we can already focus on things that matter more.

# Setup Godex to work with Godot.
The aim of Godex is to give a really deep and good ECS support, without any compromise; but still give to the developers the choice to use Godot workflow, as usual _(or with more control)_.

To achieve this, some parts of the engine were moved to a `System`:
- `CallPhysicsProcess` is a `System` that calls the function `_physics_process`. Add it if you need that `_physics_process` is called in your game.
- `StepPhysicsServer3D` is a `System` that process the `PhysicsServer`. Add it if you need the physics in your game. 
- `PhysicsSystemDispatcher` is a `DispatcherSystem`. It's a special system that contains a sub pipeline and dispatches it with a fixed delta.

To make sure that Godot works like usual you have to follow these steps:
1. In your main pipeline: add the system `PhysicsSystemDispatcher` _(this system has the ability to dispatch the specified sub pipeline with a fixed time step)_, set the name of the sub Pipeline `Physics`; we will create it in the step 2.
![Screenshot from 2021-01-17 11-17-11](https://user-images.githubusercontent.com/8342599/104837543-965e0100-58b5-11eb-8ffa-d1cb102c990d.png)
2. Create a new pipeline and call it `Physics`, so it matches the name specified on the `PhysicsSystemDispatcher`. The systems in this pipeline are processed with a fixed time, so depending on the **physics frame** settings these systems may be dispatched more times per frame.
3. On the **Physics** pipeline add the system `CallPhysicsProcess` and `StepPhysicsServer`

At this point the pipeline is setup to process Godot as usual: so `_physics_process` and the `PhysicsServer` are called with a fixed delta, as we would expect, and everything is ready to be used.

> 💡 Now the physics is fully controlled by the systems, so at editor time and without touching a single line of code, is possible to fully customize the process.
> - If your game needs to process the physics with dynamic delta you can just define the above `System`s on the main pipeline.
> - If your game doesn’t need the `PhysicsServer`, just by not defining `StepPhysicsServer` it won’t be not processed.
>
> So, it’s up to you customize the processing depending on your game needs.

