bump: major

### BREAKING
- Manual layer grading (the right-click-with-pickaxe `GradingTool`) and its supporting
  pure-logic classes moved to Layered Block Vanilla Immersion (formerly the standalone Layered Slope Grading mod,
  mod id `layeredslopegrading`): `GradingTool`,
  `Smoothing`, `SmoothRules`, `Settling`, `LayeredMaterials` and `Heading`, now at
  `io.github.brooswitminecraft.layeredslopegrading`. Dynamic Terrain no longer registers the
  grading tool itself; it now requires Layered Block Vanilla Immersion alongside Layered Blocks, and
  `Erosion.java` calls into the extracted `Smoothing`/`LayeredMaterials` classes with
  `disturb=true` exactly as before. Install Layered Block Vanilla Immersion alongside Layered Blocks to
  keep manual grading and the `/dtsmooth` debug command available (both unchanged in behavior
  and name). Worldgen smoothing, erosion, cave-ins and driving-surface physics are unaffected.

### Removed
- `Heading`/`SmoothRules`/`Settling`/`Smoothing`/`LayeredMaterials`/`GradingTool` from this
  repo's own package (now provided by Layered Block Vanilla Immersion).
