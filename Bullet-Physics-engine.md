> ⚠️ 🔥 **DISCLAIMER** 🔥 ⚠️
>
> This is a work in progress feature that was published to give the possibility to early test it.
> Any feedback / bug report is welcome but keep in mind that this is subject to changes according to the received feedbacks. 

With Godex you can use the Godot `PhysicsServer`, but if you need to interact with the physics engine in a more ECS friendly way you can use the [Bullet physics](https://github.com/bulletphysics/bullet3) ECS version provided by Godex.

To chose which version to use, you should consider the following

✖️ Disadvantages:
- The normal `RigidBody` (`StaticBody`, `KinematicBody`, etc...) nodes are not supported. So if you need to build an hybrid scene where you want to still use those nodes, you can't use the Bullet Engine ECS version. _Probably in future we will add support for it, but for now it's not planned._
- Bullet Physics ECS version is build to work specifically with [Bullet physics](https://github.com/bulletphysics/bullet3), this has the disadvantage that if you want to change Physics Engine, at some point, it requires more effort (you will need to replace the Entities' components; you can't just switch it via settings as it's currently with Godot `PhysicsServer`).

✔️ Advantages:
- You can interact in a more ECS friendly way; for example will be easy to emit and catch the Area's events, or move a kinematic body, etc... .
- As said before, Bullet Physics ECS version is meant to only work with [Bullet physics](https://github.com/bulletphysics/bullet3); the advantage is that there are no layers in between your code and the Physics Engine, resulting in a more optimal interaction and less bloated code.
- It's possible to control the Physics Engine behaviour much easily and with more freedom.

While deciding which version to chose, please keep in mind those disadvantages and advantages and chose accordingly.

![ezgif com-video-to-gif(11)](https://user-images.githubusercontent.com/8342599/111618107-44b5f200-87e4-11eb-9bea-97d1cf829360.gif)

**Sample project:** [GodexPhysics_PR1.zip](https://github.com/GodotECS/godex/files/6163592/GodexPhysics_PR1.zip)

# Features
The Bullet Physics ECS version has many features, that are listed below, but before let's list all the [Databags](https://github.com/GodotECS/godex/wiki/Glossary#Databag) and [Components](https://github.com/GodotECS/godex/wiki/Glossary#component) it provides.

#### Databags
- `BtSpaces`

#### Components
- `BtSpaceMark`
- `BtRigidBody`
- `BtShapeBox`
- `BtShapeSphere`

#### Systems
- `BtBodyConfig`
- `BtSpaceStep`
- `BtBodySync`


### Multiple Spaces
Bullet physics ECS version, supports multiples physical worlds and those are stored inside the `BtSpaces` [Databags](https://github.com/GodotECS/godex/wiki/Glossary#Databag). The physical worlds are called _Spaces_. `BtSpaces` supports up to 4 _Spaces_. Each _Space_ simulates the dynamics of its own set of `PhysicalBodies`. Usually everything is done in the main world, but there are cases where have an additional _Space_, where to simulate something else, is a lot handy.

The [Component](https://github.com/GodotECS/godex/wiki/Glossary#component) `BtSpaceMark` is optional, and you can add it to an [Entity](https://github.com/GodotECS/godex/wiki/Glossary#entity) to specify to which _Space_ that [Entity](https://github.com/GodotECS/godex/wiki/Glossary#entity) is part. When the `BtSpaceMarker` is not specified, the [Entity](https://github.com/GodotECS/godex/wiki/Glossary#entity) is put in the main _Space_.

### RigidBody
To add Physics to an [Entity](https://github.com/GodotECS/godex/wiki/Glossary#entity), you have to add the [component](https://github.com/GodotECS/godex/wiki/Glossary#Component) `BtRigidBody`. It has some properties like the `mass`, which doesn't need explanations, and the `mode`: `Dynamic`, `Character`, `Static`, `Kinematic`. The 
