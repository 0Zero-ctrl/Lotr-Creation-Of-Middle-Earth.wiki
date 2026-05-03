RACES & HERITAGE — Player guide

What you’re doing
-----------------
Use **/race** to open the heritage screen. You choose **two** lineages—they blend into one character.

Special case — **Pure Maia**
----------------------------
Pick **Maia + Maia** only. Servers cap how many pure Maia can exist (staff set this number). Pure Maia are the wizard/staff lineage with their own mana and story rules.

How blends work (simple version)
-------------------------------
Two races combine. You get perks from **both**, but some races hard-block clothing or mounts—that still applies after blending. Examples:
• **Bird-folk + Elf** blends get night-vision synergy where the server applies it.
• **Big races** scale up; **small races** shrink—this changes reach and hitbox feel.

Choosing names on this screen
------------------------------
Staff helpers sometimes reference internal names (orc, elf, dwarf…). Names like **URUK-HAI** in files are just **urk_hai** style tags—players only see the readable names on the GUI.

Every playable lineage — what players care about
--------------------------------------------------

**Humans — Men**
Baseline people. Flexible for any path. YAML may add tiny tweaks only when blended.

**Elves**
Nimble, sharper with bows than many (server bonus). Slight health trade in config. Nights feel easier thanks to clearer darkvision when rules apply.

**Dwarves**
Stouter, tougher, mine faster, shrug off knockback—but they lumber a bit on land and feel heavy in deep water compared to leggy races.

**Halflings & Hobbits**
Small, quick-social vibe. Pure tiny-folk combos can roll **bonus hidden lives** (lucky pipe-weed stamina theme—trust the lore popup your server sends).

**Orcs — Uruks — Uruk-hai (orc-blood bundle)**
All three share **Bloodlust**, **patrol etiquette**, Corruption quirks, frost relief, melee bite when wounded, underwater breath help when raging, and exhaustion ease when Bloodlust stacks.

Bloodlust fills while you strike living foes (less from duelling other players). Higher Bloodlust feeds resistance-style comfort and cries for more violence.

Sun rules — easy memory card:
• **Orc & Black Uruk** — daylight in **open sky** punishes unless Bloodlust cushions you—stay near shade, tunnels, roofs, storms.
• **Uruk-hai** — bred for marching in sun; daylight safe for that strain.

Orc-kin and **player Trolls** are usually **skipped** when patrol brains pick “easy prey”; you read as predators to wolves/orcs socially.

Extra damage when hurt — if you slug it out below ~40 % health your swings hit harder—don’t duel to test exact numbers mid-fight unless you brought milk.

Corruption synergy — nastier dagger math if corruption rides high — see Corruption wiki.

Ashborn — Ash-men — Black Numenorean vibes
Heavy bruiser kit: chunky melee profile, chunky knock shrug, deliberate footspeed.

Dragonborn — Wyrmblood
Fire-friendly; arrows sting less. Breath and fire-themed interactions exist near dragons—the server reacts when dragonborn linger in dragon fights.

Avians — Feather folk
Glide assistance—not creative flying—and **no chestplates**: think wings slot fantasy.

Twilight Trolls — hill / cave / frost strains
Huge health pools; daylight can **calcify / petrify** careless surface trolls without helmets.

Olog-hai — Sun-hardy trolls
More comfortable marching under open sky than other troll cousins.

Fangorn walkers — ents
This race is broken, fixes will com in the future

Suggested fantasy builds (ideas, not rules)
-------------------------------------------
Frontline brute: Ashborn × Uruk-hai — sun-safe orc-ish plate fantasy.
Forest terror: Ranger path × Elf — skirmish & bow math.
Wizard who still hits: Maia or Maia blend—read Wizardry page.
Living wall: Ent × Sentinel path — cap zone, no horse retreat.

Staff corner (only if you run /lotr)
------------------------------------
/lotr chooserace <player> <race1> <race2> — forces heritage; staff spell race names like **uruk_hai** lowercase.
/lotr raceinfo — dumps coded race trivia for debugging help tickets.

Tune numbers your admin cares about live in server **config.yml** under **races:** — speed tweaks, hearts, swimming pain, glide flags, dragon breath tier, projectile shave, melee multipliers—players feel them; you rarely read the file.
