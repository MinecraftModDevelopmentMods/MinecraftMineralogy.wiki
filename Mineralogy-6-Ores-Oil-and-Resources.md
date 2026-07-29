# Ores, Oil, and Resources

> **Mineralogy 6 documentation:** [M6 index](Mineralogy-6) |
> [Rocks and formations](Mineralogy-6-Rocks-Geomes-and-Formations) |
> [OreSpawn provider](Mineralogy-6-OreSpawn-Provider)

Mineralogy supplies three mineral ores and one underground fluid. OreSpawn
owns their placement rules.

## Mineralogy ores

### Sulfur ore

Sulfur ore is a Mineralogy-owned block with its own OreSpawn rule. It can
generate through enabled Mineralogy rock families and standard stone or
deepslate ore hosts.

### Phosphorous ore

Phosphorous ore follows the same provider model and supplies a distinct
Mineralogy resource.

### Nitrate ore

Nitrate ore is the third provider-owned Mineralogy ore. Together these
resources support Mineralogy's mineral and fertiliser crafting.

## Default placement

In the current reference provider, all three ores:

- are enabled in the Overworld;
- use Y 16 through 64;
- start at one expected attempt per chunk;
- use an approximate quantity of 16 blocks per attempt;
- accept all four Mineralogy rock families;
- also accept the vanilla stone and deepslate ore-replaceable tags.

Those are pack defaults, not permanent rules. The saved OreSpawn profile inside
each world is authoritative for that world.

## Patterns and abundance

OreSpawn controls:

- the generation pattern;
- height distribution;
- expected attempts per chunk;
- approximate quantity;
- rock-family, block, and tag hosts;
- biome and dimension restrictions;
- cave-exposure behaviour.

The OreSpawn world-generation screen includes abundance presets. Pack authors
can edit the underlying values in the profile.

Read the
[OreSpawn Patterns and Runtime Features guide](https://github.com/MinecraftModDevelopmentMods/OreSpawn/wiki/OreSpawn-4-Ore-Patterns-and-Runtime-Features)
for engine-level details.

## Crude oil

Mineralogy owns:

- the crude-oil fluid;
- the placed fluid block;
- the bucket and related content.

OreSpawn owns the deposit shape and placement.

The current reference provider places crude oil:

- in the Overworld;
- from Y -48 through 48;
- below ocean biomes;
- in compatible sedimentary hosts;
- as covered, lobe-shaped underground deposits;
- with at least two solid blocks above a valid deposit.

The default expected frequency is `0.08` deposits per chunk. Radius, vertical
radius, lobe count, hosts, biome rules, and cover can all be changed by a pack.

The oil is underground. It is not intended to appear as an exposed surface
lake.

## Vanilla ores

Mineralogy does not silently replace vanilla ores.

OreSpawn has an optional `manage_vanilla_ores` feature. It is off in
Mineralogy's default profile and belongs to OreSpawn, not to Mineralogy's three
ore declarations.

If a pack enables vanilla-ore management, inspect every affected dimension and
rule before shipping. Mineralogy's provider should not duplicate OreSpawn's
optional vanilla presets.

## Existing chunks and retrogen

Changing an ore or oil rule normally affects newly generated chunks.

OreSpawn supports bounded ore retrogen when deliberately enabled. It does not
retro-generate Mineralogy rock formations or fluid deposits through existing
terrain. Back up the world before enabling any retrogen feature.

## Editing the rules

Players can use the world-generation screens. Pack authors can use an OreSpawn
profile, template, or a complete Mineralogy provider override.

Exact fields and schemas for the installed OreSpawn build are exported to:

```text
config/orespawn-guide/
```
