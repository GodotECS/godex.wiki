In Godex all the data, like the [components](https://github.com/GodotECS/godex/wiki/Glossary#component) and the [databags](https://github.com/GodotECS/godex/wiki/Glossary#Databag) are stored inside the [World](https://github.com/GodotECS/godex/wiki/Glossary#World). The [World](https://github.com/GodotECS/godex/wiki/Glossary#World) organize and stores the [components](https://github.com/GodotECS/godex/wiki/Glossary#component) inside the [storage](https://github.com/GodotECS/godex/wiki/Glossary#storage); it has one storage per component type.

There are different storage type, each with a different behavior, and it's possible to specify the [storage](https://github.com/GodotECS/godex/wiki/Glossary#storage) method a [component](https://github.com/GodotECS/godex/wiki/Glossary#component) has to use.

- **DenseVectorStorage** This is the most used one. Iteration is really efficient and the data is stored contiguously. Add and remove data is fast.
- **BatchStorage** It's using the `DenseVector`, and in addition to the above allow to store more than 1 component of the same type per each [Entity](https://github.com/GodotECS/godex/wiki/Glossary#entity). This comes in two flavors: Static sized / Dynamic sized.
- **HierarchicalStorage** Used to implement the [Hierarchy mechanism](https://github.com/GodotECS/godex/wiki/Hierarchy), this one can be used when a component has to be combined with its parent; like for `TransformComponent`.
- **SteadyStorage** This storage allocates a pool of memory, that it uses to store its [components](https://github.com/GodotECS/godex/wiki/Glossary#component). The peculiarity of this storage is that once a component is created, its memory address never change until it's freed. Extraordinary useful to integrate non ECS libraries.
- **SharedSteadyStorage** This storage has the same properties of the _SteadyStorage_, but allow to share the same [component](https://github.com/GodotECS/godex/wiki/Glossary#component) between many entities. Extraordinary useful to integrate non ECS libraries.

TODO talk about in editor configuration

TODO describe the storages