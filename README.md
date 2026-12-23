# legacy-dynamic-terrain

Legacy Dynamic Terrain — repository and display name normalized from
`dynamic-terrain` for naming consistency (MINECRAFT-556); GitHub repo
rename to `legacy-dynamic-terrain` lands in a coordinated admin-rename
window right after this PR merges. The shipped mod ID, package, registry,
config and networking namespaces are deliberately unchanged — see
Compatibility note below.

Dynamic terrain, erosion and driving-surface physics for Minecraft
(NeoForge 1.21.1, Java 21). Mod ID: `dynamicterrain` (unchanged; see
Compatibility note). MIT licensed.

## Compatibility note

This repository and its GitHub display name changed; the shipped mod ID
(`dynamicterrain`), Java package, config keys, registry/resource/data
namespaces, migration checks and networking IDs did not. Existing worlds
and modpacks keep recognizing this mod exactly as before — do not install
this alongside any build still published under the old repository as a
separate mod; they are the same mod.

**Current state:** consumes the extracted Layered Blocks block family (see
below) and implements `Smoothing.smooth(direction)` and
`Erosion.erode(amount)`, the material transition registry, the grading
tool, and cave-ins (epic MINECRAFT-58). Automatic worldgen surface
smoothing moved out to the standalone Layered Block Generation mod, and
entity footfall/landing erosion moved out to Dynamic Paths, now part of Layered
Block Vanilla Immersion (see below). Driving-surface physics is not yet implemented.

## Architecture principle

**Systems emit generic physical or environmental operations; materials decide
how they respond.**

- Water does not know how dirt works; it calls erosion.
- A slipping tire does not know whether it is on sand or obsidian; it reports
  slip/erosion input.
- Vapor does not know which blocks have mossy variants; it applies a moisture
  transition, and unknown transitions are harmless no-ops.
- Structural stability checks support and breaks unsupported blocks without
  becoming part of erosion.
- Vehicle physics asks the contacted surface for driving properties rather
  than modifying terrain directly.

Design source: Confluence space BROOSWITMINECRAFT, "Consulting from an
Outsider — Dynamic Terrain, Erosion & Driving Surface Physics".

## Layered Blocks dependency (MINECRAFT-499)

The layered floor/ceiling block family (`LayeredBlock`/`LayeredGrassBlock`,
`LayerMath`, `Anchor`) moved to its own mod,
[Layered Blocks](https://github.com/brooswit-minecraft/layered-blocks) (formerly Layered Slopes), and
is now a **required** dependency (`neoforge.mods.toml`,
`compileOnly`+`runtimeOnly` on its release jar — see `build.gradle`'s
`downloadLayeredSlopes` task): this mod's manual-smoothing (`Smoothing`/
`SmoothRules`), erosion, cave-ins and grading-tool code consumes those
classes via `LayeredMaterials`, but no longer registers the blocks itself.
Every layered block/item kept its pre-split `dynamicterrain` registry
name — Layered Blocks registers them under that namespace specifically for
this — so an existing save with `dynamicterrain:layered_dirt` etc. placed
keeps resolving once this mod is upgraded past the split **with Layered
Blocks installed alongside it**. Grading tools, manual smoothing/terrain
editing, erosion/cave-ins and driving-surface physics all stay here; only
the block family itself moved here from this mod — and (see below)
automatic worldgen smoothing moved out of it entirely.

## Smooth Slopes split (MINECRAFT-500)

Automatic worldgen surface smoothing (`SmoothSurfaceFeature`, the
`worldgenSmoothing` config key, and the `smooth_surface` feature/
configured-feature/placed-feature/biome-modifier resources) moved to its
own mod, [Layered Block Generation](https://github.com/brooswit-minecraft/layered-block-generation) (formerly Layered Slopes Smooth Terrain,
also known as Smooth Slopes),
which depends on Layered Blocks directly and does **not** depend on this
mod at all. This mod no longer registers or runs that feature. Manual
grading (`/dtsmooth`, the grading tool), erosion, cave-ins and driving-
surface physics are unaffected — only automatic newly-generated-chunk
smoothing moved. Install Layered Block Generation alongside Layered Blocks to keep
newly generated terrain smoothed; an existing `worldgenSmoothing = false`
in `config/dynamicterrain-server.toml` is migrated forward as Layered
Block Generation's own default on its first config write (see its own README), so an
explicit opt-out here is not silently re-enabled by the split.

## Layered Slope Dynamic Paths split (MINECRAFT-512)

Entity movement/landing erosion (`EntityErosion`, `EntityMath`, and the
`entityErosion` config key) moved to its own mod,
Dynamic Paths (mod id `layeredslopedynamicpaths`, formerly the standalone Layered Slopes
Dynamic Paths), which now ships inside
[Layered Block Vanilla Immersion](https://github.com/brooswit-minecraft/layered-block-vanilla-immersion)
and depends on Layered Blocks directly and does **not** depend on this
mod at all. This mod no longer registers or runs walking/landing footfall
erosion. Manual grading, water/heat/vehicle erosion, cave-ins and driving-
surface physics are unaffected — only entity-footfall-driven erosion
moved. Install Layered Block Vanilla Immersion alongside Layered Blocks to
keep mobs/players wearing down the ground they walk and land on; an
existing `entityErosion = false` has no equivalent migration path here
(the key is simply removed): set the new mod's own `walkErosion`/
`landingErosion` config to `false` instead if you want that preference to
carry forward. Upgrading this mod past this split and also installing
Layered Block Vanilla Immersion does not double-erode: this mod no longer
runs any footfall erosion of its own, by design.

**Required dependency, real release:** `gradle.properties` pins
`layeredslopes_version=0.2.0` and that release's actual SHA-512.
`build.gradle`'s `downloadLayeredSlopes` task fetches
`layeredslopes-0.2.0.jar` from
[Layered Blocks' GitHub release](https://github.com/brooswit-minecraft/layered-blocks/releases/tag/v0.2.0)
and verifies it against that pinned hash before every build, failing
loudly on a mismatch or on a missing/placeholder pin. The dependency is
one-way: install Layered Blocks 0.2.0+ alongside this mod, since
`neoforge.mods.toml` declares it as required and NeoForge refuses to load
this mod without it — but Layered Blocks itself runs fully standalone and
has no dependency on this mod (see its own README).

**Installing with Layered Block Vanilla Immersion 0.5.0 or newer:** this
mod itself only asks for Layered Blocks 0.2.0 or newer, but Vanilla
Immersion 0.5.0 (the combined Grading and Dynamic Paths mod this mod
requires through `layeredslopegrading`) asks for Layered Blocks 0.3.0 or
newer. Install a Layered Blocks release that meets both, so 0.3.0 or newer.
When upgrading from the standalone mods, remove the old
`layeredslopedynamicpaths-*.jar` from `mods/`: it duplicates a mod id
inside the combined jar and NeoForge refuses to start with both present.
An old standalone `layeredslopegrading-0.4.x` jar is ignored, but remove it
too (see Vanilla Immersion's upgrade guide).

**Automated evidence (hosted CI, `ci.yml`):**
- `build`: compiles and tests against the real downloaded/verified Layered
  Blocks 0.2.0 jar, then runs `runGameTestServer` with both mods coinstalled
  (`CoinstalledGameTests`) — proving `LayeredMaterials`' vanilla-block
  lookups resolve to Layered Blocks' real registered blocks, and that a
  placed `dynamicterrain:layered_dirt` is still tagged for `CaveIns` with
  both mods actually loaded together, not just compiled together.
- `legacy-save-acceptance`: boots the actual pre-extraction build (this
  branch's merge-base with `main`) as a dedicated server, places
  representative layered blocks, saves the world to disk; then boots this
  mod's current head plus the real Layered Blocks release against that
  same saved world and reads the blocks back over RCON — proving a
  genuine legacy-world upgrade across the split, including a self-check
  that a deliberately wrong assertion is correctly rejected
  (`negative_case_verified`).
- `release-gate`: the usual changelog-fragment/version gate.

**Remaining limitation, not automated:** manual in-game playtest (actual
rendered frames, player-driven placement/collision feel) has not been
performed. Everything else MINECRAFT-499 required — standalone/coinstalled
load, client/server classloading and grass-tint rendering (see
Layered Blocks' own README), legacy registry/state resolution, and a real
save/reload upgrade across the split — has hosted, reproducible evidence
per the jobs above.

## Building

Requires a JDK 21 with `javac` on `JAVA_HOME`.

```sh
./gradlew build
```

The jar is written to `build/libs/dynamicterrain-<version>.jar`. The version
comes from `version=` in `gradle.properties`; override with
`-Pmod_version=<version>`.

## Contributing

Every PR that changes `src/` adds one `changelog.d/<TICKET>.md` fragment; see
`changelog.d/README.md`. Do not edit the version by hand.

## Releasing to Modrinth

The Modrinth project is created as a **draft** by the `Modrinth draft project create` workflow (manual dispatch only). Run it with `confirm` blank for a dry run that prints the payload; the live create needs the exact string `CREATE-DRAFT-PROJECT`, claims the slug permanently, and uses the org-level `MODRINTH_TOKEN`. Nothing here submits the project for Modrinth review; that is a deliberate human step. After a live create, record the printed project id as the repo variable `MODRINTH_PROJECT_ID`.
