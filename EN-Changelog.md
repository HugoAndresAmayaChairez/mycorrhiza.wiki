# Changelog

*[Leer en español](https://github.com/HugoAndresAmayaChairez/mycorrhiza/wiki/Novedades)* · [Mycorrhiza](https://github.com/HugoAndresAmayaChairez/mycorrhiza/wiki/EN-Home)

![Living Habitats](https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/tienda/0.2.9-beta/en-0.png)

Follow a termite from its mound to a fallen log. Look up for a swallow nesting on a cliff, then return at dusk to see the ferns fold. **Living Habitats** brings those encounters together in one update for Minecraft 26.3.

**Highlights** · 113 plants with varied models, eight that fold at night, new nests, insect harvesting, butchering, mixed wood assemblies and a local profiler. The development entries below preserve earlier designs, including tents removed in 0.2.2.

[Illustrated update](https://github.com/HugoAndresAmayaChairez/mycorrhiza/blob/main/changelog/0.2.9-beta/en.md) · [All builds](https://github.com/HugoAndresAmayaChairez/mycorrhiza/blob/main/CHANGELOG.md)

## 0.2.9-beta · Living Habitats

**Living Habitats · In play**

- Leaves keep their biome and seasonal colors. Nearby leaves reuse the same color adjustment. Exploration repeats fewer climate queries and reserves space for large crowns and branches.
- In a local game with commands enabled, the host can run `/myco perf jfr 90` to record 90 seconds or `/myco perf jfr stop` to end early. The report separates ticks, frames, Java pauses and block loot attempts.

**Technical notes**

- Discrete stages and the last color transformation per thread are reused. The base color is still sampled. Resin-pinned leaves and dimension-specific seasons retain their own calculations.
- Aligned climate samples share the existing bounded table per world and thread. The original biome provider is still queried. Initial tree capacities preserve generation order.
- The optional Java profile skips object counts that trigger heap inspections. It requires a JFR-capable JVM and will not start while another recording is active. It observes block loot calls without changing the drops.

## 0.2.8-beta (local testing, unreleased)

**Living Habitats · In play**

- Exploration takes less work when planning tree crowns and calculating dunes. Crown shapes, blossoms and sand placement stay the same.
- Birds, mammals and reptiles look up their traits faster. Animals still accept the same shelters.

**Technical notes**

- Each tree reuses leaf states while planning its crown. Dunes reuse wind direction within each 16 × 16 area and the relative positions of circular biome samples.
- Species lists are indexed by kind and form without retaining entities. Shelter checks match whole names without splitting text on every lookup. Unknown species keep their previous fallback behavior.
- No new block states, save changes, dependencies or patches to other mods.

## 0.2.7-beta (local testing, unreleased)

**Living Habitats · In play**

- With on-demand states enabled, wood and other multipart blocks use less memory after loading resources. Each part keeps its shape, texture and colors.

**Technical notes**

- Simple parts in Mycorrhiza multipart models share geometry and texture coordinates. The game rebuilds their faces on first use. Initial baking can take longer.
- Unknown data layouts and NeoForge parts with custom colors or normals keep their original representation. The JVM option `-Dmycorrhiza.compactModels=false` disables this optimization independently.

## 0.2.6-beta (local testing, unreleased)

**Living Habitats · In play**

- Branches, burnt wood and trunks reuse collision shapes. Existing worlds keep their blocks, orientations and solid mushroom caps.
- With on-demand states enabled, the index grows as you explore. The setting remains optional.

**Technical notes**

- Large tables allocate pages of 32 references. A request for the full list releases the auxiliary index. Visual keys with up to 64 selectors use an exact bit mask.
- IDs, properties, save data and network formats are unchanged. An optional per-family diagnostic counts states and references without creating states. Other mods can opt in by concrete block class.

## 0.2.5-beta (local testing, unreleased)

**Living Habitats · In play**

- Grasses, ferns, shrubs and shoreline plants vary in shape. There are at least three distinct models in a living stage for each of 113 plant types. Existing larger sets are preserved. Young shoots grow beside mature tufts.
- Bracken, ostrich, cinnamon and sword ferns, elephant ear, clover grass, beach pea and pigface fold their foliage at night. Nearby plants follow gradually. Insect occupancy is independent.
- Snakes turn their heads gradually and follow corners with their bodies and tails. Bites and strikes now require line of sight. Climbing geckos check room for their entire body.
- A bird hurt while visiting a perch turns back from its current position. If a nest entrance is blocked it can retry from outside.

**Technical notes**

- Position picks baked alternatives without storing a variety number. Eight plants gain an open property. Only green and flowering stages fold. Their clock uses world ticks 12600 through 23400 for night. Changes use plant ticks and spread to the four nearest neighbours in loaded terrain.
- Insect and bird rests are recalculated per model and orientation. The generator can process blocks in parallel and collects results in registry order.
- Snake heading changes by up to 18 degrees per tick during continuous motion. The client checks joints, links and interpolation against the terrain once per tick. Head movement, corners and plant cycles have simulation coverage. In-game visual inspection remains pending.

## 0.2.4-beta (local testing, unreleased)

**Living Habitats · In play**

- The cricket cage has bars and a latch. The insect hotel has separate chambers for reed tubes, straw and slats. You can see fireflies through the jar and sea sparkle in the water. Scallops have fan-shaped shells.
- Green bracken, fan palms, yareta, naupaka, hydrangeas, dracaena crowns and giant lobelias have three growth forms. The lobelia still closes. Pixie cups and other lichens stand out from their backing.
- Flowering cherry trees show their pink canopy without floating white flowers. Apple, citrus, cork oak, blue mahoe and eucalyptus have new bark. Eucalyptus planks have warmer colours.
- A hollow log from Creative is a full block wide. The wood display places both halves of doors.
- Residents wait when a closed shelter is blocked. Snakes shorten their exit when facing a wall. Calm birds also follow their exit route when someone is nearby.

**Technical notes**

- Position selects baked alternatives without extra states or ticking. Infested indicates insect occupancy. Seasonal stages, bare phases and workshop artwork are preserved. Lichen relief follows opaque pixels on patches at least four pixels wide.
- Cherry and branches skip the extra flower layer. Other flowers lie flush with air-facing leaves. Default hollow log radius is eight. Logs with a saved radius keep it.
- The exit check covers the animal's volume outside the shelter without loading chunks. The nest retains occupants at blocked openings during normal departures. Client interpolation still needs visual confirmation.

## 0.2.3-beta (local testing, unreleased)

**Living Habitats · In play**

- Custom rain on foliage and late drips play under the canopy. Above the treetops you hear ordinary rain. Daytime insects are slightly louder in dense forest.
- Creative pick-block uses the piece targeted by the closest player looking at the assembly.
- The local hub includes release notes and commands for the habitat walks.

**Technical notes**

- Compare column heights with and without leaves and check the listener again when a falling drop lands. Cave drips remain separate. Closed-forest daytime insect gain changes from 0.85 to 0.96 with the same voice budget.
- The picker checks individual shapes and resolves the correct branch item. Plant resting points are updated for the new models.

## 0.2.2-beta (local testing, unreleased)

**Living Habitats · In play**

- In dry weather two workers leave a natural termite mound even in daylight. Up to six emerge at night. Some follow a clear path to a fallen log two blocks away.
- Use `/myco showcase habitats` for three occupied insect homes followed by bird and mammal displays. Use `/myco showcase insects` for the homes and insect blocks. Both commands change terrain.
- Bracken has two leafy green silhouettes. Sword ferns and three grasses vary in size.
- Critter eggs are grouped together. Use the crab egg on solid ground and the crayfish egg in water up to three blocks deep.
- Removing a chicken leg hides the foot. Wood items are grouped by part and the giant coconut is in the kitchen tab.
- The five tents have been removed. Back up test worlds before upgrading as tent blocks and items lose their registry entries.

**Technical notes**

- At host discovery, termites check up to four directions in loaded terrain. Population and catches are unchanged. Decorative mounds stay empty.
- Position-based plant models reuse textures without adding states.
- Chickens skip the extra meat pass that projected a flattened foot at the joint. NeoForge avoids sharing geometry between different timber assemblies with the same part count.
- New eggs use the temporary visitor system and check ground or water depth. Tent registration and recipes have been retired.

## 0.2.1-beta (local testing, unreleased)

**Living Habitats · In play**

- Cliff swallows seek rock or masonry walls. Paper wasp nests need a ceiling touching the stalk. Log glowcaps no longer sprout in dark forests.
- Polypodies have a visible root attachment. Jumping spiders have prominent eyes and closed heads. Ground beetles have six legs.
- Build with branches in the corners and quarters of different woods. Break one piece to keep the rest.
- Try `/myco showcase plants`, `logs`, `woods`, `insects` or `habitats` on disposable terrain. Use `/myco showcase animate look` by a display bird.

**Technical notes**

- Compound timber cells share 14 states and store their own pieces. Geometry is computed when edited or loaded.
- Nest supports are checked at generation and placement. Glowcap spread checks the destination biome. Existing glowcaps are preserved.
- Animation requests target the nearest NoAI bird within eight blocks. Supported actions vary by species.

## 0.2.0-beta (local testing, unreleased)

**Fixes**

- Use a clock on a body to check its weight and the estimated time left in its current state. With an empty main hand, a clock in your offhand lets you inspect the body without picking it up or taking it off a hook. A carried body ages at the normal rate. Ice starts preserving it once you put it down.
- Herons and moths bank into turns. Each moth has its own wingbeat tempo. Doves time their pauses and bows to the length of the coo.
- Harvesting meat from a nest ant or a wing from a bush firefly now removes one resident, just like catching it alive.
- Birds searching for homes and moths looking for lights can spread their work over several ticks. Caterpillars search for food and cocoon sites in loaded terrain.
- Sneak and use an empty hand on a hanging body to lower it without breaking the hook. A message tells you if it needs more space. Heavy bodies slide less, floating bodies rock gently and hanging bones gather under the hook.
- Rain now sounds different on metal and fabric. Try stepping under a copper roof or into a tent while it rains. Pending sounds are cleared when you change worlds.
- Doves, the southern boobook and the rufous hummingbird have subtle individual voices that vary between calls. Call type, alertness and rain can affect pitch or pauses.
- Twenty bird models now have toes or webbed feet. Pigeons bob their heads while walking and tuck their feet back in flight. Herons and other water birds spread their wings to brake. Six birds have clearer eyes, and the hornero, swallow and weaver have better fitting beaks.
- Wingbeats and several flight calls follow the bird. Fixed interruptions between singers, silent birds singing and muffling when moving past walls.
- Improved foot placement for otters, mice, hedgehogs, opossums, geckos and lizards. Fixed gaps in snake necks. Reworked 23 critter models and 16 inventory icons.
- Carcasses fall when the hook breaks, bounce less in water and need room to hang. Hooks avoid pulling bodies through walls.
- Exploring reuses more climate calculations and skips repeated passes over terrain. Released critters check the nearest suitable spots first.
- Crabs now have eight solid walking legs and two eyes raised above the shell. Restored the missing textures on the termite, antlion and paper wasp 3D models.
- Owls avoid checking routes and nests in unloaded terrain and respect protected prey throughout the flight. Fishing owls return to their perch with their catch. Moths look for lights and places to lay eggs in loaded areas.
- Released critters, fireflies and creatures in wood reappear even after quick trips between dimensions. Large groups retain recent catches.
- The food table includes butcher cuts, soups, snails and aquatic foods. Syrup values were corrected.
- The workshop can show models in a landscape at different distances and times of day. Animation axes, mirrored wings and model and skin selection have been corrected.

- Birds wait for their nest area to load before trying to enter. Large groups take less work to select active animals. Shoreline ice and climate checks avoid requesting chunks that are still loading.
- Herons extend their wingtips, fold their necks and slow down to land. Updated eyes for 16 species, sleeping poses, owl, kingfisher and nightingale animations, six moth designs and lizard egg portraits.
- Group eggs saved in the first beta still choose their species by biome. Old prickly pear blocks and items map to current wood, pads or roots. Their shapes may change.
- Sneaking while butchering costs one tool use per cut. If the tool breaks, continue with another. The hook favours the closest body. Updated the hook, cuts, animations and quail compatibility with other cooking mods.

**Insects and critters**

- Creative mode has 70 dedicated spawn eggs. A net still catches live specimens you can release.
- Right-click an insect with a knife, axe or sword to gather meat, chitin or a wing, depending on the insect. Meat works as fishing bait and chicken feed and can be roasted. Three pieces of chitin make bone meal. Two wings make light blue dye.

**Other fixes**

- The workshop recognises all 36 animal models and shows separate skins for moths and caterpillars. Recipe viewers now show the names of the new ingredient groups, including cuts of meat.

- Fixed a crash when rendering animal bodies. Each cut has distinct raw and cooked artwork, and the bundle carried by hand has visible ties.
- You can now adjust cicada volume separately and set insect populations by species and biome. Insect sounds follow their source and fade with distance.
- Billets added with Shift no longer split at block edges: an H or any continuous shape stays one piece, and bark only shows where a billet touches nothing. An added billet joins only along its own sides; the other billets in the block stay as they were.
- Seasonal snow no longer looks patchy: when the season changes, the land in view is set while the season screen is up (before, far chunks kept changing afterwards), and a hole in the snow fills at once when it snows, not layer by layer.
- Tussock grass, juniper, yareta, Mount Cook lily and snow lotus no longer grow on the snowy slopes or the jagged peaks: they stay in the grove, the stony peaks and the windswept hills. The snow lotus moves to the grove and the stony peaks. New terrain only.
- Animal bodies weigh what the real animal weighs (a pig 200 kg, a cow 650, a chicken 2.5; the mod's game by its species), no longer by the size of their model, which made a goat heavier than a cow. Up to 20 kg in the hand (poultry and small game); up to 300 on a lead on foot (sheep, goat, pig, llama, donkey); a cow, a hoglin, a horse, a mule or a camel only from a saddle.
- On a hanging animal, cut high for a leg and low for a shoulder. Heavy bodies require a saddled mount. Hoppers also collect bodies already lying on the ground. Hitting a body whose loot is split into three cuts now drops only what remains.

**New**
- Half billet: use an axe on a stripped billet that sits alone in a corner of its block, and the half you aim at is cut off, leaving half a billet for details. Breaking it gives the whole billet back.
- Crossed branches: use a branch on the side of a laid branch of the same tree and the two cross in one block, on the floor, on a wall or on the ceiling. Breaking it drops one branch and the other stays.
- **Butchering:** an animal you kill leaves its body on the ground. Hit it and it drops its loot at once, as always; or butcher it with right click and a knife, a sword or an axe: each click cuts the nearest leg, which goes from the body, and gives new cuts (pork, beef and mutton leg and shoulder, goat leg and ribs, chicken leg, pork belly, beef ribs) besides the usual meat, more food than the vanilla loot. Crouch to cut it all at once. The mod's small game (dove, duck, quail, squirrel, opossum, snake) gives its whole meat in one cut, and an animal from another mod shares its loot over three cuts. Small bodies are carried in the hand; the rest are dragged on a lead (cows, hoglins, horses and camels only from a saddle). New: the flint knife and the butcher's hook, which hangs under a block: a body hung on it gives bones, one more cut and lasts twice as long. A body stays fresh a day, then darkens and its meat rots, after three days only bones are left and after five nothing; cold keeps it and fire roasts it. Young animals, pets and what dies over a hopper leave no body, and past 12 bodies together the loot drops as in vanilla, so farms do not change. It can be turned off in the settings («Carcasses»).
- The otter, the lizards, the geckos, the snakes and the field mouse now have their model in Blockbench (in the art workshop, like the birds): their shape and their held poses (the otter curled up, afloat and eating; the lizard basking, resting and on a wall; the mouse nibbling and sitting; the snake warning) can be touched up there. In game they look and move as before.
- Cold biomes now come in two kinds: the always frozen ones (snowy slopes, frozen and jagged peaks, ice spikes, frozen ocean and the ice cap) keep snow and ice all year and no plant grows there; the cold ones with a warm season (snowy plains and taiga, grove, snowy beach, frozen river, wet tundra and polar desert) spend autumn and winter under a full cover of snow, with frozen water and the grass hidden, and in spring and summer the snow is gone and the grass and flowers come out.
- Some birds leave the cold: in a cold biome's autumn and winter the summer visitors (bluethroat, nightingale, cuckoo and the rest) and the birds that leave frozen water (mallard, grey and great blue herons, common and belted kingfishers, American robin, black-headed gull, mourning dove) stay inside their homes and come back in spring. There birds nest only in the warm season, and none nest in an always frozen biome. Crows, tits, owls and woodpeckers stay all year.
- The blue mahoe's flowers change colour with the hour, as the real ones do: they open yellow in the morning, turn orange at midday and red in the afternoon and night; the next morning they fall and others open elsewhere in the crown.
- The cherry, the jacaranda and the palo verde wear drawn flowers standing out of their crown while it is in bloom in spring, like the blue mahoe's: pink turning white on the cherry, lilac bells on the jacaranda and small yellow flowers on the palo verde.
- Shelf fungi launch: stand on one and it bends down; after four seconds it throws you the way it points, and if you jump earlier it throws you with whatever strength it has built up (half at two seconds). Items that land on it wait, fully charged, until a redstone signal throws them. Sneaking does not charge it.
- A shelf fungus is also a shelf: put a flower pot, a lantern or a candle on top and it lies flat with the thing on it; tied with string it stays that way even when empty.
- Hollow logs are found: many of the world's dead trees are hollow (one in three of the thick ones), with a big hollow at its foot, and when it falls its thick logs land hollow (billets and limbs do not). A flower pot (and a plant in it), a mushroom or a flower can be put inside a hollow fallen log; an empty hand takes it out.
- Give a woodpecker an insect (a grub, beetle, cricket or grasshopper; sneak up with it in your hand): it eats it and leads you, tree by tree, to the nearest hollow tree, waiting for you on each trunk. Hollow trees also have a woodpecker's hole.
- Denser woods: ferns, shrubs and berry bushes standing side by side close the gap between them with a smaller plant of the same kind, so a row reads as one thicket instead of separate plants. Vanilla's fern and bushes too. It can be turned off in Performance → «Thickets».
- Wall plants: six plants that grow out of stone, old walls and bark, from several continents: maidenhair spleenwort in the joints of stone, polypody on mossy trunks and rocks, the tongue fern of Japan and China, wall pennywort and ivy-leaved toadflax on old walls, and the caper bush on the walls of dry lands. Each has its seasons; bone meal puts another on the same wall. Spleenwort and polypody make the maidenhair syrup in the clay pot, the tongue fern the horsetail tea, pennywort and toadflax go in the green soup, and a caper bush in flower gives capers to pick and eat.
- Bat colonies: real bats sleep hanging from the rock of the world's cave mouths (4 to 8 per colony). At dusk they pour out one after another, fly to the water nearby (or open ground) and hunt moths, mosquitoes, midges and mayflies; before dawn they fly back in and hang again. They stay in when it rains. Kill one and the colony has one fewer; a colony of two or more grows slowly. New terrain only.
- Guano: guano piles up under each colony, one layer a day (two with 6 bats or more), up to a full block. Break it or scrape it with a shovel: each layer gives one Guano (the nitrogen fertilizer). New recipe: 3 Guano and 1 Charcoal make 1 Gunpowder.
- New critters: the praying mantis on flowers (still, now and then a strike of its forelegs), the stick insect lying along thin jungle branches (hard to see until it moves, day and night), wood cockroaches on forest soil and fallen logs at night, only where no torchlight reaches, the jumping spider hopping on logs, stumps and stones with its big eyes, and whirligig beetles spinning on still water by lily pads that scatter as you come near. Each is caught with the net or by hand as its own item; chickens eat them and they go in the composter.
- Tadpoles can be caught: let go in water they are real tadpoles that grow into frogs. A mantis let go on a crop, a berry bush, a sapling or a flower stays to guard it and the plants around it grow a little faster; cockroaches, whirligig beetles and tadpoles are bait on a fishing rod. Birds, frogs, hedgehogs and opossums eat the new critters.
- **Birds that build their nests:** the rufous hornero makes its mud oven on top of a branch, a post or a fence; the barn swallow sticks its mud cup under a roof (yours too) and the cliff swallow builds colonies of mud gourds under the cliffs; the village weaver hangs colonies of woven grass balls in savanna trees and the sociable weaver makes a communal haystack under an acacia's crown. They build their nests in plain sight, bout by bout, over one or two game days; broken, they give clay balls, string or dry grass, and with Silk Touch the nest itself, which you can put up for a pair to take.
- Moths in the Land of Winter: six species from around the world that fly at night to torches and lamps, never attack, lay caterpillars on the ebonies' wood and hang their cocoons; an empty cocoon gives string, and their scales make glow ink and light gray dye.
- Wooden ladders of every wood (36): they stand on their own, with no wall behind; they stack and mix woods in one column. With Shift on a ladder another goes on top of the column when looking up, or below when looking down, like scaffolding. Recipe: six sticks around a plank of the wood make three.
- Tents of the five wools sheep are born with (white, light gray, gray, black and brown, by the climate they are born in): you sleep in them like a bed and they set your spawn point. Recipe: five wool of one colour and a stick.
- Decorated pots made to measure at the potter's table: a pot and a block of dyed or glazed terracotta give it that body (16 colours and 16 glazes); a sherd and a material (quartz, iron, gold, emerald, lapis, diamond, amethyst, redstone, copper, netherite or resin) give the sherd with its lines inlaid in that colour, like armour trims, and a glow ink sac makes them shine in the dark. The table's wheel turns when you take a piece.
- Sulfur caves have their own light: large colonies of glowworm threads hanging from the ceiling in lines up to 8 blocks long, with their glowworms shining above, and snottites (colonies of sulfur bacteria) dripping from the ceiling with a faint glow.
- Glowworm threads in ordinary caves now hang in lines of 1 to 4 blocks, and bone meal lengthens them up to 8.
- The block of sulfur is a fertilizer: used on farmland or on its crop it fertilizes it (mineral fertilizer, sulfur), like guano or ash.
- New insect homes: red-earth termite mounds two or three blocks tall in savannas, badlands and dry jungle, with termites coming out at night around their base (caught with the net or by hand); fallen logs near a mound rot three times as fast. Broken, it gives clay and termites (with silk touch, the mound).
- Antlions: funnel pits in dry sand under trees and overhangs, the larva at the bottom; by day an ant falls in now and then and never comes out. The larva is taken with the hand, a shovel or the net, and put on shaded sand it digs its pit again. Paper wasp nests hang under branches, leaves and eaves (your roofs too): touch one and wasps come out and sting a little (never deadly; campfire smoke calms them); broken, it gives paper. Termites and larvae are bait and chicken food; woodpeckers and echidnas eat termites, mockingbirds wasps.
- Naturalist mode (a server setting, under Gameplay; vanilla by default): in «naturalist» logs and thick branches need an axe, sticks come from branches, twigs, billets and bushes (not from planks) and flint is knapped on a stone into flakes: with them, a flint knife (it cuts grass and sometimes gives string) and a flint hatchet. In «primitive», on top of that, planks come only from billets, slabs and stairs are built from quarter planks, the crafting table is made of logs and sticks and torches of resin or ocote (a pine or spruce billet). With its page in the Libellus de Herbis.

## 0.1.6-beta (10 December 2026)

**Fixes**

- **Fix:** tussock grass and juniper no longer grow on the snowy plains. Tussock stays on the mountains (snowy slopes, grove and windswept hills) and juniper in the cold woods and the mountains. New terrain only.
- Wild fallen logs you strip, whittle or hollow out yourself come clean: no critters on them right away; the life of the log arrives over the days, as on a felled tree.
- Leafcutter ants that find no tree no longer pull leaves out of nowhere: they walk their loop round the nest and come back with nothing.
- Animal models no longer have flickering faces: no more shaking stripes where the head, wings, legs or tail meet the body, or between the snake's pieces. The beaks of the dove, hoopoe, quail, heron, oropendola, cuckoo and kingfisher no longer sit apart from the head with a thin slit, nor the otter's hind legs from its hips. Shapes and pictures are unchanged.
- Birds are no longer hurt by the caps of giant mushrooms: going up and down they land on top instead of passing through, and no bird suffocates inside a block.
- Squirrels, geckos and the other animals on a tree you fell no longer vanish as it starts to fall: they let go of the trunk, leap off to one side and run or fly away. Those inside a nest in the tree come out and look for another home, and the critters on its bark and leaves fly off to another plant.
- The blue mahoe's flowers are no longer a picture stuck on the leaves: they stand out of the crown as pieces of their own, with a green cup, thick petals and the column with its red tip sticking out, on the crown's outer faces (top and sides), and some are closed buds.
- Orange and lime blossoms show from the side and from below: they hang from a short stalk with a green cup, thick white petals and yellow stamens. The small green fruit that follows hangs from its stalk too: the orange's bigger, the lime's darker so it shows against its light leaves.
- Hollow logs you place (from the hand, or the ones the adze makes out of a log you laid lying) no longer fall when you break what they touch: they stay where you put them, like any block.
- Fallen logs you place no longer grow moss or fungi and no longer rot: they stay as you put them. Only the world's own (those of the woods and of trees that come down) live as dead wood.
- Fallen logs put by a command (/setblock, /fill, /give) or a structure no longer fill up with critters: they count as placed by you.
- A hollow log you placed, broken with any tool, gives back its hollow log just as you placed it and nothing else: no mushrooms, no billets. Those of the woods give what they did (with Silk Touch, their hollow log).
- A stripped fallen log now takes another tree's bark: a hollow one becomes that tree's hollow log, and a solid one a log of its own wood lying in that bark, like one you laid and dressed.
- Small fallen trees no longer fill up with critters: a felled tree has fewer spots with beetles, woodlice and the rest the smaller it is (a young tree of three pieces, only its stump); big ones as before. The world's short, thin fallen logs and stumps hardly ever have critters; long, thick ones still do.
- Birds are no longer hurt by thorns: not by cacti, sweet berry bushes, the mod's brambles and thorny plants, or a hedgehog's spines.
- The blue mahoe's flowers are flat pictures again, like the flowers on the ground: hibiscus seen from the front, three-quarter, small and in bud, on small cards just off the crown's outer leaves, some turned slightly outward.
- Orchids now bloom: in the jungle they flower in spring, summer and winter and show only leaves in autumn, both the ones you place and the ones growing on trees. Before, they never showed their flowers.

**New**

- Art workshop: everything the mod shows now lives in one folder that opens in Blockbench (drawings, animal models and animations). Hand edits are picked up on their own, win over generated files and get logged. Nothing changes in game.
- **The adze:** a new tool for hollowing out logs: two iron ingots and a stick, like a short-handled hoe. Hold right-click for about two seconds on a fallen log 12 pixels wide or more, with or without its bark: chips fly, it is hollow for good and its heart comes out (a stripped billet and shavings). It also hollows a log you laid down lying. It wears like an iron tool, is mended with iron and takes Unbreaking, Mending and Efficiency (Efficiency makes it quicker).
- **The axe whittles fallen logs:** it no longer hollows them. It takes the bark off first, as before; on a stripped one each stroke whittles it a pixel a side thinner, down to a branch's width, and drops a shaving, plus a stripped billet when the log comes down to giving less wood. Breaking a fallen log with the axe still gives its billets.
- Caterpillars of eight real species under the leaves of their trees: the black-veined white on apple and cherry trees, the lime swallowtail on orange and lime trees, the viceroy on willows and poplars, the blue morpho on jungle and purpleheart trees, the pine-tree lappet on pines and spruces, the luna moth on birches and sumacs, the tussah silkmoth on oaks and the emperor gum moth on eucalyptus trees. They eat in spring and summer, hang as a chrysalis or a cocoon (some spend the winter that way) and their butterflies and moths come out, each in its own colour. Take them with the hand or the net; let go on a leaf of their tree, they grow there into a butterfly or a moth. Tits and oropendolas eat them.
- The cocoons of the luna moth, the tussah silkmoth and the emperor gum moth give string on a crafting table (the tussah's, two).
- Every critter that looks different is its own item, with its own name and picture: each species of cricket and grasshopper, the hoverfly, the death-watch beetle, the bark beetle and the ground beetle, the white, yellow, orange and blue butterflies, the grey, green and tawny moths, each crayfish, each crab and each minnow. Let go, it is the same critter you caught (a blue butterfly flies blue).
- River minnows can be caught: always with the net, every other time by hand (the rest slip away); a hit kills one. Each is the minnow of its place (common minnow, fathead minnow, mummichog, Mexican tetra, neon tetra, zebrafish, common galaxias or barb): eaten raw, used as bait on a fishing rod, and cats eat it.
- Caterpillars, chrysalides and cocoons are 3D up close, like the other insects, each species with its own colours and marks (the lime swallowtail's eye spots, the luna moth's magenta knobs, the emperor gum moth's spiny crest, the pine-tree lappet's hairs…). Caterpillars crawl in a wave from tail to head.
- Spiders have their eight legs: the wolf spider on the ground walks moving them in turns, and the one in the web is now a garden spider with its white cross.
- **One spawn egg per species:** every species of bird, mammal, reptile and moth has a spawn egg of its own in creative (158 in all, such as the Northern Raven Spawn Egg or the Common Wall Lizard Spawn Egg), and it gives that species in any biome: by hand, from a dispenser or in a monster spawner (as an operator). They replace the one egg each animal had, which gave the biome's species. Pick-block on an animal gives its species' egg, and the egg used on an adult gives a young only when it is of the adult's species. In the Animals tab they come first, the birds, followed by mammals, reptiles and moths. Each egg shows the markings of its species from the front.

## 0.1.5-beta (9 December 2026)

**Fixes**

- Otters hit under water now swim away and surface to breathe instead of freezing in place; hitting a pup makes its mother flee with it.
- Squirrels no longer freeze after jumping into water. Squirrels, hedgehogs and opossums now float and swim to the nearest shore (or to a trunk a squirrel can climb), and a squirrel no longer jumps from a trunk into water.
- A fleeing squirrel runs all the way to its trunk instead of stopping one step short. Nothing a squirrel does lasts forever, its animations end, and it no longer hangs in the air when the way into its nest is blocked.
- A calm otter no longer hangs in the air, and a hedgehog that cannot reach its home gives up after a while.
- Snakes rest on the blocks: their body follows steps and slopes, stops at walls, does not hang over deep edges, coils on the ground and swims on the surface. They no longer sink into the ground or drown, and a dying snake no longer rolls onto its side.
- Lizards, geckos, snakes and field mice no longer get stuck: a calm one falls until it lands, warning a player ends after a while (or when the player leaves), and heading home or fleeing ends if the way is blocked.
- Lizards, geckos, field mice and snakes that fall into water swim to the shore instead of sinking.
- The glow of a totem's pots no longer flickers with shader packs. Their lit faces look lit, and the censer of a working totem gives light.
- A squirrel swims with its head above water, its tail no longer passes through its head or body, it circles the trunk as it climbs, leaps from one crown to another, and flees sooner and farther.
- A spawn egg used on an adult animal of the mod gives a young one of its species. Young hedgehogs and otters follow their mother, and ducklings and quail chicks go into their nest.
- The tip of a young tree's wood now reaches into the leaves above it (it showed on the young bald cypress), and the eucalyptus's hanging leaves drop in a strip from their cluster.
- Beetles on logs and stumps and the resting fly can now be squashed.
- Otter pups no longer drown while swimming: they float with their heads above water, alone or following their mother. Otters can hold their breath for a minute. Quails and quail chicks now fly out of water instead of sinking.
- Otters no longer keep standing up and lying back down, no longer sink while floating on their backs, and their pups no longer walk belly up.
- Prickly pears put down roots as cacti do: the sand under the first pad turns into rooted sand, and the sand and dirt below and around it fill with roots.
- Stepping on a cricket or a grasshopper of a plant leaves the plant without critters for a while, as catching it does; before, it was back three seconds later.
- Catching an insect no longer sounds like its song or its wings. The beetle, the cricket and the rest make no sound in your hand, and letting them go, putting them in the cage or using them as bait sounds the same for all of them, a soft sound. The plant goes quiet as soon as its insect is caught.
- The stingless bees of a nest can always be caught now when you aim well with the net; before, ten out of fourteen could not be caught.
- Glowworms can be put on a cave ceiling now even with torches or glow berries nearby, and they glow right where you put them.
- Beetles on the ground are squashed when you step on them now, the ones you let go from your hand too, and animals walking over the small critters of the ground squash them as well.
- There are no insects in the pale garden any more; only the ones you let go yourself.
- Subtitles for the mod's sounds now show as far as the sound is heard (birds, wolves and anything heard up to 64 blocks away), for the whole sound, with the arrow pointing at what is making it; a voice you can't hear yet no longer shows one.
- Burnt wood is no longer left half burnt: fire leaves it all black or as it was, and the thick trunk of a big tree whose flames went out looks as before. Pick-block on any charred wood (the base of the tree too) gives the charred log, not the oak log.
- Giant mushrooms and Nether fungi are no longer treated as leafy trees: leafcutter ants don't climb up to cut their caps, birds don't fly through a cap or nest inside it, squirrels don't run through it as through leaves, fire doesn't brown it like leaves, and snow stays on top.

**New**

- **Fuller ferns:** Minecraft's fern and large fern are redrawn in the shape of the ostrich fern: the fern is bigger (eight fronds instead of two) and the large fern is a shuttlecock of fronds two and a quarter blocks tall. Bracken goes from four fronds to six and is still the lightest of them, as a plant of dry places.
- **Round hydrangea:** the hydrangea is now a rounded shrub with its mophead flowers set around it, no longer a stepped cone with a flower on the point.
- **Tall grass and pampas grass in one piece:** the blades of the upper block are the ones that rise from the lower block, and every spike and plume has its stem from the clump; nothing floats at the seam.
- **Short grass a little taller.**
- **More tall grasses at the jungle's edge** (sparse jungle): in new terrain, tall grass, medium grass and patches of tanglehead grow there beside the usual short grass and ferns.
- Squashed critters no longer turn red: they are pressed flat against the ground, a little squirt of their colour comes out (green, yellow or brown, by the critter) and a small stain is left that fades in a few seconds.
- With an empty hand, a critter you don't catch is squashed instead of getting away: a butterfly, a fly or a dragonfly is caught half the time and squashed the other half. An empty hand kills a few gnats or mosquitoes of a swarm; the net still catches it whole.
- Lizards are a much more common sight in their biomes on a sunny day: there are more of them, they come out in cooler weather and they let you get closer before they run.
- Spawn eggs redrawn: the crow, dove, duck, kookaburra, cuckoo, kingfisher, heron, toucan, oropendola, hoopoe, gull, otter, lizard, gecko, snake and mouse eggs have new art: none of them has eyes any more and each shows the shape of its animal, so you can tell them apart at a glance in the inventory.
- Otters swim faster: livelier when they roam, and when fleeing they outswim a sprint-swimming player.
- Otters float on their backs with their muzzle out of the water, in flowing rivers too, and two floating together hold hands.
- Otters dive more and for longer: they go down to the bed, follow it and come up somewhere else.
- Otters no longer get stuck at the bank: they climb one-block banks, swim under lily pads and look for another place if they cannot get out.
- Ducks struck or badly startled on the water always fly off, on small ponds too; ducklings paddle away fast and their mother comes back to them.
- The duckling's and the otter's faces no longer flicker.
- The ladybug was redrawn: it is now the seven-spot ladybird, smaller and more finely drawn: a rounded red back with its black spots, a black head with two pale marks, and it opens its red wing cases to fly. Up close, far off and in the inventory it is the same ladybug.
- The sea grape is all green the whole year round; the only red is the bunches you pick, hanging under the lower boughs (in winter too). Picking them takes the bunches away and nothing else changes. The harvested bunch is the same wine red as on the plant.
- The Gambel's quail's topknot was redrawn: a plume curving forward, instead of the single pixel that looked like a beak.
- Felled trees now fall whole, all together as one body: the trunk lies on the ground, bare of leaves, and its thick limbs stay joined to it as they were on the standing tree, only turned; what hits the ground breaks into items. A tree that falls into water floats. It all comes down in one fall, and what lies never falls again: cutting a limb off a standing tree brings it down to lie on the ground; breaking a piece of a fallen tree breaks what only it held into items where it lies. Fallen limbs rot away over time, like the trunk. Birds leaving a falling tree get out of its way unharmed.
- Insects can be seen twice as far (64 blocks instead of 32), with many more at middle distance. While you walk they no longer pop in right in front of you: new ones come in far away, and the ones that show up close come out of their plant, log or the ground bit by bit. If your computer feels it, the "critter distance" setting is still there (8 to 128; 32 is the old one).
- Fewer insects in forests and more life where it belongs: each biome has its own number of bugs in sight for what it is, changing with the time of day and the season. A meadow in flower, a river or a swamp at dusk hum more than a closed forest, whose life is in the leaf litter and the logs; deserts and snow are sparse. In a forest you see about 110 within 32 blocks instead of about 230. The "critter density" setting still multiplies all of it.
- Gnat swarms are a loose cloud that breathes: each gnat darts back and forth in short hops with sudden turns, the cloud drifts slowly, opens when you walk through it and closes behind you. By day only a few are out; at dusk they all gather.
- A freshly felled tree has no critters. From the second day bark beetles arrive, and over the next days ground beetles, woodlice, death-watch beetles and snails, each on a piece of its own, the limbs of the fallen tree included, each kind on a limb as thick as it needs (only bark beetles and snails on the thin ones): a whole oak reaches about 18 at once (up to about 38 if you skip time ahead), a spruce about 9 to 20 and a giant sequoia about 33 to 70 (a bigger tree has more, but not in proportion), never hundreds. Fallen logs that were already in the world are as before.
- Otters are now active by day: they swim, dive and come out on the bank; at noon they rest for a while, and at night they sleep in their holt or on the bank, with their pups beside them.
- Otters really swim: they paddle at the surface, undulate under water, bend into their turns and swim up if they appear under water.
- The prickly pear was rebuilt: you plant the pad itself and it grows pad by pad into a bushy clump up to 4 blocks tall, each pad turned and tilted its own way; the lower ones turn woody. It grows faster with water nearby and not at all in the cold. Each pad carries one flower or fruit standing on the middle of its rim, picked with an empty hand. A plant cut down to its wood sprouts again.
- Birds and reptiles go in and out of their home in plain sight instead of appearing and vanishing. Birds speed up, turn and brake after their family, and a bird sits on its treetop nest.
- Nests are solid: you no longer walk through them. The oropendola's pouch and the branch nests sit on their wood.
- Ground nests with eggs are trampled like turtle eggs, and breaking a nest by hand scares its birds away.
- Holly and gorse were redrawn: holly is a dense, lopsided shrub with few berries, and gorse a low spiny mound covered in yellow flowers in spring.
- Experimental setting "Lazy block states" (`lazy_block_states`), off by default, in the performance section of the mod's configuration: the mod makes its block states only when they are needed, to start faster and use less memory. It works together with Sodium, Lithium, FerriteCore and Iris. It is experimental: back up your world before turning it on.
- Critters can be hit: in survival and adventure, a left click on an insect, a spider, a woodlouse, a snail or an earthworm squashes it. Its crunch is heard, it leaves a few crumbs of its colour and gives nothing; its place stays empty and fills again in time, as when you catch it. A hit on a swarm takes out a few. With no critter under the crosshair, the click breaks the block as always.
- A right click catches. The net takes any critter that has an item and reaches one block farther than the hand. With an empty hand you take the ones that walk, rest or fly slowly (crickets, beetles, cicadas, fireflies, snails, woodlice, spiders); the fast fliers (flies, butterflies, dragonflies, mosquitoes, stingless bees) half the time get away or are crushed in your fist. Bees with a sting still sting.
- The critters that can be let go (the seven insects of the plants, the butterflies, the moths, the dragonflies, the swarms, the fireflies, the glowworms and the rest) also show up in the Spawn Eggs tab of creative mode, after the game's eggs. Each one works as its own spawn egg: use it on a block and it lets its critter go, and in creative it is not used up.
- Woodlice, wolf spiders, orb-weaver spiders and stingless bees can now be caught, each as its own item. Chickens eat them.
- Lizards and geckos hunt insects where you can see them: a lizard creeps up, freezes for a moment with its eyes on it, darts, snaps it up and stays still swallowing. They eat a few a day (six at most), so they never empty their patch. A gecko hunts at night from its wall, near the lights.
- Birds that eat insects hunt them where you can see them. Thrushes, nightingales, mockingbirds, quails and black-headed gulls freeze with their eyes on one, hop up to it and peck it off the ground; tits, reed warblers, oropendolas and cuckoos flutter to the leaf and back; hummingbirds, sparrows, nightjars and the small owls snap it on the wing and return to their spot; woodpeckers pick it out of a fallen log and ducks take it off the water. You see the insect go into the bill, and now and then it gets away and hides in its plant for a while. Each bird eats six insects a day at most, so they never empty their patch, and none hunts through a wall. Crows, hoopoes and kookaburras also eat six a day at most, and only ones they can see.
- The 33 item icons drawn by Doc201 are now under the same licence as the rest of the mod (CC BY 4.0), credited to him.
- Firefly and glowworm jars: a glass bottle and three caught fireflies (or three glowworms) make a light you put on the floor or hang under a block, like a lantern. Inside, the fireflies glow and fade each in its own time; the glowworms give a still, dimmer blue-green light. Sneaking, a right click with an empty hand opens the jar: the insects go free and you keep the bottle.
- The insect hotel, made of planks, hollow stems (reed, bamboo or sugar cane) and a billet: three wild bees go in and out of its tubes by day, more butterflies, bees, bumblebees and hoverflies show up around it, and the crops, berries, saplings and small flowers within 8 blocks grow a third faster while its bees are out. Several hotels together help as much as one.
- The blue mahoe has new leaves, big and heart-shaped, and its hibiscus flowers are now a layer of their own over the leaves: they only show while the tree is in bloom, from late spring to the end of summer, yellow at the start and red by the end; out of bloom the crown is just leaves.
- Orange and lime trees bear in stages at the same spot: where the fruit will hang, an orange blossom shows first, then a small green fruit, then the ripe fruit, harvested as before. The leaf is no longer covered in painted blossoms and tiny fruit.
- Hollow logs in your hand: break a hollow fallen log with Silk Touch to take it, or with an axe strip a thick fallen log's bark and then take its heart out (a stripped billet and shavings come off). A hollow log you place or hollow out yourself no longer rots away, and it is still a home for lizards, mice and opossums.

**Under the bark**

- Trees under the bark: the first part of the tree overhaul. Nothing you see changes; felled trees and the birds' holes in trunks are kept in a new way, and the world spends less time on tree roots.
- The holes of woodpeckers, tits, owls, toucans and kookaburras in trunks stay as they were when you open a world from an earlier version, with their birds and their eggs.
- The command `/mycorrhiza grow` with no position grows the tree you look at (or the nearest one within 8 blocks), and `/mycorrhiza sap tree` with no position reports on the tree you look at.

**Texts**

- Many small corrections to names, descriptions and subtitles in English and Spanish, in the game and in the *Libellus de Herbis*.
- Portuguese (Brazil): 20 species names corrected, and more lines reviewed.
- Russian, new: every text of the game and the whole *Libellus de Herbis* in Russian.
- Simplified Chinese, new: every text of the game and the whole *Libellus de Herbis* in Chinese.
- In Spanish, Minecraft's things take the name each country's Minecraft gives them, and three mushrooms their most common local name.
- The mod's Fire Pottery Sherd no longer shares its Spanish, Portuguese and Chinese name with Minecraft's Burn Pottery Sherd.
- The totems' Plenty offering takes millet, quinoa and buckwheat, as the book already said; 19 plants of the book now have their scientific name.

**Still known**

- Most caught critters come back after rejoining.
- NeoForge has had less testing than Fabric.
- High render and simulation distances are heavy: if it runs slow, lower the simulation distance first (12 or less).
- Not tried yet with Distant Horizons, C2ME, Bobby or ModernFix (leave ModernFix's "dynamic resources" off).

## 0.1.0-beta (1 December 2026)

The first public beta, for Minecraft 26.3 on Fabric and NeoForge (Java 25).

**What's in it**

- 47 tree species that grow in stages from a seed, fall when you cut them and rot into moss, fungi and hollow logs.
- 26 biomes in any world, each in place of part of a vanilla biome of its climate, with seasons, soils and crops.
- Birds with a home and a nest, squirrels, hedgehogs, snakes and more; insects you can see and catch with a net.
- Pottery totems, two lands behind portals, and the *Libellus de Herbis*, the notebook that writes down what you find.
- The game and the notebook in English and Spanish.

**Before you play**

- It is a beta: back up your world. New trees and biomes appear in new chunks only.
- Fabric needs Fabric API. NeoForge needs nothing else.
- FerriteCore is recommended: the mod adds many block states and FerriteCore lowers the memory they use.
- Don't use it with another season mod, TerraFirmaCraft or Dynamic Trees.

**Known issues in this version**

- Most caught critters come back after rejoining. Woodlice and wolf spiders can't be caught.
- NeoForge has had less testing than Fabric.
- With shader packs, the glow of a totem's pots can flicker. *(Fixed in 0.1.5-beta.)*
- Squirrels can freeze after jumping into the water, and snakes can sink into the ground. *(Fixed in 0.1.5-beta.)*
- High render and simulation distances are heavy: if it runs slow, lower the simulation distance first (12 or less).
- The Portuguese (Brazil) translation is still being reviewed.
- Not tried yet with Distant Horizons, C2ME, Bobby or ModernFix (leave ModernFix's "dynamic resources" off).
