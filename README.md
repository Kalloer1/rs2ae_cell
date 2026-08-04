rs2ae_cell
Expose the Refined Storage 2 network to Applied Energistics 2 as a native storage cell.

A one-way bridge: the AE2 network can read / write to the bound RS2 network, while RS2 does not access AE2 in return.
Equivalent to adding a "real-time window to the RS network" storage disk to AE2.

Supported versions: Minecraft 1.21.1 · NeoForge 1.21.1 · AE2 19.2.17 · Refined Storage 2 2.0.9

## What it does

After placing this disk in an AE2 drive / ME chest, the AE2 terminal can directly see and manipulate all items in the RS network.
Use RS as a "bulk storage" for AE2: take raw materials from RS, store products back to RS, while AE2 only handles scheduling and (optional) autocrafting.
Supports ME IO Port: bulk-import items from the RS network into AE via this disk (consistent with the behavior of the "interdimensional disk").
Cross-dimension: the disk is bound to "dimension + coordinates", thus it can access RS networks in other dimensions.
## What it does NOT do

Does not bridge autocrafting: This mod only bridges "item storage", and will not expose RS2's crafters to AE2's crafting system.
For AE2 autocrafting, use AE2's own patterns + crafting CPUs (raw materials/products go through RS storage via this disk).
Not bidirectional sync: Only AE2 accesses RS; the RS side cannot see AE2's items.
## Usage

Craft the RS Network Cell using the recipe (see src/main/resources/data/rs2ae_cell/recipe/rs_network_cell.json).
Bind: Hold the disk and sneak-right-click on an RS network block (e.g., drive, grid, interface);
the disk will record the dimension and coordinates of the target.
Place the disk into an AE2 Drive or ME Chest, and AE2 can then read/write that RS network.
Switch write mode (right-click the disk):
All: read all + write all.
Non-stackable only: read all, but only write non-stackable items to RS (saves AE disk's 63-type quota;
the non-stackable disk can still read all items in RS).
Tip: Within the same AE grid, the same RS network is handled by only one "primary cell" for read/write; other same-network cells automatically switch to
read-only preview, to prevent AE2 from counting the same RS content multiple times.

## Dependencies

| Mod | Version |
| --- | --- |
| Minecraft | 1.21.1 |
| NeoForge | 1.21.1 |
| Applied Energistics 2 | 19.2.17 |
| Refined Storage 2 | 2.0.9 |
## Build from source

Requires Java 21 (GraalVM JDK 21 recommended).

```bash
# Windows
./gradlew build

# Artifact: build/libs/rs2ae_cell-<version>.jar
```

Compile dependency is located at `libs/rs2-1.21.1.jar` (provided with the repo, no extra download needed).
The build script pulls AE2 from Maven Central, and RS2 from local `libs/`.

Drop the artifact jar into the game's `mods/` folder. On first load, enter the game and confirm no
`InvalidModFileException` or similar errors in the log.

## License

[GPL-3.0](LICENSE) — free to use, modify, and redistribute (derivative works must be open-sourced).
