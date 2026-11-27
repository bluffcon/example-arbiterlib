A template/example for [ArbiterLib](https://github.com/bluffcon/arbiterlib) projects. Includes the necessary functions and checks, as well as GitHub actions!

For ArbiterLib r32+ on Minecraft 26.3

You need to:
1. Clone this repo and open in your IDE
2. Rename `example_datapack` namespace and all occurences to your id (a-z1-9 only). Rename `ExamplePackLong` with a string name (with spaces)
3. Add `MODRINTH_TOKEN` repo actions secret for quick publish (with permissions to create versions). [Get it here](https://modrinth.com/settings/pats)
4. Edit `pack.mcmeta` and `mod.json` with your data. Don't forget the mcmeta colors and correct links
5. Replace `license.txt` with your license. Keep `arbiterlib-license.txt` if possible! :D

Tips:
1. [Follow ArbiterLib Conventions](https://github.com/bluffcon/arbiterlib/blob/main/conventions.md) (repo includes a copy)
2. Using `[×VER×]` anywhere will replace that string with the coax version (eg. r4)
3. When pushing a commit, make one with a `!r1` prefix to release your first version. Any text after `!b4` will be the version name
4. Use the existing items, `block_a` and `heart` as examples. See the ticking functions and the recipe directory
5. Change this file to be about your project!

Includes:
1. Example item with an example crafting recipe, and example fuel with a smelting recipe
2. Example block with example behavior
3. Sends message on load, and uses Arbiter ticks to summon particles
4. Upload script that automatically creates a GitHub release and a Modrinth upload. Both include datapack zip, as well as NeoForge + Fabric mod jar
5. Correct tags, baseline functions, folder structure, etc.