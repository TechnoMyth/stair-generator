# Stair Generator for Unreal Engine

Stair Generator builds staircases and railings at real-world sizes from a handful of settings: straight, landing, L,
U and split stairs, winders, curved and spiral stairs, with nosed treads, stringers, turned balusters, newel posts,
moulded handrails, curtails and volutes. Stairs update as you edit them, come with collision that's comfortable to
walk and teleport on, and bake to static mesh assets for shipping.

It supports Unreal Engine 5.6, 5.7, 5.8 and 5.9, on Windows and Android, including Meta Quest. Every length is in
centimetres.

To read this manual in Unreal, choose **Tools > Stair Generator Manual**, or press **Manual** at the top of a
staircase's or railing's Details panel. It opens in your web browser.

## Contents

- [Quick start](#quick-start)
- [Parts of a staircase](#parts-of-a-staircase)
- [Shaping a staircase](#shaping-a-staircase)
- [Railing style](#railing-style)
- [Railings on their own](#railings-on-their-own)
- [Presets](#presets)
- [Materials and UVs](#materials-and-uvs)
- [Collision, walking and VR](#collision-walking-and-vr)
- [Levels of detail](#levels-of-detail)
- [Baking](#baking)
- [Checking a level](#checking-a-level)
- [Performance](#performance)
- [The Showcase map](#the-showcase-map)
- [Scripting](#scripting)
- [Limits](#limits)
- [Troubleshooting](#troubleshooting)

## Quick start

1. Open the **Place Actors** panel (**Window > Place Actors**) and pick the **Stair Generator** category. It lists
   the Staircase, the Railing and one staircase per preset; the presets are described under [Presets](#presets).
   Grand Staircase (Dog-Leg) is a good first try.
2. Drag it into the viewport. The pivot is the middle of the bottom step's front, on the floor, and the stair climbs
   along its red (+X) axis. A spiral's pivot is the centre of its column instead, so it stays put as the stair
   widens. To copy a staircase you've changed, duplicate it as you would any actor.
3. With it selected, drag the **Total Rise** handle in the viewport up towards the floor above: it adds or removes
   whole steps, keeping each step as high as it was. To fit a floor height exactly, type it into **Total Rise**, or
   set **Riser Height** for the step height you want. The line at the top of the Details panel shows the pitch and
   the comfort figure, two risers plus the tread depth.
4. Under **Materials** in the Details panel, set **Tread Material** for treads and landings, **Structure Material**
   for risers, stringers and the underside, and **Railing Material** for railings.
5. Before packaging, choose **Tools > Bake All Stairs in Level**.

## Parts of a staircase

The settings use the usual joinery terms:

| Term | Meaning |
|---|---|
| Rise, Total Rise | Height climbed: one step's rise, or floor to floor for the whole stair |
| Riser | The upright face of a step. Riser height = Total Rise / Riser Count |
| Tread Depth | How deep a step is from riser face to riser face, not counting the nosing: the going in British joinery, the run in the US |
| Tread, Nosing | The step you stand on, and its front edge that overhangs the riser below |
| Stringer | The board along each side of a flight. A *closed* stringer runs above the steps; a *cut* one is cut to the steps' shape under the tread ends |
| Newel post | The post at each end of a railing and at its corners |
| Baluster | The upright spindles between handrail and stringer or treads |
| Landing, Winder | A flat platform where the stair pauses or turns; winders are steps that fan round a turn instead |
| Curtail, Volute | A bottom step that curls round at its end; a handrail scroll that curls over it |
| Soffit | The sloped ceiling under a flight |
| Walk line | The line up the middle of a flight, where a curved stair's tread depth is measured |

Comfortable stairs have risers of 15 to 22 cm, a tread depth of 22 to 32 cm, and two risers plus the tread depth
between 55 and 70 cm. The Details panel warns outside these, and when a handrail is lower than 85 cm.

## Shaping a staircase

Select a staircase to see its settings. The Details panel shows only the settings that do something for the chosen
layout and options; for example Well Gap appears only on a U stair, and the curtail settings only when the start step
is a curtail. Problems with the settings show at the top of the panel, above the **Bake**, **Add Stairwell Railing**
and **Manual** buttons.

### Viewport handles

With a staircase selected, yellow handles in the viewport set its size by eye. Click one and drag it:

| Handle | Where it is | What it sets |
|---|---|---|
| Total Rise | Top of the stair | Riser Count, a whole step at a time, with Total Rise following at the same riser height |
| Width | Side of the first tread (on a spiral, its outer end) | Width |
| Landing | Under the front of the landing or winder turn, pointing up | Landing After Riser, a riser at a time |
| Landing Depth | Back of a straight, U or split landing | Landing Depth |
| Well Gap | On the landing, at the side of the first flight a U or returning split stair turns towards | Well Gap: drag it out to open a gallery between the flights |
| Landing Gap | On the landing, at the side of the first flight an L or sideways split stair turns towards | Landing Gap; drag it back to the first flight to remove the gap |
| Branch Width | Far edge of a split stair's right upper flight, on its first tread | Branch Width |
| Top Landing | Top edge | Top Landing Depth; drag it back to the top step to remove the top landing |
| Inner Radius | Centre of a curved stair, on the floor, or the edge of a spiral's column | Inner Radius: a curved stair's centre moves, a spiral's column grows |
| Curve Angle | Outer end of a curved or spiral stair | Curve Angle |

Every handle change can be undone.

### Size and steps

These are under **Layout** and **Treads**:

| Setting | What it does |
|---|---|
| Total Rise | Floor to floor height. Typing a new one adds or removes steps to keep the risers about as high, then fits them to it exactly |
| Riser Count | Number of steps up, counting the step onto each landing and onto the top floor. Changing it keeps the risers as high as they are, so the stair gets taller or shorter |
| Riser Height | Height of each step. Changing it keeps Riser Count, so the stair gets taller or shorter. It's Total Rise divided by Riser Count, not stored separately |
| Tread Depth | Depth of each step, riser face to riser face. Curved and spiral stairs work it out from Curve Angle instead |
| Width | Each flight, outside to outside; stringers are inside this width |
| Top Landing Depth | A nosed strip at the top for meeting the upper floor; 0 for none |
| Nosing | Square, Chamfered, Bullnose (half round) or Rounded front edges |
| Nosing Overhang, Tread Thickness | How far a tread overhangs the riser below, and how thick it is |

Riser Count and Total Rise keep the riser height only when you change them in the Details panel. Set from Blueprint,
Python or C++, each changes on its own; see [Scripting](#scripting).

### Layouts and turns

| Layout | Shape |
|---|---|
| Straight | One flight |
| Straight With Landing | Two flights in a line with a landing between |
| L-Shaped | Two flights at right angles with a square quarter landing |
| U-Shaped (Dog-Leg) | Two flights side by side going opposite ways with a half landing |
| Curved | One flight curving round an arc |
| Spiral | Treads fanning round a central column |
| Split | A wide first flight up to a landing, then two narrower flights, one on each side (a bifurcated or imperial stair) |

| Setting | What it does |
|---|---|
| Turn | Which way an L, U, curved or spiral stair turns, seen going up |
| Landing After Riser | Risers below the landing. Tick **Halfway** to keep it halfway as the riser count changes; the field shows which riser that is |
| Landing Depth | Depth of a straight, U or split landing; 0 makes it as deep as the flight after it is wide. An L landing is as deep as the stair is wide |
| Well Gap | Gap between the flights of a U stair, or between a split stair's first flight and the upper flights returning beside it. The landing spans it, with the railing along its edge, so a wide gap makes a gallery between the flights |
| Landing Gap | A stretch of landing before the second flight of an L stair, or before each upper flight of a split stair that goes sideways, with the railing along it. 0 for none |
| Turn Style | Landing, or Winders: steps that fan round the turn from the newel post on the inside, each a riser higher |
| Winders Per Quarter | 2 to 6. A U stair turns two quarters, so 3 per quarter gives 6 winders. Each winder after the first is a riser taken from the flights |

Round the outside of a winder turn, the stringer and railing follow the winder nosings, with a post at each corner.
On the inside, the newel post takes the handrail in low from the first flight and out high to the second.

### Split stairs

A split stair climbs one wide flight to a landing, then divides into two mirrored upper flights.

| Setting | What it does |
|---|---|
| Split Style | Return: the upper flights turn back alongside the first, one on each side, like two U stairs. Sideways: they go off left and right, like two L stairs |
| Branch Width | Width of each upper flight; 0 makes them as wide as the first |
| Outer Railing | A railing down the outer side of one upper flight, round the back of the landing and up the other |
| Outer Railing Type | Balustrade, or Wall Handrail for a landing between walls |

Left and Right Railing run up the first flight, along the landing and up the side of that side's upper flight
nearer the middle. Each upper flight takes the stringer settings of its own sides, seen going up it. Add Stairwell
Railing isn't offered, as there are two tops: a railing that starts or ends at a split stair's Left or Right joins
the top of that side's upper flight, at its side nearer the middle.

### Curved and spiral stairs

| Setting | What it does |
|---|---|
| Inner Radius | Radius of the inside edge of a curved stair, or of a spiral's column |
| Curve Angle | How far the stair turns, in degrees, from the first riser to the top (up to three full turns) |

The tread depth is measured along the walk line down the middle of the flight, so it comes from the radius and
angle; the line at the top of the Details panel shows it. A spiral's treads run into its column, and it has no inner stringer or railing. A spiral turns about its
pivot, the centre of the column, and its first step starts beside the pivot, climbing along +X; changing its width
moves only the outside edge.

### The bottom step

These are under **Start Step**:

| Setting | What it does |
|---|---|
| Start Step | None; Bullnose, where the step's front bows out; or Curtail Left, Right or Both, where the step curls round in a half circle at that end, with the newel post and stringer standing on the curl |
| Start Step Extension | How far the bottom step reaches out beyond a normal step |
| Curtail Segments | Smoothness of each curl |
| Curtail Volute | Over a curtail, end the handrail in a volute instead of a newel post: it eases down to level and scrolls outward round the curl to an eye, with balusters standing on the curl |
| Flare | The first flight's bottom steps fan out on Both sides, the Left or the Right. The nosing returns round the flared ends, and on a flared side the newel post and stringer stand on the last flared step. On an L or U stair, flare the outer side |
| Flare Steps, Flare Width, Flare Curve | How many steps fan out, how far the bottom one reaches past the flight on each side, and whether the step ends sweep round (Smooth) or follow a straight line (Linear) |

### Sides and underneath

These are under **Construction**:

| Setting | What it does |
|---|---|
| Risers | Off for open risers |
| Riser Thickness | Thickness of the risers |
| Left/Right Stringer | A stringer on that side, seen going up. Without one, the tread ends show and balusters stand on the treads |
| Left/Right Stringer Style | Closed, a straight board above the steps that balusters stand on; or Cut, cut to the steps under the treads, whose nosings return round their ends over it, with balusters standing on the tread ends |
| Stringer Thickness, Stringer Above, Stringer Depth | Board thickness, how far its top is above the nosings, and its depth (raised if too shallow to cover the steps) |
| Underside | Open, showing the treads and risers from below; Soffit, a sloped ceiling under each flight; or Solid, closed down to the floor like a stair with a cupboard under it |
| Landing Thickness | Thickness of landings and the top landing |

### Railings on a staircase

These are under **Railings**:

| Setting | What it does |
|---|---|
| Left/Right Railing | A railing on that side, seen going up. On an L or U stair it continues round the landing; on a split stair, see [Split stairs](#split-stairs) |
| Left/Right Railing Type | Balustrade, with balusters and newel posts; or Wall Handrail, a handrail on the wall beside the stair. The wall is taken to be at the stair's edge |

How the railings look is set by the staircase's [railing style](#railing-style).

## Railing style

Staircases and standalone railings share these settings, under **Railing** and **Wall Handrail**:

| Setting | What it does |
|---|---|
| Height | Top of the handrail above the step nosings, or above the floor on level runs |
| Handrail, Handrail Width, Handrail Height | Round, Mushroom (rounded top on a narrower base), Moulded (a Victorian crowned rail), Rectangular or None, and its size |
| Balusters, Baluster Width | None, Square, Round, Turned Vase or Turned Bobbin; turned ones have square blocks at each end |
| Balusters Per Tread | 1 to 4 on each step of a flight |
| Baluster Spacing | Largest centre-to-centre spacing on level runs |
| Newels, Newel Width, Newel Projection | None, Square (with a moulded cap) or Turned (square up past the handrail, then turned with a ball finial), its width, and how far it rises above the handrail |
| Round Sides | Sides on turned and round parts: more is smoother and costs more triangles |
| Wall Clearance | Gap between the wall and a wall handrail |
| Bracket Spacing | Largest distance between a wall handrail's brackets |

A wall handrail has no balusters or newel posts. It runs as one rail round landings, winders and curves on brackets
spread evenly along it.

## Railings on their own

For galleries, balconies and landing edges, place a **Railing** from the Stair Generator category of Place Actors.
It follows the points of its spline, **Path**.

- Select the Path component and edit its points as with any spline: drag a point, Alt-drag it to add one after it,
  or right-click the spline for **Add Spline Point Here** and **Delete Spline Point**. Each point is a spot on the
  floor; points can differ in height, and the railing then runs down the slope with its balusters upright. Only the
  points are used, not the curve between them.
- Tick **Closed Loop** on the Path to join the last point back to the first.
- **Newel Placement** puts newel posts at **Every Point**, at the **Ends And Corners**, or at the **Ends Only**.
- **Start At** and **End At** join an end to a staircase's top newel post: pick the staircase and the side. That
  end moves to the post and shares it instead of drawing a second one, and follows the staircase when you change or
  move it. Closed railings don't join staircases.

To give a Blueprint actor of your own a railing, add a Spline component and a **Railing** component to it. The
railing follows the actor's first spline, or the one named in **Spline** under the advanced settings.

**Add Stairwell Railing**, in a staircase's Details panel, adds the balustrade round the opening in the floor above
the stair, attached to the staircase. It runs back from the left top newel along the stairwell, across, and up to
the right top newel, joined at both ends, and reaches back as far as the stair needs headroom (2 m under a 25 cm
floor). Edit its points to fit the room, or delete the points on a side that's against a wall. On an L or U stair
it's sized for the top flight. It isn't offered on curved, spiral and split stairs.

## Presets

Each preset is a starting point: drag one from the Stair Generator category of **Place Actors** to place a new
staircase, then change it to suit. A preset sets the shape and railing style only.

| Preset | What it is |
|---|---|
| Grand Staircase (Dog-Leg) | A Victorian U stair with a half landing, a curtail bottom step, turned balusters and newels and a moulded rail |
| Grand Staircase (Straight) | A wide straight flight up to a gallery, curtails on both sides, balustrades on both sides |
| Grand Staircase (Flared) | A straight flight whose bottom four steps fan out, with a bullnose first step and cut stringers |
| Grand Staircase (Curved) | A wide flight curving through 140°, with balustrades on both sides |
| Grand Staircase (Split) | An imperial stair: a 1.8 m flight up to a half landing, then two 1.1 m flights returning beside it, with curtails on both sides and wall handrails round the landing |
| Attic Stair | A narrow, steep stair between walls with a wall handrail |
| Back Stair | A plain servants' stair with square balusters and newels |
| Winding Stair | A narrow back stair turning a corner on three winders, with a balustrade inside and a wall handrail outside |
| Spiral Stair | A compact spiral round a column, with open treads and a slim outer railing |
| Cellar Stair | An open-riser stair with a wall handrail |
| Georgian Stair (Dog-Leg) | A U stair with a cut string, slender round balusters three to a tread, and a plain rail ending in a volute over a curtail |
| Modern Open-Riser Stair | A straight open-riser flight with square-edged treads, slim square balusters and a flat-topped rail |

To apply a preset to a staircase you already have, call **Apply Preset** on its Staircase component from a
Blueprint or Python (see [Scripting](#scripting)).

### Your own staircases

To reuse a staircase you've set up, make it a Blueprint: select it and choose **Convert to Blueprint Class** from
the **Blueprints** menu or the right-click menu. Every copy of the Blueprint starts with its settings, and you can
change each copy in the level. Identical copies share one baked mesh.

## Materials and UVs

A staircase or railing draws with three materials, set under **Materials** in its Details panel:

| Setting | Parts |
|---|---|
| Tread Material | Treads, landings and the top landing |
| Structure Material | Risers, stringers, the soffit or solid underside, and a spiral's column |
| Railing Material | Handrails, balusters, newel posts, wall brackets and volutes |

Empty slots use the engine's default material, and Map Check points them out. Textures are mapped at world scale:
one unit of texture space is one metre, projected along each face, so a texture tiles evenly whatever the stair's
size and never stretches. Tiling or trim textures suit this best. Each slot can use any material. The levels of
detail use the same materials, and baked meshes keep the three slots, named Treads, Structure and Railing.

## Collision, walking and VR

Each staircase has two kinds of collision:

- **Walk surface**: a hidden mesh made of a smooth ramp through the step nosings plus the landings, winders and
  shaped bottom steps. Characters walk up it without stepping, and VR players don't bob. It starts at the front edge
  of the bottom tread, so a character steps up onto the first step. Its collision is set by **Walk Surface
  Profile**, under **Collision**. To teleport onto stairs, give it a profile your teleport trace hits, or build your
  navigation mesh over it if your teleport uses navigation.
- **Railing boxes**: a box per railing span and newel post on the visible mesh, so players can't walk through
  railings, with the collision set by **Collision Profile**. The treads have no collision of their own; the walk
  surface stands in for them.

Both profiles are Block All by default. Standalone railings have railing boxes only.

## Levels of detail

**Lod Levels**, under **Rendering** (1 to 3, default 3), adds simpler versions of a staircase or railing. Every level
keeps the same shapes, so switching doesn't pop:

| Level | What's simpler |
|---|---|
| LOD0 | Full detail |
| LOD1 | Half the sides on turned and round parts, and half the curtail segments |
| LOD2 | A quarter of the sides, and turned parts and handrails with about half their profile points |

LOD1 shows below 35% of the screen and LOD2 below 12%. To change that, open a baked mesh in the Static Mesh Editor
and set its LOD screen sizes; rebaking and rebuilding keep them. Collision and the walk surface always use full
detail. Set Lod Levels to 1 for a single level. The advanced **Triangles** line under Rendering shows the triangles
at each level.

## Baking

A staircase or railing that isn't baked is generated when its level loads, which costs time and, in a game, logs a
warning. Baking saves it as static mesh assets in the **Generated Asset Path** folder: `SM_Stair_<id>` or
`SM_Railing_<id>` with its levels of detail, lightmap UVs and box collision, and a staircase's walk surface as
`SM_StairWalk_<id>`. Identical staircases share one mesh.

- **Bake** is at the top of the Details panel, and **Bake All Stairs in Level**, **Bake Selected Stairs** and
  **Rebuild Baked Stair Meshes in Level** are in the **Tools** menu, under Stair Generator. **Bake Stairs** is also
  in an actor's right-click menu.
- Changing a baked staircase makes its bake out of date; it's generated again until you bake it. **Bake State**,
  under **Baking**, shows which.
- **Rebuild Baked Stair Meshes in Level** bakes everything again, rebuilding meshes that already exist, for example
  after updating the plugin.
- Baking can be undone. The new mesh assets stay in the folder; **Delete Unused Stair Meshes** removes them.

Project-wide settings are in **Project Settings > Plugins > Stair Generator**:

| Setting | Default |
|---|---|
| Generated Asset Path | `/Game/StairGenerator/Meshes` |
| On Save Behaviour | Warn: list unbaked staircases and railings in the Stair Generator message log when a level is saved; or Auto Bake them; or Off |
| Triangle Budget | 25,000: Map Check warns about staircases and railings with more triangles than this at full detail; 0 turns the check off |

Cooking also warns in the output log about each staircase and railing that isn't baked.

## Checking a level

**Map Check** (**Build > Map Check**) lists every staircase and railing in the level with a problem: settings errors
and warnings, not baked or out of date, over the triangle budget, or an empty material slot. Click the actor's name
to select it.

**Tools > Delete Unused Stair Meshes** finds baked meshes in the Generated Asset Path folder that no saved asset
refers to and no open level uses. It lists them and, if you agree, deletes them. Other assets in the folder, and its
subfolders, are left alone.

## Performance

Triangles at full detail and the two lower levels:

| Preset | LOD0 | LOD1 | LOD2 |
|---|---:|---:|---:|
| Grand Staircase (Dog-Leg) | 9,296 | 5,456 | 4,304 |
| Grand Staircase (Straight) | 19,896 | 11,176 | 8,568 |
| Grand Staircase (Flared) | 17,282 | 10,210 | 8,050 |
| Grand Staircase (Curved) | 21,202 | 12,986 | 10,042 |
| Grand Staircase (Split) | 21,676 | 12,748 | 9,948 |
| Georgian Stair (Dog-Leg) | 3,754 | 2,770 | 2,362 |
| Spiral Stair | 3,128 | 2,504 | 1,868 |
| Winding Stair | 1,374 | 1,374 | 1,286 |
| Back Stair | 968 | 968 | 952 |
| Modern Open-Riser Stair | 698 | 698 | 698 |
| Attic Stair | 560 | 560 | 536 |
| Cellar Stair | 376 | 376 | 352 |

Turned balusters cost the most. Fewer **Round Sides**, fewer **Balusters Per Tread**, or square balusters bring a
staircase down quickly. Bake everything before packaging, and keep the default three levels of detail for mobile
and standalone VR such as Quest.

Stairs with square balusters and newels and plain rails have no curved parts to simplify, so their lower levels of
detail save little. Set **Lod Levels** to 1 on those.

## The Showcase map

The plugin comes with a Showcase map in its content folder. In the Content Browser, open **Settings** and tick
**Show Plugin Content**, then open **Stair Generator Content > Showcase > Showcase**. It has:

- **Stair hall**: a Grand Staircase (Dog-Leg) in a stairwell off a tiled hall, climbing to a gallery. The gallery's
  balustrade is a Railing of its own, and the stairwell railing ends on the staircase's top newel post.
- **Attic stair**: between walls, with a wall handrail.
- **Spiral stair**: up to a platform whose railing ends on the spiral's top post.
- **Split stair**: the Grand Staircase (Split), an imperial stair with wall handrails round its landing.
- **Grand presets** and **Everyday presets**: every preset, as Place Actors places it.

Press **Play**. Number keys **1** to **9** move between the views, **Tab** goes to the next, and **F** switches to
walking, with **WASD** or the arrow keys, **Shift** to run and the right mouse button held to look round; **F** again
goes back to the tour. In the editor, the views are the Showcase Station cameras in the **Views** folder of the
Outliner: right-click one and choose **Pilot** to look through it. Everything is baked, into the Showcase's
**Meshes** folder.

The Showcase switches to VR by itself when a headset is rendering: in the editor with **Play > VR Preview** (with the
OpenXR plugin enabled), or on a standalone headset when your project is packaged to start in VR. With the Touch
controllers, **A** or **X** goes to the next view, **B** or **Y** switches to walking, the left stick moves and the
right stick turns. Views cut rather than glide, look straight ahead so your head does the looking, and show no text.
The controllers work through the project's input mappings; if your project only uses Enhanced Input's default mapping
contexts, OpenXR doesn't pass them on. To check performance on a headset, set the console variable **Showcase.TourSeconds** to a number of seconds,
for example in the `[SystemSettings]` section of your Android Engine settings: the tour then moves on by itself and logs
the average and worst frame time at each view under **LogStairShowcase**. Setting **Showcase.TourScreenshots** as well
saves a screenshot of each view to `Saved/Screenshots` and quits after the last one.

The tour and walking come from the plugin's **StairGeneratorShowcase** module, whose game mode the map uses. Your own
maps don't use it.

The materials are **Oak** for treads, **Paint** for risers and stringers, **Mahogany** for railings, and **Black
Steel** for the spiral's and the modern stair's railings, with **Plaster**, **Tiles** and **Stone** for the rooms.
Their grain and patterns are worked out in the material from the world position, so they need no textures, and they
repeat once a metre or less, to suit the stairs' world-scale UVs. Copy them into your project to use them elsewhere.

## Scripting

Everything in the Details panel can be set from Blueprint, Python or C++; the components regenerate when you set
the shape or style. Get the shape, change it and set it back:

```cpp
#include "Components/SplineComponent.h"
#include "RailingComponent.h"
#include "StairActors.h"
#include "StairComponent.h"

void BuildStairs(UWorld* World)
{
	AStairActor* Staircase = World->SpawnActor<AStairActor>();
	UStairComponent* Stair = Staircase->GetStair();
	Stair->ApplyPreset(EStairPreset::GrandDogLeg);

	FStairShape Shape = Stair->GetShape();
	Shape.TotalRise = 320.f;
	Shape.RiserCount = 18;
	Stair->SetShape(Shape);

	FVector Top;
	if (Stair->GetTopNewel(EStairSide::Left, Top))
	{
		ARailingActor* Gallery = World->SpawnActor<ARailingActor>();
		Gallery->AttachToActor(Staircase, FAttachmentTransformRules::SnapToTargetNotIncludingScale);
		Gallery->GetPath()->SetSplinePoints(TArray<FVector>{ Top, Top + FVector(-300.0, 0.0, 0.0) }, ESplineCoordinateSpace::Local);

		FStairConnection Start;
		Start.Staircase = Staircase;
		Start.Side = EStairSide::Left;
		Gallery->GetRailing()->SetStartAt(Start);
	}
}
```

To call this from your own module, add `StairGenerator` to its dependencies in its `.Build.cs` file.

In Python, in the editor:

```python
import unreal

actors = unreal.get_editor_subsystem(unreal.EditorActorSubsystem)
staircase = actors.spawn_actor_from_class(unreal.StairActor, unreal.Vector(0, 0, 0))
stair = staircase.get_stair()
stair.apply_preset(unreal.StairPreset.GRAND_DOG_LEG)
shape = stair.get_shape()
shape.total_rise = 320
stair.set_shape(shape)
ok, summary = unreal.StairGeneratorEditorLibrary.bake_stair_actors([staircase], "", False)
```

| Member | Use |
|---|---|
| `AStairActor::GetStair`, `ARailingActor::GetRailing`, `GetPath` | The staircase and railing components, and a railing actor's spline |
| `GetShape`, `SetShape`, `GetRailing`, `SetRailing` | A staircase's settings as `FStairShape` and `FRailingStyle` |
| `ApplyPreset(EStairPreset)` | Apply a preset's shape and railing style |
| `GetTopNewel(EStairSide, FVector&)` | Where a side's top newel post stands, in the staircase component's space |
| `GetStairwellRailingPoints` | The points Add Stairwell Railing uses |
| `URailingComponent::GetStyle`, `SetStyle`, `SetStartAt`, `SetEndAt`, `NewelPlacement` | A railing's style, joined ends and newel posts |
| `TreadMaterial`, `StructureMaterial`, `RailingMaterial`, `LodLevels` | Materials and levels of detail; call `Regenerate()` after setting them from code |
| `HasErrors`, `GetMessages`, `GetTriangleCounts` | Problems with the settings, and triangle counts (`GetMessages` and `GetTriangleCounts` are C++ only) |
| `IsBakedMeshCurrent`, `GetBakeHash` | Baking state |
| `OnGeometryUpdated` | C++ delegate broadcast after the meshes are generated or a bake is shown |
| `Regenerate()` | Regenerate now |

In the editor, `UStairGeneratorEditorLibrary` gives Editor Utility Blueprints and Python **Bake Stair Actors**,
**Bake Stairs In Level** and **Add Stairwell Railing**. From C++, the `StairGeneratorEditor` module's `StairBaker.h`
has `BakeStairs`, `FindUnbaked` and `FindUnusedBakedMeshes`.

Generating in a game works but is slower than loading a bake, and logs a warning once for each different staircase.

## Limits

- Curved and spiral stairs don't have start steps, flares, winders or cut stringers; a Cut stringer style is built
  closed on them.
- Add Stairwell Railing sizes the opening for the top flight only, and isn't offered on curved, spiral and split
  stairs.
- Balusters and newel posts are made by the generator; using your own meshes for them isn't supported yet.
- Wall handrails assume the wall is at the stair's edge.
- A railing runs straight between its spline's points, not along the curve between them.

## Troubleshooting

| Problem | What to do |
|---|---|
| The stair is a plain grey checker | Set its three materials (see [Materials and UVs](#materials-and-uvs)) |
| "Generated at load" warning in the output log | The stair isn't baked or changed since baking. Use Map Check, then bake |
| No handles in the viewport | Select the staircase actor, and fix any errors shown at the top of its Details panel |
| A joined railing doesn't follow the staircase | Check Start At or End At names the staircase, and that the railing's path isn't a Closed Loop |
| A setting seems to be missing | The Details panel hides settings that don't apply to the chosen layout and options |
| Characters fall through the stairs | Check Walk Surface Profile blocks your character's collision channel |
| A baked staircase looks out of date after updating the plugin | Use Rebuild Baked Stair Meshes in Level |
