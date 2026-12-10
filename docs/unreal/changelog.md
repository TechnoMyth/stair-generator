# Changelog

## [1.0.1] - 2026-12-10

Existing stairs and railings are unchanged.

### Added

- Unreal Engine 5.9 support.

### Changed

- The plugin links to its Fab page, and the download includes this changelog and the licence.

## [1.0.0] - 2026-11-30

The first release.

- **Staircases** at real-world sizes: straight, straight with a landing, L, U (dog-leg) and split (imperial or sideways) layouts, winders, and curved and spiral stairs. Set the total rise, riser count or riser height, tread depth and width; the Details panel shows the pitch and comfort figure and warns about uncomfortable sizes and low handrails.
- **Steps and sides**: square, chamfered, bullnose or rounded nosings; open or closed risers; closed or cut stringers on each side; open, soffit or solid undersides; bullnose and curtail bottom steps; flared bottom steps; landing and well gaps for galleries between flights.
- **Railings**: round, mushroom, moulded or rectangular handrails; square, round, turned vase or turned bobbin balusters; square or turned newel posts; volutes over curtails; wall handrails on brackets.
- **Railing actor** for galleries and landings along a spline, which can join a staircase's top newel post and follow it. Add Stairwell Railing puts a balustrade round the opening above a stair.
- **Presets**: twelve staircases from a Victorian dog-leg to a modern open-riser stair, in the Place Actors panel.
- **Viewport handles** for total rise, width, landings, gaps, top landing, a split stair's branch width and a curved stair's radius and angle.
- **Collision**: a smooth walk surface through the nosings for characters and VR, and box collision for railings.
- **Levels of detail**: up to three, keeping the same shapes so switching doesn't pop.
- **Baking** to static mesh assets for shipping, with lightmap UVs and collision; identical stairs share a mesh. Map Check lists unbaked, out-of-date and over-budget stairs and missing materials; bake from the Tools menu or on save, and Delete Unused Stair Meshes tidies the bake folder.
- **Materials**: three slots (treads, structure, railings) with world-scale UVs.
- **Showcase map**: a Victorian stair hall with a grand dog-leg stair and gallery, an attic stair, a spiral stair, a split stair and every preset, baked, with a guided tour on desktop or in VR.
- **Manual** at docs.technomyth.com, opened from Tools > Stair Generator Manual and the Details panel, and in the plugin's Docs folder; a Blueprint, Python and C++ API.
- Win64 and Android (Meta Quest), Unreal Engine 5.6 to 5.8.
