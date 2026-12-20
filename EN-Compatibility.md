# Compatibility with other mods

*[Leer en español](https://github.com/HugoAndresAmayaChairez/mycorrhiza/wiki/Compatibilidad)*

Minecraft 26.3. **Tested** means Mycorrhiza was played with that mod installed; it does not mean every feature was checked against it. **Expected** means it was read from how the other mod works, or tested outside the game, but not played with yet. Everything tested so far was on **Fabric** (Fabric Loader 0.19.5, Fabric API 0.161.0+26.3); on NeoForge no other mod has been tried yet. If you play with one of them and something looks or sounds wrong, please report it. `/mycorrhiza compat` in the game says which of these mods it found and what Mycorrhiza does with each.

## Tested and working

| Mod | Version tested | Note |
|---|---|---|
| Sodium | 0.9.2+mc26.3 | The seasonal leaves and the biome tints draw through it. |
| Iris | 1.11.7+mc26.3 | Draws with OpenGL. Tried with Complementary Reimagined r5.9.3: the mod's plants and leaves take the shader ids of the vanilla plants they look like, so the pack waves and lights them. Other packs (BSL and more) not tried yet. |
| Lithium | 0.26.3+mc26.3 | |
| FerriteCore | 9.0.0 (Minecraft 26.3) | Recommended: Mycorrhiza adds many block states and FerriteCore lowers the memory they use. |
| ImmediatelyFast | 1.17.1+26.3 | |
| Entity Culling | 1.11.3 | Birds out of sight are not drawn; you still hear their songs. |
| Flashback | 0.43.6 | Mycorrhiza adds its far sounds and the game's music to replays. A full check that every critter shows in a replay is still to do. |
| Sound Physics Remastered | 1.5.1+26.3 | Not yet with the newest sounds. |

**C2ME** was present in the 90-second Fabric 0.2.9 test with 18 chunks of render and simulation distance. That session did not cover every configuration.

## Known issues

| Mod | Note |
|---|---|
| Distant Horizons | Not tried yet. Mycorrhiza has a bridge for it (trees that grew far away, season colours far off). Far away, the leaves don't change shape with the seasons, and vanilla birch and spruce leaves stay in their summer colour. |
| ModernFix | Not tried yet. Its "dynamic resources" option (off by default) can stop the leaves from changing shape with the seasons: leave that option off. |
| Bobby | Not tried yet. Chunks it keeps on your side come without the season data, so they keep the game's colours until the server sends them again. |
| JEI | Not tried in game yet. Mycorrhiza's stations show with its plugin: soaking, the beating board, the drying rack, the carpenter's bench, the potter's table, the clay pot, the mortar, tapping trees, stripping bark, brushing charred wood; and pages for what has no recipe. |
| REI, EMI | Not tried yet. Crafting table, furnace and smoker recipes show; the workshop's recipes (soaking, beating, drying) don't. |
| Shader packs | The critters' light was only tried with Complementary Reimagined. |

## Not compatible

| Mod | Why |
|---|---|
| Serene Seasons, Fabric Seasons, Ecliptic Seasons | Mycorrhiza has its own seasons (calendar, snow and ice, rain, leaves). With two season mods everything happens twice. The log warns once. |
| TerraFirmaCraft | Its own climate and calendar, same as above. |
| Dynamic Trees | Both remake the world's trees. |
| Snow! Real Magic!, Snow Under Trees | Both put snow on the plants, as Mycorrhiza does: they fight over the same blocks. |

## Expected to work (not tried yet)

- **Mod Menu** (Fabric): opens the settings screen. On NeoForge it is Mods > Mycorrhiza > Config.
- **Windblown**, **Particle Rain**, **Wakes**, **Haze**, **Puddles & Floods**. Mycorrhiza tells Windblown how each plant sways.
- **Biome mods:** Terralith, TerraBlender, Biomes O' Plenty, Oh The Biomes We've Gone, Regions Unexplored, Biolith, Tectonic. Their biomes stay where they put them; Mycorrhiza's biomes only take part of the vanilla biomes that are left.
- **Chunky** (pregeneration), **ScalableLux**, **Voxy**, **Xaero's Minimap and World Map**, **JourneyMap**, **Jade** (with Mycorrhiza's plugin: a crop's soil, fertilizer, weather and light, and what stops it; a plant's phase, a farmland's kind, water and fertilizer, who lives in a nest), **WTHIT**.
- **Farmer's Delight:** rice is left to it. Mycorrhiza has no rice of its own (its northern wild rice is another plant, a wild one of the shallows), so the two don't give you two rices.
- Sodium and Iris on **NeoForge**.
