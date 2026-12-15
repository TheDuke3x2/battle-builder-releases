# Changelog

All notable changes to Battle Builder are documented here.

---

## [2.8.0]

### Added

- **HGSS (HeartGold/SoulSilver) support** — HeartGold and SoulSilver saves now open in Battle Builder with everything Diamond/Pearl/Platinum has: Auto Build, Smogon's Gen 4 OU sets, Level 100, moves, EVs, nature, ability, Max IVs, typed Hidden Power and Egg Conversion (the Gen 4 PID re-roll works on HeartGold/SoulSilver wild and static encounters), and Pal Park Pokémon.
  - **Auto Build** reads HeartGold/SoulSilver's own level-up moves, TMs/HMs and egg moves as well as Diamond/Pearl/Platinum's (Gen 4 games trade freely). 18 of 505 sets differed from DPPt's before the changes below, mostly from egg moves HeartGold/SoulSilver added (Head Smash on Nidoking, Aggron and Donphan; Nasty Plot on Mr. Mime, Misdreavus and Mismagius; Extrasensory on Typhlosion; Extreme Speed on Dratini; Brave Bird on Honchkrow), plus Ho-Oh's level-up Brave Bird. Egg moves are written with their fallback (`Head Smash|*Double-Edge`), as elsewhere.
  - **Matching Poké Ball** adds the seven Apricorn Balls and the Sport Ball. Which balls a species can be in comes from PKHeX's own ball rules for each encounter: Apricorn Balls on HeartGold/SoulSilver catches, the Sport Ball only from the Bug-Catching Contest, a Poké Ball for Pokéwalker Pokémon.
  - **Pokémon column**: HeartGold/SoulSilver sprites, with Spiky-eared Pichu.
  - Tested on the HeartGold and SoulSilver bank saves: 536 Pokémon each with full options, none newly illegal.

### Changed

- **Gen 3 and 4 Auto Builds: abilities that matter** — Huge Power and Pure Power Pokémon are built as physical attackers with that ability (Azumarill: Adamant Aqua Tail, Ice Punch, Superpower, Double-Edge in Gen 4, no longer a Thick Fat wall; Medicham drops Psychic for Bulk Up in Gen 3; in FRLG/RSE, Marill and Azumarill drop special Surf — Water is special in Gen 3 and their doubled Attack dwarfs their Special Attack — for Brick Break, Dig, Body Slam and Belly Drum), and Rock Head is chosen beside a recoil move (Aggron, Lairon and Relicanth's Head Smash, Sudowoodo's Wood Hammer). Head Smash without Rock Head counts as a 90-power move, so Nidoking, Donphan, Cranidos and Rampardos use Stone Edge.
- **DPPt and HGSS walls attack in their better category** (about 30 sets), by each move's own physical/special split, with their own type counting extra: Earthquake on Quagsire, Nidoqueen, Steelix and Marshtomp, Flash Cannon on Probopass, Surf on Lapras and Wailmer, Tri Attack on Porygon, Return on Lickilicky and Clefable. The nature follows the attack.
- **Egg move stand-ins (DPPt, HGSS)** — an attacker's egg move no longer falls back to a second attack of a type it already has (Cyndaquil's Extrasensory|*Heat Wave beside Fire Blast now stands in with Substitute), and a wall's status egg move falls back to a status move.
- **Gen 4 move ranking**: Gunk Shot (70% accurate) counts like Focus Blast, so Primeape uses Stone Edge and the evenly split Gulpin, Croagunk and Pachirisu go special; Superpower costs a wall its Defense and ranks lower on walls; Psycho Boost isn't a wall's attack (Deoxys-Defense keeps Psychic).

### Fixed

- **Matching Poké Ball cost a Pokémon its egg moves (Gen 3 and 4)** — with Egg Conversion on, a wild Pokémon whose own encounter allows its ball was kept as a catch even when its build needs an egg move the catch can't learn, so that slot was skipped (Tyranitar's Pursuit, Weavile's Pursuit, Donphan's Ice Shard, Crobat's Brave Bird from Smogon's sets). The egg-hatched route now wins when it teaches the build's moves; the log says which ("hatched, it learns Pursuit; a Friend Ball catch can't"). On the HeartGold/SoulSilver and Diamond/Pearl/Platinum bank saves about 50 Pokémon each now get their full sets, and the invalid-move warnings fall from 27 to 16 (HeartGold) and 41 to 23 (Platinum); what's left needs a move only another game teaches. Gen 3: Sapphire's Tropius (Leech Seed) and Emerald's Shedinja (Silver Wind) now hatch.
- **Shedinja's Poké Ball (DPPt)** — the ball list offered every ball for Shedinja; in Gen 4 it can only be in a Poké Ball, which the ball list now shows. Gen 4 ball legality comes from PKHeX's ball rules rather than Battle Builder's own approximation; every other DPPt species is unchanged.

## [2.7.5]

### Fixed

- **Matching Poké Ball rebuilt an egg-hatched Pokémon as a weaker catch on a re-apply (Gen 3)** — when the build stopped using a stat (Duskull trading Return for Night Shade), the catch's lower IV there no longer counted, the tie went to the ball, and an already-built Pokémon hatched with perfect IVs was rebuilt as a wild catch (Duskull: a Mt. Pyre Timer Ball catch with Attack 27). On such a tie, a Pokémon that is already egg-hatched now stays egg-hatched when its own IVs are better overall; a catch stays a catch, and a freshly hatched Pokémon still goes to its ball. On the RSE test saves this keeps Duskull, Azumarill, Shedinja and Beautifly egg-hatched; FRLG is unchanged.

## [2.7.4]

### Changed

- **DPPt Auto Builds: Protect filler does something** (26 sets) — an attacker's leftover Protect becomes Toxic or Leech Seed beside Substitute (Charmander, Squirtle, Treecko: SubToxic; Cherrim: SubSeed), otherwise a hazard, Thunder Wave, Will-O-Wisp, Encore or Taunt it can learn (Pineco and Qwilfish: Spikes; Electrode: Thunder Wave; Magmar: Will-O-Wisp; Piplup: Stealth Rock).

## [2.7.3]

### Changed

- **FRLG and RSE Auto Builds: heals on attackers** (13 sets each) — the 2.7.2 rule now runs in Gen 3 too: Recover on Alakazam, Kadabra, Ho-Oh, Deoxys and Medicham, Soft-Boiled on Mew, Wish on Jirachi, Synthesis on Meganium, Nuzleaf and Shiftry, Moonlight on Volbeat and Illumise.

## [2.7.2]

### Changed

- **DPPt Auto Builds: heals on attackers** (40 sets) — an attacker with three or more attacks and no heal gives up its weakest off-type attack (under 80 power after drawbacks: Signal Beam, Steel Wing, Rock Slide) for a heal it can learn without breeding: Roost on Zapdos, Moltres, Staraptor, Flygon, Crobat and the other Flying types, Recover on Starmie, Synthesis on Jumpluff, Leafeon and Tangrowth. Chansey and Happiny drop Return (Attack 5) for Heal Bell.

## [2.7.1]

### Changed

- **Better DPPt Auto Builds** (about 250 sets):
  - **Walls heal.** A wall with no way to heal takes the best heal it can learn (Recover, Roost, Slack Off, Soft-Boiled, Moonlight, Synthesis, Wish) in place of Protect, Substitute or Thunder Wave, else Rest with Sleep Talk (Quagsire, Lapras, Hypno, Weezing).
  - **Fewer poor attacks.** Knock Off (20 power in Gen 4), Dig, Fly, Aerial Ace (except as a Flying type's own attack) and Solar Beam without Sunny Day give way to the strongest attack of a new type the Pokémon can learn (Pikachu: Return over Knock Off and Dig; Charizard: Dragon Pulse over Solar Beam; Houndoom: Sludge Bomb).
  - **Better stand-ins for egg moves.** A stand-in that repeats another attack's type (Clefable: Wish|*Return beside Facade) or recharges (Pidgeot: Brave Bird|*Giga Impact) becomes an attack of a new type, or a status move for a wall's status egg move (Clefable: Wish|*Moonlight).
  - **Setup moves.** An attacker that can learn Dragon Dance, Swords Dance or Bulk Up (physical), or Nasty Plot, Calm Mind or Tail Glow (special), takes it in place of Protect/Substitute filler or its weakest non-STAB attack or the weakest of three coverage attacks (Raikou, Suicune, Kyogre and Alakazam: Calm Mind; Manaphy: Tail Glow; Machamp: Bulk Up; Gyarados and Dragonite: Dragon Dance; Groudon, Gallade and Garchomp: Swords Dance). Sets with two STAB attacks and strong coverage are left alone, as is a special set using Psycho Boost, Overheat, Draco Meteor or Leaf Storm.
  - **Sleep moves.** An attacker still carrying Protect puts the target to sleep instead when it can (Venusaur: Sleep Powder; Shroomish: Spore).
  - **Roles from the learnset and stats.** An attacker switches category when the attacks it can learn in the other one hit 15%+ harder, as in Gen 3; a side with no own-type attack counts for less, and with Attack and Special Attack within 10% the stronger side wins outright (Entei, Froslass, Mesprit, Azelf and Manaphy special; Lucario and Kingdra physical). Huge Power and Pure Power keep Azumarill and Medicham physical. Weak attacking stats far below the defenses make a wall however fast (Uxie, Cresselia, Deoxys-Defense).
  - **Wall natures** lower the attacking stat the wall doesn't use (Registeel, Bronzong: Bold with Flash Cannon; Clefable: Careful with Facade), and a wall attacking from a stat under 50 uses Night Shade/Seismic Toss or its other category (Duskull: Night Shade; Blissey: Fire Blast). Pain Split counts as a heal (Weezing, Dusclops), and Rest + Sleep Talk never displace Will-O-Wisp.
  - **Ranking.** Energy Ball over Petal Dance (lock-in and confusion), Focus Blast ranked by its 70% accuracy (Aura Sphere on Mewtwo and Lucario), and recharge moves (Rock Wrecker, Roar of Time, Frenzy Plant) ranked down: Rhyperior gets Stone Edge, Dialga Dragon Pulse. Gen 4 signature attacks (Seed Flare, Judgment, Spacial Rend, Crush Grip) count at their real power.
  - **Fewer hand-written sets.** Only Smeargle's set and Weezing's wall role remain hand-written; Cresselia, Entei, Froslass, Uxie, Mesprit and the Dragon Dance / Swords Dance additions now come from the general rules. Heart Swap is no longer used as a signature move.
- **Better FRLG and RSE Auto Builds** (57 sets each): the DPPt rules above that fit Gen 3 (where a move's category comes from its type) now run there too — poor attacks give way (Dig, and Aerial Ace on a non-Flying type, to Shadow Ball or Double-Edge), attackers take a setup move over their weakest coverage (Machamp and Hariyama: Bulk Up; Gardevoir, Mewtwo and Mr. Mime: Calm Mind; Heracross and Rhydon: Swords Dance), walls with a learnable heal take it (Dusclops: Pain Split), and a wall attacking from a stat under 50 uses Seismic Toss or Night Shade (Jigglypuff, Drowzee, Duskull). Gen 3 keeps its own role choice, Rest rules and wall natures.

## [2.7.0]

### Added

- **DPPt (Diamond / Pearl / Platinum) support** — Battle Builder now opens Diamond, Pearl and Platinum saves:
  - **Builds** — a new `dppt/dppt_builds.json`, refreshed from Smogon's Gen 4 OU sets plus Auto Build (Pikalytics has no Gen 4 format). Auto Build reads Diamond/Pearl's and Platinum's level-up, TM/HM and egg-move learnsets and the Gen 4 move tutors; Rotom's Platinum forms get their appliance move (Overheat, Hydro Pump, …). Attacks are ranked with Gen 4's move power and their drawbacks, as in Gen 3: Thunderbolt over Thunder, Ice Beam over Blizzard, Surf over Hydro Pump, Fire Blast over Overheat, Energy Ball over Leaf Storm, Psychic over Future Sight, and less Fly, Dig and Solar Beam without sun. A special set gets a typed Hidden Power (always special in Gen 4) in place of a weak non-STAB attack such as Swift (Zapdos: Thunderbolt, Heat Wave, Signal Beam, Hidden Power Ice), and a set with only one strong attack type also takes one in place of Rest/Substitute/Protect (Charmander: Fire Blast + Hidden Power Grass). A wall's attack no longer repeats its egg move's fallback (Jigglypuff's Wish|*Double-Edge beside Double-Edge). A second weak filler attack becomes a new-type special attack or a support move (Articuno: Roost). Signature moves that faint the user or do nothing useful (Lunar Dance, Conversion) are left out. Per-species fixes for sets the general rules don't yet produce: Smeargle (Spore, Stealth Rock, Spikes, Whirlwind), Cresselia (Calm Mind, Moonlight), special Entei, Froslass and Mesprit, Weezing and Uxie as walls, and Dragon Dance / Swords Dance on Gyarados, Dragonite, Salamence, Tyranitar, Rayquaza and Garchomp.
  - **Nature, Ability, Max IVs, Hidden Power, Egg Conversion** — the same PID-based handling as Gen 3: bred Pokémon get a new PID; wild and static Pokémon are re-rolled at their encounter for the best IVs with the build's nature and ability; breedable wild Pokémon can be egg-hatched for egg moves and 31 IVs (hatched as the first stage, then evolved). Gender and the stored ability follow the new PID.
  - **Pal Park** — a Gen 3 Pokémon in a DPPt save is re-rolled or egg-hatched in its own Gen 3 game, then moved over again with its trainer and Pal Park met data. Colosseum/XD Shadow Pokémon brought over are re-rolled at their Shadow encounter the same way.
  - **Matching Poké Ball** — adds the Dusk, Heal and Quick Balls. A ball is set where the Pokémon's own encounter allows it (Gen 4 has no Origin Game Conversion; eggs hatch in a Poké Ball). The recommendations now cover every species in the *Legal Matching Pokéballs 2.1* sheet.
  - **Pokémon column** — Diamond/Pearl and Platinum sprites, including Gen 4 forms (Rotom, Giratina, Shaymin, Arceus, Unown, …).
- **EVs for Pokémon met at level 100 (Gen 3/4)** — such a Pokémon (the Arceus and Regigigas events, a Pal Park transfer at level 100) can only get EVs from vitamins, so its build's spread is cut to what vitamins give — each stat a multiple of 10, at most 100 (e.g. 0/100/0/0/0/100) — instead of the EVs being skipped.
- DPPt joins both regression harnesses (Auto Build and apply: a Platinum save, one with Pal Park and Shadow Pokémon, a full-dex Bank save and an event Bank save).

## [2.6.1]

### Changed

- RSE joins the Auto Build regression harness (`tools/regress.ps1`), alongside BDSP/FRLG/GSC/LGPE/PLA/PLZA/RBY.
- The apply regression harness (`tools/apply-regress.ps1`) covers every supported game: RBY, RSE, BDSP, LGPE, PLA and PLZA join FRLG and GSC. RSE runs FRLG's two profiles (Gen 3 re-rolls, Egg Conversion and Hidden Power on, then off); the others run what Check All Competitive turns on. Snapshots now include Let's Go's AVs, Legends: Arceus's GVs, Hyper Training and stat natures.

### Fixed

- **One-ability Gen 3 Pokémon could become illegal when given a new nature** — when a nature change found a new PID on the Pokémon itself (e.g. an egg-hatched Vibrava), a one-ability species kept its old stored ability bit instead of the one that goes with the new PID, so PKHeX reported "Ability does not match PID" and its EVs and Max IVs were then skipped. Found by the new apply regression check.

## [2.6.0]

### Added

- **RSE (Ruby / Sapphire / Emerald) support** — Battle Builder now opens Ruby, Sapphire and Emerald saves, with everything FireRed/LeafGreen has except HOME-transferable (a Switch-only concern):
  - **Builds** — a new `rse/rse_builds.json`, refreshed from the same Gen 3 OU sources as FRLG (Pikalytics "rse", Smogon "gen3ou") plus Auto Build. Auto Build reads Ruby/Sapphire's and Emerald's level-up, TM/HM and egg-move learnsets (unioned, as they trade freely) and every Gen 3 tutor move.
  - **Nature, Ability, Max IVs, Hidden Power, Egg Conversion** — the same PID-based handling as FRLG: wild and static Pokémon (Kyogre, Groudon, the Regis, …) and Colosseum/XD Shadow Pokémon are re-rolled at their encounter for the best IVs with the build's nature and ability; wild Pokémon can be egg-hatched for egg moves and 31 IVs.
  - **Matching Poké Ball** and **Origin Game Conversion** — every Gen 3 ball, checked against the save's own game's encounters (or every GBA game with conversion).
  - **Pokémon column** — Ruby/Sapphire sprites; Emerald's own front sprites with Ruby/Sapphire's backs.
- **Deoxys sprite (Gen 3)** — the Pokémon column shows Deoxys in the save's own game's form: Normal in Ruby/Sapphire, Speed in Emerald, Attack in FireRed, Defense in LeafGreen (a cartridge save doesn't record which of FireRed/LeafGreen it is, so the game the trainer's own Pokémon were caught in decides, then the file name).

- **Apply logs are saved** — each Apply's log is also written to `plugins/builds/logs/<game>-<time>.txt` (the newest 50 are kept), and the log's last line names the file.

### Fixed

- **Gen 3 re-rolls no longer make clones** (Allow Illegal off) — because a re-roll is deterministic, two Pokémon of the same species, trainer and build used to come out identical (same species, PID, IVs and trainer), e.g. an Orre-born copy and its Shadow Pokémon. A re-roll now skips any result another Pokémon in the save already has and takes the next best, and a Pokémon that is already identical to an earlier one is re-rolled to a different result (the first keeps its identity; events and trades, which can't be re-rolled, get a warning). `tools/apply-save.ps1 -Avoid` extends the check to the trainer's other saves.
- **Gen 3 re-rolls give the same best result every time** — a wild or static Pokémon's re-roll now always lands on its best IVs instead of sometimes falling back to random rolls:
  - One-ability species (Unown, …) no longer require a particular ability bit. For Unown this had ruled out every odd letter (B, D, F, …), whose re-rolls took minutes and came out random, sometimes below 31 in key stats.
  - A wild Pokémon is re-rolled at its own met level, a Pokémon rebuilt as a catch for its ball at the encounter's lowest level with its ability kept, and PID searches are seeded by the Pokémon, so the same save gives the same result on every Apply.
  - A re-roll only for better IVs is taken when it's better by the same priorities (it used to compare IV totals, so a key stat could be traded for a dump stat).
  - When a random fallback is still needed, it keeps the build's key stats (the nature's raised stat, heavily-trained stats) at 31 first, as the search does, rather than taking the highest IV total.
- **Matching Poké Ball no longer breaks event Pokémon** — a legal event gift moved to another ball stopped matching its Mystery Gift, which PKHeX reports as an encounter problem rather than a ball one, so it got through. A Pokémon that's legal must now stay legal in its new ball.
- **Matching Poké Ball wins unless egg-hatching really helps** — a Pokémon now stays egg-hatched in its Poké Ball (instead of being rebuilt as a catch for its recommended ball) only when the egg route is better in a stat its build uses. The stat its nature lowers, an attacking stat its moves never use, and Shedinja's HP (always 1) no longer count; before, any point in any stat kept it egg-hatched.
- **Shedinja can be rebuilt as a catch for its ball** — the wild Nincada it comes from is male or female, and the gender check rejected every one.
- **Pokémon rebuilt as a catch for their ball** keep their ribbons, contest conditions, Pokérus and markings too.
- **Re-rolled and egg-hatched Gen 3 Pokémon keep what they earned** — a Pokémon rebuilt for its nature, IVs or egg moves lost its contest conditions, ribbons, Pokérus and markings. A wild Milotic (which needs its Beauty to have evolved) couldn't be rebuilt at all, so its nature and Max IVs were skipped.

## [2.5.1]

### Added

- **HOME-transferable (FRLG)** — Pokémon HOME refuses FireRed/LeafGreen Pokémon that hold an item or know an HM. With this on, Apply replaces each HM with the build's alternative or the best legal non-HM move (Surf → Hydro Pump, Fly → Aerial Ace, …) and removes held items, logging each swap (`Surf→Hydro Pump (HOME)`). It's ticked automatically for a Nintendo Switch Online save (`FireRed_e.sav`, `LeafGreen_e.sav`); the command-line apply takes `-HomeTransfer yes|no`.

### Changed

- **Matching Poké Ball on Switch saves** — a Nintendo Switch Online FireRed/LeafGreen save can't trade with Ruby/Sapphire/Emerald, so only FireRed/LeafGreen's own balls (Poké, Great, Ultra, Master, Safari, Premier) are offered or set; Net, Dive, Nest, Repeat, Timer and Luxury are left out. Origin Game Conversion is unavailable on these saves.

### Fixed

- **Colosseum/XD Pokémon on Switch saves** — PKHeX rules out every Colosseum/XD Pokémon on a Switch Online save (no GameCube link), so their re-roll could never succeed and searched to its cap: minutes per box. Their re-rolls are now judged by the GBA cartridge's rules (logged "GBA rules: Colosseum/XD"), taking seconds as on a GBA save.
- **Command-line apply on a .srm cartridge save** — a raw FireRed/LeafGreen save (which doesn't say which of the two it is) was taken for Ruby/Sapphire/Emerald and nothing applied.

## [2.5.0]

### Added

- **Matching Poké Ball (FRLG)** — a new Poké Ball group under Box Range. With **Matching Poké Ball** on, the Parsed Mappings grid gets a **Recommended Ball** column (from the *Legal Matching Pokéballs 2.1* sheet), and Apply puts each Pokémon in its selected ball where its encounter allows it.
  - Only balls the species can legally be caught in on the save's own game are offered; **N/A** when there's none. With Allow Illegal, every recommended ball is offered.
  - Click the ball to cycle the recommended balls; **▾** or right-click lists the other legal balls (any ball with Allow Illegal) and **Off** (keep the Pokémon's current ball). Normal and shiny balls are chosen separately and remembered per species.
  - A hatched Pokémon whose ball needs a catch is rebuilt as a catch in the save's game, unless the egg route gives it better nature, ability or stats; those are kept egg-hatched and logged (⇆) with the reason.
  - **Origin Game Conversion** — also offers balls only another Game Boy Advance game allows (marked ↺), and on Apply moves the Pokémon to that game's encounter for its ball (e.g. Emerald's Safari Zone for a Safari Ball Pineco). Trainer, nickname, level, EVs and item stay; origin game, met data, PID and IVs change.
- **Pokémon sprites** (RBY, GSC, FRLG) — a Pokémon column after Dex # shows each species' normal and shiny sprite for the save's own game, read from a local sprite folder. Click the header to cycle every row through the game's views (Gen 1 grayscale front/back first, then color); the header names the current view.
- **Colosseum/XD Shadow Pokémon (FRLG saves)** — Nature, Max IVs and Hidden Power now re-roll Shadow Pokémon at their own encounter, like FRLG wild and static Pokémon: the best IVs their game can give with the build's nature, keeping the Shadow team locks, trainer, met data and ball. The Japanese e-Reader Shadow Pokémon are left as-is (fixed nature and IVs).
- **Command-line apply** — `tools/apply-save.ps1` applies Battle Builder to a save without PKHeX, using the app's selected builds, balls and settings, with `-DryRun`, box range, party and option overrides. It backs the save up first and refuses to write if any Pokémon's species would change.

### Changed

- Dex # comes before Species, and click-to-sort is off on the Parsed Mappings columns.
- The Apply confirmation lists every selected option.

### Fixed

- **FRLG re-roll devolving** — re-rolling an evolved Pokémon at its encounter no longer turns it back into its pre-evolution.
- **Repeat Apply on FRLG** — a second Apply no longer changes Pokémon that were already applied (it re-rolled them to new IVs and PIDs with no gain).

## [2.4.1]

### Fixed

- **Typed Hidden Power on GSC** — a build's "Hidden Power <Type>" was taught even when its DVs weren't set (Allow Hidden Power Changes off, or a DV change that isn't legal), leaving whatever type the Pokémon's DVs happened to give. It's now only taught when the DVs are set, as in FRLG; otherwise the slot keeps its previous move, or another move the Pokémon knew, with a warning naming the type.

### Changed

- **Internal refactor (no behavior change)** — Gen 3 code moved into its own files (`FallbackMoveBuilder.Gen3.cs`, `BattleApplier.Gen3.cs`), with all Gen 3 per-species data in `Gen3Species.cs` and shared helpers replacing repeated logic. Auto Build output and apply results are identical for every game (both regression harnesses).
- Added an apply regression harness (`tools/apply-regress.ps1`): applies build data to local save fixtures with several option profiles and compares the resulting Pokémon and apply log to a baseline.

## [2.4.0]

### Added

- **Gen 3 (FireRed/LeafGreen) support** — Battle Builder now detects FRLG saves, with a full Auto Build for all 386 species. Sources: **Pikalytics**, **Smogon**, and Auto Build.
  - **Learnset discovery** — FRLG level-up, TM/HM, egg moves, and every FRLG and Emerald move tutor (Emerald tutor moves are legal on FRLG Pokémon by trade).
  - **Gen 3 physical/special split by type** — Normal, Fighting, Flying, Poison, Ground, Rock, Bug, Ghost and Steel are physical; Fire, Water, Grass, Electric, Psychic, Ice, Dragon and Dark are special. Roles, natures, EVs and move choices all follow it: sweepers take the category that hits harder, walls attack in their stronger category with a nature that lowers the stat they don't use, and Mixed Attackers split EVs by their moves and never lower an attacking stat or Speed.
  - **Gen 3 move ranking** — Gen 3 base powers, with drawbacks priced in (two-turn moves, recoil on walls, Overheat, delayed attacks, low accuracy); weak STAB (Fury Cutter, Twister) and weak filler aren't picked.
  - **Set quality** — Rest is always covered (Sleep Talk, a sleep move or Substitute) and Rest + Sleep Talk sets attack with their other slots; at most two HP-recovery sources; no boost for a stat the set doesn't attack with; walls carry Rapid Spin, take their second STAB or coverage over Roar, and skip Water Spout/Eruption; egg-move fallbacks never duplicate an attack type.
  - **Typed Hidden Power** — chosen to hit what walls the set's STAB (Zapdos: Ice, Charizard: Grass), and only taught when its IVs can be set; the IVs are set for the type at 70 power.
  - **Species sets** — the defining Gen 3 sets where the general rules can't assemble them: Kyogre Water Spout/Thunder, Groudon Eruption, Cloyster/Forretress/Skarmory Spikes, Snorlax Curse/Rest/Sleep Talk, Breloom Spore/Swords Dance, Celebi Calm Mind/Recover, Wobbuffet Counter/Mirror Coat, Chansey/Blissey Seismic Toss, a sketched Smeargle set, and more.
- **Nature and ability on FRLG** — Gen 3 stores both in the PID, so changing either finds a new PID that keeps gender, shininess and form. Bred Pokémon change directly; wild and static Pokémon are re-rolled at their original encounter for the best IVs it allows. Wild-caught and static shinies, in-game trades and event Pokémon are left as-is to preserve legality.
- **Egg Conversion (FRLG)** — optionally rebuilds a wild-caught Pokémon as egg-hatched, allowing egg moves and full 31 IVs. Off by default, behind a confirmation.
- **Allow Illegal on FRLG** — also changes nature and ability on Pokémon blocked for legality (trades, events, shinies).
- **Allow Hidden Power Changes** extends to FRLG, and **Check All Competitive** now includes it (FRLG shows one combined confirmation for Nature, Ability and Egg Conversion).
- **Max friendship for Return** (and none for Frustration), Gen 2 and up.

### Fixed

- Per-game options weren't restored when the plugin reopened (they were read before the window was shown).
- The FRLG options row pushed the Apply button out of the scroll area.
- Sketch no longer gets PP Ups.
- A typed Hidden Power that can't be taught (in-game trade IVs are fixed) falls back to another of the Pokémon's original moves instead of leaving the slot empty.

### Changed

- FRLG joins the Auto Build regression harness (`tools/regress.ps1`).
- Confirmation text notes that nothing is permanent until the save is exported.

## [2.3.0]

### Added

- **Gen 2 (Gold/Silver/Crystal) support** — Battle Builder now detects GSC saves, with a full Auto Build for all 251 species. Sources: **Pikalytics**, **Smogon**, and Auto Build.
  - **Learnset discovery** — union of Gold/Silver and Crystal level-up moves, TM/HM compatibility, Crystal's move tutor (Flamethrower/Thunderbolt/Ice Beam), and egg moves. A pre-evolution's level-up moves normally carry forward on evolution, except for Gen 2's baby Pokémon (Pichu, Cleffa, Igglybuff, Tyrogue, Smoochum, Elekid, Magby) — most specimens of their evolved forms were caught directly rather than bred through the baby stage, so those moves are treated as egg moves instead of assumed freely learnable. Hyper Beam (always recharges in Gen 2) and Hidden Power (type depends on DVs) are excluded from the learnable pool entirely.
  - **Move-selection engine** shares the same offense/defense/last-resort pass structure introduced for RBY, with Gen 2-specific staple pools: Rest + Sleep Talk, Curse, Spikes, and Roar for defensive roles; Return, Earthquake, and the elemental beams for attackers.
  - **Fixed movesets** for Magikarp (Flail/Tackle/Splash), Ditto (Transform), and Unown (Hidden Power only, excluded from every other species' pool). Smeargle gets a dedicated Spikes/Substitute/Baton Pass/Thunder Wave support set — Sketch technically opens its whole movepool, but its stats (Atk 20, SpA 20) rule out being an actual attacker.
  - **Purpose-matched egg-move substitutes** — an attacking egg move substitutes for the best learnable attack of the same category in a type the build doesn't already cover, instead of the first STAB-pool entry (which often just duplicated a move already in the set). A status egg move (Swords Dance, Synthesis, Leech Seed, Spikes, ...) substitutes for the closest-purpose learnable move instead of an unrelated attack.
- **Allow Hidden Power Changes** — for a build that specifies a Hidden Power type (Smogon/Pikalytics commonly do), optionally sets the DVs needed to hit that exact type at maximum power (70), for the specific Pokémon Hidden Power is actually being set on. Overrides Max IVs' own DV choice for that Pokémon only. Off by default, behind a confirmation dialog: Gen 2 derives gender and shininess directly from DVs with no separate stored flag, so this can change either as a side effect.
- **Allow Egg Encounter Edit** — optionally clears Met Level/Location/Catch Data so an egg-only move can be legal on an individual whose actual encounter says it wasn't bred. GSC only, off by default, behind a confirmation dialog. Works for a move from any source (Auto Build, Smogon, Pikalytics) that turns out to need it, not just ones Auto Build's own generation pass already flagged as egg-only.

### Fixed

- **Max IVs on Gen 1/2** compared DVs against the modern 31 cap instead of their real 15 cap, and tried to write IV_HP directly even though it's derived from the other DVs in these games — it never recognized a DV-game Pokémon as already maxed, so reapplying kept reporting changes forever. Now caps at 15, skips the derived HP DV, and settles after one apply.
- **"All moves skipped (illegal)" warning** fired whenever nothing changed on a given pass, even when most slots already held the intended move from a previous run. Now only fires when none of the four slots hold an intended (primary or substitute) move.
- **Mapping List textbox** was invisible at every window size — a chain of GroupBox AutoSize collapse, a wrapping format-hint label bloating its toolbar row, and `Dock=Fill` being fundamentally incompatible with `AutoScroll`'s overflow detection. Resolved with fixed-pixel row heights inside a proper scroll host.
- **Per-species build source selection** was keyed by raw list position — a Refresh rebuilds each species' build list from whichever sources currently have data for it, so a saved index could end up silently pointing at a different source after the list's composition or order changed. Now keyed by the build's own source name (`BuildSourceBySpecies`), so a Refresh can't misattribute a saved pick; existing index-based selections reset once on upgrade.
- **A duplicate recovery move** (e.g. both Rest and Moonlight on the same build) could end up in an Auto Build set on any game, since the role pools deliberately list several recovery options together and nothing capped the pick at one. `TryAdd` and the final "any learnable move" fallback pass are both capped now.
- **Rest + Sleep Talk quality** — an ailment move (Sleep Powder, Toxic, Will-O-Wisp, ...) or zero real attacks alongside Rest + Sleep Talk defeated the pairing's whole point (Sleep Talk calls a random move from the set while asleep). Now capped to one recovery move plus at least one real attack, and the "pair Sleep Talk with Rest when learnable" rule — previously Gen 2-only — applies to every game.
- **Swords Dance/Amnesia's "does this species have real own-type damage to boost" check** lived only in `TryAdd`; the final fallback pass built its move list directly and could in principle bypass it. Closed for consistency, though no case of it actually happening was found in current data.
- **Max IVs on Gen 2 Unown** always maxed every DV to 15, which always produces the 'Z' letter form (Unown's form is computed live from its DVs, not stored separately). Now brute-forces the DV combination that maximizes DVs while keeping the individual's actual letter.
- **Reapplying moves to an already-correct-but-still-illegal Gen 2 Pokémon** (e.g. an egg move present but the encounter never got converted to bred) reported no diff, since the moves already matched. Rerunning with Allow Egg Encounter Edit now catches this case and fixes the encounter even when no move slot changes.
- **Allow Illegal let a naive move write "succeed" and be reported as fixed** even when the written moveset was still genuinely illegal, because the pre-existing baseline-tolerance check only compares generic error text and `AllowIllegal` short-circuited the legality check entirely. Both the primary and substitute move-write passes now additionally require every move slot to independently check out under a real (non-baseline, non-`AllowIllegal`) legality analysis before accepting a write; the final per-slot fallback is unchanged and remains the genuine last resort.
- **Legality checks used whichever save was last loaded, not the one actually being applied to** — Battle Builder never told PKHeX.Core which save's era (real Gen 1/2 cartridge vs. Virtual Console) was in play, so a check that depends on it (e.g. Stadium's move relearner, cartridge-only) could silently use the wrong answer. Now synced from the save being applied to on every Apply run.

### Changed

- GSC joins the automated Auto Build regression harness (`tools/regress.ps1`), alongside BDSP/LGPE/PLA/PLZA/RBY.
- Added `BuildsJson.RegenerateAutoBuildEntries` — refreshes only a game's Auto Build entries in place, leaving Pikalytics/Smogon/other sources' entries untouched. Used to roll an Auto Build fix into already-merged live data without a full network Refresh (which re-fetches and reshuffles every source, not just Auto Build).

## [2.2.0]

### Added

- **Persisted settings** - the Parsed Sources checklist (checked state and priority order), the apply-option checkboxes, the box range, each species' selected build (for species with more than one source), and each species' toggled form (e.g. a Mega Evolution) are now saved to `builds/settings.json` and restored automatically when the plugin reopens. Saved per game family (Red/Blue/Green/Yellow share one set of settings, Gold/Silver/Crystal share another) rather than per individual cartridge.

## [2.1.2]

### Added

- **Max PP** - applying Competitive Moves now also gives every move 3 PP Ups and refills PP to the maximum. Skipped in Legends: Arceus (no PP Ups); in other games the change is reverted with a warning if PKHeX rejects it.

## [2.1.1]

Maintenance release. 2.1.0 was never published, so 2.1.1 ships everything listed under 2.1.0 below.

### Changed

- **Internal refactor (no behavior change)** - Auto Build output is identical to 2.1.0 for every game (verified with a regression harness under `tools/`). The move-selection engine moved out of `BuildsJson` into `FallbackMoveBuilder` (split into offense/defense/last-resort/post-check passes), Gen 1 data and rules moved into `Gen1Rules`, and `BuildsJson` was split into partial files.

## [2.1.0]

### Added

- **Gen 1 (RBY) support** — Pokémon Red / Blue / Yellow saves are detected and supported, with a full Auto Build for all 151 species. Sources: **Pikalytics**, **Smogon** (gen1ou), and Auto Build.
  - **Stat Exp** replaces EVs (all six stats set to 65535, no total cap); the UI relabels the option "Competitive Stat Exp" and hides Nature, Stat Nature, and Hyper Train (none exist in Gen 1).
  - **Mixed Attacker** role — sweeper and bulky roles whose Attack and Special are within 10% (Charizard, Pikachu, Weepinbell…) get a blended physical/special build. Role labels now show in the moves row, e.g. `Moves (Special Wall)`, for every game.
  - **Gen 1 learnable pool** — union of Red/Blue and Yellow level-up + TM data, plus every pre-evolution's moves (Gen 1 evolution never removes moves), each species' starting moves from PKHeX's base-stat data (e.g. Tentacool's Acid), fixed movesets for Caterpie/Metapod/Weedle/Kakuna/Ditto, and Surf on Pikachu/Raichu.
  - **Gen 1 move-selection rules** — see the README's *Gen 1 (RBY) Auto Build* section: per-type physical/special split, real Gen 1 move types, charge-move and accuracy ranking adjustments, one ailment per build (sleep > paralysis > poison for walls), Dream Eater only with a sleep move, Rest skipped when Recover/Soft-Boiled/a drain move exists and only kept with a sleep or paralysis source, one drain move, one self-KO move (not on high-HP tanks), Body Slam > Double-Edge > Hyper Beam, Thunder Wave/Seismic Toss/Agility/Reflect support, and limited special coverage for Normal-only physical sweepers.

### Improved

- **Applying to already-illegal Pokémon** — a Pokémon that was illegal before Battle Builder touched it (e.g. a Mew with no matching encounter) no longer rejects every change. A change is now accepted as long as it introduces no *new* invalid checks beyond the Pokémon's baseline; a genuinely illegal move is still rejected. Fully legal Pokémon behave as before. Applies to all games.
- **Post-check for defensive roles** — the "guarantee at least one attack" fallback no longer mistakes status moves that appear in the type-coverage table (e.g. Rest) for attacks, fixing all-status walls in every game.
- **Moves label** — the Parsed Mappings grid now actually paints the `Moves (…)` label; a custom cell painter was previously overwriting it with plain "Moves".

### Documentation

- README updated for Gen 1, Stat Exp, the already-illegal apply behavior, and the PLZA merged datasource, which is fetched from a Gist on every Refresh rather than shipped as a local CSV.

---

## [2.0.0]

### Added

- **PLZA support** — full Pokémon Legends: Z-A support. All species and alternate forms covered via Game8, Deltias Gaming, YouTube, Reddit, and Auto Build.
  - Sources: **Game8**, **Deltias Gaming**, **YouTube**, **Reddit** (in configurable priority order)
  - **Merged datasource** — builds from all sources are consolidated into a single curated CSV, hosted externally as a Gist (`gist.github.com/TheDuke3x2/81fea803a427383d2a1fed27fb4e65d9`) and fetched fresh on every Refresh, just like any other scraped source. It acts as a first-class source just like any website or JSON feed, containing reviewed and curated builds from multiple origins, then merged with Auto Build fallbacks into `plza_builds.json`
  - **Plus Move flags** — moves mastered through level-up in PLZA (using the PA9 `SetMovePlusFlag` API) are automatically set when applying at level 100, using `PersonalInfo9ZA.PlusMoveIndexes` cross-referenced against the PLZA learnset

- **Multi-build system** — species can now have multiple builds per form from different sources. The Parsed Mappings grid cycles through all available builds with the **⟳ build cycle button** (`*` prefix on species names indicates multiple builds exist). Build index is tracked per-row and persists through form toggles.

- **Build source display** — the source DB is shown in parentheses next to each species name in the Parsed Mappings grid (e.g. `Garchomp (Deltias)`, `*Greninja (Game8)`), making it clear which source is active for each row.

- **Battle Form Toggle improvements** — the BF column toggle system was overhauled to support multiple independent toggle groups per species (e.g. Meowstic has separate M→Mega-M and F→Mega-F groups). The column header click expands/collapses all toggleable rows simultaneously.

- **Species search filter** — a real-time search box above the Parsed Mappings grid filters rows by species name. When Competitive Moves is on, the associated moves sub-row stays visible alongside its matched species row.

- **PLZA-specific move filtering** — invalid moves are filtered at both merged datasource load time and auto-build generation time:
  - `PlzaLearnsetExcludes` — moves not available in PLZA (Twineedle, Eerie Spell, Poison Tail)
  - `PlzaStarterUltimateMoves` — starter ultimate tutor moves restricted to final evolutions
  - `PlzaFormExclusions` — forms excluded from auto-build (Ash-Greninja, Zygarde mid-battle forms, Magearna cosmetic duplicates)

- **`FormNameOverrides`** — per-game canonical name overrides for forms whose PKHeX auto-name differs from the merged datasource (e.g. Eternal Flower Floette).

- **`NormalizeSpeciesName`** — battle-form names are normalized to `Species (Form)` convention on Refresh write (e.g. `Mega Greninja` → `Greninja (Mega)`), ensuring UI display names match JSON names consistently.

- **Regional dex ordering** — PLZA builds are written to JSON in regional dex order (Lumiose dex 1–232, then Hyperspace dex). The `national` field is embedded per-entry so the correct species key is always recovered on load regardless of JSON key encoding.

### Improved

- **Move pool completeness** — added missing STAB and coverage moves across all type pools: Sacred Fire, Heat Crash, Bitter Blade, Crabhammer, Origin Pulse, Volt Tackle, Supercell Slam, Petal Dance, Grass Knot, Low Kick, Dire Claw, Precipice Blades, Headlong Rush, Mud Bomb, Esper Wing, Psyshield Bash, Gigaton Hammer, and more. Fixed Wave Crash type classification (Normal → Water).

- **Window default size** — increased default window dimensions (1300×750) and minimum size (1000×600) for better usability on standard displays.

- **`MovePower` registry** — expanded with accurate base powers for all newly added moves.

---

## [1.3.1]

### Fixed

- **Check All Competitive skipped Level 100** — Set Level 100 was not included in the Check All Competitive selection, so it had to be ticked manually every time.

### Improved

- **Check All Competitive** — the button now selects all competitive options (Stat Nature, EVs/AVs, GVs, Moves, Level 100, Hyper Train) without touching Nature, which is left to the user since it can affect legality more aggressively.

---

## [1.3.0]

### Added

- **PLA support** — full Pokémon Legends: Arceus support. All species covered via RankedBoost and Auto Build refresh. Grit Values (GVs) are applied per-stat using the IV-based formula (IV 31 → 7 GVs, IV 26–30 → 8, IV 20–25 → 9, IV 0–19 → 10).

### Fixed

- **Move application at level 100** — moves for level-100 Pokémon with encounter-restricted or partially-locked movesets no longer fail with "all moves skipped (illegal)". Root cause: intermediate per-slot legality checks during set assembly (with fewer than 4 moves set) caused PKHeX to report spurious "Empty Move" violations that cascaded to every remaining slot. The applier now assembles the full 4-slot set from the current moveset baseline before running a single legality check, falling back to per-slot validation only if the complete set is rejected.
- **Subsequent-run false "moves updated"** — Pokémon whose moves were already correct no longer report "moves updated" on every subsequent run. Root cause: `TryApplySlot`'s "already in place" early return was being counted as a write, triggering a false change record. The applier now compares slot state directly against the original to detect real writes.

### Improved

- **Move apply skip** — when the current moveset already matches the build's primary moves exactly, the entire move apply step is skipped with no legality checks performed.
- **Move substitution** — the substitute move set is only tried when it differs from the primary set, avoiding a redundant legality check on species with no egg-move substitutes defined.

---

## [1.2.0]

### Added

- **LGPE support** — full Let's Go Pikachu / Eevee support covering all 151 Kanto species + Meltan.
  - Awakening Values (AVs) replace EVs in the UI and JSON (0–200 per stat, no total cap)
  - Stat Nature checkbox hidden for LGPE (no stat nature in game)

### Fixed

- **Move slot swapping** — when a desired move already exists in a different slot, the applier now swaps slots instead of writing a duplicate, which PKHeX flags as illegal. Affected any Pokémon whose current moveset contained one of the target moves out of order (e.g. Will-O-Wisp in slot 2 when the build wants it in slot 1).
- **Check All** now correctly detects Max IVs as an active option when deciding whether to uncheck all.

### Improved

- **PkmHelper** — extracted LGPE-specific PKM preparation (CP sync, Stat_Level init, hyper train flags) into a shared helper class to keep the apply engine game-agnostic.

---

## [1.1.0]

### Added

- **Auto Build** — introduced as a fallback for Pokémon with no competitive data from Pikalytics or Smogon. Derives ability, nature, and EVs from base stats, and classifies each Pokémon into a role (Physical Sweeper, Special Wall, etc.) stored as `_buildRole` in the JSON.
  - Move generation uses a three-pass formula: role-specific pool → universal pool → raw learnset, guaranteeing 4 moves for any species with 4+ learnable moves. Egg moves are paired with a non-egg substitute using the `EggMove|*Substitute` format for games where egg moves require breeding; in BDSP and later games where egg moves are freely transferable, they are treated as normal learnable moves.

### Improved

- **Move application** — improved reliability across all build sources, correctly handling cases where intermediate move states caused valid sets to be rejected.

---

## [1.0.2]

### Fixed
- Stat cache is now recalculated and written back for all processed Pokémon, including
  those where no fields changed. Previously, Pokémon that were skipped or already
  up-to-date would not have their stat block updated, requiring a battle to refresh stats.

---

## [1.0.1]

### Fixed
- EV, IV, and nature changes now reflect immediately in-game without needing to enter a battle.
  PKHeX's `ResetPartyStats()` is called after each apply to recalculate the cached stat block.

---

## [1.0.0] — Initial release

Full BDSP support. All 493 species covered via Pikalytics and/or Smogon refresh.

### Added

**Core apply engine**
- Bulk application of ability, nature, stat nature, EVs, moves, level, max IVs, and hyper training across save file boxes and party
- All legality gated exclusively by PKHeX's `LegalityAnalysis` — no custom legality logic
- Per-field revert on failure: if a change would make the Pokémon illegal, it is reverted and a warning is logged
- Allow Illegal mode bypasses all PKHeX legality checks
- CSV mapping list with per-species overrides; CSV values take priority over dictionary

**UI**
- All checkboxes default off; Check All / Uncheck All toggle
- Mutual exclusion between Max IVs and Hyper Train
- Box range selector (From / To / All) with optional party inclusion
- Preview / Validate grid showing resolved builds before applying
- Single-line log output per Pokémon: green (all applied), gold (partial), red (none), blue (egg/no mapping)
- Warnings inline on the log line showing the PKHeX reason for each skipped field

**Build dictionary**
- Per-game JSON files loaded at runtime from `builds/{game}/` alongside the DLL
- Pikalytics refresh for BDSP — all 493 species, top 4 moves by usage
- Smogon refresh for BDSP — competitively relevant species, first listed set
- Merge Refresh combining both sources with configurable priority order
- Per-entry `_buildSource` field recording origin (`Pikalytics`, `Smogon`, `Pikalytics>Smogon`, `Auto Build`)
- Stat-derived base entries for species not covered by any source
- Multi-form support with per-form dictionary entries
- Auto-bootstrap: creates `builds/` folder structure and shell JSONs on first launch
- Shell state detection with gold warning prompting Refresh if no data is loaded
- `GameBuildsConfig` record — adding a new game requires only a new config instance
- Shell JSON for 14 future games: swsh, pla, hgss, oras, usum, dppt, xy, lgpe, sm, rse, frlg, gsc, rby
