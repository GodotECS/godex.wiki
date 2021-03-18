> ⚠️ 🔥 **DISCLAIMER** 🔥 ⚠️
>
> This is a work in progress feature that was published to give the possibility to early test it.
> Any feedback / bug report is welcome but keep in mind that this is subject to changes according to the received feedbacks.

### Multiple Spaces
Bullet physics ECS version, supports multiples physical worlds and those are stored inside the `BtSpaces` [Databags](https://github.com/GodotECS/godex/wiki/Glossary#Databag). The physical worlds are called _Spaces_. `BtSpaces` supports up to 4 _Spaces_. Each _Space_ simulates the dynamics of its own set of `PhysicalBodies`. Usually everything is done in the main world, but there are cases where have an additional _Space_, where to simulate something else, is a lot handy.

The [Component](https://github.com/GodotECS/godex/wiki/Glossary#component) `BtSpaceMark` is optional, and you can add it to an [Entity](https://github.com/GodotECS/godex/wiki/Glossary#entity) to specify to which _Space_ that [Entity](https://github.com/GodotECS/godex/wiki/Glossary#entity) is part. When the `BtSpaceMarker` is not specified, the [Entity](https://github.com/GodotECS/godex/wiki/Glossary#entity) is put in the main _Space_.