> ⚠️ 🔥 **DISCLAIMER** 🔥 ⚠️
>
> This is a work in progress feature that was published to give the possibility to early test it.
> Any feedback / bug report is welcome but keep in mind that this is subject to changes according to the received feedbacks.

As any other mechanism in Godex, you need to add the proper [Systems](https://github.com/GodotECS/godex/wiki/Glossary#System) to make it work. If you are already familiar with [Physics System Dispatcher](https://github.com/GodotECS/godex/wiki/Godot-with-Godex#setup-godex-to-work-with-godot) understand how to setup the following [Systems](https://github.com/GodotECS/godex/wiki/Glossary#System) is easy.

![Screenshot from 2021-03-18 13-11-07](https://user-images.githubusercontent.com/8342599/111624017-6f577900-87eb-11eb-87b0-b6bee8ee7de9.png)

### BtBodyConfig
`BtBodyConfig` is the first [System](https://github.com/GodotECS/godex/wiki/Glossary#System) you have to add, inside the **Physics sub pipeline**.

This [System](https://github.com/GodotECS/godex/wiki/Glossary#System) is responsible for the Rigid Body lifetime:
- It add the Rigid Body inside the Physical Space.
- Removes it when you remove the [Rigid Body Component](https://github.com/GodotECS/godex/wiki/Rigid-Body-Bullet-Physics-engine) or the [Shape component](https://github.com/GodotECS/godex/wiki/Shape-Bullet-Physics-engine).

In short, it make sure the Rigid Body + Rigid Shape behave like expected.

### BtSpacesStep
`BtSpacesStep` is the second [System](https://github.com/GodotECS/godex/wiki/Glossary#System) to add inside the **Physics sub pipeline**.

This [System](https://github.com/GodotECS/godex/wiki/Glossary#System) is simply responsible to process the [Physical Spaces](https://github.com/GodotECS/godex/wiki/Space-Bullet-Physics-engine).

### BtBodySync
`BtBodySync` is the final [System](https://github.com/GodotECS/godex/wiki/Glossary#System) to add inside the **Physics sub pipeline**.

It's responsible to sync the _Transform_ and propagate the contacts [events](https://github.com/GodotECS/godex/wiki/Glossary#EventComponent).

# Sample projects
With these information you are able to setup a Physics Scene in Godex. Remember that you can always download a sample project from here: https://github.com/GodotECS/godex/wiki/Bullet-Physics-engine#sample-projects