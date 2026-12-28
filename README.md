# Prototype Environment

607 models with clean, simple shapes to build levels and prototypes, for Unity, Unreal Engine and any program that opens
FBX files. Free, also for commercial games.

<!-- Only in the repository -->
![An adventure level built with the pack](Images/Adventure.png)
<!-- End of only in the repository -->

---

## What it contains

| Category | Models | Some of them |
|---|---|---|
| Structures | 29 | Floors, stairs, ramps, pillars and railings |
| Constructions | 34 | Walls with and without openings, roofs and nine complete buildings |
| Environment | 32 | Trees, rocks, terrain and water |
| Furniture | 54 | Doors, windows, lamps, kitchen, bathroom and living room |
| Props | 59 | Barrels, boxes, tools and everyday objects |
| Interactables | 39 | Chests, levers, buttons, locks and machines |
| Mobility | 29 | Ladders, ropes, zip lines, elevators and pipes |
| Transport | 33 | Vehicles, roads and rail tracks |
| Weapons | 38 | Swords, bows, firearms, shields and ammunition |
| Hazards | 17 | Traps, barricades and dangerous surfaces |
| Pickups | 23 | Coins, keys, gems, potions and supplies |
| Games | 14 | Dice, cards, balls and goals |
| Markers | 53 | Where things happen: starts, checkpoints, objectives, paths and cameras |
| Icons | 153 | Letters, numbers and symbols in 3D |

- **Real size**, in meters. The doors are 2.4 m high, and a crate measures 0.8 m.
- **Five materials without textures**: bone, carbon, red, glass and water. Change the color of one, and it changes in all
  the models.
- **137 models have moving parts**, such as lids, doors or wheels, each with its own pivot.
- **They are light**: half of them have less than 500 triangles, and none reaches 10,000.
- In Unity and Unreal, all of them come **ready to drag** to the level, with their materials and, where it makes sense, with
  [collision](#good-to-know).
- **Six scenes**: one with all the models, and five levels that show how to use them.

<!-- Only in the repository -->
| City | Street | Platformer |
|---|---|---|
| ![A city seen from above](Images/City.png) | ![A street in first person](Images/Street.png) | ![Floating platforms with coins](Images/Platformer.png) |
<!-- End of only in the repository -->

---

## Download

| For | File |
|---|---|
| Unity | [PrototypeEnvironment-Unity.unitypackage](https://github.com/wealksplayground/prototype-environment/releases/latest/download/PrototypeEnvironment-Unity.unitypackage) |
| Unreal Engine | [PrototypeEnvironment-Unreal.zip](https://github.com/wealksplayground/prototype-environment/releases/latest/download/PrototypeEnvironment-Unreal.zip) |
| Blender, Godot and other programs | [PrototypeEnvironment-FBX.zip](https://github.com/wealksplayground/prototype-environment/releases/latest/download/PrototypeEnvironment-FBX.zip) |

---

## Installation

### Unity

You need Unity 6000.3 or later, in a project with the Universal Render Pipeline (URP).

1. Select **Assets > Import Package > Custom Package...** and choose the file. In Unity 6000.7 the menu is
   **Assets > Import Asset Package...**.
2. Select **Import**.

Everything is in `Assets/Wealk's Playground/Environment/Prototype`. Open `Scenes/SC_Overview` to see all the models, and
drag them to your scene from `Prefabs`.

### Unreal Engine

You need Unreal Engine 5.9.

1. Close the editor.
2. Extract the ZIP in the `Content` folder of your project, so that you have `Content/PrototypeEnvironment`.
3. Open the project.

Open `Maps/Lvl_Overview` to see all the models. Drag the ones with moving parts from `Blueprints`, and the rest from
`Meshes`. If you want to move the folder, do it from the Content Browser.

### Blender and other programs

Extract the ZIP and import the FBX files that you need. There is one for each model, in the folder of its category. They
have the five materials, with their names and colors, and the moving parts as separate objects.

---

## Good to know

- To open a lid or a door, turn its object: the pivot is already in the hinge.
- **Icons**, **Markers** and the small plants (crop, flower, grass and mushroom) have no collision. **Pickups** have one that
  does not block: a trigger in Unity, and an overlap in Unreal.
- The nine complete buildings, in `Constructions/Buildings`, are for the background and have no interior. To build places
  to go into, use the walls, the openings and the roofs.
- The pieces of water join every 4 meters. Do not turn or stretch them, or the waves will not match.

---

## License

[Creative Commons Attribution 4.0](LICENSE.txt). You can use the models, change them and share them, also in commercial
games. In exchange, name the author in the credits of your game, in its store page or in its README. This is enough:

```text
"Prototype Environment" by Wealk's Playground (https://wealksplayground.com)
License: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)
```

If you change the models, say so too: for example, "modified by" and your name.

Questions and problems: [issues](https://github.com/wealksplayground/prototype-environment/issues). Made by
[Wealk's Playground](https://wealksplayground.com).

Prototype Environment is not sponsored by or affiliated with Unity Technologies, Epic Games, Inc. or their affiliates.
Unity is a trademark or registered trademark of Unity Technologies or its affiliates in the U.S. and elsewhere. Unreal
is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere.
