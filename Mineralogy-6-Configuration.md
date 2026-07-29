# Configuration

> **Mineralogy 6 documentation:** [M6 index](Mineralogy-6) |
> [Player guide](Mineralogy-6-Player-and-Server-Guide) |
> [Modpack guide](Mineralogy-6-Modpack-Guide)
>
> The exact reference for an installed build is exported to
> `config/mineralogy-guide/`.

Mineralogy 6 has two separate kinds of configuration:

1. Mineralogy content configuration;
2. OreSpawn world-generation configuration.

Keeping them separate prevents a content flag from being mistaken for a
terrain setting.

## Mineralogy content configuration

Mineralogy writes:

```text
config/mineralogy-common.toml
```

These settings control registered content, recipes, drops, creative tabs, and
old-world handling. They do not control rock formations, ore placement, oil
deposits, geomes, or dimensions.

Changes require a restart.

### General options

| Key | Default | Purpose |
| --- | --- | --- |
| `patch_world` | `true` | Allow compatibility patching for older Mineralogy worlds |
| `SMELTABLE_GRAVEL` | `true` | Allow gravel to smelt into generic stone |
| `DROP_COBBLESTONE` | `false` | Make ordinary rock blocks also drop cobblestone |
| `COBBLESTONE_EQUIVILENT` | `true` | Treat rocks as cobblestone equivalents where supported |
| `GROUP_TABS_BY_TYPE` | `false` | Split creative entries by item type where supported |

`COBBLESTONE_EQUIVILENT` contains a historical misspelling. That spelling is
the real configuration key.

### Generated content flags

All of these default to `true`:

- `GENERATE_RELIEFS`
- `GENERATE_ROCKSTAIRS`
- `GENERATE_ROCKFURNACE`
- `GENERATE_ROCKSLAB`
- `GENERATE_ROCKWALL`
- `GENERATE_BRICK`
- `GENERATE_BRICKFURNACE`
- `GENERATE_BRICKSTAIRS`
- `GENERATE_BRICKSLAB`
- `GENERATE_BRICKWALL`
- `GENERATE_SMOOTH`
- `GENERATE_SMOOTHFURNACE`
- `GENERATE_SMOOTHSTAIRS`
- `GENERATE_SMOOTHSLAB`
- `GENERATE_SMOOTHWALL`
- `GENERATE_SMOOTHBRICK`
- `GENERATE_SMOOTHBRICKFURNACE`
- `GENERATE_SMOOTHBRICKSTAIRS`
- `GENERATE_SMOOTHBRICKSLAB`
- `GENERATE_SMOOTHBRICKWALL`

The names use `GENERATE` for historical compatibility. Most of these flags
control content registration and recipes, not chunk generation.

### Disabling content

Choose optional content before creating a world or pack.

Disabling a family can remove registrations or recipes on the next launch.
Do not disable blocks already present in a world unless the world has been
backed up and the missing-registry result has been tested.

## OreSpawn world-generation configuration

OreSpawn owns:

- geology mode and formations;
- rocks, weights, depth preferences, and geomes;
- terrain dimensions and replacement hosts;
- ores and fluid deposits;
- biome influence;
- templates and the per-world profile;
- retrogen and flat bedrock.

The main locations are:

| Location | Purpose |
| --- | --- |
| `config/orespawn-worldgen.json` | Defaults for newly created worlds |
| `<world>/serverconfig/orespawn-worldgen.json` | One world's complete profile |
| `config/mineralogy-orespawn.json` | Optional complete override of Mineralogy's provider |
| `config/orespawn-guide/` | Exact fields, schemas, and examples |

Use the in-game OreSpawn screens for ordinary world setup. Edit JSON by hand
only when building or maintaining a pack.

## Configuration precedence

For a new world, OreSpawn combines:

1. passive OreSpawn defaults;
2. packaged providers such as Mineralogy;
3. provider override files;
4. installed-pack defaults;
5. a selected template;
6. Create World edits.

The final result is written into the world. Later edits to the global file do
not silently replace choices already stored by an existing world.

## Which file should I edit?

- To remove optional decorative content before starting a pack, edit
  `mineralogy-common.toml`.
- To change a single new world's geology, use the world-creation screens.
- To set defaults for every new world in a pack, edit the global OreSpawn
  profile or provide a template.
- To replace Mineralogy's full declaration, provide
  `config/mineralogy-orespawn.json`.
- To change an existing world's future chunks, edit that world's profile after
  making a backup.

Read [OreSpawn Provider](Mineralogy-6-OreSpawn-Provider) before shipping a
provider override.
