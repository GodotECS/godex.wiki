One of the main concept of ECS is to organize the data inside the [Storage](https://github.com/GodotECS/godex/wiki/Glossary#Storage). Usually, the data is fetched from the [Systems](https://github.com/GodotECS/godex/wiki/Glossary#System) (In godex you can also fetch the data from any Godot function, like `_ready` or `_process`) using a [Query](https://github.com/GodotECS/godex/wiki/Glossary#query). This page, is fully dedicated to the [Query](https://github.com/GodotECS/godex/wiki/Glossary#query) and how to use it.

## Query & DynamicQuery
Godex can be used from scripting but also from native code (C++). To guarantee both the best, it was chosen to have a dedicated mechanism for each approach:
- The **Query** is used by C++ `Systems`; it's statically compiled so to guarantee the best performance.
- The **DynamicQuery** is used by scripting; it can be composed at runtime and has the ability to expose the data to scripts.
Despite the above differences, both extract the data from the storage in the same way and provide the exact same features and filters.

Since both provide the exact same features, with the difference that one can be created at runtime while the other is statically compiled, keep in mind that the below concepts and mechanisms apply to both.

## Syntax
When you compose a scene like this:
![Screenshot from 2021-02-19 18-03-12](https://user-images.githubusercontent.com/8342599/108536527-d7926800-72dc-11eb-9107-0d4e8fd8cdf3.png)
the components of each `Entity` (that you can see under the inspector _components_, at the right side of the above image), are added to the `World` storage.
For example, the `World` of the above scene, has three storage (for simplicity just imagine each storage like an array):
- `TransformComponent`
- `Velocity.gd`
- `MeshComponent`

Let's say, we want to move the `Entities` that have a `Velocity.gd` component: so we can write a system like this:
```GDScript
# VelocitySystem.gd
extends System

func _prepare():
	with_databag(ECS.FrameTime, IMMUTABLE)
	with_component(ECS.TransformComponent, MUTABLE)
	with_component(ECS.Velocity_gd, IMMUTABLE)

func _for_each(frame_time, transform, velocity):
	transform.transform.basis = transform.transform.basis.rotated(
		velocity.velocity.normalized(),
		velocity.velocity.length() * frame_time.delta)
```
Or in C++
```c++
void velocity_system(const FrameTime* p_frame_time, Query<TransformComponent, Velocity> &p_query) {
	for(auto [transform, velocity] : p_query) {
		// ...
	}
}
```

Both `System`s are fetching the data using a `Query` (the GDScript system is creating the `DynamicQuery` for you, when you specify the component inside the function `_prepare`).

## What a Query does.
Just before the `System` is executed, the query takes the entire storage _Transform_ and _Velocity_, which are the one it uses.
At this point, the `System` starts, so the query fetches the data from the storage: it returns the components pair, only for the `Entities` that have both. In the above example, since each `Entity` has both a `TransformComponent` and a `Velocity.gd`, all are fetched.

## Query filters
The `Query` provides many filters, so to focus only on the needed information.

For example, let's say we are coding the chess; this is how I would organize my `Entities`:
- I would use the component `Piece` to identify that such `Entity` is a piece.
- I would use the component `Alive` to identify that such component is still on the board.
- I would use the component `White` or `Black`.
- I would set the piece type: `Pawn`, `Knight`, `Bishop`, etc...
```
[Piece][Alive][White][Pawn]
[Piece][Alive][White][Bishop]
[Piece][Alive][White][Knight]
[Piece][Alive][Black][Pawn]
[Piece][Alive][Black][Bishop]
[Piece][Alive][Black][Knight]
[Piece][Black][Bishop]
....
....
....
```

> **This is the storage view:**
> ```
> [Piece][Alive][_____][White][Pawn][______][______]
> [Piece][Alive][_____][White][____][Bishop][______]
> [Piece][Alive][_____][White][____][______][Knight]
> [Piece][Alive][Black][_____][Pawn][______][______]
> [Piece][Alive][Black][_____][____][Bishop][______]
> [Piece][Alive][Black][_____][____][______][Knight]
> [Piece][_____][Black][_____][____][______][Knight]
> ....
> ....
> ....
> ```

#### Without
Is a filter that requires the component is not assigned to the `Entity`.
Let's count the dead **pieces**, for the **black** side:
```GDscript
func _prepare():
	with_component(ECS.Piece, IMMUTABLE)
	with_component(ECS.Black, IMMUTABLE)
	without_component(ECS.Alive, IMMUTABLE)
```
```c++
Query<Piece, Black, Without<Alive>> query;
```

#### Maybe
Is a filter that doesn't put any requirements, it returns the `Component` if assigned or `null`.
Let's get the _Knights_ and evaluate during the query if they are dead or not:
```GDscript
func _prepare():
	with_component(ECS.Piece, IMMUTABLE)
	with_component(ECS.Knight, IMMUTABLE)
	maybe_component(ECS.Alive, IMMUTABLE)
```
```c++
Query<Piece, Knight, Maybe<Alive>> query;
```

#### Changed
Is a filter that doesn't put any requirements, it returns the `Component` if assigned or `null`.
Let's get the just dead _Knights_:
```GDscript
func _prepare():
	with_component(ECS.Piece, IMMUTABLE)
	with_component(ECS.Knight, IMMUTABLE)
	changed_component(ECS.Alive, IMMUTABLE)
```
```c++
Query<Piece, Knight, Changed<Alive>> query;
```

## Other features
### Fetch the `EntityID`
Sometimes, it's useful to know the `EntityID` you are fetching; You can extract this information in this way:
```GDScript
func _prepare():
	with_component(ECS.Piece, IMMUTABLE)
	with_component(ECS.Knight, IMMUTABLE)

func _for_each(piece, knight, alive):
	var entity = get_current_entity()
```
```cpp
Query<EntityID, Piece, Knight> query;
```

### Count the entities of this `Query`.
To count the `Entities`, is possible to use the function `.count()`: this function fetches the storage and return the count of the `Entities`.
```GDScript
var query = DynamicQuery()
query.with(ECS.Piece, IMMUTABLE)
query.count()
```
```cpp
Query<Piece> query;
query.count();
```

### Global and Local space.
There are components that can have a __Local__ value and a __Global__ value; for example the `TransformComponent`, can return the `Entity` local transformation (relative to its parent), or global (relative to the world). Check this for more info: [Hierarchy](https://github.com/GodotECS/godex/wiki/Hierarchy).

It's possible to fetch the information of a specific space just by specifying it.
```GDScript
func _prepare():
	set_space(ECS.GLOBAL)
	with_component(ECS.TransformComponent, IMMUTABLE)

func _for_each(transform):
	pass
```
```cpp
Query<TransformComponent> query;
for(auto [transform] : query.space(GLOBAL)) {
	// ...
}
```

## Performances
Under the hood, the `Query` and the `DynamicQuery` are able to iterate only the needed `Entities`, depending on the filters that you provide, so no resource is wasted. For example, if you have a game with a million `Entities` that are using the `TransformComponent`, and you need to fetch only the changed one: the following query `Query<Changed<TransformComponent>>` will only fetch the changed components, thanks to a storage that keeps track of it.

On top of that, if you want to know the changed transforms for a specific set of entities, using `Query<Changed<TransformComponent>, RedTeam>`: notice that this query is not going to iterate over all the changed transforms as before, but will iterate only on the `RedTeam` entities, and will return only the one with the changed transform.

The query, has a mechanism that establish which is the best way to fetch the data, according to the data given in that particular moment. This mechanism works with all filters.

Even if it's blazing fast for a storage to keep track of the changed `Component`, not all are tracking the changes. At runtime, the `Storage` is marked to track or not to track the changed components: depending on if there is a `System` using the `Changed` filter for that storage.

# Conclusion
This is the conclusion for this overview of the Query mechanism in Godex, if you have any question join the community on [discord](https://discord.gg/EFmWpf869q) ✌️.