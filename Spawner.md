You can add or remove [Components](https://github.com/GodotECS/godex/wiki/Glossary#Component) directly from a [System](https://github.com/GodotECS/godex/wiki/Glossary#System) using the `Storage<ComponentName>`.
```cpp
/// Add the Winner component to the Red team
void my_system(Query<EntityID, RedTeam> &p_query, Storage<Winner> *p_winners_storage) {
	for (auto [entity, red_team] : p_query) {
		p_winners_storage->insert(entity, Winner());
	}
}
```
However, when you don't know the exact component to add or remove when you write your system, you can use a `Spawner`.

# How it works
The `Spawner` is used when it's not know at compile time which are the [components](https://github.com/GodotECS/godex/wiki/Glossary#Component) that a [system](https://github.com/GodotECS/godex/wiki/Glossary#System) has to insert. The `Spawner` is used by the [bullet physics Area](https://github.com/GodotECS/godex/wiki/Area-Bullet-Physics-engine) mechanism, let's take it as example.

When a [Rigid Body](https://github.com/GodotECS/godex/wiki/Rigid-Body-Bullet-Physics-engine) overlaps an [Area](https://github.com/GodotECS/godex/wiki/Area-Bullet-Physics-engine), the engine adds to such [entity](https://github.com/GodotECS/godex/wiki/Glossary#Entity) a [component](https://github.com/GodotECS/godex/wiki/Glossary#Component) (or [event component](https://github.com/GodotECS/godex/wiki/Glossary#eventcomponent)) specified by the user.

> Imagine you have a bonfire 🔥, and the Character takes damage when it walks in 🤕.
> 
> Your bonfire Area is marked to insert the **Damage** event component to anything that overlaps.

The Area can add any [component](https://github.com/GodotECS/godex/wiki/Glossary#Component), even the one created by the user (_like the Damage component_), but the [system](https://github.com/GodotECS/godex/wiki/Glossary#System) that handles this mechanism is implemented by the Engine **that can't know the components the user will add**.

Godex is multi-threaded, and would be extremely suboptimal if this mechanism would fetch the [storage](https://github.com/GodotECS/godex/wiki/Glossary#Storage) directly from the [world](https://github.com/GodotECS/godex/wiki/Glossary#World), since all the other threads should wait for it to finish. To avoid this situation, the overlap mechanism, adds the components via the `OverlapEventSpawner`, **that add the component only if such `Spawner` is allowed to spawn it**.

> 💡 The `Spawner` can only add a specific set of [components](https://github.com/GodotECS/godex/wiki/Glossary#Component): this allows Godex to correctly organize the multi-threaded pipeline dispatching. 

# Syntax
To allow a `Spawner` to spawn a specific [component](https://github.com/GodotECS/godex/wiki/Glossary#Component), it's necessary to specify that during the [component](https://github.com/GodotECS/godex/wiki/Glossary#Component) definition.

In GDScript this is done by implementing the function `get_spawners()`:
```gdscript
extends Component

func get_spawners():
	return ['OverlapEventSpawner']

var damage_amount: int = 10
```

While in C++, it's done with the macro `SPAWNERS()`:
```c++
struct Damage {
	COMPONENT(Damage, DenseVectorStorage)
	SPAWNERS(OverlapEventSpawner)

	int damage_amount = 10;
};
```

Now the `Damage` component can be spawned by the `OverlapEventSpawner`.

# New `Spawner` & usage

**If you want to create an engine feature or a plugin,** you may need to define a new `Spawner` so, it's possible to use the following syntax:

```c++
struct OverlapEventSpawner {
	SPAWNER(OverlapEventSpawner)
};
```

You can fetch it using the `Spawner` utility with a system:
```c++
// Way 1
void spawner_example(Spawner<OverlapEventSpawner> &p_spawner) {
	// ...
	Dictionary data;
	data["damage"] = 10;
	p_spawner.insert_dynamic(component_id, entity_id, data);
}

// Way 2
void spawner_example(Spawner<OverlapEventSpawner> &p_spawner) {
	// ...
	p_spawner.insert(entity_id, Damage(22));
}
```