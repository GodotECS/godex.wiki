The `Spawner` is an utility that allow a [System](https://github.com/GodotECS/godex/wiki/Glossary#System) to add [Components](https://github.com/GodotECS/godex/wiki/Glossary#Component).

# How it works
The `Spawner` is used when it's not know at compile time which are the [components](https://github.com/GodotECS/godex/wiki/Glossary#Component) that a [system](https://github.com/GodotECS/godex/wiki/Glossary#System) has to insert. The `Spawner` is used by the [bullet physics Area](https://github.com/GodotECS/godex/wiki/Area-Bullet-Physics-engine) mechanism, let's take it as example.

When a [Rigid Body](https://github.com/GodotECS/godex/wiki/Rigid-Body-Bullet-Physics-engine) overlaps an [Area](https://github.com/GodotECS/godex/wiki/Area-Bullet-Physics-engine), the engine adds to such [entity](https://github.com/GodotECS/godex/wiki/Glossary#Entity) a [component](https://github.com/GodotECS/godex/wiki/Glossary#Component) (or [event component](https://github.com/GodotECS/godex/wiki/Glossary#eventcomponent)) specified by the user.

> Imagine you have a bonfire 🔥, and the Character takes damage when it walks in 🤕.
> 
> Your bonfire Area is marked to insert the **Damage** event component to anything that overlaps.

The Area can add any [component](https://github.com/GodotECS/godex/wiki/Glossary#Component), even the one created by the user (_like the Damage component_), but the [system](https://github.com/GodotECS/godex/wiki/Glossary#System) that handles this mechanism is implemented by the Engine **that can't know the components the user will add**.

Godex is multi-threaded, and would be extremely sub optimal if this mechanism would fetch the [storages](https://github.com/GodotECS/godex/wiki/Glossary#Storage) directly from the [world](https://github.com/GodotECS/godex/wiki/Glossary#World), since all the other threads should wait for it to finish. To avoid this situation, the overlap mechanism uses the `OverlapEventSpawner`, that will take care to fetch only the related [components](https://github.com/GodotECS/godex/wiki/Glossary#Component).

# Syntax