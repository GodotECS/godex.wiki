The `Spawner` is an utility that allow a [System](https://github.com/GodotECS/godex/wiki/Glossary#System) to add [Components](https://github.com/GodotECS/godex/wiki/Glossary#Component).

# How it works
The `Spawner` is used by the [bullet physics Area](https://github.com/GodotECS/godex/wiki/Area-Bullet-Physics-engine) mechanism, let's take it as example.

When a [Rigid Body](https://github.com/GodotECS/godex/wiki/Rigid-Body-Bullet-Physics-engine) enters an [Area](https://github.com/GodotECS/godex/wiki/Area-Bullet-Physics-engine), the `Spawner` is used to insert a [component](https://github.com/GodotECS/godex/wiki/Glossary#Component) or an [event component](https://github.com/GodotECS/godex/wiki/Glossary#EventComponent) to that [entity](https://github.com/GodotECS/godex/wiki/Glossary#Entity) (Check the [this](https://github.com/GodotECS/godex/wiki/Area-Bullet-Physics-engine) to know more).