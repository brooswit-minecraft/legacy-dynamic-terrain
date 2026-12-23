bump: major

### BREAKING
- Entity-footfall erosion (`EntityErosion`, `EntityMath`, and the `entityErosion` config key)
  moved to Dynamic Paths (mod id `layeredslopedynamicpaths`), now part of Layered Block Vanilla
  Immersion, which depends on Layered Blocks directly and no longer needs Dynamic Terrain at all. Dynamic Terrain no longer registers or
  runs walking/landing footfall erosion; install Layered Block Vanilla Immersion alongside Layered
  Blocks to keep mobs/players wearing down the ground they walk and land on. Manual grading,
  water/heat/vehicle erosion, cave-ins and driving-surface physics are unaffected.

### Removed
- `DynamicTerrainConfig.ENTITY_EROSION` / the `entityErosion` config key.
