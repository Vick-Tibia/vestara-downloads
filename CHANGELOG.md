# Vestara client patch history

Published player-client updates, newest version first. Dates are the UTC release-note dates.

<!-- vestara-client-history:v1; maintained by the publisher -->

<!-- vestara-client:1.17.0 -->
<!-- source-archive-sha256:73f35f8e9568f7fe9cef7ed985f927c077a364f984394af9d419d49277753b0f -->
<!-- source-content-sha256-v1:9629d326d9af7e2cee133678c3fd8e79aceccc3645b340bcdd5a3971b9171927 -->
## 1.17.0 — 2027-01-02

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.17.0)

### Added

- New Monk spell: Spirit Attunement (\`utito tio\`, level 20, 100 mana). It changes the Elemental Bond of the weapon in your hands, so your attack spells deal another element. Each cast goes to the next one: physical, energy, earth.
- Spirit Attunement: say an element to switch straight to it, for example \`utito tio "earth\`. The weapon keeps its new bond, also when you log out, until you attune it again. Basic attacks do not change. A weapon sold on the market or put in the stash goes back to its own bond.
- New command: \`!repair\` repairs your worn soft boots wherever you are, for 30,000 gold (from your backpack or bank). Aldo in Venore still does it for 10,000. It repairs one pair at a time, highest rarity first, and the boots keep their rarity and affixes.
- Cyclopedia: trinkets have their own category on the Items tab, under Jewellery and trinkets. All 25 are listed there; nine of them, such as the milk tooth and the asuri talisman, were not in the Cyclopedia at all.
- Depot: a new tab, Shared store items, at the top of the box list. Every character on your account can use what is in it. It takes store items only, also inside bags that hold nothing else, and holds up to 500 items. It does not use up your normal depot space.
- Shared store items: drag store items in from your store inbox or depot. To take one out, right-click it and choose "Take to store inbox". Gems from the reward calendar stay with the character that got them.
- Training weapons: right-click a training weapon with charges and choose "Change into ..." to turn it into another kind, for example a sword into a wand, for 5 gold tokens. It keeps its charges and stays in its tier. Sparring weapons cannot be changed.

### Changed

- Druid, Bear Form: Roar (Beast Cry, \`exevo bestia\`) now forces ranged monsters to come and fight you up close for as long as the taunt lasts (4 seconds, 6 with Ursine Bulwark). It reaches ranged monsters up to 5 squares away; other monsters still need to be within 2 squares (3 with Ursine Bulwark). Bosses with a reward chest keep their distance.
- Raids: The Knights of the Fallen Table (was 4 players) and The False Ascension (was 6) can now be entered with a party of 2. Every other raid can still be entered alone.
- The Knights of the Fallen Table: the knights have less health against a small party: half with 2 players, 75% with 3. With 4 or more nothing changes. They hit as hard as before.
- The False Ascension: the Envoy and Lucifer have less health against a small party: a third with 2 players, half with 3, two thirds with 4, 83% with 5. With 6 or more nothing changes. They hit as hard as before.
- The False Ascension: the lever at the fountain now needs 2 of the 8 plates taken instead of 6.
- Adventure Guide: the rewards for reaching a level now include prey wildcards, from level 20 up: 5 for each milestone, and 10 for each from level 1,000. They are added straight to your Prey window. Rewards you already claimed do not pay them afterwards.

### Fixed

- Druid, Spell Mastery: Roar's Far option now reaches 4 squares when you have Ursine Bulwark, as its text says. It stopped at 3.
- The Zaoan Monk Robe and Stoic Iks Robe no longer weigh ten times too much. They now weigh 110 oz and 128 oz instead of 1,100 oz and 1,280 oz.

<!-- /vestara-client:1.17.0 -->

<!-- vestara-client:1.16.0 -->
<!-- source-archive-sha256:df71905c682b1ae278350c13c419f7677e3b1bda8c52e4736d4a87d21ee5485e -->
<!-- source-content-sha256-v1:ca473341390ed41adc2994931db12556c5073c57d2b99c321a43eefd6dbd102b -->
## 1.16.0 — 2027-01-01

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.16.0)

### Added

- The Weapon Proficiency window now shows each weapon's ultimate spell: weapons that have one show it under the last perk, with its name. Hover over it for the spell words, what it does and how much experience you still need. It lights up once the weapon is fully mastered.
- The website has a guide to Solo Self Found and Hardcore: what each mode allows, what you can pick up, who you can hunt with and what happens when you die.
- Website highscores: Solo Self Found and Hardcore characters now have their own highscores, for every category and vocation. In all lists an SSF or HC SSF badge shows next to their name. A Hardcore character that dies leaves the Hardcore list.
- 28 new gems, each in five grades. They drop from monsters like the other gems, and you find them in the Gem Shrine, the gem bank of your depot, the sockets and the Cyclopedia. There are 21 new resonances between them and gems you already know.
- Six Surge gems for Sorcerers: Stormcrest raises how much Surge you can build, Surgebreaker makes a spell at full Surge hit much harder, Kindling Shard can build two Surge at once, Lingering Charge makes Surge fade later and slower, Undertow gives mana at full Surge, and Surging Aegis protects you for every Surge you have.
- Trigger gems, a new kind: a chance to do something of their own. When you hit a monster, Thunderclap, Meteor Shard, Frostbite Shard, Venom Gland, Sunlance, Wraithcall and Phantom Blade strike it in their own way. When a monster hits you, Reprisal Nova, Hardening Amber, Mending Moss and Static Mantle answer. Mana Geyser gives mana when an attack spell hits.
- Trigger gems get one roll per attack, spell or rune, or per hit you take, and only one goes off at a time. Echoes, damage over time and summons never set them off. Their descriptions say so, and the Gem Tracker shows when each of them, and Surgebreaker, is ready again.
- Three gems make your trigger gems better: with Lodestone they go off more often, with Tuning Fork they are ready again sooner, and with Magnifier their damage, healing and mana are higher.
- Seven gems reward how you play: Grindstone (staying on one monster), Windrunner (moving), Point Blank (close by), Far Sight (far away), Kaleidoscope (many damage types), Deep Well (high mana) and Metronome (switching spells).
- Town criers now shout the recent deeds of players, such as "HEAR YE, HEAR YE! BOB WAS THE FIRST TO REACH LEVEL 500!" World firsts can be heard from further away.
- Townsfolk gossip about players. Stand around in a town and someone may mention who slew a boss, cleared a raid, finished a quest, reached a high level or found a rare item in the past week. World firsts are talked about for a month.
- Bestiary Tracker: click a creature's bar to switch it to XP rewards. The purple bar shows the kills to your next XP reward and how much XP it gives; hover over it for every reward and your XP bonus. Click again for the green Bestiary progress. Your choice is remembered per creature and character.

### Changed

- Bestiary: the XP Rewards bar on a creature's page is easier to read. It is purple now, like in the Bestiary Tracker, with one part for each reward instead of the small leaves. Hover over it for every reward and which ones also raise your XP bonus.
- Wyrdin's weekly spell task: you now choose what to hunt. A window opens with five creatures for your level, with the kills and the reward of each. Every choice pays the same. Tasks you already have stay as they are.
- Wyrdin's weekly spell task has two more creatures to hunt at every level, such as Mummies, Lizard High Guards, Serpent Spawns, Grimeleeches and Vexclaws.
- Decrees from the rulers of the cities: you now choose your daily and your weekly decree from five options in a window, instead of getting one creature picked for you. Swapping an old decree lets you choose as well.
- Weapon mastery is faster: weapons of level 400 and up now earn mastery experience four times as fast, so their ultimates are much quicker to unlock. Lower-level weapons speed up too, less so the lower their level: about twice as fast at level 300 and half again as fast at level 200. Weapons without a level requirement keep their speed. Progress you already made stays.
- Issavi: Sphinxes and Feral Sphinxes are much tougher, with 50% more health and 20% more damage. They give 50% more experience and loot to match.
- The other monsters around Issavi have about 45% more health and deal about 15% more damage: Lamassu, Crypt Wardens, Manticores, Gryphons, Ogre Rowdies, Ruffians and Sages, Young and Adult Goannas, Black Sphinx Acolytes, Burning Gladiators and Priestesses of the Wild Sun. Their experience and loot rise along with their health.
- The crypts and catacombs of Kilmaresh, under Issavi, hold about 50% more monsters.
- Falcon Bastion holds about 50% more Falcon Knights and Falcon Paladins on every floor, and three times as many in the big cellar hall with the entrance to Grand Master Oberon.
- Albion's monsters are far more dangerous. They hit harder and each has two to four new spells: Bog Lantern Hags, Thornwardens, Dusk Manticores, Storm Wraiths, Emberbone and Frostbone Wyverns, Obsidian Drakes, Gravecallers, Cinder Behemoths, both Moonspawn and all the Radiant knights and clergy. The moonsilver monsters and the angels stay as they were.
- Those same Albion monsters also have 50% more health, and give 50% more experience and loot to match. The Radiants, Obsidian Drakes, Storm Wraiths and both Moonspawn have a better loot table on top of that: more coins, and new drops such as gems, potions and elemental armor.
- The Undead Annihilator Demon in Roshamuul Prison now has loot worth the trip. It used to drop next to nothing.
- Watch out in Albion: Thornwardens and Bog Lantern Hags can root you to the spot, Gravecallers can make you flee in fear, and many monsters there now cast spells that jump from one player to the next.
- Soul War: every monster in the hunting grounds has 45% more health and deals 15% more damage. Their experience and loot rise along with their health, except for the Bag You Desire: its chance per kill stays the same.
- Rotten Blood: every monster in the hunting grounds has 45% more health and deals 15% more damage. Their experience and loot rise along with their health.
- Many hunts between level 450 and 850 died too fast to good gear, so their monsters are tougher. Where they have more health, they also give more experience and loot.
- Nimmersatt's Breeding Ground: Mega Dragons, Wardragons and Dragolisks have 75% more health and deal 80% more damage.
- Roshamuul: Frazzlemaws, Guzzlemaws, Silencers, Choking Fears and Retching Horrors have about 60% more health and deal about 30% more damage. Demon Outcasts have 30% more health and deal 40% more damage.
- Were-Beast Jungle east of Port Hope: Werepanthers, Werecrocodiles and Weretigers, and their stronger kin, have about 65 to 70% more health.
- Marapur: Two-Headed Turtles and Foam Stalkers have 55% more health and deal 15% more damage. Naga Warriors, Naga Archers and Makaras have about 50% more health and deal about 10% more damage.
- Courts of Summer and Winter: the Crazed elves, Insane Sirens and Arachnophobicas have 40% more health and deal 25% more damage.
- Cobra Assassins, Scouts and Viziers have 20% more health and deal 10% more damage, and so do both Carnisylvans in the Forest of Life. Bashmus and the elite skeletons north of Drefia have 15% more health.
- Secret Library: the monsters of the energy section deal 20% more damage and those of the ice section 15% more.
- The bosses that drop the Bag You Desire (all of Goshnar's forms) and the Bag You Covet (Murcion, Chagorz, Ichgahal, Vemiath and Bakragore) have 45% more health and deal 15% more damage. Their rewards stay the same.
- Creating a character on the website now explains the mode you choose: Normal, Solo Self Found or Hardcore.
- The Spell Mastery guide on the website no longer says that some choices are not active yet. Every choice works.
- Fully elemental swords, axes and clubs, such as the Soulshredder, now say "weapon damage" instead of "physical damage" on their Berserker or Bloodletter line. Their strength is the same: the bonus always raised the whole hit, its elemental damage included.

### Fixed

- Courts of Summer and Winter: the portals into the Dream Labyrinth below are now open for everyone. Before, you first had to charge eight ward stones. The seven Dream Doors inside still need their keys.
- The Seven Keys of the Dream Labyrinth: the first key you found was sometimes not counted, so the last door could never open. New key hunts now count every key.
- The task window of an NPC could show a stray scroll bar running out of the window. It now only shows one when the list is too long to fit.
- Cyclopedia: items that cannot be sold on the Market now have a page too, such as the Chaos Stone, the forge gems and sigils, the Twinning Stone, the Moonsilver Bag and pet toys. New items like these show up by themselves from now on.
- Gem Shrine, forge and house anvil: the window did not open for players who owned several hundred different gems. It does now.
- Weapon oils now work on elemental weapons. Whetting, ember, rime and venom oil did nothing on a fully elemental weapon such as the Soulshredder. Whetting oil now raises the whole hit of any melee or ranged weapon, and the other three add their damage to the weapon's own element. Bonuses to elemental damage on your gear count for the damage these three oils add.
- Bonuses to fire, ice, energy, earth, death or holy damage on your gear now also raise the elemental damage of your weapon hits. Before, they did nothing for a sword, axe or club with an element. They count for the damage of elemental gems too (Ember, Frost, Volt, Venom, Radiance and Umbra).
- Chubbymaws walked sideways: they showed the wrong side in every direction. They now face the way they walk.
- Soul War: Goshnar's taints now really raise your chance of a Bag You Desire, by 10% for every taint and 50% with all five. Before, the bonus was never applied.
- Soul War: Goshnar's taints now work everywhere in the Rotten Wasteland. Their penalties were missing in almost all of it.
- Soul War: monsters only teleport to players who carry Goshnar's first taint. Before, they did it to everyone.
- Soul War: the Apparitions and Hazardous Phantoms can now heal themselves instead of dying when you carry Goshnar's fourth taint, like every other monster there, and Monk's Apparitions give the extra experience for taints too.
- Soul War: when you gain one of Goshnar's taints, the message now says what it does.
- Goshnar's Megalomania now has the 20% more health and 10% more damage that the last update announced for level 500+ bosses. It was left out by mistake. This comes on top of the new Soul War increase.
- Website: if a character name was refused, the form went back to Normal mode. It now remembers that you chose Solo Self Found or Hardcore.
- Kilmaresh: removed a loose piece of rope bridge floating over the water west of Issavi. It led nowhere. The real bridge beside it is unchanged.

<!-- /vestara-client:1.16.0 -->

<!-- vestara-client:1.15.0 -->
<!-- source-archive-sha256:b881ccd86c19040090d746a513a11da227bdd481a3df42819ca44b7387d2a912 -->
<!-- source-content-sha256-v1:10f8eb803408384b99eba2161d858221641e9b675a971cb856b3fbe3f51930b6 -->
## 1.15.0 — 2027-01-01

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.15.0)

### Added

- Sorcerers have a new mechanic, Surge: every damage spell or rune that hits a monster adds one Surge, up to 10, and each Surge makes your spells and runes deal 3% more damage to monsters (30% at 10). Hits you take cost nothing: Surge only fades when you stop casting, one every second after 6 seconds without a damage spell. An icon on your character shows the count.
- Surge also strengthens two Sorcerer talents that used to miss it: the strikes of Eye of the Storm and the spirit explosions of Restless Dead now deal 3% more per Surge, like your spells (more with Sorcerer gear). Chain Lightning and Overload already followed Surge.
- Sorcerer gear sets now strengthen Surge. With 2 pieces, each Surge gives more: 10% more with Dawnfire Vestments, Eldritch Sorcerer, Iks Ritualist and Norcferatu Bloodscribe, 15% with Arcanomancer Reservoir and Soul Reaper, 20% with Sanguine Bloodmage and 25% with Moonsilver Eclipse (a full Surge is then +37.5% spell damage instead of +30%).
- Sorcerer gear now has a second line that strengthens Surge: every Sorcerer-only piece and every wand a Sorcerer can wield, from +1% on the first wands to +6% on moonsilver pieces. The lines of everything you wear add up with your set's, to at most 50% (a full Surge is then +45% spell damage). Other vocations that wield a wand get nothing from the line.

### Changed

- Monsters made for level 500 and above are tougher, to keep up with how strong characters have become: they have 20% more health, and give 20% more experience and loot to match the longer fight. This includes Vestara's own high-level monsters, such as the moonsilver, angel and radiant creatures of Albion.
- The same monsters also hit harder with their attacks and spells: 5% more damage for monsters around level 500, rising to 10% for monsters of level 1000 and above.
- Bosses made for level 500 and above have 20% more health and deal 5 to 10% more damage as well; their rewards stay the same. This counts for The Knights of the Fallen Table, The False Ascension, The Silver General, Morshabaal, Arbaziloth, Timira and the bosses of the Dream Courts, Feaster of Souls, the Secret Library, Primal Ordeal, Soul War and Rotten Blood.
- Ferumbras (raid) puts far more pressure on whoever holds him, also when every marked attack is dodged: his staff hits about two thirds harder, his energy strikes twice as hard, and his bolts deal more damage and come faster. Bring a healer or a very well geared knight.
- Ferumbras now and then turns his attention to someone who is not holding him: after a warning, three bolts in a row that can't be dodged and take almost half of their health. He never picks someone who is already badly hurt.
- Zargothrax the Thrice Risen hits harder: his melee, death beam, ground shake, life drain and fire wave all deal half again as much damage. His marked attacks (the red squares) hit as hard as before but come faster.
- Dodging alone no longer beats Zargothrax the Thrice Risen: he drains everyone in the room for the whole fight (2% of maximum health every 4 seconds, 3% once he is at half health, 4% in his last fifth), and he uses his beam, ground shake, life drain and fire wave more often.
- Sorcerer spells from the early levels hit harder: Fire Wave, Energy Beam and Great Fire Wave deal 40% more damage, Energy Wave and Great Energy Beam 30%, Lightning 25%, Rage of the Skies and Hell's Core 20%, Strong Flame Strike and Strong Energy Strike 15%.
- Swords, axes and clubs that were mostly elemental now deal all of their damage as their element: the small physical attack moved into the elemental attack (8 attack + 56 energy became 64 energy), with the same total. This changes 158 weapons, from the gnome sword and falcon weapons up to the sanguine, inferniarch and level 1000 weapons. Their hits no longer lose anything to armour, and deal nothing to a monster immune to the element. Mostly physical weapons, like the fire sword, are unchanged.
- Two-handed melee weapons now roll clearly stronger bonuses than one-handed ones, which they were always meant to: Weapon Attack lines are 50% higher than before, critical damage lines 60% higher and critical chance lines 35% higher. This counts for two-handed swords, axes and clubs and all Monk fist weapons.
- One-handed axes and clubs, and one-handed swords that Nightblades can't use, roll weaker weapon bonuses: Weapon Attack, critical damage and critical chance lines are 20% lower than before. They used to roll the same values as two-handed weapons by mistake. Every one-handed sword or dagger a Nightblade can use keeps its values, also for Knights.
- Bows and crossbows roll stronger bonuses too: Weapon Attack, critical damage and critical chance lines are 30% higher than before. The raise is smaller than for two-handed melee weapons because ammunition already adds a lot of damage.
- The inferniarch greataxe and warhammer (and their rending, draining and siphoning versions), the gilded eldritch warmace, the enchanted staff and the arcane staff are now really two-handed. They roll the stronger two-handed bonuses and Reavers can fight with them, but you can't hold a shield with them any more. If you wear a shield with one, it moves to your backpack (or your inbox) when you log in.
- Weapons you already own change with these new values, up or down, and keep their roll quality, so a perfect line is still perfect.

### Fixed

- Weakened undead demons and Zargothrax the Twice Risen walked sideways: heading east they showed their back, heading north their side. They now face the way they walk.
- Some holes in the floor could not be walked onto, so you never fell through. You now fall to the floor below when you step into them.
- An elemental damage imbuement on a weapon that already deals elemental damage replaced the weapon's own element with a small share of its physical attack, so the hit lost most of its damage. The weapon now keeps its own element; the imbuement does nothing on such a weapon.
- Shield Bounce with a spectral shield and Groundshaker's Seismic Wave counted only a weapon's physical attack, so they were weak with elemental weapons. They now count the elemental attack too.
- Expose Weakness gave nothing to hits from elemental weapons. The elemental part of those hits now gets its 8% bonus.
- Fully elemental weapons, such as the Amber weapons, no longer show a block spark on the monster with every hit, roll the same lowest hit as other weapons, and show 100% converted damage in the character window.
- Ember, Frost, Volt, Venom, Radiance and Umbra gems did nothing on hits from elemental weapons. Their share (10% for a radiant gem) now counts the whole hit and is added to the weapon's own element, so elemental weapons gain as much from these gems as physical ones, including weapons that deal all of their damage as their element. The gems' descriptions now say this.
- The same gems did nothing on Monk attack spells cast with a weapon that has an energy or earth Elemental Bond. Those spells now gain the gems' full share too, in the bond's element.

<!-- /vestara-client:1.15.0 -->

<!-- vestara-client:1.14.0 -->
<!-- source-archive-sha256:02f67b0c06a53cf6ebdd6bbd98e78e546c4cfbb0aeae685305d16469433ec222 -->
<!-- source-content-sha256-v1:57ab6b4692c0fff03c8858688c2b27457ecce515f5605551b158ec2b15b20643 -->
## 1.14.0 — 2026-12-31

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.14.0)

### Added

- New stone: the Chaos Stone. Use it on a piece of equipment to reforge the whole item. It rolls a new rarity, anything from common to mythic whatever the item was before, then a completely new set of affixes for that rarity and new sockets: how many it has and their colours. Gems in the item go back to your backpack. Stars, the forge tier and forged upgrades stay. The window shows all the odds before you confirm, and it costs gold like the other stones.
- Chaos Stones come from the weekly raids only: a 5% chance per win in Ghazbaran's Proving Ground, 7% in Ferumbras, 10% in The Knights of the Fallen Table and 14% in The False Ascension. The raid window lists them. Monsters don't drop them and salvaging never finds one.
- Store: sparring weapons for the training machines, 100 coins each under Consumables \> Exercise Weapons: a sparring sword, axe, club, pair of fists, wand and rod. They never wear out, so one is all you need. On a training machine you strike at the highest attack speed, every 1.2 seconds instead of every 2. They only work on training machines, are bound to your character and are one-handed, so you can hold a shield and train shielding too.
- Sparring wand and sparring rod: every hit on a training machine trains your magic level, as if you had spent 86 mana. You don't have to cast anything.
- Training arrow, bolt and spear: you now shoot at the highest attack speed on a training machine too, every 1.2 seconds instead of every 2. This also goes for the ones you already own.
- Gem shrine, Exaltation Forge, anvils and the depot's gem bank: a search box above the list. For gems, type part of the name, the colour, a grade or a word from what the gem does (a spell or a vocation, for example). At the forge and anvils, type part of an item's name, its rarity, its kind (swords, armors) or what its row says, such as "5 stars" or "forged". The list shows only what matches, and several words narrow it down further.
- Market: My Listings, Listing History and the Auction House each have a search box. Type part of an item's name to see only those rows; several words narrow it down. In the history you can also type a status such as "expired", and in the Auction House a rarity or a seller's name. The Auction House search filters the auctions the list already shows.

### Changed

- Supply Stash and Market: the search box now takes several words in any order ("potion health" finds health potions). In the Supply Stash it also finds items by their category, such as "potions" or "armors".
- Training weapons: trainers and shops now sell them for gold or silver tokens once you are a Friend of their land. Before, you had to be a Champion.
- Weekly raids can now drop more than one piece of gear: you always get one, with a chance at a second, third and even a fourth. In The False Ascension this counts for moonsilver bags. The raid window shows the chances.
- Paladin: the Ricochet talent now says that its bounces don't trigger life or mana leech. Only the first enemy your shot hits does. This is how it already worked; nothing about its strength changed.
- The frozen starlight can no longer be sold to NPCs, so selling all your loot at once never takes this trinket with it.
- Spell Mastery: every choice is now described in a full sentence. Shorthand such as "As today, +8% damage" or "Round2 twice 0.8 s apart" is gone, effects say what they do with their numbers, and Haste shows how many seconds it takes off that spell's cooldown.
- Warlock, Spell Mastery: Shared Drain (Drain Life) and Shared Blood (Blood Siphon) used to heal your minions, which nothing can hurt. They now make your minions deal more damage for 4 seconds after the cast: 3% for Shared Drain, 5% for Shared Blood.
- Warlock, Spell Mastery: Ossuary (Bone Wave) and Grave Claim (Death Grasp) used to give risen minions more health, which did nothing. Ossuary now makes Bone Wave deal 5% more damage for each minion you have, up to 20%. Grave Claim now makes all your minions deal 15% more damage for 6 seconds after a kill with Death Grasp, including the minion that rises from it.
- Warlock, Spell Mastery: with the Blood Oath, Ossuary and Grave Claim now work too. Each kill with the spell heals you, for 2% of your maximum health with Ossuary and 5% with Grave Claim, and the Spell Mastery window shows that text when you have the Blood Oath.
- Warlock, Spell Mastery: more choices about minions now work with the Blood Oath. Legion (Bone Wave, Corpse Explosion, Plague, Death Grasp, Grave Tide) makes your own blood spells and bleeds deal half as much more for the same time. Mass Grave gives Grave Tide 20% more damage while your Bloodlust is half full or more. Offering gives 1 Bloodlust. Whipcrack makes your next blood spell cost half its health.
- Warlock, Spell Mastery, with the Blood Oath: Shared Drain and Shared Blood also heal the closest wounded party member in sight for a quarter of what the spell healed you. Second Coming makes Hemorrhage hit the same enemies again after 1 second with a bleed a quarter as strong. The Spell Mastery window shows these texts when you have the Blood Oath.
- Warlock, Spell Mastery: Pact of Flesh now works with the Blood Oath too. Transfusion gives half as much health again, spread over the next 6 seconds.
- Warlock, Spell Mastery: Pact of Flesh (Blood Pact) now simply halves the health the pact costs while you have at least one minion. It no longer takes health from your minions, which also made Detonate weaker.
- Spellbook: clearer and corrected descriptions for about 40 spells and runes, among them Soul Harvest (it no longer spends Carnage), Tick, Chained Penance (up to 5 enemies), Spiritual Outburst (up to 8), Virtue of Justice, Divine Grenade, Shield Bash and the Vestara runes.
- Spellbook: every Warlock spell now says what its Blood Oath version is called and what it does.
- Talents: several descriptions said an effect was for your party when it protects or heals you too, also without a party. Corrected for Aegis of Light, Oath of Light and Sanctified Ground (Paladin), Spirit of Water (Monk), Heart of the Grove and Primal Avatar (Druid). This is how they already worked.
- Talents: about 50 more descriptions now match what the talent does and state limits they left out, such as Blood Frenzy's health drain, Shield Bounce's mana cost, Deadeye's 6 seconds, the pause between slows of Hamstring and Thunderclap, and Mana Barrier keeping your last quarter of mana. Only the texts changed, not the talents.
- Talents: every spell art of the Paladin, Sorcerer and Druid now makes its spell cost 15% less mana, as the other vocations' spell arts already did. Split Arrow makes the Sharpshooter stance 15% cheaper.
- Talents: spell arts now say that their spell costs 15% less mana (health instead of mana for a Warlock with the Blood Oath). The Knight's Shield Bounce is the one exception: it costs more, and says how much.
- Spell Mastery: Haste now scales with the spell. It takes 20% off the cooldown in steps of 2 seconds, and at least 2 seconds: still 2 seconds off a 4 to 10 second spell, but 4 off a 20 second spell (was 2), 6 off a 30 second spell (was 4) and 12 off a one minute spell (was 6). The option shows the exact number for each spell.
- Druid beast forms: your rod's weapon mastery perks for ice and earth now count for claws and beast moves. Its ice or earth magic level perk (the higher of the two) adds to beast damage, and its ice and earth critical chance and critical damage perks count for every beast hit.
- Druid beast forms: your rod's spell perks also work on the beast moves. Perks on the strike spells count for Beast Strike, perks on Terra Wave, Strong Ice Wave and Heal Friend for Beast Cry, and perks on Eternal Winter, Wrath of Nature, Terra Burst and the Ultimate Strikes for Beast Fury. They keep working on their own spell too, and the weapon mastery window names the beast move in each perk's tooltip.
- Druid beast forms: a rod's cooldown perk also shortens the beast move it counts for, by the same share of the move's cooldown, in steps of 2 seconds and never below 2 seconds. Cobra Rod's perk makes Maul and Lash ready after 2 seconds instead of 4; the upgraded Inferniarch Rods' perk takes 2 seconds off Savage Flurry and Thrash and 6 off Sheltering Canopy.
- Monk: casting Mystic Repulse, Forceful Uppercut or Focus Harmony before you have learned it now tells you which shrine of the Three-Fold Path teaches it, where that shrine is and the level it asks for. Before, it only said "You need to learn this spell first."
- Druid beast forms: your rod's healing perks count for the Grove Guardian's Pollen Burst. Its healing magic level perk raises the heal, and perks on Light Healing work on it as perks on Heal Friend already did. Heals that are a share of your maximum health (Thrash, Ironhide, Deep Roots) are unchanged.
- Wheel of Destiny: casting a spell that a Revelation Perk unlocks before you have it, such as an Avatar spell, Executioner's Throw, Divine Grenade, Ice Burst or Death Toll, now tells you which Revelation Perk in the Wheel of Destiny unlocks it, for example Twin Bursts for Ice Burst and Terra Burst. This goes for every vocation. Before, it said "You need to learn this spell first" or "You cannot cast this spell".

### Fixed

- Training arrow, bolt and spear: every shot that lands on a training machine now trains your distance fighting. Before, the shots of a low-level character were all stopped by the machine's armour, and the training ended after a short while.
- Druid and Paladin: Thornfield's brambles and Sanctified Ground now deal their last tick. Brambles hurt 5 times in their 5 seconds (it was 4), and Sanctified Ground burns and heals 4 times in its 4 seconds (it was usually 3). Gems that make them last longer add a tick for every extra second.
- Paladin: Holy Flash now counts as a Paladin spell for your talents. A cast that lands Brands (Radiance) and Profanes its target, and every tick gets Zealotry, Blood Price and Oathbreaker's low-health bonus and heals you through Spite. This goes for the corrupted curse too. Until now it got none of them.
- Chronomancer: with Epoch, Delayed Time that pays out by itself and kills its monster now leaps to the nearest other monster, as its description says. Before, only payouts the monster survived and collapses leapt.
- Talents window: long talent names such as Command the Dead no longer run past the edge of the panel.
- Zargothrax: the crypt doors behind the Twice Risen now open for everyone who beat him. If you already did, log in and they let you through.
- Zargothrax: the locked door to the crypt is no longer backwards. You need Oscar's key to get in from the stairs, and you can always slip out from the inside.
- The Dream Courts: the dream talisman now charges the ward stones on Okolnir and in Feyrist, and tells you when you already charged a stone.
- The wooden grinder works again: grind green crystal splinters into crystal dust and small enchanted sapphires into sapphire dust.
- The bloodstained crystal gives you a vial of medusa blood whenever you carry none, so you can always make Medusa's Ointment for the Dream Labyrinth.
- Using an item on an object that stands on a snow or grass edge now reaches the object instead of the edge under it.
- Spell Mastery: the Close Quarters shape of Plague (Warlock), Dagger Storm (Nightblade) and Dilation Field (Chronomancer) can now be cast without a target, as it lands around you. Before, the spell still refused to cast until you targeted an enemy.

<!-- /vestara-client:1.14.0 -->

<!-- vestara-client:1.13.0 -->
<!-- source-archive-sha256:9ad0d71472f7ea94e176caf711a5fc14ced06b6b85021652d536f5dd65b36603 -->
<!-- source-content-sha256-v1:9106938a742d95d4bdde10c41d2a3a69ff4f8701a082df84456690d93b02b42f -->
## 1.13.0 — 2026-12-29

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.13.0)

### Added

- Frozen Starlight, the Pits of Inferno reward, is now a 4-star trinket for level 100 and up, and the quest chest gives a Mythic one. It protects against ice, regenerates mana and has an active effect. Starlit Ward: use it on yourself from the trinket slot to take 15% less damage for 8 seconds (2 minute cooldown).
- Already have a Frozen Starlight? It gets its rarity and affixes automatically. If you took the Pits of Inferno reward, one of yours becomes Mythic. Any other copy gets a random rarity, Uncommon or better.
- Gem Shrine: choosing a gem now shows which gems it resonates with and what each pair does, including the new Frost, Volt, Venom, Radiance and Umbra pairs with Hemorrhage, Ricochet Lens and Hexweaver. A pair is gold when you also have the other gem. All other pairs are listed below.
- Spell list: Rend, Maul and Pounce now also explain the spirit beasts, which strike when you cast Beast Strike or Beast Cry outside a beast form.
- Gem nodes: with a pick you can now mine small amethysts (Mining 20), topazes (25), emeralds (30), sapphires (35), rubies (45) and diamonds (60). They are mostly underground, with the most in the Kazordoon mines.
- Rich copper and rich iron veins: they hold 3 more strikes than a normal vein. Look for them around the main cities, most of all near Kazordoon.
- Five new things to mine, in 80 new veins: tin (Mining 5) and coal (10) around the cities and near Kazordoon, platinum (50) in mines, tombs and on the ice islands, mithril (70) near dragons, demons and sea serpents, and adamant (90) in the most dangerous places.
- Five new ingots at the forge: bronze (Crafting 5), steel (18), platinum (50), mithril (70) and adamant (90). These ingots, and every new ore except coal, also come in high quality.
- Mithril pick (Crafting 75, at a forge, made from a master's pick): as forgiving as the master's pick, a fresh vein holds one more strike for you, and it is the only pick that cuts adamant. It cuts deep ore too.
- New recipes for the new metals: faint essence from bronze (Crafting 12), the tier 2 station upgrade kit from steel (35), prism shards from platinum and small gems (60), three radiant essences from mithril (72) and moonsilver essence from adamant (95). The old recipes still work.

### Changed

- Cyclopedia: ores, small gems, ingots and smithed tools now say how you get them, such as "mined from tin ore veins (Mining 5)".
- Soft boots went from 1 to 4 stars, so their affixes roll much higher. Pairs you already own are upgraded too and keep the quality of their rolls. Worn-out pairs follow when Aldo repairs them.
- Soft boots regenerate far more: 20 mana and 10 health per second while worn, up from 2 mana and 0.5 health.
- Frozen Starlight no longer shatters when you use it to wake Yakchal.
- Druid Wheel passives Rejuvenation and Ebb and Flow now react to healing spells and healing runes only. Drinking a potion no longer starts Rejuvenation or readies the stronger damaging spell.
- Druid capstone Primal Avatar: Stampede no longer also Weakens the monsters it roots. Weakening a Rooted monster stays what Pounce does to a monster that was Rooted before the leap.
- Paladin capstone Huntmaster: basic attacks take 1 second off the Arrow Volley cooldown with a bow or crossbow only. With other weapons, which cast the plain Ethereal Barrage, the cooldown is no longer shortened.
- Pits of Inferno, Infernatil's throne: the lever can no longer be pulled through the fire that burns on it. Remove the fire first (Destroy Field rune).
- Ore veins have a new look: each ore has its own rock, and a vein you have worked out shows as a depleted rock until it is rich again for you.
- Heal bot: potions in closed backpacks are now used too, so your potion bag no longer has to be open. The setting is now called "Only use items you carry".
- Heal bot: the window now says that the top entry goes first. Put health potions above mana potions, or a mana potion can be drunk when you needed health.
- Guild levels now need much less Renown, so small guilds can fill in their Guild Charter too. Level 5 takes 2,400 Renown instead of 6,400, level 10 takes 12,150 instead of 32,400, level 20 takes 54,150 instead of 144,400 and level 30 takes 126,150 instead of 336,400.
- Your guild keeps all the Renown it has and moves up to its new level right away. Every extra level is another charter point to spend.

### Fixed

- Troll cave near Kazordoon: an iron vein no longer blocks the tunnel behind the door, so you can reach the rest of the cave again. The vein is now inside the cave.
- Talents window: long talent texts are no longer cut off. The panel on the right now shows the whole description and every rank line, and scrolls when needed, so the recent changes to Paladin and Druid talents such as Huntmaster, Oathbreaker, Feral Frenzy and Primal Avatar can be read in full.
- Spell list: long spell descriptions are no longer cut off on the right; they scroll.
- Druid capstone Primal Avatar: its description now also mentions the frostbite its Swipe leaves.
- Pits of Inferno, Bazir's maze: the goblins that pose as demons are called "Demon" again, as in Tibia. They still fight like goblins, and killing one does not count as a demon for achievements or Academy tasks.
- Spell Mastery: Holy Flash, Inflict Wound, Envenom and the other spells that only leave damage over time no longer also earn experience from other hits of the same element on that monster, such as Smites, the Oathbreaker's second strike and the aftershock of a Maul. Only damage over time counts for them.
- Wheel of Destiny: on a long hunt, Vanguard, Opening Shot and Settle the Score no longer forget the monsters you are fighting right now. Before, after about 400 monsters, a monster already in the fight counted as new once more and a running Settle the Score ended early.
- Reaver Wheel passive Shattered Ward: casting Bone Ward again just as the old ward ran out no longer swallows the old ward's burst.
- Pits of Inferno: when the lava at the entrance returns after five minutes, anyone still standing on the path is moved to the nearest solid ground instead of being left in the lava.
- Pits of Inferno: the floor switch behind the ladder, after the lever that removes the stone, no longer pushes everyone back with "The tile seems to be protected against unwanted intruders". The way on is open again.
- Soft boots keep their rarity and affixes when Aldo repairs them. Before, he handed back a new, plain pair and the roll was lost. If you carry several worn pairs, he repairs the one with the highest rarity first. A pair he repairs while it is on your feet works again at once.
- Heal bot: hiding the spell cooldown bar no longer stops healing. Before, the bot kept trying a spell that was still on cooldown and never reached the heals below it.
- Heal bot: potions react faster. A small hit that needed no potion no longer delays the potion for the next, bigger hit by up to half a second.
- Heal bot: switching profile, changing an entry or receiving potions now works at once, without waiting for your health or mana to change.

<!-- /vestara-client:1.13.0 -->

<!-- vestara-client:1.12.0 -->
<!-- source-archive-sha256:0ee2b8527ff14e971e2abf1cfbb42698375752e9c052ced417f4ef157100442f -->
<!-- source-content-sha256-v1:c9bf4cf310126129b04b6c73ad40fbb5ce5c775654bd4b1c1e7a014cbd4fe561 -->
## 1.12.0 — 2026-12-29

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.12.0)

### Added

- Depot: a gem bank. The new Gems button in the Depot window shows all your gems in one list, a row for each gem and a column for each grade. Filter by colour or by your vocation, and sort by colour, name or amount.
- Gem bank: store every gem from your bags or from your whole depot (inbox included) with one click, or drag gems onto the list. Click a gem to see what it does and take out 1, 10 or all of them.
- Gems in the gem bank take no depot space, and the forge and gem shrines can use them without taking them out. They are kept in your Supply Stash, so gems you stowed there before are already in it. Locked gems and gems from the reward calendar can't be stored.
- Guild window: any member can give gold to the guild bank on the Overview tab, without visiting a banker. Type an amount (250000, 250k or 1.5kk all work) and press Give gold; it comes from your backpack first, then your bank. The tab also shows how much the guild bank holds.
- Gems: 15 new resonances. Hemorrhage, Ricochet Lens and Hexweaver now also pair with Frost, Volt, Venom, Radiance and Umbra, the way they already did with Ember. Set the two gems in the same item. The Sockets tab of the forge lists them all.
- Wound resonances (Hemorrhage + an element gem): your bleeds also deal 20% of their damage as that element. Frostbitten Wounds also slows the monster by 10%, Galvanic Wounds arcs to a monster next to it for half, Festering Wounds deals 25% as earth two seconds later, Cauterised Wounds heals you for 10% of the holy hit, and under Withering Wounds the bleeding monster deals 3% less damage to you.
- Volley resonances (Ricochet Lens + an element gem): ricochet bounces also deal 20% of their damage as ice, energy, earth, holy or death. Cursed resonances (Hexweaver + an element gem): 8% more damage of that element against Hexed targets.
- Wearing several wound resonances, or several volley resonances, adds their shares up to at most 30%, dealt as one extra hit in the element of the biggest share.
- Druid: spirit beasts. Cast Beast Strike or Beast Cry without being in a beast form and a spirit beast strikes your attack target, up to 4 squares away, for 80% of the move. You stay a caster where you stand: no beast body, no spell lock. Beast Fury and Beast Instinct still need a form.
- Spirit beasts pick the move by your target. Beast Strike sends the bear's Maul (the 3x3 around the target) at Frozen or Rooted monsters, the wolf's Rend (the target and the monsters next to it) at monsters you poisoned, and otherwise the beast you last used. While that move recovers, the other beast strikes. Beast Cry is the wolf's Pounce bite, without the leap.
- Spirit beast moves keep their own cooldowns (Rend 2 s, Maul 4 s, Pounce 6 s, shared with the forms) and work with your talents as in a form: Maul Shatters Frozen monsters, Rend tears out your poison, and wounds, Pack Hunter and Ursine Bulwark all count. The spirit bear needs level 55.
- Pits of Inferno: a body now lies by the river, just before the rusty lever. It holds a note that tells you why the lever will not move.

### Changed

- Raids: a defeated raid boss now counts for the whole party in the Bosstiary, also for members who already claimed their reward and came to help, as long as someone in the party still receives the reward. Members who leave the raid get nothing.
- Raids: a defeated raid boss also counts for everyone in the raid on the Task Board, whoever dealt the damage and with or without shared experience.
- Rarity Ascension Sigils succeed more often at every step, most of all on low rarities. Common to uncommon is now 90% (was 50%), uncommon to rare 75% (was 35%), rare to epic 50% (was 25%), epic to legendary 20% (was 10%) and legendary to mythic 10% (was 4%).
- Being paralysed by a monster no longer stops you from acting while you walk. You are still slowed, but you can heal, cast, drink potions and cleanse in the middle of a step instead of having to stand still first. Being paralysed by another player, or by their summon, works as before.
- Clearer gem texts: Thermal Shock (Ember + Frost) now says that it strengthens only the elemental damage your conversion gems add, not your total damage. Ember, Frost, Volt, Venom, Radiance and Umbra now say that they don't work on Crusader Smites, because those are holy and the gems only use physical damage. The effects themselves are unchanged.
- Wheel of Destiny: 26 of the passives on the former spell slices are new. They now build on how each class plays instead of plain health, mana or speed. Your points stay where they are, the Wheel window shows the new texts, and resetting the Wheel is still free (!resetwheel). Numbers below are for one and two filled slices.
- Knight Wheel passives: Vanguard (the first hit each monster lands on you deals 15/30% less damage), Settle the Score (a monster that hits you takes 2/4% more damage from you for 4 seconds), Die Hard (+6/12% healing received below 40% health) and Mercy Stroke (+6/12% basic attack damage against enemies below 30% health). Unshaken stays.
- Paladin Wheel passives: Opening Shot (your first basic attack on each monster deals +20/40% damage), Disengage (+20/40 speed for 3 seconds after a monster next to you hits you) and Hunter's Focus (a kill restores 0.5/1% of maximum mana). Sidestep and Pilgrim's Ward stay.
- Sorcerer Wheel passives: Spell Shield (after 5 seconds without being hit, the next hit deals 10/20% less damage), Kill Rush (+20/40 speed for 4 seconds after a kill) and Overflowing (+2/4% damage while above 80% mana). Vast Mind and Grave Bargain stay.
- Druid Wheel passives: Briar Skin (a monster next to you that hits you takes earth damage, once a second), Rejuvenation (players you heal recover 0.3/0.6% of their maximum health a second for 4 seconds) and Ebb and Flow (after a healing spell your next damaging spell is 3/6% stronger, and the other way round). Wellspring and Shared Breath stay.
- Monk Wheel passives: Steady Rhythm (basic attacks have a 5/10% chance to give 1 Harmony) and Centered (3/6% less damage taken at full Harmony). Inner Calm, Flowing Water and Balanced Body stay.
- Reaver Wheel passives: Slaughter (each Carnage stack gives a further +0.5/1% damage), Shattered Ward (when your bone ward breaks or runs out, monsters next to you take 50/100% of what it absorbed) and Harvest Time (+5/10% basic attack damage for 4 seconds after a kill). Death Feeds and Dread Presence stay.
- Nightblade Wheel passives: Twist the Knife (+5/10% basic attack damage from behind), Counterstrike (after you evade a hit, your next basic attack deals +15/30% damage) and Payoff (popping Marks restores 1/2% of maximum mana per Mark, at most 3 Marks a second). Slip Away stays, and Opportunist is now called Killer Instinct.
- Chronomancer Wheel passives: Stolen Seconds (3/6% less damage taken while Quickened) and Gathered Hours (+0.5/1% damage for each monster holding your delayed time, up to 4). Long Memory, Slowed Wounds and Foresight stay.
- Warlock Wheel passives: Closed Ranks (1/2% less damage taken for each minion within 2 squares, up to 4; with the Blood Oath for every 5 Bloodlust) and Carrion Call (recover 0.3/0.6% of maximum health a second while a corpse is within 3 squares). Dark Reservoir, Unhallowed and Forbidden Power stay.
- Roshamuul: about 50% more monsters on the surface (Frazzlemaws, Guzzlemaws, Silencers, Choking Fears, Retching Horrors and Shock Heads), with the emptiest areas filled first. Three Retching Horrors that took from half an hour to four hours to come back now return at the normal pace.
- Druid beast forms: claws now make monsters bleed. Every claw hit, Rend, Maul and the Primal Avatar's Swipe opens a wound that deals part of the hit again over 4 seconds (Wolf and Primal Avatar 25%, Bear 15%). A monster can carry up to 5 of your wounds at once (was 3, and only Rend caused them).
- Druid talent Pack Hunter: Pounce now lands hard and also hits the monsters next to your prey for 20/35/50% of the bite.
- Druid talent Ursine Bulwark: a Maul now breaks the ground. A second later an aftershock hits the same area for 30/50% of a Maul as earth damage.
- Druid talent Feral Frenzy: your bleeds deal 15/30% more, and your bites are venomous. Pounce, the last bite of a Savage Flurry and Thrash poison what they hit for 20/35% of the hit over 6 seconds.
- Druid capstone Primal Avatar: the great beast now carries every path. Each Swipe hit bleeds and adds 2 Chill, so the third Swipe freezes a monster. Stampede roots what it tramples for 1.5 seconds (bosses are slowed) and poisons it for 30% of the hit.
- Druid beast forms: cold hits now cause frostbite. Every Primal Avatar Swipe hit, and a Winter Wolf's Rend (with the talent Permafrost), deals 20% of the hit again as ice damage over 4 seconds, up to 3 times at once. While a monster is frostbitten its Chill does not fade.
- Druid Earth talents: with Snare, a monster you root now bleeds from the thorns for 4 seconds. With Wrath of the Grove, Overgrowth makes everything it reaches bleed, Rooted enemies take 15/22/30% more from your earth spells, poisons and bleeds (was 10/15/20%, earth spells and poisons only), and your bleeds tick twice as fast on them, like your poisons.
- Druid talent tooltips: the rank lines of Frostbite, Shatter, Permafrost and Ursine Bulwark are shorter. What these talents do has not changed.
- Paladin capstone Huntmaster: Arrow Volley now works with your Archery talents. Its waves use no ammunition (you still need arrows or bolts equipped) and gain Precision and Woodcraft like arrows. A wave that hits your Quarry ricochets at half strength if you have Ricochet, and adds a guaranteed critical hit to its Deadeye mark, up to 5, if you have Deadeye.
- Paladin capstone Huntmaster: every basic attack takes 1 second off Arrow Volley's cooldown, and Long Shot no longer weakens your hits on a Quarry standing next to you.
- Paladin capstone Oathbreaker: the second strike of a basic attack now counts as a corrupted spell. Broken Oath, Blood Price and the capstone's low-health bonus all raise it, and it Profanes what it hits.
- Paladin capstone Oathbreaker: health you pay for spells is no longer simply lost. Your next second strike deals it as extra death damage and heals you for 80% of it (up to 30% of your maximum health, if you strike within 10 seconds). Health paid in the last 8 seconds also counts double as missing health for the low-health bonus and Blood Price, so draining yourself back up no longer switches them off.
- Pits of Inferno, Bazir's seal now works as in Tibia. In the room at the top of the rope maze, pull the lever in the north: it vanishes and a second lever appears in the south. That one opens the teleporter to the Phantasm caves for five minutes. The teleporter is no longer open from the start, and the north lever no longer throws you back to the start of the maze.
- Pits of Inferno: the stone in front of the ladder behind the burning corridor now returns 15 seconds after its lever is pulled, so run. Before, it returned as soon as the first player was up the ladder and shut out everyone behind them.
- Pits of Inferno: the lava path at the entrance (pick on the stone) now lasts five minutes, then the lava and the stone return. Before, the first player of the day opened it for good.
- Pits of Inferno, Bazir's seal: the second lever now appears under the dead orc in the south of the room, as in Tibia. Drag the body aside to reach the lever.
- Pits of Inferno, Infernatil's throne: the lever in the hall is now hidden under a fire, so bring a Destroy Field rune. After the pull the lava stays cool for five minutes; then the lava, the lever and the fire return.

### Fixed

- Hemorrhage and the wound resonances now also work on the bleeds of the Druid's beast forms and thorns. Before, the gems skipped those wounds.
- Spell Mastery: spells that only leave damage over time now earn experience from the kills their ticks help with: Curse, Ignite, Electrify, Envenom, Holy Flash, Inflict Wound, and the Warlock's Hex and Plague (with the Blood Oath too). Before, their damage did not count for the spell, so these spells never gained ranks from fighting.
- Paladin Oathbreaker: the second strike of a basic attack and corrupted Smites now drain life, as the capstone says. Until now they did not.
- Pits of Inferno: the fifteen levers start over 15 minutes after the last one was pulled. Before, a team that gave up halfway left the first levers dead for everyone after them until the server restarted.
- Pits of Inferno: the book with the riddle for the order of the fifteen levers is no longer blank when you take it from the corpse.
- Cyclopedia: the Items tab no longer lists or finds 184 items that do not exist in the game, such as the Stag set, the crypt weapons and a number of soul cores. They were pictures only, with no details to show.
- Decrees: accepting a ruler's daily decree no longer changes the creatures of the weekly decree that ruler offers (and the other way round). A ruler's daily and weekly decree also no longer name the same creature.
- Books from quest chests and corpses are no longer blank when their text was only written on the map, for example the cyclops' complaint and Hengis Wulfson's diary near the Plains of Havoc, and the list of names in the Dreamer's Challenge.
- Wings sit on your character's shoulders again instead of at the waist. This goes for every outfit, on foot and on a mount.

<!-- /vestara-client:1.12.0 -->

<!-- vestara-client:1.11.0 -->
<!-- source-archive-sha256:0ed1d8668e7718b2acd8dc6295164d04078277cf042e89bb2ab4eb682e73b5c9 -->
<!-- source-content-sha256-v1:8717ff964da71f3543dbe7a059695204446a165c0a348f44df6a8b07b217dcbc -->
## 1.11.0 — 2026-12-28

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.11.0)

### Added

- Legendary powers: original Tibia boss equipment from level 220 up now has a power of its own, stronger than the signature of ordinary gear. Weapons strike again, burst, leap to nearby enemies or leave lasting damage, armour softens hits, and other pieces heal you, restore mana, return damage or speed you up. Equipment you already own gets it too, and the tooltip shows it in orange under Legendary.
- Legendary powers, Soul War, Primal and Rotten Blood equipment (level 400 and up): boots make you immune to paralysis, legs to being rooted and helmets to fear, on top of a much stronger power. The Alicorn Headguard, for example, also restores 30% of your health when a hit leaves you below 30%, once every 45 seconds.
- Legendary powers, Moonsilver: the strongest in the game. Every Moonsilver helmet makes you immune to paralysis, being rooted and fear, and restores 40% of your health when a hit leaves you below 30%, once every 40 seconds. Moonsilver weapons strike again, burst, leap to more enemies or finish off weakened ones harder than any other weapon, and Stellar Moonsilver weapons are stronger still.
- Legendary powers, Druid: with legs that make you immune to being rooted you can walk during Deep Roots, but walking away ends it early. Stand still to keep it.
- Guilds: any member can now donate gold for guild Renown, on top of the Renown members earn by playing. 100 Renown costs 1,000,000 gold in a guild of up to 10 members, 2,000,000 up to 20 and 3,000,000 above that. A guild can get up to 2,000 Renown a week this way, starting again on Monday. You find it on the Overview tab of the Guild window, with the price and what is left this week.
- Reputation: the rulers of the cities now give tasks, called decrees. Say "decree" to King Tibianus, Queen Eloise, Emperor Kruzak or one of the nine others for creatures to defeat, chosen for your level. For each faction you can do one daily decree for 100 reputation and one weekly decree for 500, on top of the daily limits. Kills count anywhere.
- Reputation: the Factions section of the Chronicle window has a new Decrees page with your progress. Click a ruler for the way there, or "Where to hunt" for a hunting ground with your creature. If a decree does not suit you, you can swap it the next day, or the next week for a weekly one.
- Reputation: your running decrees are also in the Task Tracker and count up with every kill. Click a finished one for the way to the ruler who gave it. Rulers with a decree for you show a "!", and a "?" when you can hand one in.

### Changed

- Ghazbaran's Proving Ground: it is now clear when you must stack. Everyone gets a message naming the doomed player, a green flag with "STACK HERE!" shows over them, and the spot to stand in is a green circle instead of the red squares that mean step out.
- Ghazbaran's Proving Ground: Legion's Doom now depends on how many of you are alive. If the whole party stacks, each of you loses 40% of your health; before, a party of three lost 67% each. His Rending Strike, Searing Gaze and the constant hellfire damage also pause until 3 seconds after it lands, so you have time to heal.
- Moonrise: it is now clear when Lucifer's false blessing must be shared. Everyone gets a message naming the blessed player, a green flag with "STACK HERE!" shows over them, and a green circle marks where to stand. When he blesses two of you, the message says to split up.
- Moonrise: Lucifer's false blessing now hurts smaller parties less. If all of you stack and at least three are alive, each of you loses at most 40% of your health; before, a party of three lost 70% each. With fewer than four alive he blesses only one of you, and his halo and the constant holy damage pause until 2.5 seconds after it lands.
- Raids: you can now join the queue and enter from any protection zone, even if you were fighting a moment ago. Outside a protection zone you still have to be out of combat. This goes for every member of the party.
- Boss equipment is stronger. Original Tibia gear from level 100 up that only bosses and their reward bags drop now has better armour, skills or magic level, protections and attack, so it is worth more than gear you can find on ordinary monsters. Equipment you already own improves too.
- Boss equipment, level 400 and up: the biggest gains are on helmets, armour and legs from the Primal, Soul War and Rotten Blood bosses, with +2 to their skills or magic level. The Alicorn Headguard, for example, now gives +5 distance fighting, 12 armour and 6% protection from every element.
- Boss equipment: the Reaver, Nightblade, Warlock and Chronomancer versions of these pieces get the same improvements.
- Falcon Knights and Falcon Paladins now have the same mitigation as in Tibia, so they take slightly less damage from every hit.
- Paladin, Oathbreaker: potions and healing spells now heal you 15/20/25% less, down from 30/40/50%. Your death damage still drains twice as much health.
- The asura princesses hit much harder and each fights with her own element, like the True Asuras: The Diamond Blossom with ice, The Blazing Rose with fire and The Lily of Night with death. They also drain mana and slow you, and the first and last drain life. Bring matching protection and stay out of their beams.
- Knight: the biggest blood effects from masteries are gone. Spinning Assault, Exsanguinate and the start of Blood Frenzy now show a ring of steel, and bursting bleeds tear the enemy open without the large splash of blood. Small red wounds stay. Damage is unchanged.
- Spell Mastery, Knight: your physical spells no longer splash blood over the enemies they hit from rank 3 on, and the pool of blood at rank 10 is gone. They now show steel hits that grow with the rank.
- Spell Mastery, Knight: the ground now feels your blows. From rank 7 it cracks under every enemy your physical spells hit (up to 5 per cast), and at rank 10 it breaks open under the first one.
- Spell Mastery, Knight: with an elemental weapon, these hits follow its element. From rank 3 the steel turns to fire, ice, energy, earth, death or holy, and from rank 7 so does the ground: it glows with fire, freezes over, crackles with energy, tears open in shadow or shines with holy light.

### Fixed

- Gear effects that strike again when an enemy is below 30% health now work properly with area spells. Before, only the first enemy the spell hit was checked, so the effect rarely went off.
- The hints for drowning, being drunk and being hungry now name Vestara instead of another server, and their lines no longer break in odd places.
- Bestiary: a creature whose resistances you have not unlocked yet no longer shows those of the creature you looked at before. It now says how many kills unlock them.
- Bestiary: the resistance bars now have the right length. A creature that takes half damage from an element shows a bar half as long as normal; before, it looked much less resistant than it is.
- Falcon Paladins: their bolt attack now deals its full damage. Before, many of the bolts did nothing to you.
- The messages about the end of the free Adventurer's Blessing no longer send you to the Store, which does not sell blessings. They now point to the temple NPCs, and to Henricus in Thais, who sells all five regular blessings at once.
- The asura princesses The Blazing Rose and The Lily of Night can now both be beaten. The Blazing Rose always drops the perfume flacon you need to harm The Lily of Night. Use the perfume just before you step into her portal.
- The three asura princesses now have loot. Before, The Diamond Blossom, The Blazing Rose and The Lily of Night dropped nothing of their own.
- Asura princesses: what you need to harm each one (red armor, silver chimes or the perfume) now counts for the whole fight once you enter with it, so you can switch back to your own gear inside. Your summons can hurt them too, and you are told when you come in unprepared.
- Asura princesses: a portal no longer lets you in while someone else is fighting, and the fight now really ends after the announced ten minutes. The Blazing Rose has 18,000 health instead of 10,000.
- Albion: Boatman Ifor on Gull Rock no longer stands inside the rocks. He now waits on open ground next to where the ferry lands.

<!-- /vestara-client:1.11.0 -->

<!-- vestara-client:1.10.0 -->
<!-- source-archive-sha256:09a01ba28c6b20a703a85ec249c40213cb37b4a59dbecf8d72c4aad8c0ca166a -->
<!-- source-content-sha256-v1:987ed946cddbd211182934802b9f5dd7fef1de8fa904794ed9b64a2aafe66351 -->
## 1.10.0 — 2026-12-28

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.10.0)

### Added

- Dying while you still have the free Adventurer's Blessing now warns you that you will lose it: from level 21 on you are no longer blessed for free.
- You are told when you reach level 21 and the free Adventurer's Blessing ends, and once more after you have lost it, with where to get new blessings.
- Store: blood herbs in nine colours as house decorations, 15 coins each: red, orange, yellow, blue, turquoise, purple, pink, white and black. You find them under Houses \> Decorations. They are ornaments only: shops do not buy them and they do not count as a blood herb for quests.

### Changed

- Store: carpets and floors now arrive in your Store inbox as the rolled-up or unlaid item instead of a furniture package. Put it on the floor of your house and use it to lay it. Packages you already have still work.
- You can now lay a carpet on top of a Store floor: each square of your house holds one floor and one carpet. The carpet always lies on top, whichever you lay first, and you can take it up without touching the floor. You can't lay either over a garden plot.
- Daily tasks on the Task Board now give twice as much banked spell experience: 3,000 instead of 1,500 at level 100, for example. The board's weekly tasks are unchanged.
- Wyrdin's weekly spell task: the spell experience you get now rises with every level, and keeps rising past level 650. It no longer depends on which monster he asks for that week. No level gets less than before; a task you already accepted keeps its reward.
- Wyrdin's weekly spell task no longer asks for monsters that are hard to find: Ancient Scarabs replace Heroes, Dark Torturers replace Ghastly Dragons and Draken Warmasters replace Draken Elites. A Juggernaut week now asks for 250 kills instead of 500. The rewards are the same.
- The Task Board now shows how much spell experience each daily and weekly task gives. You spend it on any spell you like in the Spell Mastery window.
- Chronomancer: Hour Wave, Clock Hand and Time Ripple now all have a 6 second cooldown (Hour Wave had 4, Time Ripple 8), so there is room to use runes between your waves.
- Chronomancer: Time Ripple is now a straight lane in front of you, 3 squares wide and 5 deep, instead of a fan 5 wide and 3 deep. It has a new look: beams of light strike down the lane.
- Chronomancer: Hour Wave is now 4 squares deep instead of 5 and hits about 18% harder. Clock Hand is now 5 squares deep instead of 6. Both have a new look that shows exactly the squares they hit.
- Spell Mastery, Chronomancer: Time Ripple's shape options are now Lane, Long Lane (1 square further) and Expanding (the squares along both sides are hit half a second later for half damage). Your picks are kept.
- Spell Mastery, Chronomancer: Hour Wave's Long Hour now reaches 1 square further instead of 2, and Clock Hand's Striking Twelve counts from the third square.
- Chronomancer masteries: Stillwater Ward (up to 10% less damage taken) moved to the fifth row, so you no longer have to give up Clockwork Precision or Lingering Moment for it. Stolen Moments moved to the second row to make room. Your Chronomancer mastery points are refunded once: open the Masteries window to spend them.

### Fixed

- Tournament carpets and all other carpets and floors now unroll when another rolled-up carpet lies on the same square. Before, two different rolls on one square blocked each other. If you lay a second carpet on a carpet, or a second floor on a floor, you are now told which one to take up first.
- Store: Zaoan Bamboo Tiles 1 to 6 are now six different designs. Only three designs were sold, each of them twice.
- Store: the opulent wooden floor and the opulent floor intarsia are now listed once each. Both were listed twice under different names.
- The rainbow opal, milk tooth and cerulean abyss trinkets now drop with rarity and bonus lines like every other trinket. They always dropped plain, because they were stackable items.
- Those three trinkets no longer stack. Stacks you already have become single trinkets; none are lost.
- Bestiary: the XP Rewards bar and its tooltip now show the experience you really get for each kill goal. They showed half of it. The rewards themselves are unchanged.
- You can throw items through teleports, loot bags included: they land where the teleport leads. A teleport still refuses items that would be lost or stuck, for example when it leads into water, onto a blocked spot, or into or out of a house.
- The rope now pulls items up through every ladder opening. Many wooden trapdoors, stairs and ladder shafts with a ladder below did not work before.
- Chronomancer masteries: Settling Sand now shows its real numbers. 45/50/55% of the damage Borrowed Time holds back never arrives (it said 25/30/35%). Its effect is unchanged.
- Talents window: on a talent whose row is still locked, the line that tells you how many points you still need is no longer cut off. It now shows the points the row needs and how many you have spent.
- The free Adventurer's Blessing now ends at level 21, as its message always said. Level 21 characters were still blessed for free at every login.

<!-- /vestara-client:1.10.0 -->

<!-- vestara-client:1.9.0 -->
<!-- source-archive-sha256:5f18774107d32e924362b5c87044dbccebfaafad9c405f3a20ab600c6ee68431 -->
<!-- source-content-sha256-v1:0fce1e60cc3256dac1c5cfe40edb900fb765dbd6e6b24bcf319413d807ba7138 -->
## 1.9.0 — 2026-12-27

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.9.0)

### Added

- Addon doll: a new rare drop from every boss, raids included. Use it to unlock a random addon you are missing for one of the outfits you own. If there is nothing left it can give you, you keep the doll, and you can trade it or sell it on the Market.
- The addon doll covers addons from ordinary quests, trades and common drops, such as those of the Citizen, Warrior, Pirate and Demon Hunter outfits. Legendary addons such as Ferumbras' hat, very rare boss addons and Store outfits still have to be earned their own way.
- Albion's temple now has a teleport that makes you a citizen of Albion, like the ones in other cities. It works once you have finished The King's Envoy, and Royrin Elver in the embassy still offers citizenship too.
- No Rest for the Wicked can now be played from start to finish. Talk to Fernlor below the academy in Edron, travel to Azzilon and find Lai in the central tower. The quest has its own quest log entry and ends with the Fiend Slayer outfit.
- Azzilon: three team tasks for level 250 and up. Lead hungry slave trolls to freedom, stop the charged imps before they fill the powercollector, and fish energy spheres out of the refinery's pools.
- In the refinery, a higher fishing skill and a better rod raise your chance to catch an energy sphere, from 40% up to 80%. Every sphere you catch also trains your fishing skill a little.
- Azzilon: demonic core essences now have a use. Use them or give them to Lai to become more resistant to the agony in the catacombs, in ten ranks.
- Azzilon: Gralvalon, Malvaroth and Twisterror can be called. Put ten of the right trophies on a sacrificial altar in the catacombs; several players can add to the same ten.
- Bot: Auto Magic Shield on the Tools tab, for Sorcerers, Druids, Chronomancers and Occultists. Switch it on and it casts Magic Shield (utamo vita) for you, never in a protection zone.
- Auto Magic Shield has three ready-made setups. Hunting shields you when a fight starts and again when the shield is gone. Boss fight has it up before the fight and renews it at 40%. Emergency only waits until your health drops to 60%, to save mana.
- You can also tune Auto Magic Shield yourself: at what health it casts, how much mana it always keeps, when it renews the shield, and whether it only works in a fight. A line below the settings tells you in plain words what it will do.
- The doomforge: beat Arbaziloth without killing the Forgemaster and he forges your unfused inferniarch weapon for critical hits, life leech or mana leech. After ten such wins he gives you the key to a chamber where you may take one inferniarch weapon.
- New quest: Primal Ordeal. Talk to Gnomcruiter in the academy in Edron, or go straight to Gnominer in Gnomprona. Eight missions lead you to Magma Bubble, and all of them are in your quest log. At the end Gnominer gives you the Fire-Fighter outfit.
- Primal Ordeal: seven lazy fairies are hiding in Gnomprona. Buy a candy lure from Gnomfurry and use it on them to send them back to work. The candy melts after two hours.
- Primal Ordeal: the four excavation sites in Gnomprona's mines are open, for teams of one to five players of level 250 or higher. Carry charges past raging monsters, cross the burning ground of Firefoot, destroy three magma crystals in the heat, and test an old artifact against lava puddles.
- The gnomes at the excavation sites and at the volcano in Gnomprona now explain what you have to do there.

### Changed

- Fishing log: the hint for a fish you have not caught now names both the time of day and the weather it needs, such as "Bites by day, under overcast skies" for the Edron Halibut. Before, it named only one of the two.
- Boss cooldowns now reset at the daily server save at 10:00. Fight a boss at any time of the day and you can face it again after the next save, instead of waiting 20 hours or, for some bosses, up to 20 days. Bosses with a 2 hour cooldown keep it.
- Bosses that could be fought again after 10 hours, such as the Grimvale, Kilmaresh and Dangerous Depths bosses, now follow the same rule: once per day, free again at the server save.
- Long boss cooldowns you already have are shortened to the next server save the first time you log in.
- Rarity Ascension Sigils, the stones that raise an item's rarity, are easier to find: bosses drop them about two and a half times as often, and the chance in raid rewards is doubled.
- Elite and mythic monsters can now drop Rarity Ascension Sigils too, mythic ones far more often. Until now only bosses did.
- Professor Annatar now fuses 10 alloy reforge gems into a Rarity Ascension Sigil instead of 25. The other two fusing steps still take 25.
- Rewards that held one Rarity Ascension Sigil now hold two: the monthly grand reward, waves 90 and 100 of the Infinity Chalice, and the level 2000 reward in the Adventure Guide.
- Arbaziloth now has his real fight. Energy spheres shield him at 80, 60, 40 and 20% health: lure him into the purple fire, then pull a sphere out of him with a fishing rod. Don't kill his overcharged demons beside him, that heals him.
- Arbaziloth's loot now depends on the Forgemaster. Kill him and Arbaziloth can drop inferniarch weapons and the demon claws. Spare him and Arbaziloth heals completely once, but can drop the inferniarch head gear, the demon skull and the demon in a green box.
- The catacombs below Azzilon now hurt you with agony every 20 seconds, 5% of your health at first. Demonic core essences bring that down to nothing.

### Fixed

- The Exaltation Forge button in the sidebar is gone. It opened the old forge window, which still offered to turn slivers into exalted cores although nothing in it worked anymore. To enhance, salvage and socket gear, use an Exaltation Forge or an anvil in your house.
- Depot window: putting an item into a backpack that is open in the depot no longer throws that backpack out into a side panel and jumps back to the box. The same happened when you took an item out of it or turned its page.
- Depot window: emptying a loot backpack in your inbox now takes you back to the inbox, item counts follow when you drop something on a closed bag in a box, and the search results no longer jump back to the top while you scroll.
- Depot window: on the second and later pages of a box, dropping an item on a bag now puts it in that bag, stacks merge where you drop them, and an item you let go on its own slot stays there. Before, all of these moved the item loose to the first page.
- Depot window: an item dropped between two slots now goes to the nearest one, as in backpacks.
- You can now lock and unlock items in your depot and inbox, so a locked item no longer has to be taken out first before you can stow it.
- Marking a bag as a loot bag now marks the right bag when it is on the second or a later page of a depot box.
- Dario in Ankrahmun now sells the full range of arrows and bolts, from sniper arrows and piercing bolts up to diamond arrows and spectral bolts, plus royal spears and throwing stars. Prices are the same as in the other full ammunition shops.
- Fishing: high-quality shrimp and high-quality bait fish now work as bait and show in the Tackle tab. Before, a perfect catch gave you bait you could not use, so 42 fish that need it, such as the Elfbow Garfish and the Edron Halibut, would not bite on it. When one quality runs out, the other goes on the hook before a worm does.
- Spell Mastery, Front Sweep (exori min) with the Gale Slash talent: picking Backswing no longer halves the slash behind you. Both slashes now keep their full damage and deal 8% more.
- Spell Mastery, Front Sweep (exori min) with the Gale Slash talent: Thrust and Crescent now show their effect on the squares they really hit. Before, they always showed the normal three-square slash.
- Spell Mastery, Fierce Berserk (exori gran) with Spinning Assault: Two spins no longer splits the spin into two weak halves, the second without its bleed. The spin stays whole and deals 8% more. Half-ring and Plus reach now show exactly the squares they hit, and so do the shapes of Exsanguinate.
- Spell Mastery, Groundshaker (exori mas) with Seismic Wave: Round4 now really makes the wave larger and Round2 smaller; before, neither changed it. Travelling, which did nothing, now makes the wave deal 8% more.
- Beam Mastery: the damage beside Great Energy Beam and Great Death Beam now follows your Spell Mastery shape. Before, it landed on the beam itself, so enemies in the beam were hit twice and those beside it not at all.
- Beam Mastery: the first square of every beam is no longer hit twice. The squares to the left and right of it take the side damage instead, as they do along the rest of the beam.
- Spell Mastery, Longer on Great Energy Beam and Great Death Beam: it now adds 2 squares on top of Beam Mastery. Before, it added nothing to the one and made the other a square shorter.
- Spell Mastery, Terra Wave with Thornfield: with Travelling, brambles now grow on the whole wave instead of only the square in front of you.
- Spell Mastery, Mass Spirit Mend: Round4 is now larger than the circle from the Wheel upgrade too. It used to make it smaller.
- Spell Mastery, Reaver: Withering Wave now Withers and counts every enemy its Long Wave and Wide Front shapes hit. In the Reaper form, Half-ring on Eldritch Sweep now hits only its half (it kept the full circle and the bonus damage), and Plus reach deals 8% more.
- Spell Mastery, Nightblade: Blade Fan with Half-ring now leaves Marks on the enemies it hits, also 2 squares away, and none on those behind you. With the Wheel upgrade it also hits only its half; it kept the full circle and the bonus damage.
- Spell Mastery, Chronomancer: Paradox with Round3 now collapses Delayed Time in the whole larger circle, not only in the middle of it.
- Spell Mastery, Warlock: with the Blood Oath, the shapes of Bone Wave, Soul Lash, Void Spike, Grave Tide, Detonate and Corpse Explosion now work too. Before, the blood versions ignored them, though Bone Wall's bonus damage did count.
- Spell Mastery, Warlock: Blood Siphon with Round2 now also heals from the outer enemies, Grave Tide with Round4 also bursts corpses in its outer ring, and Detonate no longer takes over the Round2 choice of Corpse Explosion.
- Spell Mastery: shapes that leave squares out, such as Half-ring, Donut, Fork, Star beam and Bone Wall, no longer show the full spell on squares they do not hit. With Close Quarters, Ethereal Barrage and Divine Barrage no longer throw a missile at your target.
- Spell Mastery, Tempest: your Rage of the Skies choices now count for the storm: damage from ranks, both choice rows, effects and Forms. Any shape makes it deal 8% more, and Thunderhead makes it last 1 second longer and strike each enemy up to 4 times. Tempest now also earns Spell Mastery experience for Rage of the Skies.
- Spell Mastery, Arrow Volley: your Ethereal Barrage choices now count for the volley: damage from ranks, both choice rows, effects and Forms. Any shape makes it deal 8% more, and Rolling Barrage adds a fourth, weaker wave of arrows, which uses 3 more arrows or bolts.
- Spell Mastery, Sanctified Ground: the ground now follows your Divine Caldera shape. Round4 makes it a larger circle, Round2 a small cross that burns 15% harder, and with Donut3 it burns 8% harder.
- Inferniarchs: Brinebrutes, Spellreapers and Hellhunters now use all their attacks instead of barely fighting back, and all six kinds have the resistances and armour they should have.
- Inferniarchs dropped far too little: platinum coins, gems, potions, demonic core essences and mummified demon fingers are now much more common, and items missing from their loot were added.
- Arbaziloth hits with death, energy and life drain as well as in melee, always drops coins, and can drop the inferniarch claws and the demon mengu for monks.
- Azzilon: portals in the castle and the catacombs that did nothing now lead where they should.
- Your chats no longer disappear when you die. After you respawn, Local Chat, the Server Log, your channels and your private conversations are still there with everything that was said. Private channels are the exception: those still close.
- Magma Bubble in Gnomprona: The End of Days now heals and calls lava creatures at half health, as it should. The charged flames they leave behind can be used on the cooled crystals again, so you can finally earn heat shields for the overheated parts of the volcano.
- The crystals in Magma Bubble's volcano now switch between hot and cool during the fight.
- After you defeat Magma Bubble or Timira the Many-Headed, your team is brought out of the room after one minute, so the next team can start. A new team is also no longer told that the boss has already been defeated.
- The Monster: Doctor Marrow now stays protected until all four antennas are destroyed, and at half health he leaves and The Monster breaks free. Before, he could be killed and the fight got stuck.
- Gnomadness no longer stops listening when you answer his question about the hazard level with something other than a number.

<!-- /vestara-client:1.9.0 -->

<!-- vestara-client:1.8.2 -->
<!-- source-archive-sha256:898e15c4533609aac1a1e2289f14b27b42264308436bb6ce782095ec0c3a7327 -->
<!-- source-content-sha256-v1:95c75291716e6d9decf05a63ce25a1146d9f7927fad4dd01802a7cee4f16626d -->
## 1.8.2 — 2026-12-26

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.8.2)

### Changed

- The slime slide above Rathleton no longer picks your hunt by the day of the week. Step on it and a window lists all three: the demons, the golems and the minotaurs. Choose one and slide there, any day.
- Merlin in Albion now sells the strongest potions too: superior, ultimate and both distilled mana potions, ultimate spirit potions and supreme health potions. The Knight of Camelot and Champion discounts apply to them as well.

### Fixed

- A depot box or bag full of rolled gear opens again. With around 80 or more such items in one box, the box refused to open. Your items were always safe.
- Albion: the icy stairs west of the city take you back up, the stone ramps on the hill south-east of the city work both ways, and you can enter the cave in the mountainside just east of there.
- Browse Field, bags and corpses no longer close your other backpacks while there is still room in another side panel. They now open in a panel where they fit.
- With many containers open, Browse Field no longer closes a backpack instead of opening. Browsing a second field also works right away instead of only closing the first one.
- The strip of red roof tiles floating beside the barn east of Thais is gone.
- Superior mana potions are now sold by Topsy and Xodet in Thais, Rachel in Carlin, Shiriel in Ab'Dendriel, Sigurd in Kazordoon, Digger in Venore and Gnomegica in Gnomebase.
- Raffael on the Isle of Destiny now sells health and mana potions and buys back small empty potion flasks.

<!-- /vestara-client:1.8.2 -->

<!-- vestara-client:1.8.1 -->
<!-- source-archive-sha256:3c39ad79e3e13a3fd81c83a618129b4c15d9a7855e0dd9d2c79d5f6b9ba948e2 -->
<!-- source-content-sha256-v1:a809377734fa297b249d1c2c3f77d3cbfd127c53c448b1350866e7139ffbe0cd -->
## 1.8.1 — 2026-12-25

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.8.1)

### Changed

- The Hollow Grove: killing a Blight Seedpod next to Hollowbark now hurts him badly. The fire burst takes 5% of his maximum health and makes him take double damage for 30 seconds (was 15% more damage for 15 seconds).
- The Hollow Grove is now more doable for one or two players: one seedpod sprouts at a time instead of two, with at most two seedpods and one healing Rotting Treeling alive (was four and three).

### Fixed

- Careful Aim (Dexterity perk) no longer makes endless copies of training arrows and bolts, or of any other ammunition you didn't fire. Only the arrow or bolt you actually shot can come back.
- Careful Aim now also works when your stack of arrows or bolts is 100 or larger.
- The PvP button now always shows whether PvP is really on. After logging in it could look off while PvP was still on from last time, so area spells such as Divine Caldera hit other players.
- Diamond arrows and burst arrows now really bounce to nearby enemies, as their description says. Their hits count as ranged attacks instead of spells, so ranged bonuses and Careful Aim work with them too.
- Thorns and other reflected damage no longer give you a skull when another player hit you first. The attacker is now marked as the aggressor.

<!-- /vestara-client:1.8.1 -->

<!-- vestara-client:1.8.0 -->
<!-- source-archive-sha256:700f77d01aa361808d64442b3605d5f8129373f212019dc3f786a2c0af4481e8 -->
<!-- source-content-sha256-v1:a312fd4fc28c8914bba2f2937ea434d0e6653128ef63ec89b738c7dae2524528 -->
## 1.8.0 — 2026-12-24

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.8.0)

### Added

- New spell: Magic Training (exana mana), for every vocation from level 8. It spends a share of your maximum mana and does nothing else, so you can train your magic level without casting something you do not need. Say the share with it, from 1 to 100 percent: exana mana "25 spends a quarter of your mana.
- Bot: a new Tools tab with Auto Eat. Put the food you want to eat in its list and switch it on: when you are about to get hungry it eats the first of those foods you carry, also from a closed backpack. Only food can go in the list.
- Bot: Magic Training timer on the Tools tab. Set how much of your mana to spend (1 to 100 percent) and how often (every 2 to 3,600 seconds), and the bot casts Magic Training for you whenever you have that much mana. It casts that one spell only.

### Changed

- Heal bot: its spell list now takes healing spells only (healing and cure spells, and Heal Friend and its kind with a name). A spell you saved there earlier that is not a healing spell stays in the list, greyed out, and is no longer cast; remove it or change it to a healing spell. Magic Shield is not a healing spell, so the heal bot no longer casts it.
- Late-game monsters are tougher, from about the asuras upward. Ordinary monsters meant for level 250 and above have more health, and the same amount more experience and loot, so a kill takes longer but pays for it: asuras about 12% more than before, cobras, falcons and demons about 23%, and monsters for level 650 and above about 40%. Bosses and Vestara's own monsters are not affected, and nothing changes below level 250.
- The same late-game monsters (level 250 and above) also hit 15% harder with their attacks and spells.
- Raid and dungeon bosses are a real threat outside their mechanics. Every boss from Ironjaw to Lucifer now deals steady, guaranteed damage to whoever holds it: its melee no longer rolls very low, and it adds a hit every second that a shield does not block. A tank in ordinary gear for the raid's level needs a healer; more health and protection make it clearly easier. Do not hold a boss as a mage. Marked attacks are unchanged, and the rare very heavy rolls are gone.
- The Envoy of the Heavens and Lucifer cast their fire wave and moonsilver cone more often, for less damage each.
- Bows have their own strength now: high-end arrows hit almost as hard as the best bolts, and their shots bounce to more enemies. Bolts still hit hardest on a single target; arrows win against groups. Arrow bounces add to your Ricochet mastery and other bounces, up to the usual 5.
- Diamond arrows: attack 70 (was 39) and 2 bounces (was 1). Firestorm, terrastorm, froststorm and thunderstorm arrows: attack 64 (was 45), still 2 bounces. Crystalline arrows: attack 62 (was 55) and they now bounce once. Every bouncing arrow says so when you look at it.
- Bows and crossbows now roll affixes as two-handed weapons, like a knight's two-handers: Weapon Attack lines are twice as high, critical extra damage 60% higher and critical hit chance 35% higher. Bows and crossbows you already own were upgraded and kept their roll quality, so a perfect line is still perfect. Thrown weapons are one-handed and unchanged.
- Melee weapons from level 50 upward hit a little harder, to keep pace with the magic sword, warlord sword and stonecutter axe: +2 attack for level 50 to 149, +3 for level 150 to 299, +4 for level 300 and above, and +5 on moonsilver. This covers swords, axes, clubs and fist weapons; weapons that deal mostly elemental damage gain it on their element. The magic sword, warlord sword, stonecutter axe and magic longsword stay as they are.
- Gardeners and expeditions now train your own skills, as crafting hirelings already did. Each harvest by a gardener gives you half the Farming experience of harvesting that crop yourself, and each ore or plant in an expedition's pack gives you half the Mining or Herbalism experience of gathering it yourself. You get it when the work is added to your storage: on visiting your house, or on collecting the pack.
- Hirelings gain job levels much faster. Level 2 now takes 2 hours of work (was 8), level 3 another 5 (was 19), and level 10 takes 385 hours in total (was 862). Your hirelings keep the work hours they already have, so most of them move up at once. Higher levels work faster and, from level 4, cost a higher wage, as before.
- Hirelings sleep in their beds. A working hireling that rests now lies in its bed, and you see it asleep there, where it used to stand beside the bed. When its rest is over it gets up and walks back to work. While it sleeps you cannot talk to it. Wrapping, moving or restyling the bed, or giving the hireling another bed, wakes it first.
- A raid boss stays on the player holding it when someone else steps just as close; it only turns to a player who is really closer.

### Fixed

- Items whose star rating changed after you found them now get their new rating. Zaoan legs and Zaoan shoes you already own go from 2 to 4 stars with stronger affix lines, blue quivers from 1 to 2, and admiral crossbows from 4 to 3. Every line keeps its roll quality, so a perfect line is still perfect; a line the item can no longer carry becomes another one of the same quality. Items in your depot, inbox and house are included.
- Shields no longer roll the Armor affix. They roll Defense instead, which is added to the shield's own defence value. Armor lines already on your shields have become Defense lines of the same quality, so a perfect Armor line is now a perfect Defense line; your other lines are untouched.

<!-- /vestara-client:1.8.0 -->

<!-- vestara-client:1.7.0 -->
<!-- source-archive-sha256:4ddb83e5e424fdf231219f9bd6739d8a816d45f36671466efa3b949bde111470 -->
<!-- source-content-sha256-v1:51ddee1d1b10dc70d8f80a8b3b326235249208ae4ffd8831a4e5ea0ed255d245 -->
## 1.7.0 — 2026-12-24

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.7.0)

### Added

- Affix stones can be fused into the next rank. Professor Annatar at the Edron Academy, in Edron castle, binds 25 resonance gems into 1 affine exchange gem, 25 affine exchange gems into 1 alloy reforge gem, and 25 alloy reforge gems into 1 rarity ascension sigil. Say "fuse" to him, name the stone you want and how many; he shows the price and asks before anything is taken.
- Professor Annatar has a new look: an elven arcanist with pale golden hair, white robes and gold trim.
- Essences can be upgraded into the next type at the Exaltation Forge and at anvils in houses. Open the new Essences entry at the top of the gear list: 25 faint essence and 25,000 gold make 1 bright essence, 25 bright essence and 100,000 gold make 1 radiant essence, and 25 radiant essence and 500,000 gold make 1 moonsilver essence. You can make several at once, and essences in your supply stash count.
- NPC conversation buttons: when an NPC asks you to choose something (a colour, a town, a reward, a dish), the choices now show as gold answer buttons next to Yes and No, first in the row. 81 NPCs ask such questions.

### Changed

- Magic sword: its weapon mastery track is longer and stronger, as fits a one-time quest reward a tier above the giant sword. It now has 5 rows instead of 3 (the giant sword has 4). Row 3 gains 3% critical hit chance on auto-attacks. New row 4: +2 attack, 12% of your Sword Fighting as spell damage, or 25% critical extra damage on auto-attacks. New row 5: 3% more damage against powerful foes, or 5% critical extra damage. Your earlier picks stay; a mastered sword has more to earn.
- NPC conversation buttons show much more of what an NPC answers to. 94 NPCs gained words that were missing, and 25 that showed no buttons at all now have them, among them Professor Annatar, Rectrix Marmalade, Rom Tiddle, the dice casino and the shops that sell by category.
- NPC conversation buttons: words for what an NPC does (quests, services, its own features) now come before small talk. A word you already asked with a button is dimmed until you log out, so what you have not asked yet stands out.
- NPC conversation buttons: two words that get the same answer from an NPC (mission and quest, offer and wares) are now one button, so the row is shorter and easier to read.
- Spell Mastery: "Spend on this spell" now asks before it spends your banked experience. The question names the spell and how much you have banked; spent experience cannot be taken back or moved to another spell.

### Fixed

- NPC conversation buttons: NPCs with very many words no longer lose the last ones. 28 NPCs were cut off at 60 words, which hid Cipfried's attribute help among others; the list now holds every word.
- NPC conversation buttons: words that only work as an answer to an NPC's question no longer show as normal buttons before the question is asked.
- Forge window: text is no longer cut off. Gem effects, resonance descriptions and an item's lines now wrap onto more lines, the materials at the bottom show their full names, and the window is a little wider. An item's full name shows when you hover it in the list.
- Options: the Mouse controls setting (Classic or Left smart-click) no longer jumps back to Regular every time the client starts, which began with 1.6.0. If you were moved to Regular and your loot click was set to Shift+right-click or Left-click, Classic is switched back on for you once. If you used Classic with the normal right-click loot, pick Classic again under Options, Controls; it now stays.

<!-- /vestara-client:1.7.0 -->

<!-- vestara-client:1.6.0 -->
<!-- source-archive-sha256:cdced480a61ebe0e833260bbb1348429c6d93847a4ced786c8571cbe9635e4f1 -->
<!-- source-content-sha256-v1:e96fb7caaecc0e3161ae5eba94bb7465778a8f638654d680a73687cfb927e103 -->
## 1.6.0 — 2026-12-24

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.6.0)

### Added

- New Depot window. Using a depot locker now opens one window with all twenty depot boxes listed on the left and the open box shown as a large grid on the right, instead of a pile of small bags. You move items by dragging as before, also straight onto a box in the list.
- Depot boxes can be named. Open a box and press Rename; the name is kept for that character.
- Depot search. Type an item's name in the Depot window to see every box, the inbox and the supply stash that holds it, then click a place to go there with the item marked.
- The Depot window shows how many items each box holds, how full your depot is, and how many items wait in your inbox. Inbox, Supply stash and Market have their own buttons.
- Right-click an item in your backpack while the depot is open to store it in the open box, and right-click an item in the depot to take it to your backpack.
- If you prefer the old bags, turn on "Use the classic depot bags" in Options, Controls.
- Holiday events, from Christmas Eve to New Year's Day. On the Christmas weekend and the New Year's weekend every weekend event runs at once: +50% experience, +50% loot, double bestiary kills, 50% faster respawn and the Gatherer's weekend bonuses. On the other days, starting on Christmas Eve, one weekend event runs each day, a new one at every server save. The event calendar on the login screen shows it.
- Albion: Fay'Ruz, a cyan djinn who walked away from the djinn war, has moved into Sir Bedivere's smithy. He buys and sells everything the blue djinns (Nah'Bob, Haroun) and the green djinns (Alesar, Yaman) do, at one counter and at their best prices, with no djinn quest needed. He only trades with those King Arthur vouches for: finish Camelot's Needs first, as for Sir Kay.
- The map now tidies itself every 3 hours: items left lying on the ground are removed, and a bag on the ground goes with what is in it. Everyone is warned 5 minutes, 1 minute and 10 seconds before, so pick up anything you put down to show off. Nothing is ever removed inside houses or in protection zones such as depots and temples, and corpses stay until they decay as usual.
- Loot bags are safe from the map cleanup. Right-click the bag or backpack you drag along on a hunt and choose "Mark or unmark as loot bag" (or put it on the ground, face it and say !lootbag): from then on the cleanup leaves it and everything in it alone, wherever it lies, also after you move or carry it. Looking at the bag shows the mark. Do the same again to take the mark off; only the character that marked it can, so nobody can unmark your bag.
- Loot bags, good to know: the mark only keeps a bag safe from the map cleanup. The daily server restart still clears everything lying on the ground outside houses, so pick your bag up before it, and the mark is not a lock: other players can still open a bag that lies on the ground. A marked bag put inside another bag keeps that bag safe too.
- Raid and dungeon bosses are in the Bosstiary: Munster, King of the Cellar, Ironjaw, Lady Ravenna, Hollowbark, Ghazbaran, the Proving General, the three Knights of the Fallen Table, the Envoy of the Heavens and Lucifer. Bosses of daily raids are Archfoes (5, 20 and 60 kills for the three stars), bosses of weekly raids are Nemeses (1, 3 and 5). They give boss points like any other boss.
- A raid boss counts for the Bosstiary when you receive the raid's reward: once per daily or weekly reset. Runs you join as a helper after claiming your reward do not count. Winning the Knights of the Fallen Table counts for all three knights, and The False Ascension for both the Envoy and Lucifer.

### Changed

- Raid bosses now count as bosses for your spells and masteries, as Ferumbras already did: effects that say they do not work on bosses (most roots and pulls) no longer work on them, and slows and weakening effects that are halved on bosses are halved on them.
- Ferumbras now counts for the Bosstiary once per weekly reset, together with the raid's reward, instead of on every kill. He no longer leaves a boss relic shard in his corpse; the raid sigils in the reward are unchanged.
- Chronomancer: Collapse is now a finisher. On an enemy below 40% of its health, the Delayed Time it collapses lands with 150% more damage instead of 50%, so it is the spell to end a fight with. Above 40% health it works as before.
- Chronomancer: Slow Time now works on a pack. It still hits one target, but that target and every enemy within 1 square of it are slowed, and while slowed they deal 10% less damage (bosses half as much). In Spell Mastery its Twin Slow option became Wide Slow (reaches 2 squares), so pick it again if you had Twin Slow, and One target is now called Long Slow.
- Knight: Blood Frenzy looks like a fighter's rage now instead of a spell. The red smoke is gone: Bloodlust building up spatters blood on you, the Frenzy starts with a stomp and a ring of slashes, and blood runs from you for as long as it lasts. Every frenzied hit cuts a red cross on your enemy, and Rupture and Exsanguinate tear the wounds open in a splash of blood instead of a fountain. Damage is unchanged.
- Chronomancer: Delayed Time no longer goes to waste on monsters that die quickly. The moment the damage stored on a monster is enough to finish it, it lands at once instead of waiting out its 4 seconds, whoever dealt the last hit. This matters most in fast hunts and in parties; long fights and bosses are unchanged.
- A depot box and the inbox now show 96 items per page instead of 32 and 30.
- Chronomancer: Time Ripple is now a wave. It hits a fan in front of you, 5 squares wide next to you and 3 squares deep, instead of the 8 squares around you. Its new words are exevo gran hora hur; the old words (exevo mas hora) still cast it, so your action bar keeps working. Damage, mana and cooldown are unchanged.
- Chronomancer: Paradox now lands on your target, up to 5 squares away, so it reaches the monsters your waves loaded with Delayed Time. With no target in reach it still lands around you.
- Chronomancer: Quickened is much stronger. It now shortens every step by at least 0.05 seconds for 4 seconds at any level and on any ground (before, its bonus was too small to notice at most levels), a monster dying with your Delayed Time on it triggers it too, and a gold shimmer shows when it is on.
- Chronomancer: Temporal Cascade hits about 40% harder. As the Chronomancer's biggest spell, one cast now clearly out-hits any other area spell it has.
- Chronomancer: Rewind now gives back the mana you lost in the last 4 seconds as well as the health (up to 30% of each). In a fight a golden echo that only you see marks where Rewind will take you.
- Chronomancer: Rewind moves you more reliably. If where you stood 4 seconds ago is out of reach, it takes you to the furthest spot since then that is; if a monster stands there, you land next to it; and it tells you when it could only heal.
- Spell Mastery, Chronomancer: Time Ripple's shape options are now Fan, Deep Fan (1 square further) and Expanding (the row beyond the fan), and Undertow pulls toward you. Paradox's "At target" option is replaced by "Around You" (lands around you, and the Delayed Time it collapses pays 10% more); pick it again if you had At target.
- Wheel of Destiny: the ten slices that used to upgrade a spell now give your character a passive bonus instead, such as more maximum health or mana, speed, basic attack damage, a chance to dodge or less damage taken. One filled slice of a pair gives the first stage, both give the second. Open the Wheel and hover a slice to read what yours gives.
- Spell Mastery: the spell upgrades the Wheel of Destiny used to give are now choices in Spell Mastery, called Classic upgrade. The first is a choice at rank 2 and the second at rank 4 of that spell, and you can take either one without the other.
- Characters who already had those Wheel slices filled lose nothing: at your next login each of those spells starts at rank 2 (one slice) or rank 4 (both slices) in Spell Mastery with its Classic upgrades already picked. A message tells you which spells moved. Resetting the Wheel is free with !resetwheel if you want to spend your points differently.
- Revelation spells, vessels, gems and the other Wheel bonuses are unchanged. Monks still learn Mystic Repulse from its Wheel slice.
- Paladin: with Broken Oath or Oathbreaker, the Smite from cashing in a Brand (and its Oath of Light splash) now deals death damage instead of holy, like your corrupted spells. As death damage, Oathbreaker's life drain applies to it too.
- Druid: Winter's Heart's Permafrost no longer gives Chill to monsters just for standing near you. Instead, your ice damage adds 1 extra Chill to the monster it hits, at most once every 2 / 1.5 / 1 seconds for each monster. Reflected damage and damage over time never add it. You still move 10% slower.
- Multi tools (sneaky stabber of eliteness, squeezing gear of girlpower, whacking driller of fate) no longer jam. They work every time you use them.
- The Annihilator: the demon armor, the Sword of Valor (magic sword) and the stonecutter axe from the reward room are now always mythic. They used to be legendary.
- The magic sword (Sword of Valor), the warlord sword and the stonecutter axe each have 5 more attack: 53, 58 and 55.
- The admiral crossbow is now a 3-star item instead of 4, in line with its level of 60.
- Paladin: the Huntmaster's Arrow Volley is much stronger. Each wave now deals 60% / 80% / 100% of an Ethereal Barrage (was 40% / 50% / 60%), and the waves now count as real spell hits: they benefit from your damage bonuses (gear, attributes, skills, Long Shot), can land critical hits and leech, and earn Spell Mastery experience for Ethereal Barrage. Before, the waves ignored all of that.
- Paladin: Arrow Volley now also grows with your distance fighting. Each wave deals 0.2% more per level (+20% at distance fighting 100), on top of the barrage's own damage, and it uses your distance fighting bonus from the skills window instead of the magic level one.
- Pocket Portal: it now remembers where you used it. Use it again and it takes you back to that spot; after that, the next use is a normal trip to your temple (or your house, if it is attuned there) again. Going back has no cooldown and, like every trip, does not work in battle. It cannot remember a spot inside a boss room. Don't want to go back? Say !portalreset and the portal forgets the spot, so its next use is a normal trip.
- Weapon mastery: ten of the new weapons had a mastery tree that offered the same perk over and over. The duellist's rapier, nightstalker dagger, fungus axe, ginkgo axe, raven axe, shell hammer, leafguard greatsword (and its harrowed twin), shadow bow, flamebound recurve and chronomancer's sceptre now have trees with varied perks, like other weapons of their kind and level. Mastery experience is kept; check your perk choices on these weapons.
- Weapon mastery: the new weapons of level 330 and up (42 weapons and their vocation twins, from the oath broadsword to the juggernaut crossbow) have their own mastery trees. They follow the Amber, Soul and Sanguine trees, but no perk is offered twice any more: repeated critical damage and spell perks made way for auto-attack critical damage, skill-based damage, life or mana leech, bonus damage to powerful foes or hit chance. Mastery experience is kept; check your perk choices.
- Weapon mastery: the Moonsilver and Stellar Moonsilver trees no longer offer critical extra damage three times and +1 attack twice. Row 1 now gives +1 skill or magic level (+2 on Stellar) on one-handed weapons, rods and wands, 10% auto-attack critical damage (15% on Stellar) on two-handed weapons and katars, and hit chance on bows. Rows 2, 4 and 5 gained new choices; row 6 still offers 12% critical extra damage. Check your perk choices on these weapons.
- Trainers: you are no longer disconnected for being idle while you attack a Training Machine. When you stop attacking, the usual 15 minutes start from the beginning.
- The magic longsword is stronger and much rarer. Its attack is 61 instead of 55. It is no longer one of the ordinary gear rewards of The Hollow Grove: instead every rewarded win there has a 0.25% chance to give one, to any vocation, and the whole server is told when it happens. Each win without one raises your chance by 0.05%, up to 2%. The raid's loot list shows your current chance.
- Paladin: the older bows and crossbows now have the same attack as the newer ones of their level. Bows: bow, elvish bow and musician's bow have 1 attack; silkweaver bow, shimmer bow and Yol's bow 3; crude umbral bow, warsinger bow and hive bow 4. Crossbows: crossbow 3; modified crossbow, ornate crossbow and triple bolt crossbow 4; arbalest, crude umbral crossbow, ironworker and crystal crossbow 5. Bows and crossbows from level 100 up already matched and are unchanged.
- The new equipment (the weapons, armour, shields and other gear added this month) drops a quarter less often from monsters, so it is worth more when it does. Raid rewards, quest rewards and shop prices are unchanged. The Cyclopedia shows the new chances.

### Fixed

- Chronomancer, Nightblade, Warlock and weapon ultimates only treated bosses with a reward chest as bosses. Every Bosstiary boss now counts, raid bosses included: slows, weakening and withering effects are halved on them, Exposed lasts half as long (at least 4 seconds), and roots do not hold them.
- The Giantslayer gem's boss bonus and the guild charter's Bossbreakers damage bonus now work on every Bosstiary boss, raid bosses included. Before, they only worked on bosses with a reward chest.
- Solo Self Found and Hardcore: you can always pick up what you dropped yourself. Before, your own dropped equipment was refused for good after one failed attempt (too heavy, or no room in the backpack), and an item or bag could be refused because another player had dropped the same kind of item or filled a bag on that spot. Other players still cannot take it or put anything into it.
- Spell Mastery: the spell tome now shows every spell of your vocation. Spells you have not reached the level for yet (such as Exsanguinate before level 200) are shown dimmed with the level you learn them at, so you can read their choices ahead of time.
- Spell Mastery: spells changed by a talent now earn experience for the whole spell. The later parts of Gale Slash, Spinning Assault, Seismic Wave, Sanctified Ground, Arrow Volley, Tempest and Frost Nova used to earn nothing.
- Spell Mastery: the talent spells Meteor Storm, Restless Dead, Blizzard and Overgrowth now earn experience too. It goes to Hell's Core, Death Echo, Eternal Winter and Wrath of Nature.
- Wyrdin's weekly spell task now shows in the Task Tracker with its kill count, and turns green when you can return to him for the reward.
- Hirelings: a hireling no longer says "bed blocked" when nothing is in the way. It happened after furniture near the bed was wrapped or cleared away without being carried, with a bed whose pillow end stands in a corner (standing at the foot end now counts), and in houses where the way to the bed goes by a ladder.
- Farming: the timing bar for watering and harvesting now shows how you did and closes right after you press Space, instead of staying on screen for several seconds.
- Pits of Inferno: the stone by the lava at the entrance can be broken with a pick again, so the lava gives way and you can cross. Using a pick on it used to do nothing.
- Pits of Inferno: the backpack chest in the reward room now gives its four silver rune emblems. It used to hand out an empty backpack.
- Adventure Guide: the route to the Demonwar Crypt now leads to its real way in, the portal deep in the Edron Hero Cave, step by step. It used to send you to a cave south of Edron that has no way into the crypt.
- Chronomancer: the second wave of Temporal Cascade now feeds Delayed Time and counts for your masteries, as its description says. Until now only the first wave did, so the spell dealt less than it should.

<!-- /vestara-client:1.6.0 -->

<!-- vestara-client:1.5.0 -->
<!-- source-archive-sha256:e123ad398199bd1840cd8c6b6a1d9ab9d06e2e18ae0b6a7e79e8ec1f19bcd795 -->
<!-- source-content-sha256-v1:fa169221fe1a7331a7f5e93d9a5c07e358b31415082a324ac6b3b50abf263948 -->
## 1.5.0 — 2026-12-23

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.5.0)

### Added

- Spell Mastery is live: every spell you use now earns its own experience and its own rank, from 1 to 10. Killing monsters with a spell, healing with it and supporting your party all count. Every odd rank makes that spell 1% stronger.
- Spell ranks open choices. At ranks 2, 4, 6 and 8 you pick one option for that spell, such as a lower mana cost, a shorter cooldown, more damage, a different area or an extra effect, and at rank 10 a Form that changes how the spell plays. Changing a pick is free and can be done at any time.
- New Spell Mastery window: click the spark button with your character buttons, or say !mastery. It opens as a spell tome: every spell is a bookmark, the left page shows that spell's ranks and choices, and the right page tells you what an option does. Click an option to read it, double-click to pick it.
- Mastered spells show it: from rank 3 every enemy a spell damages shows a small impact in the spell's element, at rank 7 the impact becomes a shatter, and at rank 10 the first enemy of each cast also gets a nova.
- Wyrdin in the Edron academy gives a weekly spell task: kill a number of monsters that fit your level with your spells. The reward is banked spell experience, which you spend on any spell you like in the Spell Mastery window.
- Quests and task board tasks now also give banked spell experience, more at higher levels, so hunting is not the only way to rank up your spells.
- The website has a Spell Mastery guide, with the ranks, the experience needed and the choices explained.
- Skinning without the minigame: with a hunter's knife or a master skinner's knife in your backpack, corpses near you are skinned by themselves while you hunt. You can turn this off in the Professions window, on the Skinning tab.
- The hunter's knife has a 10% chance and the master skinner's knife a 20% chance to cut a high-quality hide without the minigame, whether it skins by itself or you use it with "work steadily" on. The obsidian knife and the skinning knife work as before.
- New in the Store: four elf outfits, the Elven Wayfarer, Elven Arcanist, Elven Bladeguard and Elven Scout. You choose the colours of the hair, clothes, trim and boots yourself. 600 Tibia Coins each.
- New in the Store: seven dwarf outfits, the Dwarven Townsman, Elder, Electromancer, Miner, Crossbowman, Stonecarrier and Warrior, also in your own colours. 600 Tibia Coins each. The elf and dwarf outfits look the same for every character and have no addons.

### Changed

- Knights can now get two-handed swords, axes and clubs from every raid that rewards a piece of gear, next to the one-handed weapons and shields. Examples are the umbral slayer, warlord sword and magic longsword from The Hollow Grove, and the falcon longsword from Ferumbras. Most of these were only offered to Reavers.
- The level 20 weapon choice in the Adventure Guide now also offers Knights two two-handed weapons: the two handed sword and the twin hooks.
- Ore veins are far more common: more than twice as many across the world, and over four times as many in and around Kazordoon, most of them near dwarves.
- Items your Hirelings craft now give you half of the recipe's Cooking or Crafting experience, five times as much as before.
- Hirelings level up faster: every job level takes about a quarter less work. Hirelings you already have keep their work time, so some will go up a level straight away. Higher levels also ask higher wages, as before.
- Town notice boards, guild messages and town crier news now only tell of players' deeds. Deeds of staff characters are no longer shown there.
- Gamemasters can now check that someone is at the keyboard: you may get a small window with a simple sum to answer within two minutes. They can also mute a character that spams or insults for a set time; a mute now lasts through a logout.
- Mining, Herbalism, Skinning, Cooking, Crafting and Farming level up one and a half times as fast: every level needs a third less experience. The experience you already have counts, so your levels may be higher than before.
- You can now craft up to 100 items in one go at a station, instead of 20. The Max button goes up to 100 as well.
- If you were given an elf outfit (Elf, Elf Arcanist, Elf Guard or Elf Scout), it is now the recolourable version with its new name: Elven Wayfarer, Elven Arcanist, Elven Bladeguard or Elven Scout. You get it by itself the next time you log in.

### Fixed

- Updates are much smaller and faster: the Launcher now downloads only the files that really changed, usually a few megabytes, instead of the whole client of about 1 GB at every update.
- The game itself is about half the size: old files the game no longer used are gone. A first install downloads about 500 MB instead of 1 GB, and your next update frees about 500 MB on your disk.
- Hirelings: a gardener without plots in its care no longer just says "no plots to tend". It now says that no plots were handed to it and how to do that (use a hoe on an empty plot and choose Tend), or that it only waters your own plots.
- Monk: Chi Burst, Tidal Palm, Overflow, the start of Tiger's Fury and the Spirit of Water shield and aura now show a visual effect. They had none before.
- The Paladin's Arrow Volley (Huntmaster talent) and the Careful Aim perk now work with ammunition in a quiver. Before, the volley was not cast at all and Careful Aim never gave an arrow or bolt back.
- Daily tasks: going to the Adventurers' Guild and back no longer swaps your three offered tasks for new ones. In the guild you are now also offered tasks for your own level instead of Rookgaard tasks. To get other offers, use a reroll token.

<!-- /vestara-client:1.5.0 -->

<!-- vestara-client:1.4.0 -->
<!-- source-archive-sha256:22d4df1f6fc7b5e7b06d9ab04dd022df91d9c26b7b98453a2d2103a825f2a197 -->
<!-- source-content-sha256-v1:a0d77da36c489adfb21c59e55e8ae232f4445952852409615fa1abbf4fce011f -->
## 1.4.0 — 2026-12-22

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.4.0)

### Added

- Your party members now show on the minimap and the world map, wherever they are: a gold dot for the leader and blue dots for the others. Hover over a dot for the name; the world map also writes it beside the dot. A faded arrow means the member is on a higher or lower floor.
- New option "Party members on the minimap" on the HUD options page, under "On the map", turns the party markers off. It is on by default.
- Four new distance fighting rings for Paladins, who had far fewer rings than other vocations: the fletcher's ring (level 90, +1 distance), hawkeye ring (level 160, +2), swiftwing ring (level 240, +3) and dawnstar ring (level 340, +3). Each has its own playstyle and signature effect.
- The new rings drop from monsters such as the Giant Spider and Necromancer (fletcher's), Behemoth and Werebear (hawkeye), Medusa and Elder Wyrm (swiftwing), and Sphinx and Silvered Cherub (dawnstar), and can be raid rewards. Nightblades get their own shadowed versions with sword fighting instead.
- Four new fist fighting rings for Monks: the prayer band (level 90, +1 fist fighting), tiger claw ring (level 160, +2), peony ring (level 240, +3) and thunderpalm ring (level 340, +3). Each has its own playstyle and signature effect.
- The new Monk rings drop from monsters such as the Giant Spider and Necromancer (prayer band), Behemoth and Werebear (tiger claw), Medusa and Draken Warmaster (peony), and Sphinx and Grim Reaper (thunderpalm), and can be raid rewards.
- Website: a new talent guide under Guides. It explains how talent points, rows and capstones work, and has a page for each of the nine vocations with its paths and every talent, rank by rank.
- Website: a new guide to Elite and Mythic monsters under Guides. It explains how to read them, what each of the 18 traits does and how to fight it, how strong they get, and what they drop.
- Albion: 54 more houses. The upper floors of Lantern Row, Weaver's Row, Tallow Row, Market Lane, Wallside and Riverside now have homes of their own, and the two large harbour buildings can be bought too.
- Sir Gawain's hunts are in the quest log, each with its kill count. Put a hunt in the quest tracker and it counts along with every kill, and tells you when to report back to him.

### Changed

- Basic attacks with melee weapons, fists, bows, crossbows and thrown weapons now hit more evenly, for every vocation. Each hit lands within 50% of your average hit, so the tiny hits are gone and the very highest hits are lower. Your average damage stays the same. For example, hits of 35 to 1355 become about 345 to 1045.
- Wands and rods already hit this evenly, so they do not change, and neither do spells and runes.
- Zaoan legs and Zaoan shoes now have 4 stars (were 2), like the Zaoan armor and helmet, so their affixes can roll higher.
- The cobra stiletto, lionheart dirk and inferniarch shiv have a little more attack: 52 on the stiletto (was 50), 8 plus 44 elemental on the other two (was 7 plus 42).
- Sir Percival in Camelot now gives Sir Gawain's knights the same discount as Merlin, on ammunition: a Knight of Camelot gets 5% of the price of arrows, bolts, spears and other throwing weapons back, a Champion of Camelot 10%. It is paid to your bank right after each purchase. Bows, crossbows and quivers keep their normal price.
- Website: new passwords can be at most 40 characters and use only plain keyboard characters (no accents or emoji), so they always work in the game client too. Your current password keeps working.
- Warlock minions now also grow stronger with Arcane Magic: each point gives them a quarter of the damage a point of Intelligence does. Warlocks see the bonus in the Arcane Magic tooltip of the attribute window.
- The fish buyer now pays only for salmon, northern pike and shrimp you caught yourself, not for ones bought from shops or looted.
- "Work steadily" now stops when a node is worked out for you, instead of giving one more every 15 seconds for ever.
- Every member of a guild can now send their expedition Hireling from their guildhall's Expedition Lodge without being a housemate there. The trip uses one of the guildhall's places.
- Six shop houses in Carlin and Thais (Harbour Lane and Farm Lane) that allowed no beds now allow one.
- The Black Keep: Lady Ravenna is harder to tank. Her Black Blade now takes 12% of the tank's health every 2 seconds (was 7% every 3 seconds), and her melee hits are stronger.
- The Black Keep: when Lady Ravenna orders "Kneel, or fall", everyone standing more than 4 tiles away is dragged to 4 tiles from her, inside the marked area. You then have 4 seconds to kneel next to her or run back out, so waiting at the edge of the hall no longer works.
- The Legion gem costs less summon damage: 5 points less at every grade, from 20% on a chipped gem down to 10% on a radiant one (was 25% to 15%). It still gives one more minion slot.
- Demon Helmet Quest: the steel boots, demon helmet and demon shield from the reward chests are now always Mythic (were always Legendary). Rewards you already collected stay as they are.
- Paladin: ricochets now trigger your Brands. When a bounce hits an enemy you Branded (Radiance talent), it sets off the Smite, for the same share of the bounce's damage as a basic attack gets: 15%, 25% or 35% by rank.
- Albion: Sir Bors now sells his ropes, shovels and backpacks from behind the counter of the shop on the temple square, instead of standing in the street by the harbour.
- Druid Grove Guardian: Pollen Burst now counts as a healing spell. Your Sap and Deep Roots bonuses now raise what it heals on your party, like your other heals, and so does anything else that strengthens healing spells.

### Fixed

- Skills window: Protection under Quest Bonuses now shows as a plus, such as +1%, instead of -1%, which looked like a penalty. It always lowered the damage you take, and still does by the same amount.
- Fixed a random client crash that could happen when you teleport, log in, change floors or walk, while the game clears the parts of the map you left behind.
- Solo Self Found and Hardcore characters could still trade with other players and pick up items others had left for them. Both are now refused, as the modes always promised.
- Solo Self Found and Hardcore characters can no longer hand items over in other ways: nobody else can pick up what they put down, including gold, potions and ammunition, or take anything from their house. They can no longer put things into other players' bags, corpses or houses.
- Solo Self Found and Hardcore characters now really gain no experience in a party with characters of other modes, outside raids. Before, this rule did not work.
- A trade is now cancelled when an offered item's affixes, tier or gems change before both players have accepted.
- Emptied Infinity Chalice loot backpacks disappear from your depot mail again, and nothing can be put into them.
- The training arrow, training bolt and training spear from the store can now be moved out of the store inbox, so they fit in a quiver, a hand or your backpack. They stay bound to the character that bought them and cannot be traded. Ones you already own are unlocked the next time you log in, as long as they are in your store inbox.
- Merlin's discount for Sir Gawain's knights is now worked out from the price of what you buy. Change that fell on the floor because your backpack was full no longer counts as spent, which could give far too much gold back.
- A backstab with the Nightblade's offhand dagger now gets the extra critical damage of a backstab. Before, only the main hand did.
- Dying in a raid still costs experience, but the items your body held are no longer stuck in the arena: they are sent to your depot mail, and you are told so.
- The buttons in the side panel no longer all stay faded, as if pressed, after a window such as the Market has locked the screen. The same goes for drop-down lists and some checkboxes. Only the buttons of windows you have open are highlighted.
- Weapon proficiency's Life and Mana Gain on Hit no longer trigger on damage over time, such as bleeds, poison and burning, or on thorns and other extra hits from talents, items and gems.
- The level 20 Adventure Guide reward can always be claimed: anything too heavy to carry goes to your store inbox, arrows and bolts come as one stack, and the choice window tells you when a claim did not go through.
- Rows in Options \> Interface \> Control Buttons no longer lose their striped background after you hover over them.
- The Level and Voc. filters in the Cyclopedia's Items tab and in the Market work again: Voc. now hides gear your vocation cannot use (it hid nothing before), and Level now checks the required level of about twice as many items.
- Cities you had already visited but that never counted for your diaries or journal now count: walk into the city again and it is credited (for example "Discover every city of the land").
- Beds in houses now count as one bed, not as two halves: you can unwrap the second half of a bed next to the first one even in a house that allows only one bed, and pushing a bed half around the house no longer uses up your bed limit.
- Expeditions: the sea serpent grounds and the Kha'zeel mountains can now be chosen for a Hireling's expedition. A gathering region now also counts as reached as soon as you walk into it, and finding the Ghostlands, the Ice Islands or the Darashia and Ankrahmun deserts counts for their regions too.
- Paying a paused expedition lodge's upkeep by using it now opens its expeditions straight away, instead of still showing the lodge as paused for a moment.
- Beds: the second half of a bed now fits even if you turned the first half, and a bed kit can no longer be unwrapped inside a box. The Verdant, Flower, Knightly, Kraken, Grandiose and Sleeping Mat beds no longer get stuck looking slept in, turn into the wrong item or refuse to pair, and you can sleep in the Sleeping Mat again.
- Hirelings: a bed that was pushed while a hireling had it reserved is freed properly, hirelings notice furniture you wrap or unwrap straight away, and wages are charged correctly even when you check on your hirelings very often.
- Hirelings: a hireling whose owner moves out is no longer paid as working without a bed or station, and a hireling sent back to its lamp during an expedition stays away until the trip ends. You can still collect its pack, even without a house.
- Expeditions window: Send only lights up while you stand in your hireling's house, the "Expedition places" tile shows your lodge's real places, a lodge with unpaid upkeep says it is paused instead of missing, and trip lengths are no longer wrongly marked "better lodge".
- Garden: pressing Esc in a garden window now always cancels. It no longer digs up your crop, fills in your plot or picks an option. When a house changes owner, plants the old owner cleared now grow back without undoing the new owner's own clearing.
- Portal nexus: if a destination is blocked, the trip is refused and no gold is taken. Esc on the Pocket Portal's "Attune?" question now answers No, and a failed trip shows its reason even with the Homestead window closed.
- Furniture vendors: the 80-gold oven kit gives a plain oven again. The Kitchen station is now its own line at 15,000 gold.
- The compost bin now turns properly instead of becoming a forge.
- Housemates whose notice ran out lose their house rights straight away, and all housemates lose them when the house changes owner.
- Fishing: dropping your bait during a reel now loses the fish. A trophy fish can be mounted only once, and weighed fish no longer stack with plain ones and lose their weight. Contest rewards that fail to arrive are given later instead of being lost.
- A disbanded guild's storage now goes to its current leader, not a former one. Amounts typed in the two guild storage lists no longer copy each other.
- Local chat no longer appears in your guild's chat tab. While the guild tab was open, everything said, whispered or yelled near you landed there instead of in Local Chat.
- Albion: the stairs at the western end of the bridge out of the city work again, so you can walk between the bridge and the plains in both directions.
- Albion: twelve houses had doors that nobody could open, not even the owner. Seven of them could not be entered at all. All those doors now work.
- Albion: farmsteads can be looked up and bought at their garden gate, and the upstairs rooms of Farmsteads 3, 5 and 11 now belong to the house. The rent of those three goes up to 300,000 gold with their new size.
- Albion: the teleport to the trainers no longer stands in front of the spectral statue that The Circle's quest needs. It is now in the alcove at the south end of the temple chapel.
- Druid beast forms: the cooldown of a beast move now shows on its own spell button. It used to appear on an unrelated spell.

<!-- /vestara-client:1.4.0 -->

<!-- vestara-client:1.3.0 -->
<!-- source-archive-sha256:3afc54e221c093bb4ec4ecde54f656821e54e82739d6da19ebc449dac2c23fd7 -->
<!-- source-content-sha256-v1:d59e1f47720cb3fc3f3bf524e143d224c328869e7b4db2ffe51426a231204de4 -->
## 1.3.0 — 2026-12-21

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.3.0)

### Added

- You can now buy a house from anywhere: open the Cyclopedia's Houses tab, pick a house that is for sale and press Purchase. The price and the rules are the same as at the door, and buying at the door still works. Guild leaders can buy a guildhall this way too, paid from the guild bank.
- Knight: new spell Exsanguinate (exori gran kor) at level 200. It hits everything around you, harder the higher your weapon skill, then bursts your bleeds on those enemies: the bleeds end and deal the damage they had left at once. 400 mana, 12 second cooldown.
- Knight: Blood Frenzy turns Exsanguinate into a big bleed spender. Burst bleeds deal 140%, 170% or 200% of the damage they had left (by rank), and every bleed you spend fills Bloodlust.
- Gardens for every house: the garden grass that furniture sellers offer (500 gold) is now real ground. Unwrap it on a free floor square in your house and that square becomes part of your garden, where you can dig plots, place garden decorations and let hireling gardeners work.
- Changed your mind? Use a garden mattock on garden grass you laid to take it up: you get the grass back and the old floor returns. Fill in the plot or wrap up the decoration on it first. Laid grass stays with the house if it gets a new owner.

### Changed

- Masteries are now called Talents: the button, the window, your talent points and every text about them. Only the name changed. Your tree, your points and your choices are exactly as you left them. Weapon Proficiency and creature mastery keep their names.
- Knight: bleeds are much easier to stack. They last 6 seconds instead of 4, and every new bleed restarts the others on that target. Lacerate, Bloodletting, Spinning Assault and Blood Burst bleed for half as much again in total, so each tick is about as strong as before.
- Knight: the burst at the end of Blood Frenzy now deals 60% of the damage your bleeds had left (was 150%). More bleed is left on your targets now, so it hits about as hard as before.
- Infinity Chalice: the rewarded run is now daily instead of weekly, and solo and party runs count separately. Every day you can do one rewarded run alone and one rewarded run with a party, in either order. Both come back at the daily server save. More runs that day are still practice runs.
- The Dungeons & Raids window shows for the Infinity Chalice whether your solo reward and your party reward are still ready today.
- House exercise dummies (Demon, Ferumbras and Monk) now train 20% faster than public dummies, up from 10%.
- Grass and Flowery Grass from the Store now count as garden too, on any floor in your house. Roll them out, then dig plots and place garden decorations on them. Plots there show as neat beds with the grass or flowers around them. Garden grass bought before this update works the same way.
- Your Store grass stays yours: it is never used up by a plot. To roll it up or move it, fill in the plot on it first.

### Fixed

- House exercise dummies now give their bonus to every skill. Before, only magic level got it: sword, axe, club, distance, fist and shielding trained no faster than on a public dummy.
- Paladin: Ricochet no longer bounces to your own or other players' summons. It only bounces to enemies.
- Warlock: a minion sacrificed with Detonate now runs straight to your target, also around walls and corners. It sometimes ran the wrong way, jittered back and forth or burst far from the target.
- Warlock: Detonate's minion now only explodes once it reaches your target. If the target dies first, it explodes where the target stood. If it can't get there, it returns to your army unharmed, and if none of your minions has a way to the target when you cast, the spell costs nothing. A minion that is stuck no longer holds up the others.
- Sorcerer: Restless Dead spirits now go around walls and corners to their target instead of flying through them, and only explode once they reach it. Enemies they have no way to are skipped. A spirit that can't catch its target fades away.
- Homestead window: the Garden Squares tooltip now says how hireling gardeners really work. They only grow crops on plots you hand to them: use the hoe on an empty plot and choose Tend.
- Homestead window: Garden Squares no longer counts grass and earth hidden under the walls of your house, so the number shows squares you can really use. Some houses showed dozens too many.
- Garden tools no longer destroy Flowery Grass, Flowery Carpets, stone tiles or the Sylvan Sapling Carpet laid in a garden. A garden hoe, scythe or mattock could clear them as if they were wild plants or stones.

<!-- /vestara-client:1.3.0 -->

<!-- vestara-client:1.2.0 -->
<!-- source-archive-sha256:20c4ea081ae0d08a54e3c525b1b9c38af7f723e4a199431d6a638a09600ae06c -->
<!-- source-content-sha256-v1:497d2513480b682d5e5ef145f41eb1715dd271ea59bebff3661b692c58bfa35c -->
## 1.2.0 — 2026-12-21

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.2.0)

### Added

- New quest line in Thais: The Old Master's Tally. Master Eon Dung, a veteran warrior in the front hall of the temple, rewards you the first time you win each raid: The Ironjaw Feast, The Black Keep, The Hollow Grove, Ghazbaran's Proving Ground, Ashes of Ferumbras, The Knights of the Fallen Table and The False Ascension. Your quest log shows which raids you have won and which are left.
- Every first raid win Master Eon Dung pays for gives a large amount of experience (250,000 for Ironjaw, up to 128 million for The False Ascension) and a small bonus that stays with you for good. Win all seven for 2% more maximum health, 1% more maximum mana, 3% more damage and 2% less damage taken. The Skills window lists them under Quest Bonuses.
- Raids you already won before this update count too: talk to Master Eon Dung, agree to join his tally and ask for your reward.
- Houses are now bought at their door. Look at the door of a house nobody owns and a small window shows its size, rent and price with a Purchase button. If you cannot buy it, the window says why. Look at an owned house to see its owner in the same window.
- The price of a house is 1,000 gold per square metre plus the first rent. The Houses tab of the Cyclopedia lists the price of every house that is for sale.
- Bot: every spell and item in the Self Healer now has an Edit button (or double-click the line). Its values go back into the fields, and Save changes it in place, so you no longer have to delete it and make it again. Cancel leaves it as it was.
- Cyclopedia, Items: when many creatures drop an item, click "View more" under the list to see the rest of them.
- Skills window: hover a skill to see the bonus your skill level gives you, and at which level the next one comes. Weapon skills add damage to your weapon hits, magic level adds spell damage, shielding gives a chance to block a hit completely, and fishing makes reeling and hooking easier.

### Changed

- Forge: every tier on a wand or rod now gives +1 magic level and +2 damage on the wand's own attacks, on top of its affixes. Wands and rods you already forged get it at once. The item's details and the forge window show it.
- Cyclopedia, Items: "Dropped by" now lists ordinary creatures first and bosses after them. Before, bosses with their high drop chances filled the list and hid the creatures you can hunt.
- House auctions are gone: there is no more bidding or waiting. If you had a running bid, all of its gold is returned to your bank with this update.
- Guildhalls are bought by the guild leader and paid from the guild bank: the price, the first rent and every later rent. Every member can help pay by saying "guild deposit" and an amount to a banker. The guild log shows each payment for the hall.
- Fishing outside the named waters now gives the common and uncommon fish of the nearest named water only. Before, fish from far away could bite too, such as a Thaian Mackerel in Edron. Rare fish still bite only in their own named water.
- Item details: the large Armor number at the top now includes the item's Armor affix, the way Attack already does on weapons. A helmet with 8 armor and +3 Armor shows 11.
- Cooking: when a dish fails, the message now says that you are left with overcooked noodles.

### Fixed

- Adventure Guide: the level 40 goal about the Exaltation Forge described the old way of fusing two items, and its button opened the old window. It now explains how to salvage spare gear for essences and use them to raise your item's tier, and where to find the forge.
- Bot: a wrong or missing value in the Self Healer no longer empties the fields you had already filled in.
- Bot: "Reset Current Profile" in the Self Healer now shows the emptied profile straight away, and healing with an item at an exact health value ("Current Health", "Equal To") works.
- Holding a walking key at some stairs, ramps and stacked items could disconnect you, most often with a high frame rate. You can now hold the key without being disconnected, and walking there is as fast as before. The on-screen joystick had the same problem and is fixed too.
- A short pause of the server or a hiccup in your connection could disconnect you right afterwards, because everything you did in the meantime arrived at once. That no longer counts against you.
- The client could close suddenly without any error message or crash report, at any moment and seemingly at random. This happened when something small went wrong in the background, such as a window or script asking for something that was not there. Such a mistake is now only written to the log and the game keeps running.
- After the client crashed or was closed by force during its very first session, it could refuse to start again. It now always starts.
- A character that was dead when the server stalled for a moment could no longer log in: every attempt said "You are already logged in." until the next server restart. Logging in now takes the character over as it should.
- Equipment added to a corpse by the Collection Log's bad luck protection (for example a dragon shield), and a nemesis' extra Collection Log drops, came without a rarity. They now roll one like any other drop.
- Wheel of Destiny: hovering a perk with a word like "Divine" in its name (for example Augmented Divine Caldera) showed a winged item frame with cut-off text and colour codes. It now shows a normal, readable tooltip.

<!-- /vestara-client:1.2.0 -->

<!-- vestara-client:1.1.0 -->
<!-- source-archive-sha256:8d55a4287794a9b47b3f88f1381584ff01a08a0017ff8e9fecc4f123848f0dca -->
<!-- source-content-sha256-v1:cbbcc48c2750aec1e7b5aafd231d313f37274a75cb6c753b75051bbb5df1a139 -->
## 1.1.0 — 2026-12-21

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.1.0)

### Added

- New foes in the Hero Fortress north of Edron: Footmen, Guardsmen, Hero Scouts and Black Knightesses, and more rarely Royal Heroes and Royal Heroines. They stand among the squires, renegade knights, grandmasters and heroes there, are about as strong as those, and each has a bestiary entry.
- Each of the new foes fights in its own way: Footmen and Guardsmen thrust, bash with the shield and throw spears, Hero Scouts shoot volleys, poisoned arrows and shots that slow you, the Black Knightess throws dark lances and shouts you to a crawl, and the Royal Hero and Heroine strike with holy light.
- The new foes drop their own materials: footman's chain helmet, guardsman's plate armor and plate shield, black knightess helmet, hero's broken bow, royal hero helmet and royal hero shoulderplate. Yasir and Sir Kay in Albion buy them.
- The Black Knight can now drop a black knight helmet and a black knight sword, and Heroes a hero's cape and a noble shield. Yasir and Sir Kay in Albion buy all four.
- The Cyclopedia and the item details now name the merchants who buy the materials of the newer monsters (skeleton ribcages, cyclops heads, demon heads and the like) and what they pay: Yasir, Sir Kay in Albion and, for the ones from weaker creatures, Tom on Rookgaard.
- New raid: The Black Keep, for four players of level 100 and up, resets daily. It fills the gap between The Ironjaw Feast (50) and The Hollow Grove (150). You face Lady Ravenna, the Black Knightess, commander of the Black Order, in her hall.
- The Black Keep: get out from in front of Lady Ravenna's blade, step off the marked line of her lance and kill her Oathguards, who halve the damage she takes. When she orders you to kneel, stand right next to her or far away: the ground in between is struck.
- The Black Keep rewards experience (up to level 180), 45,000 gold, gold and silver tokens, a Resonance Gem, one piece of level 60 to 130 gear for your vocation and a chance at a trinket. It has three new achievements.
- Trainer islands: two islands with 269 training booths, each with two training machines to train your skills on. Step into the magic forcefield next to the "TRAINERS!" sign in the temple of any major city to get there. The east island has six floors of booths; a teleport in its hall leads to the west island.
- Trainer islands: to leave, step into the forcefield in your booth or in the hall and you are back in your home temple. Training on the machines brings your stamina back, as on an exercise dummy.
- New setting "Walk diagonally with Q, E, Z and C" (Options, Controls, under Movement). Turn it off if you walk with W, A, S and D and do not want Q, E, Z and C to move your character; the four keys are then free for your own hotkeys. It is on by default, so nothing changes unless you switch it off.
- Sorcerers can now conjure two new heavy runes: Flame Lance (fire, "adori gran flam") and Thunderbolt (energy, "adori gran vis"). They hit as hard as Sudden Death, anyone with level 45 and magic level 15 can use them, and Merlin in Albion sells them.
- New in the Store (Consumables, Exercise Weapons): the training arrow, training bolt and training spear, 100 coins each. They never run out, so one is all you need to train distance fighting on the training machines for as long as you like.
- Training ammunition has 5 attack and only works on training machines: a shot at a monster or a player does nothing. Use the arrow with a bow, the bolt with a crossbow, and throw the spear from your hand.

### Changed

- Warlock minions no longer push items out of their way. They now walk around boxes, parcels and other things lying on the ground, like a player has to.
- The creature of the day and the boss of the day are now chosen for the players who are actually on the server. Every day the server looks at the levels of the active characters and picks a creature that suits them and is worth hunting: found in good numbers and good for experience, with the monsters of the Adventure Guide's hunting grounds picked most often. Most days suit the levels where most players are, some days the highest levels. Before, it could be any creature at all.
- The creature of the day is never again one you can barely find (a handful in a quest room, or very rare), and the same creature does not come back within two weeks. The boss of the day follows the stronger half of the active characters and does not repeat within three weeks.
- The Adventure Guide is up to date again: hunting grounds list the monsters that live there now, including the newer ones such as the Footmen, Guardsmen and Royal Heroes of the Hero Fortress, with their current looks, loot and gold per hour. Its equipment tips follow the latest level and vocation changes.
- The Black Knight and Heroes have a new look, drawn in the style of the newer monsters, and leave a matching body behind.
- Stamina now comes back while you are online and resting: in any protection zone (temples, depots, houses) and while training on an exercise dummy or a training machine. It returns as fast as when you are logged out: 1 minute of stamina per minute, all the way up to the full 42 hours. Logged out it no longer slows down above 39 hours either.
- Infinity Chalice: a run's loot and wave rewards now really arrive in your depot mail packed in one backpack (with the next backpack inside it when it fills up) instead of as a long list of loose items. Until now the packing silently failed. The loot backpacks are for unpacking only: you can take things out and move the backpack around, but nothing can be put in one and it cannot be worn, and a backpack vanishes as soon as you take the last thing out of it.
- Addon quests ask for far less: where an NPC wanted 50 or 100 creature products, 5 or 10 are now enough. Examples: 10 minotaur leather for the citizen backpack, 10 chicken feathers and 5 honeycombs for the feather hat, 5 bear and 5 wolf paws for the druid paws, 10 of each pirate item for the sabre, 10 perfect behemoth fangs for the knight helmet. The quest log shows the new amounts. Rare single items are still needed, such as Ferumbras' hat for the mage hat.
- Also lighter: the hunter, barbarian, warrior, wizard, oriental, assassin, beggar and mage addons (1 enchanted chicken wing instead of 5 or 2, 2 magic sulphur, 5 ankhs, 5 of each cloth) and the beggar outfit itself. Nightmare Knights and Brotherhood of Bones ranks cost 50, 100 and 150 demonic essences (was 500, 1000 and 1500). If you already started one of these quests, you just need the smaller amount for the step you are on.
- Weapon mastery: perks on swords, axes and clubs that added a share of your magic level as damage now use your sword, axe or club fighting instead, so Knights, Reavers and Nightblades feel them. Eldritch weapons now add 20% of your weapon skill to auto-attacks (was 75% of magic level) and 15% to spells (axe 25%; was 50% and 100%); Gilded Eldritch 30% to auto-attacks. Also stronger: the Naga and Crypt weapons, Twin Axe, Great Axe, Thaian Sword, Magic Longsword and Poet's Fencing Quill.
- Weapon mastery: on the Pharaoh Sword, Solar Axe and Brutetamer's Staff, the magic level perk next to the weapon skill perk now uses your shielding instead, and the Avenger's healing perk gives 500% of your magic level (was 200%). Perks you already chose stay chosen.
- Vestara's own armour is stronger at every level from 60 up. Its helmets, armours, legs, boots, shields and spellbooks, and every vocation's version of them, now have as much armour or defence as classic gear of the same level and vocation, or a little more. For example, the level 140 warlord helmet for Knights has 10 armour (was 8), the level 180 kraken shield 38 defence (was 34) and the level 400 royal guard plate 20 (was 18). Pieces you already have get the new values.
- Mage gear gains the most: robes, hats and legs for Sorcerers, Druids, Occultists and Chronomancers were well below classic mage gear. For example, the level 150 verdigris robe has 13 armour (was 11), the level 400 necromancer's mantle 17 (was 14) and the level 400 candle cowl 9 (was 6). Paladin and Nightblade armours and helmets also gain 1 to 2 points at every level, so they now match classic Paladin gear.

### Fixed

- The painting booths hanging in the air above Thais, Ab'Dendriel and Darashia are gone.
- The wooden platform floating above the meadow north of Thais is gone.
- Warlock masteries: Command the Dead and Malediction have their icons again. Their circles in the third row were empty.
- Houses in the Cyclopedia: when you cannot bid on a house, the reason now stands next to the greyed-out Bid button, for example how much gold you need in your bank. Before, the button was grey without any explanation.
- Wings, capes and head pieces now stay on your character while you ride a mount, in every direction. Before, they stayed behind at the height of the mount's back, and the part drawn in front of your character hung even lower. Auras stay around the mount, and their front and back halves line up again while riding.

<!-- /vestara-client:1.1.0 -->

<!-- vestara-client:1.0.3 -->
<!-- source-archive-sha256:213873909725688f9e1a9dbc2e866fc3ed00e38ac281bd39372c900d94d2f798 -->
<!-- source-content-sha256-v1:ed884d81e9f35d10c584adf29222e23cab91c4ae4f1c94c7c130da8e425202fe -->
## 1.0.3 — 2026-12-20

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.0.3)

### Added

- New command !yasir: type it in chat to see which city Yasir, the oriental trader, is visiting today and where exactly he stands.
- The skills window now has a Professions section below Fishing, with your Mining, Herbalism, Skinning, Cooking, Crafting and Farming levels and a bar for each that fills as you gain experience. Hover over a row to see how much experience the next level needs. You can hide a bar by clicking its row, like the other skills.
- Crafting and Cooking: the Professions window now shows what an item does. Select a recipe and hover over the picture or name of what it makes, or over any of its ingredients, to see the same item card you get in your backpack: stats, effects and description. So you can read what a meal, elixir or tool does before you make it.
- The Launcher has a Website button next to Discord. It opens vestara-ot.com, where you find your account, the highscores and the shop.
- Website: a log out button in the top bar and in the menu, on every page while you are logged in.

### Changed

- The two handed sword and the crystal sword no longer need a level, so new Reavers and Knights have more two-handed swords to choose from besides the broadsword. To fit their new place, the two handed sword now has 28 attack (was 30) and the crystal sword 30 attack (was 35).

### Fixed

- Trading with merchants who buy a lot of items, such as Yasir, no longer makes the game stutter every time you sell something.
- Taking off wings, auras and effects in the outfit window works again. Before, the window kept offering the wings you had taken off, so pressing OK later (even just to change colours) put them back on. A change made while you are transformed, for example in a mastery form, now also sticks once the form ends.
- The magic gold converter works again: switched on, it changes every 100 gold into a platinum coin and every 100 platinum into a crystal coin from anywhere in your backpack, no matter how high your coins are stacked or how they are split. Its charges now count down where you can see them, and switching it off and on no longer makes it burn charges faster.
- The gold converter now works on coin stacks bigger than 100: using it on a stack of 100 or more changes 100 of them up, and using it on a smaller stack changes one coin down.
- The "attack next target" and "attack previous target" hotkeys no longer pick other players or NPCs from the battle list. They only go through monsters.
- Clearing the hotkey of an empty action bar slot now removes the key from the slot right away. Before, the key stayed written on the slot until you dragged something onto it.
- Party frames no longer show a member twice after they died and joined the party again. A character that dies now leaves the party and can be invited again; this also stops shared experience being split with a member who was no longer there.
- Trying to leave a party during a fight now tells you to wait until you are out of combat, instead of telling you to contact the administrator.
- Right-clicking an NPC (or choosing Talk) now greets only that NPC. Before, every NPC standing close by answered too and their windows opened over each other, for example at the banker in the Thais depot. Typing "hi" yourself still greets everyone nearby.
- Website: after changing your password, redeeming a code or managing your guild, a message now pops up telling you whether it worked. Before, that message was at the top of the page, where you usually could not see it.
- Website: after confirming a new email address, the page now says that you log in to the game with the new address from then on.

<!-- /vestara-client:1.0.3 -->

<!-- vestara-client:1.0.2 -->
<!-- source-archive-sha256:1ab9610c3f83f9778c19042a8addf0192ec32b64062e25688e9cb008ca743784 -->
<!-- source-content-sha256-v1:f316dc46cf9735d608df6de54fc2e7cf1912a544ba2ecadc318e143dfb8c0a7f -->
## 1.0.2 — 2026-12-19

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-1.0.2)

### Added

- Materials from the newer monsters, such as skeleton ribcages, cyclops heads, minotaur horn pairs and demon heads, can now be sold: Sir Kay in Albion and Yasir buy all of them, and Tom on Rookgaard buys the ones from weaker creatures.

### Changed

- Monsters that run away when badly hurt now start running at the intended point, a little earlier than before.
- Furniture sellers no longer sell the steward's desk for now: it does nothing yet. It comes back once it has a use; desks already placed stay where they are.

### Fixed

- Deer and other shy animals run from you again instead of following you around.
- The website now tells you to log in to the game with your account's email address, which is what the game asks for.
- A torch worn as a trinket keeps its rarity and affixes when you light it or put it out.
- Using a public oven or campfire now opens the cooking window for simple recipes, instead of only switching the oven off. A cold oven is lit when you use it.
- Training weapons now visibly count down their charges while you train, and their tooltip shows one Charges line with charges left out of the total.
- Using a compost bin now opens its composting recipes, instead of saying it does nothing yet.
- A kitchen, artisan bench or storage barrel that you turned can be used again; before, a turned one said you could not use it.
- Using your storage barrel opens the Storage tab of the Homestead window, and using a sprinkler or scarecrow opens the Garden tab.
- Walking with the keyboard no longer stops after you click one of the game's windows; you no longer have to click the game screen again first.
- Character pages on the website now show the names and pictures of the newer weapons and armour instead of an item number.

<!-- /vestara-client:1.0.2 -->

<!-- vestara-client:0.50.2 -->
<!-- source-archive-sha256:8642c9d7fc824c929d8f846d406fed4ab325c67f1cf82195b6cd28e059f12549 -->
<!-- source-content-sha256-v1:aa6f65da8f709a46b19273e786374a328c1806f47045556e2c1c6dafb1d827cf -->
## 0.50.2 — 2026-12-17

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.50.2)

### Added

- Albion: the great walled fortress's caves go deeper. Floor 10 opens into a further cave with a ramp down to a winding hall on floor 11, both full of angels from the fortress.
- Weapon ultimates: every weapon of level 400 and up (the new ones, the soul and sanguine weapons of every class) and every moonsilver weapon now has its own ultimate spell, unlocked once you fully master that weapon and cast while holding it. Each one is a short show of force fitting its vocation and weapon: a windup, a shout, then a big finish. They share one minute of cooldown. Moonsilver ultimates strike with moonsilver, and as holy against the creatures moonsilver cannot hurt.

### Changed

- Oscar the Gravekeeper now wears the new ghoul look and shuffles around between his graves instead of standing still.
- Forge: every tier on a weapon now also gives +1 attack, and every tier on an armour, helmet, legs or boots +1 armour, on top of its affixes. Items you already forged get it at once; the forge window shows it before you upgrade. Wands and rods are not affected.
- Weapon mastery now grows ten times faster than before, so the higher perk levels and the new weapon ultimates are within reach of regular hunting.
- Weapon mastery: for Reavers, Nightblades, Occultists and Chronomancers, the mastery perks that boost a spell now boost their own spell of the same kind instead of a Knight, Sorcerer or Druid spell they cannot cast (for example Annihilation becomes Soul Rend for a Reaver and Eviscerate for a Nightblade). The mastery window names their spell. Cooldown perks are scaled to the spell's own cooldown.
- Weapon mastery: 33 of the new weapons now use the same mastery tree as other weapons of their kind and level. The starter weapons no longer carry a special tree stronger than any other low-level weapon's, a few high-level weapons get the tree of their level instead of an upgraded or much lower one, the key axe gets a one-handed tree, and the chronomancer's sceptre a wand tree. Weapon experience on them is kept, but check the perks you chose: the tree's options changed.

### Fixed

- Fog no longer shows square patches when you stand under tree tops or other things on the floors above you, such as in the Ghostlands.
- Albion: the sea around Gorre, Tintagel, Stormkeep, Lyonesse and the fortress isle no longer ends in straight-edged boxes; every isle sits in an even ring of sea, without floating debris.
- Albion: 13 creatures in Lyonesse's keep that stood on crates and chests, and so never appeared, now walk about there.
- Reaver and Nightblade: item bonuses for their single-target spells (such as Soul Rend damage on a weapon) now work.
- Weapon mastery window: the moonsilver weapons, the gobcalibur and the gobbin hood bow now show the mastery tree they really use, instead of another weapon's.

<!-- /vestara-client:0.50.2 -->

<!-- vestara-client:0.50.1 -->
<!-- source-archive-sha256:d05c947c5eb76c8b584d05c4ad0532807e0e950e33026c27a8128d9c6eeb54b6 -->
<!-- source-content-sha256-v1:b8b6d13541f62d140b483690da650ebb672cf639b8ad10949d7cbc26ea6d2f04 -->
## 0.50.1 — 2026-12-16

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.50.1)

### Added

- The great walled fortress of Albion is whole: its eastern island with the lava ruins, the gardens and the south gate are open to hunt, more than twice the ground it had.
- Gorre has its western islet and its ship, and Tintagel its southern villa, reached over a new pier.

### Changed

- The ferry to Tintagel lands on the east beach, and Boatwoman Morwen waits there too.

### Fixed

- Albion's isles no longer end in straight cuts or black emptiness: every isle has its own coast and sea around it.
- Monsters on Albion's isles no longer stand in the sea, and nobody can walk over open water there any more.
- The deeper floors of the purple caverns, the lava cave, the ruined caves and the fortress caves have stairs. Before, nobody could reach them, so the Five Statues missions of Fafnar and the bonelord could not be finished.
- Lucerne the Lamplighter appears in the middle of Tintagel's castle instead of out at sea.
- The minimap shows the repaired isles.

<!-- /vestara-client:0.50.1 -->

<!-- vestara-client:0.49.0 -->
<!-- source-archive-sha256:41b23381ca1eeb90e54e5f0a5d26eee26b39c98721f9218c5fc24f9f61615696 -->
<!-- source-content-sha256-v1:2bfe060a2cdc8b62e2759b8a4dcfb168172b2365992800cfd9e95dc9598c930e -->
## 0.49.0 — 2026-12-15

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.49.0)

### Added

- Every vocation can now walk the Merudri pilgrimage of The Way of the Monk: ask Enpa-Deia Pema in the Blue Valley about the pilgrimage to begin. Completing it awards the Hope of the Merudri achievement and 10 Wheel of Destiny promotion points to every vocation; players who already finished get the achievement when they log in.
- Monks now take 2% less damage from melee auto-attacks for every Merudri shrine they have honoured, up to 20% after all ten.
- Knight masteries, Battle Drill: your Knight attack spells deal 3/6/9% more damage and your attack spells cost 5/10/15% less mana.
- Knight masteries, Bloodletting: your Knight attack spells make enemies bleed for 6/10% of the hit, and each enemy can hold up to 5 of your bleeds instead of 3.
- Knight masteries, Flowing Blade: after a Knight attack spell hits, your next swing within 2 seconds deals 20/35% more damage.
- Monk spells have their own animations instead of the white whirl they shared with Knights: palm strikes, rising kicks, tiger claws, jade winds that sweep the area you hit, and a jade dragon that coils around you for Spiritual Outburst.
- Monk masteries, Hundred Fists: every Harmony you spend makes one of your next basic attacks hit 20/35% harder, up to 10 attacks.
- Monk masteries, Mending Fist: your spenders heal you and your most wounded party member for 5/8% of the damage they deal.
- Monk masteries, Flowing Forms: every different builder you hit with since your last spender makes the next spender 3/5% stronger, up to 5 builders.
- Warlock masteries, Command the Dead: your area spells order every minion to strike a monster they hit at once for 40/60% of a hit, at most every 4 seconds.
- Warlock masteries, Blood Bargain: your attack spells also cost 1% of your maximum health and deal 8/12% more damage. With the Blood Oath, that blood builds Bloodlust too.
- Warlock masteries, Malediction: a spell that hits a monster under your curse or bleed sets off 60/100% of one of its ticks at once.
- Nightblade masteries, Fixation: every hit in a row on the same target makes your next ones on it 1/2% stronger, up to 5/10%. Hits on the monsters around it don't break the row.
- The Cyclopedia's Items tab has a new Fist weapons category under Weapons, listing the Monk's nunchakus, bos and other fist weapons, with the class and one-/two-handed filters.

### Changed

- The enlightenment items you receive at the Merudri shrines now roll a rarity, like other quest rewards.
- The Knight mastery tree was reworked so your spells matter in every path, not only your swings. All Knight mastery points are refunded once: open the Masteries window to spend them.
- Knight, fighting styles: you now choose one of Bloodletting, Flowing Blade or Retaliation. Retaliation has 2 ranks: every 5/4 hits you take, your next swing strikes a second time for 65/80%. Relentless and Steadfast are gone, Precise moved to row 5 and Second Wind to row 2.
- Knight: Battle Rhythm's Momentum now also builds when an attack spell hits. Gathering Storm's bonus and Precise now count for Knight attack spells too. Precise gives 4/7% critical chance and 10/15% critical damage.
- Knight: Gathering Storm and Gale Slash are now useful without Windfury. Gale Slash's next swing, and a full Storm every 10 seconds, bring one extra swing at 60% strength.
- Knight: Kinetic Armor works with any stance as long as you wear a shield, and its waves hit harder: up to 15/20/25% of your shield's power.
- Knight: Bastion with a shield now takes 6/10% off the damage you take and makes Kinetic Armor's waves 25/50% stronger. At rank 2 you also take 10% of the damage monsters deal to party members next to you, but never below 30% of your own health.
- Knight: spells that taunt now fill Unbreakable too (5 Resolve per cast), and while you are Unbreakable, Kinetic Armor's waves come every 2 seconds.
- Knight spells have new animations. Spinning Assault comes in two waves: a ring of steel that hits, then a red one that starts the bleeds. Gale Slash cuts in one wide arc, and Shield Bounce throws a real steel shield (a ring of blue light without a shield), and Seismic Wave's Aftershock, Kinetic Armor and Retaliation have new looks.
- The Monk mastery tree was reworked: row 3 is now about what spending Harmony gives you. Way of the Wind and Way of the Flame are gone, Way of the Stone moved to row 5 and Inner Peace to row 2. All Monk mastery points are refunded once: open the Masteries window to spend them.
- Monk: Serene Mind now makes you Serene for 3/4/5 seconds whenever you spend 5 Harmony, even in a party or surrounded. Dragon Fist deals 20% more damage to bosses, which can't be rooted. Ripple heals you when no party member is near.
- Monk: Spiritual Outburst now hits up to 8 enemies, jumps up to 3 tiles between them and uses the Harmony you cast it with, so it hits much harder.
- Monk: Chained Penance now hits 5 enemies, with each jump 5% weaker than the one before.
- Monk Wheel of Destiny: Augmented Mystic Repulse II now gives +40% damage, Augmented Chained Penance I an extra target and II +18% damage, and Augmented Flurry of Blows II +15% damage.
- Monk Wheel of Destiny: the gem mod for Focus Serenity now takes 150 seconds off its cooldown, as its description says, instead of 300.
- The Warlock mastery tree was reworked: row 3 is now one way of fighting per path. Unholy Precision and Desperation are gone, Grave Patience moved to row 2 and Grave Ward to row 5. All Warlock mastery points are refunded once: open the Masteries window to spend them.
- Warlock: the minion masteries now also help you with the Blood Oath. Grave Discipline makes blood spells 3/6/9% stronger, Bound Souls keeps Bloodlust 1/2/3 seconds longer, Bone Harvest gives 0.5/0.75/1% health per kill, Dark Offering heals 2/3% when Hemorrhage hits, and Grave Patience makes Hemorrhage 10/20/30% stronger.
- The Nightblade mastery tree was rearranged: Opportunist is now on the Edge path and costs 3 points instead of 6, Whirling Steel is on the Shadow path, Bloodthirst moved to row 2 and Shadow Hide to row 5. All Nightblade mastery points are refunded once: open the Masteries window to spend them.
- Nightblade: Evasive now also takes 2/4/6 seconds off Evasion's cooldown.
- The Shattered Isles: every character now starts with the island storyline done (Eleonore's ring and errand, the mermaid's poem, the djinn's date and Chondur's counterspell), so Goroma, Meriana, Nargor and the Laguna Islands are open from the start and the quest log shows those steps complete. The Sabrehaven missions, Ray Striker's missions, the ship and the pirate outfit are still yours to earn.
- The Discord buttons in the Launcher, the game's top menu and the Store now open our new Discord invite.

### Fixed

- Monk attack spells were ignored by your masteries, equipment, gem and set bonuses. They all count now, so Monks deal noticeably more damage, and Dragon Ascendant's spirit dragon, Chi Burst, Overflow, Dragon Fist and Tiger Rake finally trigger.
- Monk masteries: Inner Fire, and Dragon Ascendant making Virtue of Harmony count as Serene, did nothing. Both work now.
- Wheel of Destiny: gem mods that add capacity gave Monks and Nightblades nothing, and the Monk's Spirit Mend gem mod did not grow with its grade.
- The Merudri shrine of Respect on Tyrsung can now be reached: two spots on the mountain's north side no longer have a wall in the way, so you can levitate up to the plateau.
- Enpa-Deia Pema and Enpa Rudra now tell you where the next Merudri shrine really is, instead of always pointing south of Thais.

<!-- /vestara-client:0.49.0 -->

<!-- vestara-client:0.48.0 -->
<!-- source-archive-sha256:a39a494b882c25baf590dffbea79f7c9467092573ab449f642f53cb1bc52f9d0 -->
<!-- source-content-sha256-v1:014d060a52067cd127d17ae12f0936cb63dc38bb178c08a5e783ccb25a47e4cf -->
## 0.48.0 — 2026-12-14

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.48.0)

### Added

- Nightblades get their own shadowed versions of 18 more Paladin armour pieces, with sword fighting instead of distance fighting: wood cape, master archer's armor, enchanted werewolf helmet, the four soul tabards, dark whispers, embrace of nature, winged boots, ghost chestplate, bast legs, eldritch breeches, feverbloom boots, stoic iks casque and boots, and norcferatu skullguard and thornwraps.
- A Nightblade who gets one of these pieces receives the shadowed version, and pieces you already own change to your vocation's version when you log in. The Paladin originals are for Paladins only again.

### Changed

- The Annihilator can now be done by one to four players. It's always the same six demons, so going in alone is a real risk. The lever also works again as soon as the demon room is empty, instead of only once a day for the whole server.
- Nightblades can now wield most one-handed swords that were for knights only, such as the umbral blades, summerblade, winterblade, naga sword and the new swords from squire sword to dragonwing bejewelled blade. Swords that already have a Nightblade dagger version (the sanguine and moonsilver blades, cobra sword, lion longsword, soulcutter and plain inferniarch blade) stay with knights. As before, a sword works in place of a dagger, but your spells hit softer and there is no offhand strike.
- Looking at an item (Shift+click) no longer puts green text in the middle of the screen: the item card shows everything. The text still goes to the Server Log, and doors, signs and creatures keep their text.
- The Warlock's Grave Wyrm is now as fast as your other minions, so it runs up to your target and bites in melee instead of trailing behind.
- The Grave Wyrm now turns to face where it breathes before it unleashes its breath, instead of breathing sideways or backwards.
- Nightblade: Storm Edge's lightning arcs from basic attacks now show only a small bolt, so fights are easier to read. The big chain lightning burst now marks a Static discharge of 5 stacks instead.
- Reaver: Soul Harvest no longer uses up your Carnage stacks, so casting it on cooldown keeps them ready for Soul Rend or Requiem. It still gets the normal Carnage damage bonus while you hold stacks.
- Big square spell areas are now round, like Great Fireball and Divine Caldera: they reach just as far, but the far corners are no longer hit. This covers Death Echo, Paradox, Plague and Crimson Plague, Wyrm's Fall, Hemorrhage during Crimson Ascension, Blade Fan's wider spin, Thousand Cuts, Smoke Bomb's bigger cloud, Requiem in Grave Stance, Time Fracture, Death Blossom, Death Toll, and the Warlock dragon's Blight Orb and Grave Roar and the Nova of its mage minions.
- Raid bosses have much less health, so a party at the level a raid is made for can finish well within the time limit: Hollowbark 420,000 (was 1 million), Ghazbaran 1.4 million (was 2.5 million) and his two lieutenants 60,000 each (were 150,000), Ferumbras 2.6 million (was 7.5 million), each Knight of the Fallen Table 1.8 million (was 4 million), the Envoy of the Heavens 3 million (was 8 million) and Lucifer 8 million (was 24 million). Ironjaw is unchanged.
- Infinity Chalice: the loot and wave rewards a run sends to your depot mail now arrive packed in a backpack (with more backpacks inside it when it fills up), so each run is one item in your mail instead of a long list of loose pieces.

### Fixed

- The Dungeons & Raids window shows all its text again: boss descriptions, field notes, rewards, the party list and the time limit are no longer cut off, and the right column scrolls when a raid has a lot to say.
- Dropping a bag that holds a locked item now says which item inside is locked, instead of asking you to unlock the bag you had already unlocked.
- The new smaller creatures (Imp Minions, skeletons, elves, dwarves, goblins, ghouls, strigoi, vampires and others) and their corpses now stand on their own square instead of floating a square up and to the left.
- Selling to merchants who buy a lot of items, such as Yasir and Sir Kay, no longer makes the game freeze for a moment after every sale.
- The stoic iks casque now checks its level and vocation when you put it on.
- The new equipment no longer drops from monsters far too weak for it: snakes, bats, orcs and the like stop dropping gear meant for level 50 to 200. Each piece now drops from monsters worth hunting at roughly its level.
- Spectres and the Warlock's Pale Spectre minions look like classic Spectres again, so they float the right way when moving east or west instead of flipping between front and back.
- Warlock texts no longer say your minions can be hit: Grave Ward, Bone Wave, Detonate and the Soul Anchor gem now describe how they work today (Guards make you take less damage instead of blocking, and Soul Anchor lowers the mana your army reserves).
- Your wings, aura and effect now stay on after you die or log out. Before, they came back switched off and you had to put them on again in the outfit window.
- Capes, cloaks, mantles and the other large back pieces now hang from your shoulders instead of sitting too low on your character, in every direction and in the store pictures.
- Raid rewards now only give gear your class can use. Reavers no longer get shields or one-handed weapons from raids: they get two-handed swords, axes and clubs instead. Pieces that have a version for your class, such as the harrowed Reaver pieces, come as that version.
- The moonsilver bag from The False Ascension now holds a piece for the class of whoever opens it, so a Knight no longer opens it into a bow and a Reaver no longer into a shield or a one-handed weapon.
- Vestaran caches now open into equipment for the class of whoever opens them, wherever they came from (Elite and Mythic monsters, the Infinity Chalice): no more bows for Knights, wands for Paladins, or shields and one-handed weapons for Reavers.
- The game no longer closes when you or a player near you takes off wings that have a front piece, for example when wings switch off or change during a hunt. It could crash everyone who could see that player.

<!-- /vestara-client:0.48.0 -->

<!-- vestara-client:0.47.1 -->
<!-- source-archive-sha256:1fd1eb52da35f7660fbabb2c7fc6842c6b6ce2eb842eb517df8db9392cb8084c -->
<!-- source-content-sha256-v1:596c511be76d4f67980a171ecb38811b40c3bdbc2c910d6005b5392f444ef064 -->
## 0.47.1 — 2026-12-14

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.47.1)

### Fixed

- The Launcher can install the latest client update again: version 0.47.0 showed "Missing or oversized remote client manifest" and could not be downloaded.

<!-- /vestara-client:0.47.1 -->

<!-- vestara-client:0.47.0 -->
<!-- source-archive-sha256:55570cd520619ca15fe70721ae8d7501d2cb9f8adb5a869fb769500d2f782b40 -->
<!-- source-content-sha256-v1:7795fbbac63353e43c0d8f9323b54ec3990fdbb0ff0b2b5babe7517f9b354673 -->
## 0.47.0 — 2026-12-14

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.47.0)

### Added

- The website has a smaller header with the most used pages and a Menu button that opens every page, sorted under Game, Community, Downloads and Account.
- "Today in Vestara" on the website: today's boosted creature and boss, walking in their real game look, and the event running right now (for example "+50% experience weekend is active!"). You find it in the menu on every page and on the home page.
- From launch the website's front page shows the live world instead of the countdown: players online, how many days Vestara has been live, the creature of the day and the event that's running, with a Play now button. A page left open on the countdown switches over by itself.
- The login screen of the client now shows today's boosted creature and boss with their names before you log in, plus a banner when an event is running.
- Giveaway codes: when you win a launch pack in a giveaway, log in on the website and type the code under Redeem a code on your account page. The whole pack goes to your account, exactly as if you bought it, and each code works only once.
- Reavers now see their Souls on the health circle around their character: up to 10 marks fill along the arc as you gain Souls, drain as they fade, and light up brighter when you reach all 10.
- Reavers now see their Carnage as up to 5 red marks inside the mana circle, glowing brighter at 5. At full Carnage a Reaver is wrapped in a blood aura that everyone around can see, until the stacks are spent or run out. It takes the place of any cosmetic aura you wear, which comes back afterwards.
- Big spells now announce themselves: when you cast one of your class's big spells (Hell's Core, Eternal Winter, Annihilation, Requiem, Grave Tide and the like), a glowing aura in the spell's colour rises around you for a moment so everyone nearby sees it coming. Meteor Storm, Tempest and Blizzard keep their own larger aura for as long as they rage, and Temporal Cascade shows a clock face. Your own cosmetic aura stays on underneath.
- The new monsters from the latest update (Greater Demons, Strigoi, Fel Orcs, Ogres and the rest) now have their own Bestiary entries, so they count towards charms, prey and tasks, and they have their own things to say while you fight them.

### Changed

- The XP gain rate in the Skills window and the Cyclopedia now counts every general bonus: premium, rested and campfire, Homestead meals, achievements, the Guild Charter, catch-up and low level bonuses, XP events, the global XP boost and party sharing. Hover it to see each one. Bonuses for a single monster, such as the boosted creature and prey, still come on top.
- From launch, green stamina is gone: the 50% extra experience it gave is now part of the normal rate for everyone, so you earn the old green-stamina experience at every stamina level above 14 hours. Dipping below 39 hours no longer costs you anything; at 14 hours or less you still earn half.
- From launch, premium no longer locks anything: every area, spell, boat and promotion is open to every player, with or without premium time.
- From launch, premium time is a pure boost: +15% experience from hunting (up from +10%) and +15% experience in every homestead profession. Players without premium no longer get the beta's free +10%.
- A Reaver's Death's Echo (the extra strike every 3rd basic attack) now has its own bold effect in your stance's colour: a red rend without a stance, a dark burst in Grave, a frost cross slash in Rime and a green rend in Blight, so you can see it land.
- A Nightblade's offhand strike (the second hit an offhand dagger adds after a basic attack) now flashes a red cross slash on the target, so you can clearly see when it lands instead of losing it in the normal hit.
- New monster balance: the Weakened Undead Demon now fights back properly instead of being free experience, Swamp Ogre Crushers and Frost Ogre Shamans are easier on low levels (the shaman now casts ice and calls winter wolves), Gargantuan Minotaurs are tougher than ordinary Minotaurs, and Dwarf Stonecarriers show their own look.
- The new mid and high level monsters fight with their own abilities now: Greater Demons breathe hellfire and call Imp Minions, the Undead Annihilator Demon has a full set of death beams, ground slams, bleeds and skeleton summons, Krampus chains you in place, Cyclops Warlords stomp and hurl boulders, Skeleton Elites whirl and make you bleed, Fel Orc Warlords call in their warband, and many more.
- Reaver Carnage can now be spent for burst: Soul Rend (+12% damage per stack), Soul Harvest (+8%) and Requiem (+15%) use up all your stacks for a bigger hit. Bosses and very large monsters now give a Carnage stack for every 5% of their health you deal, so it works where nothing dies; in a party your whole party's damage counts, as long as you are fighting that monster too. The tutorial card and spell descriptions explain it.
- Reaver masteries reworked from player feedback. Your Reaver mastery points are refunded once at login so you can rebuild.
- Reaver: the third mastery row is now one choice per stance. Soul Bond (Grave) sends the Souls you spend on Soul Rend and Soul Harvest to your thrall instead of it echoing those spells. Frozen Hide (Rime) coats you in ice that shatters after a few hits, damaging and slowing the monsters next to you. Contagion (Blight) is now a stronger choice node. Relentless, Butchery and Iron Hide are gone.
- Reaver: Soul Hunger now gives a chance for an extra Soul on hit. Cold Steel (critical hits) replaces Cold Embrace, Septic Edge (a chance for an extra poison stack) takes Contagion's old place, Thrall Hunger (your thrall's bolts can store Souls) replaces Soul Siphon, and Thrall Fury (more thrall damage) replaces Deathless.
- Reaver: Overflow now leaves 1, 2 or 3 Souls in your thrall per rank, and Soul Feast heals for Souls spent by Soul Harvest too. Soul Harvest no longer heals you on its own. Frostwarden no longer slows monsters with your hits outside Rime Stance; Lingering Chill and Frozen Hide provide those slows.
- Esrik in Farmine now buys Zaoan and draken loot from everyone; you no longer need to finish the Farmine quests to sell it to him.
- Locked items can now be moved around your backpacks, equipped and unequipped, and stored in your depot. They still can't be dropped, traded, put in your Supply Stash or sold to NPCs or on the Market until you unlock them; stowing a whole backpack skips them.

### Fixed

- From launch, in a party with shared experience, low stamina halved your experience twice and left you a quarter. It now halves it once, the same as hunting alone.
- From launch, your account status shows real premium time: the Cyclopedia says Premium only when your account has premium time, and the character list no longer shows "Gratis Premium Account". Spells no longer carry a Premium label, and the blessings, daily reward and calendar texts no longer credit premium for things every player gets.
- About 25 pieces of equipment, such as the Soulcutter, Spiritthorn Armor, Falcon Circlet, Ring of Ending, Phantasmal Axe and Helmet of the Deep, now have their own affix rating, so their affixes roll in the range that fits them instead of an estimated one. Fourteen of them, such as the Ring of Ending and the Phantasmal Axe, were also missing their playstyle line and now have one.
- The Nightblade's daggers and offhand daggers (from the shadow dirk and parrying dagger up to the umbral main-gauche), the harrowed soulcutter and the soulshiv now have proper affix ratings and playstyle lines. Offhand daggers now rate by their level, so their affixes can roll as high as a main dagger's of the same level. The blue quiver's affixes can roll a little higher.
- The blessings button next to your inventory now shows the blessings you actually have, instead of saying you are not protected while you are blessed.
- The Weekly Progress bar in the Hunting Tasks window now fills up as you complete weekly kill and delivery tasks instead of staying empty.
- Sandstorms no longer flicker when you move fast: blowing sand, dust and fog now slide smoothly past like the rain does, even with haste.

<!-- /vestara-client:0.47.0 -->

<!-- vestara-client:0.46.0 -->
<!-- source-archive-sha256:b480057639b86d9f0344e73841e690cfcbe8901167cc9fd5bc05cafdcf88257b -->
<!-- source-content-sha256-v1:ea0acb03d4b026441c2ba8e11a947e9a135ad3114708ffedd80538d113d300d0 -->
## 0.46.0 — 2026-12-13

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.46.0)

### Added

- Cyclopedia items: a piece that comes in a version for several vocations (a Knight's sword with its Reaver and Nightblade versions, a Sorcerer's piece with its Warlock and Chronomancer versions) is now listed once. Open it and use the vocation buttons above its details to switch between the versions. Searching for any version's name finds it, and the vocation filter shows your own version.
- Every other piece of equipment in the game now has a playstyle line too, like the new equipment from the last update, from a leather helmet to moonsilver: maximum health, attack speed, spell echo, minion damage, Carnage, backstab damage and more, suited to the vocations that can wear it and stronger on stronger pieces. It is written in the item's description, so you see it when you look at an item, in its tooltip and in the Cyclopedia, and it counts while you wear the piece.

### Fixed

- Cyclopedia items: long item descriptions are now left-aligned and given as much room as they need, so they no longer overlap the lines around them or get cut off at the top, and the details box scrolls all the way up.
- Cyclopedia items: the item list's scrollbar no longer jumps back up while you drag it. It has the size of the whole list from the start, and dragging it straight to the end (or anywhere in between) shows those items at once.
- Cyclopedia character: opening General Stats no longer pushes Character Titles out of the menu. The menu scrolls when it does not fit, and closing a group no longer shifts the buttons below it. The Battle Results pages now say "Date and Time".

<!-- /vestara-client:0.46.0 -->

<!-- vestara-client:0.45.0 -->
<!-- source-archive-sha256:88ecf774d44c3a989d5758fd1b3201393b76660b14663b6f25c4a55d7c2d6121 -->
<!-- source-content-sha256-v1:ae0833af3c9b8d34a2da9a0a0b8c64bcc057d4723928667a22cb8fa79e1ae26d -->
## 0.45.0 — 2026-12-13

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.45.0)

### Added

- Celebrations you can see: every level up now plays a golden level-up animation over your character, a raid, dungeon or Infinity Chalice run that you win (or, in the Chalice, any run in which you cleared a wave) ends with a golden victory animation, and finishing a quest shows a "Quest Complete" animation. Everyone nearby sees them too.
- Infinity Chalice: wave 100 is a duel. The Chalice Unbound stands alone in the ring, with no other creatures, and it does not scale with your level: a fixed, hard fight that a strong, well-geared character can win solo, with 10 minutes on the clock. It rages when it is nearly beaten.
- Infinity Chalice: every tenth wave is now guarded by one of ten new bosses made for the Chalice, from the Spillwight on wave 10, a gentle first test, up to the Chalice Unbound on wave 100. Each boss has its own attacks, and the first nine grow with your level. Boss waves get more time.
- Over 800 new pieces of equipment, all animated: weapons, shields, spellbooks, armour, legs, helmets, hats, boots, rings, amulets and backpacks for every vocation, from level 5 up to level 1000. They drop from monsters across the world at the level they are made for, low-level pieces from up to five kinds of monster, and a stronger monster drops a piece more often than a weaker one. The Cyclopedia lists where each one drops.
- Every vocation has gear of its own among the new pieces. Reavers get harrowed versions of the Knight's armour and two-handed weapons, Nightblades shadowed versions of the Paladin's armour using sword fighting, Warlocks accursed versions of the Sorcerer's gear and Chronomancers aeonic versions of the Druid's, recoloured (shadowed pieces keep their colours, only darker), with their vocation's element and a signature effect. A drop, raid or quest reward always comes as your version.
- The bloodstone sword and void blade are now daggers for Nightblades, the marrowbone sword is a two-handed sword for Reavers, and the clock hand sword is now the clock hand dagger, for Knights and Nightblades.
- Each set among the new equipment has a version for the vocation twins, such as the Shadowed Russet Ranger, with bonuses that suit them (sword fighting in place of distance fighting for Nightblades).
- Twinning stone: buy it from Yasir or Sir Bedivere for 2,000 gold and use it on a piece of gear in your backpack to turn it into the next vocation's version, such as a Knight's armour into the Reaver's or a Sorcerer's wand into the Warlock's. You keep the version you chose, so you can hold a piece for a friend or another character; whoever you give it to still gets their own version.
- Signature effects: most of the new equipment has an effect of its own, written in its description. Weapons can strike again, burst around the target, arc lightning-like to nearby enemies, wound over time, heal you or restore mana as you hit; armour can soften a hit or strike back at melee attackers; some pieces speed you up or heal you when you land a killing blow. Each has its own chance and cooldown.
- Every piece of the new equipment now has a playstyle line that shapes a build for its vocation, shown in its tooltip with its signature effect. Warlocks can build around minion damage, blood magic and maximum health, cheaper blood spells or stronger curses and bleeds; Reavers around spell damage, Carnage, Blight poison or Bone Ward; Nightblades around backstabs, the offhand strike, longer Exposed or energy damage.
- Chronomancers can build around Delayed Time, Collapse, Rewind or holy damage, and Knights, Paladins, Monks, Sorcerers and Druids around maximum health, reflection, leech, attack speed, dodge, holy or physical damage, their element, spell echo, penetration or healing power. The skills window now also shows holy and physical damage bonuses.
- Three endgame signature effects, only on level 1000 and Dragon King pieces: Execute strikes an enemy you leave below 30% health a second time, Detonate makes a slain monster's corpse burst and hurt the enemies around it, and Last Stand heals a large part of your health when a hit leaves you below 30%. Every new weapon, shield, spellbook, piece of armour, ring and amulet from level 100 up now has a signature effect.
- Signature effects play their own animations in their element's colours: slashes, fireballs, ice lances, lightning bolts, venom, soul skulls and holy orbs fly between enemies, novas erupt around the target, and a Detonate corpse explodes. Healing, mana and blocking effects have their own animations on you too.
- The trinket slot's dragon trinkets are no longer listed as quivers in the market and can't be held in the hand.
- The raids from Ironjaw to The Fallen Table can now reward the new equipment of their level, for every vocation, beside their usual gear. Vestaran Caches from Elite and Mythic monsters can hold it too.
- The new equipment can be traded on the market and is listed in the Cyclopedia, with where it comes from and who buys it. Yasir buys every piece. The rarer pieces (level 150 and up, and the Dragonlord treasures) are also bought by Rashid and the djinns: Alesar and Nah'Bob take weapons, shields and armour, Yaman and Haroun jewellery and the rest. In Albion, Sir Bedivere buys all of it at the best price.
- The new weapons grow through weapon proficiency like other weapons of their kind and level, so a level 1000 weapon has the full seven-level perk tree. The Nightblade's new daggers power its spells and off-hand strike. The high-level rings and amulets and the dragonskin quiver can roll seven or eight affix stars. The Adventure Guide counts the new equipment among each hunt's loot and gear.
- The rarer drops among the new equipment have slots in the collection log's Rare drops section, so there are many new slots to fill and your completion percentage starts lower.
- New level 1000 endgame gear beside moonsilver: armour, legs, rings and amulets for every vocation, plus weapons, shields, a spellbook, boots and hats, so far more of an endgame outfit can be put together. It drops rarely, and only in the hardest hunts, such as Soul War and Rotten Blood.
- Dragonlord Treasures: four dragon sets with glowing, animated art. The Dragon Cultist (level 650, sorcerers), the Red Dragonlord (level 750, knights), the Dragonslayer (level 750, paladins) and the Dragon King's hoard (level 1000, every vocation). The first three drop from Dragolisks, Wardragons and Mega Dragons; the Dragon King's pieces only from The First Dragon and Vemiath. The sets give fire resistance, health or mana and more with 2, 4 and 6 pieces.
- Seven smaller sets with bonuses for wearing 2 to 4 pieces: Russet Ranger, Apothecary, Arena Champion, Desert Nomad, Verdigris Adept, Candlekeeper and the level 1000 Ivory Regalia.
- Four new dragon trinkets for the trinket slot, from level 650 to 1000, dropped by Dragolisks, Wardragons and Mega Dragons, each with an active effect: Dragon's Watch, Hatchling's Warmth, Draught of Kings and Dragon's Blood.
- Albion quests now give equipment for your vocation as well: Sir Gawain's ranks (a ring, an amulet, a backpack and a level 500 ring), freeing each of the four isles (legs, a helmet or hat, armour, and a weapon or amulet for Gorre) and Beyond the Chasm (a level 1000 amulet). It rolls a random rarity, at least uncommon, where the piece can have one.
- 51 new monsters roam existing hunting grounds: Greater Demons and Hungermaws at Ferumbras' Seals, Chubbymaws and Fatblows in Roshamuul Prison, a full Skeleton Elite barracks, Strigoi in the Edron vampire crypt, Fel Orcs at the Orc Fortress, Dwarf Electromancers and Warriors in the Kazordoon mines, Gargantuan Minotaurs in Mintwallin, Cyclops Warlords below Cyclopolis and many more, each with its own corpse and creature products.
- Ogres have joined the troll caves of Ab'Dendriel, Venore and the northern isles, and even Rookgaard: watch out for Crimson Ogre Warriors there.
- The Krampus Thaw: during December, frozen Krampuses may thaw out of the ice south-west of Svargrond and break free.
- Deep in Roshamuul Prison lurks a rare Undead Annihilator Demon that shields itself in a bone cocoon when wounded.
- Warlock: a new Archer minion, the Deadeye Revenant, rises instead of the Hollow Marksman from level 100. It takes the same two slots and hits a little harder, like the later minions of the other roles.
- Warlock: seven more minions to raise as you level: the Cinderbone (25), Bone Vanguard (70), Hellbound Stalker (130) and Soulreaper (180) join the Warriors, and the Nightwing Harbinger (120), Keening Banshee (170) and Pale Spectre (200) join the Mages. Each hits a little harder than the one before it. Short on free slots, you still raise the best minion that fits.
- Warlock: your minions now spread out around you and around their target instead of piling onto one square or standing under you, so you can see your whole army at a glance.

### Changed

- Diabolic Imps, Juggernauts, Banshees, Ghouls, Grim Reapers, Skeletons, Skeleton Warriors, Spectres, Cyclopes, Dwarfs, Dwarf Soldiers, Elves, Elf Arcanists, Elf Scouts and Goblins have new animated looks and, all but the Spectre, new corpses that decay from fresh to bare bones. Dwarfs come in four different looks.
- Those monsters also drop new creature products, such as a juggernaut head, a banshee dress or a dwarf crossbow, which you can sell on the market.
- Infinity Chalice: waves start bigger and faster-paced, with 6 creatures on wave 1 (was 3), up to 16 alone (was 12) and up to 36 for a full party. You can now keep up to 100 loot items a run (was 60).
- Infinity Chalice: all the experience a run earns now grows by 10% for every 10 waves you clear, paid when you leave. Clear wave 100 and it is doubled.
- Infinity Chalice: waves 25, 50, 75 and 100 now also give a Vestaran cache of your level on your weekly rewarded run (an Elite cache at 25, Mythic caches after that).
- Warlock: your minions are now an army of skeletons and other undead with brand-new looks. Warriors rise as skeletons, skeleton soldiers and skeleton slayers, Guards as shielded skeleton warriors and elite skeleton guards, Archers as hooded skeleton rangers and Mages as skeleton adepts and elite skeleton mages. The Grave Wyrm and the Pactbound Wraith keep their looks.
- Warlock: two minions were renamed to fit their new looks: the Gravewretch is now the Bone Legionary and the Marrowhulk the Bonewarden. Archer minions now shoot arrows instead of spears.
- Warlock: bigger armies. You have 4 minion slots (was 3), 7 once promoted (was 5), and up to 12 with talents and gear (was 9). Each slot now holds back 5% of your maximum mana instead of 7%, so a full promoted army costs the same 35% as before. The army planner in your spellbook goes up to 12.
- Gear made for your vocation's twin now changes into your own version the moment it reaches you: picked up, taken out of your depot or market inbox, or received in a trade. Before, it only changed when you logged in.

### Fixed

- Affix stones now work on trinkets, like on every other piece of equipment that rolls affixes.
- Items no longer show empty imbuement slots in their description, the market or the Cyclopedia: gems in sockets replaced imbuing. The Adventure Guide's level 30 step now mentions gem sockets instead of imbuements.
- A Reaver's, Nightblade's, Warlock's or Chronomancer's own version of a rare drop now fills that item's collection log slot, and the log's bad-luck drop now gives you your vocation's version instead of an item you cannot wear.
- Exalted Monks can now equip the moonsilver katar, the moonsilver strike helm and the stellar moonsilver katar (only unpromoted Monks could).
- The trinket slot now holds a single trinket. A stack of milk teeth, rainbow opals or cerulean abysses can no longer be put in it (a stack only looked stronger; it never gave more).

<!-- /vestara-client:0.45.0 -->

<!-- vestara-client:0.44.0 -->
<!-- source-archive-sha256:4f26fb0bca3781dc11335fd18de997720c543be78d0673cde6a7c8c3e95e8184 -->
<!-- source-content-sha256-v1:d32be756f0d219c6a8159f49b588afa2fe1d86e940bf64157578c5d4b681d799 -->
## 0.44.0 — 2026-12-12

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.44.0)

### Added

- New quest in Thais: The Kids These Days. Old Man Calp, once the champion of the Halo Arena, can't keep up with the young folk any more. Make friends with Nebvlx, Jory and Wren on the streets of Thais (beat Nebvlx, a pink-haired Halo Arena star, at his hand game, pass Jory's slang test and bring Wren some cookies) to find out what young people enjoy nowadays.
- New quest in the Ghostlands south-west of Carlin: Fika for the Dead. Oscar the Gravekeeper, a nervous and very polite ghoul, has had his tube of caviar stolen by the other ghouls and has forgotten the names of the colonists he buried. Help him, then give the dead their fika after dark.
- Finishing Fika for the Dead makes you a Friend of Oscar: 5% more damage to ghouls, skeletons, ghosts, mummies and banshees for good, plus experience, gold and hunting task points. Afterwards Oscar would love an egg and a bread for breakfast once a day, and there are two new achievements to find.

### Changed

- Mastery trees: the Techniques row of the Knight, Monk, Reaver, Nightblade, Chronomancer and Warlock is no longer a pick-one. Like the Paladin, Sorcerer and Druid, you can now take every node in it, so your first real choice is the row below. Mastery points in those six trees are refunded for a free respec.
- Each of those six trees keeps one full technique: Cleave (Knight), Raking Combo (Monk), Death's Echo (Reaver), Opportunist (Nightblade), Compound Interest (Chronomancer) and Sanguine Thirst (Warlock). The other techniques now cost 1 point per rank instead of 2 and are about half as strong: Blood Burst, Kinetic Armor, Ripple, Chi Burst, Cold Embrace, Contagion, High Voltage, Whirling Steel, Time Sink, Recycled Time, Bone Harvest and Withering Curse.
- Reaver: Contagion's extra jumps now add to Blight Stance's own spread instead of replacing it, so every rank counts in Blight Stance: the poison jumps to 1/2/3 more monsters, or 3/4/5 in Blight Stance.
- Reaver: Ossuary is replaced by Grave Rites, the Reaver's answer to the Paladin's Zealotry: your Reaver spells hit 3/6/9% harder and your attack spells cost 5/10/15% less mana. Your Reaver mastery points are refunded for a free respec.
- The Paladin, Sorcerer and Druid mastery trees now show their paths above the columns, like the other vocations: Hunt, Light, Oathbreaker and Skirmish for the Paladin, Fire, Storm, Death and Arcane for the Sorcerer, and Ice, Earth, Wilds and Grove for the Druid.
- Reaver spells come back faster: Reaving Strike every 2 seconds (was 6), Shadow Step 10 (was 12), Eldritch Sweep 4 (was 6), Withering Wave 6 (was 8), Soul Harvest 8 (was 12) and Requiem 30 (was 40). The area spells and Requiem hit a little softer each so your damage stays about the same, and each cast costs less mana.
- Reavers now fight with two-handed weapons only: they can no longer use shields or one-handed swords, axes and clubs. Every harrowed Reaver weapon is two-handed now, with the same stats. If you log in holding a shield or a one-handed weapon, it is moved to your backpack (or your inbox), and a harrowed soulbastion turns back into a soulbastion.
- To make up for the shield, Reavers block better with their weapon and take less physical damage while holding a two-handed weapon: 2.5% at level 100, 5% at 200, up to 10% from level 400. Reaver healing spells now grow with the fighting skill of your weapon instead of shielding.
- Reaver: your Souleater Thrall now joins in when you spend Souls. Soul Rend makes it cast its single-target stance spell at the same enemy, and Soul Harvest makes it cast its area spell, free and however many Souls it holds.
- Reaver: Grave Nova, Hoarfrost Ring and Plague Burst are now one spell, Requiem (exevo mas nox), that takes the shape of your stance: skeletal hands in Grave Stance, a slowing whiteout in Rime Stance, a poisoning plague pool in Blight Stance. Its action bar icon follows your stance, so one button is enough. If you bought any of the three, you get Requiem for free when you log in, and buttons with the old spells keep working.
- Reaver spells cost less mana: Raise Souleater 30 (was 120), Reaving Strike 25 (was 30), Soul Rend 50 (was 60), Shadow Step 50 (was 60), Eldritch Sweep 90 (was 150), Withering Wave 120 (was 190), Soul Harvest 130 (was 230) and Requiem 250 (was 300). Feeding your thrall no longer drains your mana.
- Reaver: Raise Abomination is now Raise Souleater. The stitched abomination is replaced by a Souleater Thrall, a ranged undead that takes your stance's colour and element. It stores the Souls you feed it, up to 10 (Souls that don't fit stay with you), and casts more the more it holds: a bolt every 2 seconds, its stance spell from 4 Souls, an area spell that spends 2 Souls from 7, and at 10 a Soul Nova that spends them all.
- Reaver: the thrall's stance spells are Soul Leech in Grave Stance (heals you), Frost Bloom in Rime Stance (slows the target and the monsters beside it) and Plague Bolt in Blight Stance (leaves Virulence's poison). Every cast hits 3% harder for each Soul it holds.
- Reaver masteries: Rotting Aura and Flesh Cleaver are replaced by Soul Siphon (every Soul your thrall spends heals you) and Overflow (Soul Nova hits harder and keeps some Souls for the next one). Your Reaver mastery points are refunded for a free respec.
- Harrowed Moonsilver: the set bonus now powers the thrall, and kills near it feed it a Soul instead of making it grow.
- Avatar of Souls (Reaver wheel): while it lasts, your Souleater Thrall casts one tier higher: its stance spell even with few Souls, its area spell from 4 Souls and Soul Nova from 7.
- Reaver: outside Blight Stance, the damage over time from Virulence (and Blightbringer and Plague Wave) now deals the stance's own element: frost in Rime Stance and death in Grave Stance. Blight Stance keeps its stronger earth poison. Festering still boosts your damage against monsters carrying it, whatever its element.
- Wheel spell cooldowns now always land on whole steps of the 2-second global cooldown, so every cooldown bonus really lets you cast sooner. Eldritch Sweep and Collapse augments now take 2 seconds off their cooldown (was 1).
- Hour Wave, Bone Wave and Soul Lash have a 4-second cooldown, so their 1-second cooldown augments did nothing. Those augments now give +10% base damage instead, and the Hour Wave and Bone Wave supreme gems now take 2 seconds off (was 1), bringing the spell down to 2 seconds.
- The Energy Wave supreme gem now takes 2 seconds off its cooldown (was 1), and the Nature's Embrace supreme gem now takes off the 10 seconds it always said it did (it took 5).

### Fixed

- Sorcerer wheel: the first Special Spells augment now really lets you cast Lightning, Strong Energy Strike and Strong Flame Strike every 4 seconds. It took 4 seconds off their cooldown, but the 8-second cooldown the three share still held them, so it did nothing. It now takes 4 seconds off that shared cooldown too.
- Warlock wheel: the first Plague and Death Grasp augments now really let you cast sooner. They took 2 seconds off the spell's cooldown, but the spell's own group cooldown (12 seconds for Plague, 8 for Death Grasp) still held it, so they did nothing. They now take 2 seconds off both: Plague 10 seconds with the first augment and 8 with the second (the same 8 the second gave before), Death Grasp 6 seconds.
- The elemental and replica versions of two-handed weapons, such as the fiery dragon slayer and the icy orcish maul, are two-handed again like the originals.
- Reaver: if you had bought Raise Abomination, you now get Raise Souleater for free when you log in.
- Every stackable item now stacks up to 1000 instead of 100: great spirit and ultimate mana potions, boost potions, empty flasks, spears, throwing stars and knives, all food including feasts, gems and other valuables, soul cores, creature products, fertilisers and the rest. Tibia coins are unchanged.
- Second Wind and Clear Mind (the Vitality and Intelligence perks at 100 ranks) now really restore health and mana while you are fed and out of combat.
- Fleet-footed and the Fleetfoot forge unique no longer keep their extra speed during fights, and Long Stride now brings that speed back 5 seconds after your last fight, as described.
- Thick Skin and Hardy Blood (the Vitality and Nature Magic perks at 250 ranks) now really work: damage over time hurts you less, and poison or burning can wear off early.
- Finders Keepers and Lucky Find (the Luck perks) now always see the gold a monster dropped, so the extra coins arrive every time they should.

<!-- /vestara-client:0.44.0 -->

<!-- vestara-client:0.43.0 -->
<!-- source-archive-sha256:29250559dc69f7bc4c65f5804fac04c6055cf55792023de204274f4ac01f2c13 -->
<!-- source-content-sha256-v1:7f601755c509e3c785b4e6093d88742ce3eb9a2cd77fb301985050300815ea14 -->
## 0.43.0 — 2026-12-12

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.43.0)

### Added

- Nightblade: a third stance for Phantoms, Storm Edge (utori tempo sica, level 20). While it is on, every basic attack that connects sends lightning to up to 2 other enemies within 2 squares of your target, for a quarter of the hit as energy damage. You take 5% more damage in it. Lightning Reflexes stays the stance for one target; Storm Edge is the one for packs.
- Nightblade: every offhand dagger now has armour penetration for your basic attacks and spells. Each one rolls its own value, and higher quality and rarer offhands roll higher, from a few percent on a starter offhand up to about 30% on a top mythic one. Look at an offhand to see its roll and range.

### Changed

- The Raids window now closes by itself when your raid, dungeon or Infinity Chalice run starts, so it no longer covers the screen while monsters attack you. You can open it again any time.
- Nightblade: area spells come back much faster so you can keep cycling them on a pack: Blade Fan every 4 seconds (was 8), Dagger Storm 6 (was 8), Star Volley 8 (was 14) and Thousand Cuts 10 (was 16). Each hit deals about 15% less to keep overall area damage about the same.
- Nightblade: single-target spells follow the same faster rhythm, so early levels no longer stand around between casts: Cutthroat every 4 seconds (was 6), Throwing Stars 6 (was 8), Feint 8 (was 10), Ambush 10 (was 12) and Assassinate 12 (was 18). Eviscerate stays at 6. Each hit deals about 15% less (Assassinate about 25% less) so overall damage on one target stays about the same.
- Nightblade: Smoke Bomb's vanish no longer ends when you auto attack. You stay hidden while your basic attacks (and offhand strikes) land, and only an attack spell ends the vanish. That first spell hit is still a backstab.
- Nightblade: Thousand Cuts is now your big area spender instead of a builder. Every enemy in the 5x5 around you takes 25% more for each of your Marks on it (up to 3), and those Marks are used up, just like Dagger Storm but around you. Build Marks on a pack with Blade Fan, Star Volley and backstabs, then cash them all in with Thousand Cuts.
- Adventure Guide rewards now give potions that match your level and vocation: strong potions from level 50, great from 80, ultimate from 130 and supreme health for knights from 200, instead of always the weakest kind. The level 75 and 100 milestones and every milestone after that now also give potions.

### Fixed

- The Ironjaw Feast: the roast boars now walk to Ironjaw's table step by step, around pillars, instead of jerking and blinking forward a tile at a time. They still move at the same pace, so you have just as long to stop them.
- Critical hit numbers are easy to read again. They used a font with a blurry dark shadow that looked like a second, black number behind a white one; they now use a clean bold font with a black outline in the colour of the damage type, a bit larger than normal hits.
- Raids window: scrolling down the Expeditions list (for example to the Infinity Chalice at the bottom) no longer jumps back to the top every few seconds.
- Rain now falls at the same speed past the ground whichever way you walk. It no longer seems to freeze when you walk north or rush when you walk south. It also comes down faster, and falls right up to the walls of buildings instead of stopping short of them.
- Nightblade: the offhand dagger's extra strike now actually lands. Monster armour used to swallow most of it, so you often saw no second hit at all. It now shows as its own number shortly after each basic attack that connects.
- Town raids (the monster invasions near cities) now start at random as intended. Before, the same raids always ran in the same order after each server restart, one after the other.
- Karith, the ship captain in Yalahar, now opens the travel window like the other captains, listing the towns you have opened with him and their prices. Asking him about a town you have not opened yet still starts his trade-route mission.

<!-- /vestara-client:0.43.0 -->

<!-- vestara-client:0.42.0 -->
<!-- source-archive-sha256:2ac3d7df545c126bba3b85f62fb087bb28d8e5f7b7cc6b7af2bcb8f29444fcb5 -->
<!-- source-content-sha256-v1:84d5f88d0ebe0490614940938a01e57619c7f77a1b7a6a0b4a7999e5ac33ca97 -->
## 0.42.0 — 2026-12-11

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.42.0)

### Added

- Cyclopedia, Items: an item that a raid can reward now says so ("Found: reward of the raid ..."), for every raid that is open, including the gear each raid holds for your vocation and the others. Before, raid-only gear read "Source: unknown".
- Website: every page now shows how many players are online and how long the server has been up. The home page shows them too once the server is live.
- Website: a new "Need to touch grass" page, a leaderboard of the players who gained the most experience today, this week and this month. Staff characters are not on it.

### Changed

- The Discord buttons in the Launcher and in the game (top menu and the store's Get Coins) now lead to the new Vestara Discord, and the website's Terms link it for purchase help.
- Cyclopedia, Items: the page now opens on "All items", the whole list by name, and the search box narrows it while you type. Categories are grouped: Weapons (Swords, Axes, Clubs, Distance, Wands and rods, Ammunition), Armor, Jewellery, Supplies and Other; clicking a group shows everything in it. Swords, Axes, Clubs and Distance open "One-handed" and "Two-handed" rows under them.
- Reaver: spell damage is back to its value from before 25 November (15% lower). That increase came from a calculation that undercounted the Reaver, which in fact stood well above the Knight. The abomination's hits no longer grow as steeply with your level.
- Reaver: Eldritch Sweep costs 150 mana (was 110), Withering Wave 190 (was 150) and Soul Harvest 230 (was 180).
- Warlock: Wraith's Call and Death Grasp hit much harder (about 30% and 45% more), so they are worth casting. Blood Pact now gives three mana for every point of health you pay.
- Hemorrhage rune: its hit is now as strong as a Sudden Death, on top of the bleed.
- Chronomancer: Borrowed Time now cancels 40% of the damage it holds back (was 20%). Overclock makes you take 5% more damage instead of 10%.
- Nightblade: Lightning Reflexes makes you take 5% more damage instead of 10%.
- Launcher 0.4.23: the game client now stays in one fixed folder ("client") instead of a new folder for every version. Programs you point at the game, such as key-mapping tools, overlays or firewall rules, keep working after an update. The folder moves there once, the first time the new Launcher starts while the game is closed.
- Capstones: every capstone's influence is now a rule of its own that changes how it plays, in place of the plain stats it gave since 0.41.0. The Hemomancer keeps "mana becomes health". Each rank in the Masteries window shows the new influence with its numbers; the lines below name them per vocation. Rank 1 to 3 is written as a/b/c.
- Knight influences. Blood Frenzy: healing over your maximum health fills Bloodlust. Windfury: every square you walk gives your next swing +3/4/5% chance to start a chain (up to 5 squares). Unbreakable: you move 5/8/10% slower and gain 6/10/15% maximum health, and Resolve builds 50% faster once you have stood still for 2 seconds.
- Monk influences. Tiger Spirit: +1.5/2/3% basic attack damage for every Harmony you hold, lost when you spend it. Spirit of Water: 30/45/60% of your healing over a target's maximum health becomes a ward on them. Dragon Ascendant: 10/20/30% of the mana your spenders cost comes back as health.
- Sorcerer influences. Firewalker: standing on your own embers restores 1/1.5/2% of your mana every second. Eye of the Storm: damage you take is paid from Charge first, each Charge absorbing 0.5/0.75/1% of your maximum health, up to 30% of a hit. Restless Dead: +2/2.5/3% death damage for every spirit that follows you.
- Paladin influences. Huntmaster: +1/1.25/1.5% damage for every square between you and your target (up to 7), 5% less against a target next to you. Crusader: your healing spells strike everything next to you for 20/30/40% of the health restored. Oathbreaker: healing from potions and spells is 30/40/50% weaker on you, and what your death damage drains is doubled.
- Druid influences. Winter's Heart: you move 10% slower and monsters within 2 squares gain Chill every 2/1.5/1 seconds. Wrath of the Grove: after 2 seconds without moving, +5/8/12% earth damage and mana every second until you step. Primal Avatar: in a beast form, mana potions restore health instead (50/75/100%). Heart of the Grove: 5/8/10% of the damage party members within 4 squares take is paid from your mana.
- Reaver influences. Soulreaper: Souls no longer fade, each gives +0.5/0.75/1% death damage, and under 30% health they are all spent to heal 3% each (every 30 seconds). Frostwarden: basic attacks deal 6/10/15% less, you take 6/10/15% less damage, and monsters that hit you are slowed. Blightbringer: every monster you poisoned within 3 squares (up to 5) restores 0.3/0.4/0.5% of your health every second.
- Nightblade influences. Shadowdancer: when a marked target dies its Marks move to the next monster you hit, and every Mark you have out gives +2/3/4% movement speed. Stormblade: every 3 squares you walk store a Static stack (up to 3/4/5) for your next hit. Duelist: +5/8/12% damage with exactly one monster next to you, 5% less with three or more.
- Chronomancer influences. Epoch: when a monster dies with Delayed Time left, 50/75/100% of it moves to the nearest monster. Stillness: 20/30/40% of every hit you take lands 4 seconds later, and freezing a monster cancels a quarter of what is waiting. Quickening: Collapse and Paradox can be cast during their cooldown for 10/8/6% of your maximum health.
- Warlock influences. Lord of the Legion: each minion you have out (up to 5) restores 0.15/0.2/0.3% of your mana every second, and your minions keep hitting 4/7/10% harder; the extra maximum mana is gone. Plaguelord: 2/3/4% of the damage your curses and bleeds deal returns as mana. Sanguine Ascendant is unchanged.
- Masteries window: a capstone's influence now has its own block under "Next rank", in full sentences with the numbers of your rank. Before, it was added to the end of the rank line and cut off at the edge of the panel. The tooltip shows it on its own lines too.

### Fixed

- Cyclopedia, Items: the item list showed no rows at all, whatever category or search you used. It is back, and a little taller.

<!-- /vestara-client:0.42.0 -->

<!-- vestara-client:0.41.0 -->
<!-- source-archive-sha256:a5685449f55fa5f2c1ac08c159ebfbc51c0fb011cbe3d6251b23042d7bba22f1 -->
<!-- source-content-sha256-v1:6988cb0a1573089bb3fd160b3aba69c519edb4a998a11464480ba473bcbb6e4f -->
## 0.41.0 — 2026-12-10

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.41.0)

### Added

- Capstones now carry an influence: plain stats that fit the capstone, on top of what it already does. A Crusader gains holy damage and maximum health, a Firewalker fire damage and fire protection, a Windfury Knight attack and movement speed. The bonus grows with the capstone's rank and is listed on each rank in the Masteries window.
- The Hemomancer's influence is special: part of your maximum mana (20%, 35% or 50% by rank) is given up, and every 2 mana come back as 1 maximum health.
- Three new offhand daggers for Nightblades fill the long gap between level 130 and 400: the cobra parrier (level 220), the lionheart parrier (270) and the inferniarch parrier (300). They come the same way as the daggers of their tier: when a Nightblade gets a cobra, lion or inferniarch blade drop, half of the time it is the offhand. Both raids can also reward them.
- Cyclopedia, Items: opening an item now shows more of where it comes from. Bosses are listed and marked, and an item that comes out of a reward bag (bag you desire, bag you covet, primal bag, moonsilver bag) names the bag and what drops that bag. An item with no listed source says "Source: unknown": some things are left for you to find.
- King Arthur in Camelot can promote you (20,000 gold, level 20), like the kings and queens of the old world. Say "promotion" to him.
- Fishing now shows a bobber: when you cast, a red-and-white bobber floats on the water where your line is, and it stays there until the cast ends. When a fish bites, an exclamation mark and a splashing fish appear over it. Everyone nearby sees it, so you can tell at a glance who is fishing and where.
- Reavers can now fight with axes and clubs as well as swords. Every Reaver spell works with any of the three and scales with the fighting skill of the weapon you hold, so an axe Reaver with axe fighting 100 hits like a sword Reaver with sword fighting 100.
- Twenty new Reaver weapons: harrowed versions of the Knight's endgame axes and clubs. The soulbiter, souleater, soulcrusher and soulmaimer; the sanguine cudgel, hatchet, bludgeon and battleaxe with their grand forms; and the moonsilver axe, chopper, crusher and mace with their stellar forms. They have the Knight versions' stats with Reaver spell bonuses, count for the Reaver sets, and a Reaver who loots one of these weapons gets the harrowed version.
- The Infinity Chalice: a new endless arena in the Dungeons & Raids window, for any character from level 8, alone or in a party of up to five. Waves of creatures of your own strength come one after another, each wave stronger than the last, with more elites and mythics, until you fall or clear wave 100. Falling there is no death: you wake in your temple and lose nothing. It is fought in the tournament ring of Camelot, one party at a time: while a run is on, the next party waits.
- Infinity Chalice checkpoints: every tenth wave has a guardian, and clearing it lets your later runs start on the wave after it (the Start button in the window). Checkpoints reached alone also count in a party. A party starts where all its members have been, and meets more and tougher creatures for every extra member.
- Infinity Chalice rewards: your first run each week pays gold and experience every fifth wave, tokens and gems for every guardian, and more the deeper you go. Creatures leave no loot in the hall: coins go to your bank and useful items to your depot mail (up to 60 a run). All experience of the run, from creatures and waves alike, is saved and paid in one sum when you leave it. Further runs that week are practice: no rewards, but checkpoints and achievements still count.
- Ten Infinity Chalice achievements, for waves 10, 25, 50, 75 and 100, guardians defeated and waves cleared. Clearing wave 100 is announced to the whole server and gives a mythic title: Chalicebearer in a party, The Unquenchable alone.
- The Lord of the Legion's capstone influence is maximum mana and minion damage: your minions hit 4%, 7% or 10% harder by rank, on top of what the capstone already gives them.

### Changed

- The Nightblade's early offhand daggers are easier to find. The parrying dagger, main-gauche, nightglass parry and umbral main-gauche each dropped from two creatures; they now drop from four to six, at a somewhat higher chance. New sources include stalkers, vampires, banshees, renegade knights, vile grandmasters, nightmares and grim reapers.
- Cyclopedia, Items: the search narrows the list while you type and matches any part of a name, so "dra" already finds the dragon shield. Names that start with what you typed come first.
- Store cosmetics that were exact copies of another one are gone: the outfits Northland Raider, Snowmane Champion, Lizard Masquerader, Orbweaver and Wandering Squire, and the mounts Bloomfang Wolf and Blossom Raven. If you owned one, you own its original from your next login: Veteran Paladin, Lion of War, Dragon Slayer, Void Master, Forest Warden, Hyacinth or Mystic Raven.
- The Bloodaxe Warrior outfit is now called Bloodblade Warrior: it carries a claymore, not an axe.
- Nightblades now start on the mainland with a poison dagger (attack 16) instead of the plain dagger (attack 8), in line with the other vocations' starting weapons.
- The !bless command is gone. Henricus in Thais now sells all five regular blessings at once to everyone, without The Inquisition; the temple NPCs sell them one by one as before.
- Torches, lamps, candelabra, candlesticks, rainbow torches and the magic light wand no longer burn out. Lighting one and putting it out keeps its affixes, so a light source worn in the extra slot is a trinket you can keep.
- Gem descriptions now mark what a gem gives with + and what it costs with -, everywhere a gem's effect is shown. For example the Legion gem reads "+ One more minion slot; - all your summons deal 15% less damage". No gem's effect changed.
- A Solo Self Found character that dies with a red or black skull can now be looted by anyone, like any other player killer. Its equipment stays its own: other characters can take, sell or destroy it, but cannot wear it.
- Reavers now advance sword, axe and club fighting at the Knight's speed. Sword fighting was many times slower at high skill before, and axe and club fighting hardly advanced at all.
- Reavers can use the Knight's other axes and clubs (those without a harrowed version), raid rewards for Reavers now include axes and clubs, and exercise weapons train whichever of sword, axe and club fighting a Reaver is best at.
- The Reaver's abomination now stays with you like a Warlock's minions: it follows you up and down stairs, through teleports and onto boats, and is no longer lost when you travel far. It still waits outside protection zones.

### Fixed

- Store outfits that stood off their square now stand on it: Bloodblade Warrior (the former Bloodaxe Warrior), Ironclad Guard, the Frost, Flame, Verdant, Storm and Stone Arcanists, Sunforged Champion, Lunar Lancer, Wildling Scout and Moonstone Excavator.
- The Trophy Hunter outfit in the Store gave you the Lupine Warden look. It now gives the Trophy Hunter look.
- Rain no longer looks like it rises when you walk north: the streaks are drawn falling head first, and rain falls twice as fast.
- Rotem Valos now sells the promotion (20,000 gold, level 20); he only greeted before. Ishebad now confirms a promotion instead of staying silent.
- Warlock: Blood Lance (exevo nekro lux under Blood Oath) now sprays its needles the way you face; it always played the same spray before.
- Spell looks that ignored direction now point the right way: the Nightblade's plain slash, the cleave of a Warlock's warrior minions and the Chronomancer's Avatar of Time.
- Solo Self Found and Hardcore characters can no longer pick up equipment (weapons, shields, armor, jewellery, trinkets) that lies on the floor or in a bag on the floor, unless they put it there themselves. Loot from their own kills, chests, depots, reward chests and their own house work as before.
- Equipment a Solo Self Found or Hardcore character puts on the floor can only be picked up again by that character.

<!-- /vestara-client:0.41.0 -->

<!-- vestara-client:0.40.0 -->
<!-- source-archive-sha256:e45c95aa8b715599a9390450f0871e26bcd3b29f0b71d042598a306ae2b8325d -->
<!-- source-content-sha256-v1:c373c415e5dbc660838097939d81d3a33664703ca1b80d00db69c6b7787fd3e4 -->
## 0.40.0 — 2026-12-07

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.40.0)

### Added

- Chronomancers can conjure five time runes: Time Bomb (holy damage in a Great Fireball circle, with a clockwork explosion), Second Hand (a light holy strike), Final Hour (holy damage like Sudden Death), Stopped Clock (a little less damage, but it slows the target for 4 seconds), and Hourglass Field and Hourglass Wall runes, which leave holy fields.
- Warlocks can conjure five blood runes: Blood Bomb (death damage in a Great Fireball circle that heals you for part of the damage), Hemorrhage (heavy death damage that makes the target bleed), Soul Rend (a light death strike), and Blight Field and Blight Wall runes, which leave cursed fields.
- Druids can conjure two new Sudden Death-strength runes: Frost Lance (ice) and Thornspike (earth).
- Only their own vocation can make these runes, but anyone with the magic level can use them. Merlin in Albion sells all of them.
- Chronomancers and Warlocks can now conjure the shared runes as well: Blank Rune, the fire, energy and poison fields and walls, Fire Bomb, Explosion, Magic Wall, Destroy Field, Disintegrate, Animate Dead, Convince Creature, Chameleon, Soulfire, Stalagmite, Light Stone Shower and the magic missile runes.

### Changed

- Solo Self Found and Hardcore characters can no longer be in a guild: they cannot found one or join one. Those already in a guild leave it with the next server start; a self-found leader hands the guild to its highest ranked member.
- Hardcore characters can no longer be attacked by other players at all. Before, a guild war let players kill them.
- The Guild Masters have moved out of the temples, which were getting crowded. You now find one by the depot of every major city.
- Solo Self Found and Hardcore characters can now buy everything in the store, the homestead offers included. Nothing there gives an edge any more. Hardcore characters still cannot buy blessings.
- Reavers can now cast Grave Nova, Hoarfrost Ring and Plague Burst before their promotion. Without a stance they deal physical damage; once promoted, each still needs its own stance.

### Fixed

- The body of a Solo Self Found or Hardcore character can now only be looted by that character, also after logging back in. Other players could take its items, which let self-found characters hand items over.
- The spell list shows spell descriptions again. One broken description stopped all of them from loading.

<!-- /vestara-client:0.40.0 -->

<!-- vestara-client:0.39.2 -->
<!-- source-archive-sha256:5af4f4d8b817e795c690755a0c7e091b244500a0ea8d634cdaaf3b8bdead38d0 -->
<!-- source-content-sha256-v1:0989edcccea71f886eaf3a012d29719a3f1b2cfacdb3ebf52c9f67da8cac7911 -->
## 0.39.2 — 2026-12-07

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.39.2)

### Added

- Bonus coins in the website Shop: buying 50 EUR or more of Vestara coins at once gives 10% extra, and 100 EUR gives 20% extra.
- The website Shop shows a picture of every wing and aura in the launch packs, worn by a character as it looks in the game, so you can see what you are buying.

### Changed

- The Shop's packages and prices are final. Launch packs now hold more coins than buying coins directly: Wanderer 1,250, Pathfinder 2,500, Vanguard 4,800 and Founder 7,500. Packs bought before this change get the extra coins too.
- Reaver: while you fight, your Stitched Abomination now blasts every monster beside it every 8 seconds, in your stance's element (death, ice or earth). To make room for it, its normal hits are a little weaker: it now deals about the same to a single monster and clearly more to packs. The Harrowed Moonsilver set's extra abomination damage applies to the blast too.
- Reaver: Bone Ward is stronger. It now absorbs 8% of your maximum health plus 1% per Soul (was 6% plus 1% per Soul), so it still helps when you have few Souls left.
- Warlock: every minion now learns its first ability as soon as it can rise, instead of many levels later. Warriors Cleave from level 12 (was 40), Guards Shield Bash from 30 (was 80), Archers Volley from 50 (was 90) and Mages cast Hex Bolt from 60 (was 100).
- Warlock: Dark Communion now drives your minions berserk. They deal 10% more damage, attack 30% faster and use their abilities more often, and a red aura shows on them while it is on. It no longer raises your own damage.
- Warlock: Bone Shroud now reduces damage taken by 10% (was 8%) and your damage by 8% (was 5%). With the Blood Oath, Bloodlust now gives 10% more damage (was 8%); Clotting is unchanged.

### Fixed

- Warlock: your minions now deal damage to anything within 7 squares of you. Before, a minion that stood more than 4 squares from you dealt nothing at all, so Mages, Archers and the minions of a Warlock fighting from range often hit for zero.
- Warlock: Warriors', Guards' and Archers' hits are no longer cut by a monster's shield and armor, which could take away up to half of each hit. Minions also haste themselves now and then, so they keep up when you are hasted.
- Reaver: the Stitched Abomination is much faster and hastes itself now and then, so it keeps up with you instead of trailing behind and missing most of its hits. Its hits are no longer cut by a monster's shield, and in a stance they deal that stance's element like your spells, so it deals the damage it was always meant to.

<!-- /vestara-client:0.39.2 -->

<!-- vestara-client:0.39.0 -->
<!-- source-archive-sha256:620334deb9d1786511a5eb3aa5a9d10949e781af4d15804d3bbea3330cd1bd76 -->
<!-- source-content-sha256-v1:a847456c4909a1b4fa852437b8e329a20e270bbad05e648a7caa0d1d6138cec2 -->
## 0.39.0 — 2026-12-06

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.39.0)

### Added

- The website has a Shop: log in, pick a package of Vestara coins and pay with PayPal, and the coins are added to your account for the in-game store, even while you are playing. Your account page now shows your total coin balance and your purchase history, and the terms on the website now explain the purchase and refund rules.
- The four launch packs (Wanderer, Pathfinder, Vanguard and Founder, from 20 to 100 EUR) are sold in the website Shop, once per account. Their wings and auras unlock on every character of your account, also ones you make later, and their premium days and coins come with them. They arrive within a few seconds if you are playing, or the next time you log in, and your account page lists each pack with its coins, premium days, wings and auras and whether they have arrived.
- Guild wars: a guild leader can challenge another guild from the new Wars tab of the Guild window, with a kill limit, a number of days and gold from the guild bank at stake. The other guild's leader accepts or declines; an unanswered challenge runs out after three days and the gold goes back.
- A war ends when one guild reaches the kill limit, when its time runs out (most kills wins) or when a leader surrenders. The winner's guild bank gets both stakes; a draw gives each guild its gold back. Members see each other as enemies as soon as a war starts, without logging out.
- The website has a Wars page: the wars being fought with their kill counts, challenges waiting for an answer, finished wars and their winners, and every kill of each war. A guild's page lists its wars too.

### Changed

- Looking at another player no longer puts green text in the middle of the screen: the look card next to the mouse shows it all instead. Their guild now sits on top with its coat of arms in the corner, its title, level, members and how many are online, when it was founded and who leads it, and the card also shows their party size.

<!-- /vestara-client:0.39.0 -->

<!-- vestara-client:0.38.0 -->
<!-- source-archive-sha256:b740eca42cefb4cc2d1766386f0a199f7162f250ad6632eda76b3ffc1e9a7a3d -->
<!-- source-content-sha256-v1:93d81f029360b96f998eebd7114798a081bbd8a4b89b4377b34b53d5808f91ac -->
## 0.38.0 — 2026-12-06

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.38.0)

### Added

- Guilds can now have a coat of arms. The guild leader or a vice leader designs it in the Guild window (Overview, Coat of arms): pick a shield, how it is divided and two colours. It shows in the Guild window and on the guild's website page.
- The Heraldry node of the Guild Charter now adds an emblem to the coat of arms (a lion, eagle, wolf, dragon, sword, tower, crown and more) in a colour of your choice, and a border. Guild crest colours set earlier become a coat of arms in the nearest colours.
- Looking at another player (shift-click, Look or the battle list) now also shows a card next to the mouse with their level, vocation, titles, Hardcore or Solo Self Found mark, Legacy rank, and their guild with its rank, nickname, guild title and coat of arms.

<!-- /vestara-client:0.38.0 -->

<!-- vestara-client:0.37.0 -->
<!-- source-archive-sha256:23316bf25f96092f071badf54bfd9ac7c31fb0cb559a01cd5eb3075eec3f7d5f -->
<!-- source-content-sha256-v1:ca82e019967f04b9500dca9db233a9d50e65207ac9806c3abbbf572f9f64bf61 -->
## 0.37.0 — 2026-12-06

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.37.0)

### Added

- Guild Masters now stand in the temple of every major city. Talk to one to found a guild (say "found") or to open the Guild window.

### Changed

- Guilds are now founded only with a Guild Master; elsewhere the Guild window tells you where to go. The !guild command is gone: open the Guild window with its button, or at a Guild Master.

<!-- /vestara-client:0.37.0 -->

<!-- vestara-client:0.36.0 -->
<!-- source-archive-sha256:06516acbd82a46c12de9e042cdbdbcff3042de4cc31150fd68cd34500963dfc8 -->
<!-- source-content-sha256-v1:c05c90b565971df3c405a81be2924988d1b7d9eca6ebd0b0eb2ec4e3f4831dab -->
## 0.36.0 — 2026-12-06

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.36.0)

### Added

- Guilds: you can now found your own guild in game. It costs 100,000 gold and needs level 50. Open the new Guild window with its button or by saying !guild. Guild names, nicknames and guild titles cannot use rude or staff words.
- Guild leaders and vice leaders can invite players (online or offline), remove members, set nicknames and write a message of the day. A player whose invite was taken back or declined can be invited again after a day. The leader can promote, demote, pass on the leadership or disband the guild. Every change appears in the guild log.
- The website now has guild pages: browse every guild, search by name, and see each guild's level, leader, members, ranks and who is online. Guilds can be sorted by level.
- Guild Renown and guild levels: members earn Renown for their guild by gaining levels from level 50, killing bosses together with guildmates, completing quests, winning raids with a guildmate and finishing Task Board tasks. A guild that wins a war gains 500 Renown.
- Each character can earn up to 1,000 Renown a week. Renown is never lost, and it raises the guild's level up to level 30. The Guild window shows your guild's level, the progress to the next level and everyone's Renown this week. Solo Self-Found and Hardcore characters earn no Renown.
- Guild Charter: guilds get one charter point per guild level to spend on bonuses for every member, in four branches: Warband, Prosperity, Wayfarer and Fellowship. The leader and vice leaders unlock them in the new Charter tab of the Guild window, paying with gold from the guild bank; the biggest ones also need gold tokens that members hand in. Only the leader picks the guild's one keystone.
- Charter bonuses include more experience in a party with a guildmate, more magic damage, more damage to bosses, less experience lost at death, faster attacks, more gold and loot, lower market fees and boat and carpet fares, longer-lasting food, extra speed, faster stamina while logged out, more guild hall hireling yield, faster skill training in the guild hall and a higher member limit (up to 60).
- New members get charter bonuses 48 hours after joining (12 hours with the Kinship keystone). Each spent point costs 5,000 gold a week from the guild bank; if the bank cannot pay, the bonuses pause until it can. The leader can reset the charter for half the gold back, after which nothing can be unlocked for 7 days. Solo Self-Found and Hardcore characters get no charter bonuses.
- More Charter bonuses: 3% elemental resistance with three sworn guildmates nearby (Iron Oath), free boat and carpet travel (Wanderers), +2% experience for every member (Kinship), and a guild hall goods storage that holds twice as much with five times the daily take (Guild Vault).
- War Banner (Guild Charter): the leader or a vice leader raises it from the Charter tab, and guildmates within 7 squares get +4% damage and healing for 10 minutes. The guild can raise it once every 2 hours; with the Ironbound keystone every hour, and it also gives +5% maximum health.
- Guild Recall (Guild Charter): teleport to your guild hall's door or your home temple once every 6 hours, outside a fight, from the Charter tab. It does not work in raids, boss rooms, arenas or other places you cannot log out from. Waystones add the temple of every city you have found, and the Wanderers keystone makes it every 2 hours.
- Heraldry (Guild Charter): the leader and vice leaders choose a guild title and two crest colours. The title shows when someone looks at a member, and the title and crest show in the Guild window and on the guild's website page.
- Shared Hunt (Guild Charter): guildmates in your party within 10 squares also get the bestiary kill and the Task Board kill when you kill a creature they did not get credit for.
- Guild pages on the website now show each guild's Guild Charter: every node, its rank and what it does.
- Run your guild from the website: on the new My guild page of your account you can accept or decline invites, invite and remove members, promote, demote, set nicknames, write the message of the day, leave, unlock charter nodes and set the heraldry. The game applies each change within a few seconds, with the same rules as in game, and the page shows its answer.

<!-- /vestara-client:0.36.0 -->

<!-- vestara-client:0.35.2 -->
<!-- source-archive-sha256:12a26e5eeef15ab228216a43d31d82a3f6b57eefc43aebd87b27a29b926bedd8 -->
<!-- source-content-sha256-v1:52d96552f8b2d7d8a69dc446e659e61b457fcd86ecf1aad75be4c495240615e2 -->
## 0.35.2 — 2026-12-05

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.35.2)

### Changed

- Gems from the daily reward calendar can't be rerolled or combined at a gem shrine. They can still be set into sockets, and come back as calendar gems when taken out, salvaged or transferred.
- New characters start with level 1 health, mana and carrying capacity (150, 55 and 400). Characters waiting for deletion count toward the 10 per account on the website too, as in the game.
- Mentoring: a Hardcore or Solo Self Found character no longer claims the mentor's rewards from recruits; they stay for another character of the account.
- The bot's online config sharing is switched off.

### Fixed

- Homestead: when a housemate's notice to leave runs out while they are away, their hirelings' work is counted up to the end of the notice, not for the days after.
- Launcher: if an update of the launcher itself gets damaged (for example by antivirus software), the launcher opens anyway and updates again, and running Setup repairs it. A launcher update that fails no longer restarts over and over: you can play and press Try again.
- A party member who died in a raid and then presses Leave now really leaves: no reward for that run, and they can queue for another raid at once.
- A nemesis can no longer rise inside a raid arena, where nobody could reach it.
- A damaged hotkey file no longer stops the game client from starting.

<!-- /vestara-client:0.35.2 -->

<!-- vestara-client:0.35.1 -->
<!-- source-archive-sha256:32640d160d6c08ee29cdb7adb2037ec8147aa047b3ce9ca2e92b217efc2e8440 -->
<!-- source-content-sha256-v1:5dea7e3ce4b22ba8c624de4de4c1bba4fe07ce699c172ff279b5053302e5f5ba -->
## 0.35.1 — 2026-12-05

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.35.1)

### Changed

- A remembered account name and password are now locked with Windows' own protection for your Windows account: no other account, PC or copied settings folder can read them. Saved logins from before carry over the next time you log in.
- The server saves every 2 hours instead of every 15 minutes, and warns 10 seconds before: the game, monsters included, pauses for a moment while every character is saved.
- Daily rewards: the monthly reward track now belongs to your account. All your characters share it, with one claim a day per account.
- The game client download is smaller: it no longer carries files that only the developers use.
- A Vestaran cache only opens while you carry it, not from the floor or from a corpse.

### Fixed

- Daily rewards: a supply day now lists only the potions you can use at your level, strongest first, then the runes, under a clear "Choose your reward" label. Before, it started on the plain health potion, so claiming without opening the list gave 10 of those.
- The Dungeons & Raids window shows the raids again instead of staying on "Loading...". Other windows with a lot to show (task board, forge, homestead and more) no longer go blank when their information grows large.
- Trading with another player: the trade is refused if an offered item's gems, forge tier or forged choices changed after it was offered, as it already was for its affixes.

<!-- /vestara-client:0.35.1 -->

<!-- vestara-client:0.35.0 -->
<!-- source-archive-sha256:7be7c720b40b2499d4dcca5507af0e04cf09f75adc5879cba35daf02f164fd65 -->
<!-- source-content-sha256-v1:54e15f3188191ae9bfdcb44efa38e9f21641baf707d74269ad1f8491070492e6 -->
## 0.35.0 — 2026-12-04

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.35.0)

### Added

- Merlin gives Sir Gawain's knights a discount on runes and potions in Camelot: a Knight of Camelot gets 5% of the price back, a Champion of Camelot 10%. The shop shows the normal price and the discount is paid to your bank right after each purchase.
- The Five Statues: a new questline for Lightbreakers (level 600). Merlin's Echo in the hall of portals has a task behind each of the five statues: find what is hidden deep inside, thin out its creatures and recover what they carry. Each pays experience, gold, task points and an achievement, and all five together reveal what the statues watch.

### Changed

- Ironjaw no longer gives experience for the kill itself, like every other raid boss. The raid's own reward is unchanged.
- Homestead: putting a working hireling back in its lamp no longer restarts its working hours.
- Website: wrong passwords are now counted per account and per network. Someone guessing your password from elsewhere no longer locks you out of the website.
- Website: when the email address of your account changes, the old address gets a message about it.
- Nightblade and Reaver: Ambush, Phantom Rush and Shadow Step no longer carry you across a quest barrier or another square that reacts to being stepped on. A rooted Reaver can't use Shadow Step to leave the root.
- Chronomancer: the second wave of Temporal Cascade now counts as the spell itself. It feeds your Delayed Time pools and gets the bonuses your talents and items give Temporal Cascade.
- Reaver: Cold Embrace heals from the damage you actually take, after shield and armour. A blocked hit no longer heals.
- Chronomancer: a Spell Echo of Slow Time or Dilation Field slows again but no longer counts as one more slow toward a freeze, and Time Lock holds only once per cast.
- Nightblade: the Storm Stars art adds its Static stacks once per cast, not again on a Spell Echo.
- Warlock: a weaker curse no longer replaces a stronger one on the same monster. A Mage minion's Hex Bolt or a Hex leaves your Plague running while the Plague still has more damage left.
- Warlock: an army above its limit (after taking off the Legion gem or a minion-slot item) loses its weakest minions until it fits.
- Warlock: blood spells always cost health, also under a magic shield.
- Nightblade: any attack ends the vanish, including runes and thrown weapons. A rooted Nightblade can't dash out with Ambush or Phantom Rush.
- Chronomancer: a Spell Echo of Time Fracture repeats its strikes only, not the collapse and its rewards.
- Market: listing, buying, cancelling and bidding take at most one action every half second, and exact-item listings count towards a limit of 100 per character, like normal offers and auctions.
- Appraiser (Intelligence 400): the 5% bonus never raises a sale above the cheapest price an NPC sells the same item for. Loot that no NPC sells still gets the full bonus.
- The bank commands !deposit, !withdraw and !transfer only take whole amounts of at least 1 gold.
- House auctions: a bid must be covered by your bank balance even when it only raises the price for the current leader.
- Hardcore and Solo Self Found characters can't give away or receive a house.
- Accounts are now created on the website (vestara-ot.com/register), where your email address is confirmed. The login window's "Create an account" link opens it. Creating characters for your account still works in the client.
- Logging in: after 10 wrong passwords from one connection within ten minutes, further tries are refused for ten minutes.
- Store name change: the new name follows the rules of a new character (3 to 18 letters and single spaces).
- Character names: a staff word such as "God" or "Admin" is refused in any capitalisation, and so are names with a space at the start or end or two spaces in a row.
- An account can hold at most 10 characters, in the game client as on the website.
- The five places behind the portals of the heaven hall are now Albion's final hunting grounds: seraphs, cantors, archons and virtues in the walled fortress, moonsilver demons in the lava cave, judicators and false angels in the purple caverns, moonsilver dragons on the cliff island and ophanim in the library.
- Sir Gawain's Moonsilver Demon hunt now needs Lightbreaker, since the demons live behind the heaven portals.

### Fixed

- The Oracle's starting kit for the mainland now always arrives whole, also when you carry a lot. If there is no room for its backpack, it waits in your depot inbox.
- Raid wins count for quests that wait for them (Beyond the Chasm, Rectrix's examination) also when you helped after claiming the week's reward.
- A party leader can no longer start a new raid while the party is still fighting a raid they started.
- Homestead: a housemate who takes over the house keeps their hirelings and stations.
- Homestead storage and guild storage only take whole amounts, and your backpack is saved together with the storage.
- The game client starts again. Client 0.34.0 stopped at launch with "Unable to load 'gamelib' module".
- House auctions in the Cyclopedia: the confirmation windows for bidding, moving out and house transfers open again.
- Hardcore and Solo Self Found: items and coins that fall to the floor because another player's backpack was full now count as left by that player, and so do items another player puts into the corpse of your kill, also after the corpse decays. Self-found characters can't take either.
- Sorcerer: Aura of Exposed Weakness now adds its 8% elemental damage against exposed monsters. Aura of Sapped Strength no longer stacks with Wither and Dazed (the strongest applies).
- Reaver: the Soulreaper form comes back after its rest while you stay at 10 Souls.
- Chronomancer: Rewind works right after logging in or respawning, and costs nothing when there is no moment to return to.
- Trading with another player: if one of the two items can't be handed over, the whole trade is cancelled and both players keep what they had. A full backpack's own bags now count as room.
- Market: buying the same amount from one offer twice now reduces the offer both times.
- Market: creating two identical offers in a row now creates both.
- Houses lost for unpaid rent or inactivity can be bid on again.
- House rent warnings now come once a day; several server restarts on one day no longer count as several warnings.
- The house kick spell only works on players in the house you are standing in.
- The Store no longer charges again for something you already own (for example the charm expansion) when the Store window was out of date.
- A character can no longer be disconnected by someone else trying to log in to it without the password.
- Website sign-up: if the confirmation email could not be sent or never arrived, you can sign up again with the same name and address right away instead of waiting 48 hours.
- Website: changing or resetting your password now also cancels any email-change link that was still open for your account.
- Adventure Guide: the route arrow now leads to the stairs into the cave instead of straight at the monsters below at six more hunts (Ab'Dendriel's trolls, Venore's swamp trolls, Mintwallin, the Port Hope water elementals, Roshamuul's prison and Meriana's gargoyles).
- Adventure Guide: routes to the Oramond minotaurs, the guzzlemaws, the Hive, Nargor, Okolnir and Yalahar's Alchemist Quarter no longer end at the stairs next to the temple or harbour: they lead on to the hunting ground.
- The Envoy of the Heavens (the first boss of the Moonsilver raid) and the Sunfire Dominion no longer look like they are walking on the spot while standing still.

<!-- /vestara-client:0.35.0 -->

<!-- vestara-client:0.34.0 -->
<!-- source-archive-sha256:68d50b19dfe6c53ebc85b84152820979ecc16690760f67e7c180afe9d2383561 -->
<!-- source-content-sha256-v1:12415f59d9d5cd169cef7dbe6b590b8a70ca3cdb4d83da1843c8d93a40e9cd1f -->
## 0.34.0 — 2026-12-02

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.34.0)

### Added

- Munster's Cellar, Rookgaard's own dungeon raid: from level 3, alone, once a day, in the Dungeons & Raids window, for characters who have not chosen a vocation yet. Face Munster, King of the Cellar, in a small stone cellar: step out of the red squares his cheese lands on, kill the rats he hides behind, and stand on the cheese when the whole floor turns red. Six minutes, no difficulty prompt, and the warnings leave a new character time to walk.
- Beating Munster pays a katana or a mace, whichever you fight with, rolled with the raid's rarity odds (never common), plus a little experience (never enough to reach level 10), 100 gold, five small health potions and the achievement Cellar King.
- Rookgaard teaches Vestara's own systems now: The Ways of Vestara, five short lessons in the quest log, each from a villager, with small rewards, an achievement for the raid, and the Adventure Guide leading you from one teacher to the next.
- The lessons: Seymour at the academy shows you the Bestiary (kill ten rats and the rat's page opens), Obi hands you a rare wooden shield and explains rarity, bonus lines and stars, Norma at the bar sends you to your first Task Hunt bounty, Dallheim on the east bridge calls a rat raid, and Paulie the banker reminds you of the daily reward in the Calendar.
- Rats at the Gate: Rookgaard's own raid. A warning on your screen, then three waves of rats in the village square, the last led by Munster. It happens a few times a day by itself, and Dallheim can call one for you. Only players on Rookgaard see its announcements. The old rat invasion that dropped thirty rats on the village with no warning is gone.
- The rarity, stars and daily-tasks tips of the tutorial now also show on Rookgaard, at the moment a lesson makes them matter.
- Your beta account carries over to launch, with your beta titles: log in on vestara-ot.com with your usual account name and password, add an email address, and create your launch characters there. Beta characters, coins and premium stay in the beta. New players can sign up on the site and make their characters right away; everyone starts at level 1 when the Gate opens on 18 December.
- Solo Self Found: a new character mode next to Normal and Hardcore. A Solo Self Found character never trades, uses the market, sends or receives parcels or bank transfers, and only loots its own kills and items nobody else left behind; the store sells it cosmetics and services only. Unlike Hardcore it keeps its mode after dying, can be blessed and plays by the normal PvP rules. Pick it when you create a character in the game or on vestara-ot.com.
- Solo Self Found characters wear their own plate in the top left of the game view, and Hardcore and Solo Self Found characters gain experience together in a party.

### Changed

- Task Hunt daily bounties on Rookgaard ask for 25 kills and pay 25 hunting points (they used the mainland's 50), so a level 3 can finish the first one in a quarter of an hour.
- Sorcerer and Druid masteries look stronger: Meteor Storm now drops flaming comets that burst in cinders, Restless Dead sends out skull spirits that drift after you as wisps, Ice Lance throws a real ice spear and Barkskin wraps the healed player in bark.
- Every new character starts with all combat skills at 10 and magic level 0 (they used to start at 12 and 2). Characters already made on vestara-ot.com for launch start with the same values.
- More Druid and Sorcerer masteries got new art: Blizzard gathers in rime pillars and collapses in a frost nova that throws ice shards, Shatter bursts in shards and throws real frost shards, Overgrowth erupts in thorns and roots, Thornfield's brambles look like brambles, and Scorched Earth and Firewalker's embers leave burning ground and glowing coals.
- You can now see Druid holds on monsters: a Frozen monster stands in a block of ice, which shows it can be Shattered, and a Rooted one has roots around its feet, both for exactly as long as the effect lasts. A Sorcerer with Eye of the Storm crackles with lightning while charged (10 Charge or more, when the storm also makes them faster).
- Tempest and Chain Lightning throw real storm bolts: each Tempest strike bursts in white-hot lightning on the monster it hits, and Chain Lightning's arcs leap from enemy to enemy as crackling bolts.
- Strangling Vines now visibly wraps every monster it seizes in vines, and its lashes leave when the strike lands and take hold when they reach their target.
- Knight and Paladin big moments look stronger: the Eye of the Gale is a ring of steel around you, Rupture bursts in blood geysers, Unbreakable shows a shield and circling plates for as long as it lasts, Sanctified Ground glows with holy light from the moment you cast it, and Deadeye's target carries a reticle while crits are left.
- A Monk in Tiger's Fury now burns with an orange outline for as long as the Fury lasts.
- The Monk's Dragon Ascendant now summons its own spirit dragon, gold with crimson trails, instead of the blue water dragon.
- The Chronomancer's Clock Hand (14 squares, was 10) and the Warlock dragon's Umbral Breath (22 squares, was 13) now hit everything their art shows.

### Fixed

- Meteor Storm's meteors now burst and hit when they land, not a moment before. Restless Dead's spirits no longer flicker double while they run, chase an enemy that walks away, and their blast now shows the full area it hits. Ice Lance now flies on from its target once the strike gets there, lighting each tile as it passes.
- Druid beast forms: your spell bar now shows the real cooldowns. After you change shape, Beast Strike, Beast Cry, Beast Fury and Beast Instinct show the cooldown of the move they do in your new form, the other form spells show the 4 seconds before you can shift again, and Pounce's reset clears its icon. A beast move also keeps its cooldown when you change shape and come back, instead of being ready early.
- Spell cooldowns on the action bar now always follow the server: a cooldown that a mastery, gem or Monk harmony shortens or resets updates at once instead of counting down the old time, and shared cooldowns (Strong Strikes, Ultimate Strikes, Great Beams, Bursts of Nature, Focus spells) now show on every spell that shares them.
- The spell list and tooltips show the right cooldowns: Intense Recovery 60 seconds, the druid forms' shared 1 second and no shared cooldown for Restrain Power. The cooldown bar lights the right icon for Great Beams and Bursts of Nature.
- Magic Patch and Mud Attack no longer share a cooldown, and conjuring a Wand of Darkness no longer locks Enchant Staff for 30 minutes. Find Fiend and Lesser Front Sweep now show their cooldowns on the action bar.
- The spell list no longer shows Mentor Other, which was removed from the game, and the buff icon you get from a monk with Virtue of Justice now explains that buff.
- Blizzard's strikes and its collapse, and Shatter's shards, now hit when their missile lands instead of the moment it is thrown. Enemies frozen by a Blizzard stay held until the collapse's shard reaches them.
- Tempest's strikes and Chain Lightning's arcs now hit when their bolt reaches the monster, not before it gets there. Arcs to enemies farther away take a moment longer to land.
- Arrow Volley's waves and Split Arrow's second arrow now hit when the arrows land, not while they are still in the air, and Arrow Volley's arrows point the way they fall. Unholy Flash's jump shows when the curse arrives.
- The Chronomancer's Epoch and Last Moment leaps and the Warlock dragon's Blight Orb now strike when their missile lands. Blight Orb marks the whole 5x5 it hits and no longer leaves a toxic pool that did nothing.
- Area spells of the Reaver, Nightblade, Chronomancer and Warlock now show every square they hit. Many looked much smaller than they were, such as Red Tide, Paradox, the wide Blade Fan, Crimson Wave, Heartpiercer, Detonate and the dragon's Grave Roar. Apart from Clock Hand and Umbral Breath, what they hit has not changed.
- Blood Boil no longer draws a long cone it does not hit, Red Tide no longer leaves a pool, and Plague and Crimson Plague no longer leave ground that looks dangerous but does nothing.
- The Hallowed Earth gem now really makes Sanctified Ground last longer; the ground used to vanish after its normal 4 seconds.
- The Paladin's Ricochet and the Knight's Shield Bounce now hit each enemy when the arrow or shield reaches it, not while it is still in the air. Damage and number of bounces are unchanged; a full chain takes a little longer.
- A Shield Bounce repeated by Spell Echo now deals the echo's reduced damage on every bounce (later bounces could hit at full strength), and it no longer cuts short the first shield while that is still bouncing.

<!-- /vestara-client:0.34.0 -->

<!-- vestara-client:0.33.1 -->
<!-- source-archive-sha256:9d7289a8a1eb7987129bcd7ddc5b1daa3737dd9d2a1e5bccbde29bf136ac69e3 -->
<!-- source-content-sha256-v1:90c05f4d98e2ad8e77bc2318ef789798371ce3b3dd4ead370adff02d2f24272d -->
## 0.33.1 — 2026-11-30

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.33.1)

### Changed

- Logging in is now encrypted: your account name and password travel over a secure connection (login.vestara-ot.com) instead of plain text. Your saved login carries over, so you don't need to type it again.
- Your game connection now uses Vestara's own encryption key instead of the one every server shares, so nobody can read your session off a shared network. Update through the Launcher as usual; an older client can no longer connect.
- The built-in bot is heal-only: it casts healing spells and uses potions. Edited bot scripts are now put back the next time the bot loads. Other automation (hunting, targeting, looting, or scripts that gather, skin, fish or garden for you) is not allowed and can get your account banned.
- A long run of Perfect skill checks while mining, gathering herbs or skinning no longer gives extra materials after 30 Perfects in a row. High-quality items, experience and streak milestones are unchanged.
- Tintagel, the fortified coast town in Albion, has fallen to the light: radiant zealots, inquisitors and templars now hold its streets. Sir Bors' Tintagel quest is now for level 400 and ends with a new champion, Lucerne the Lamplighter, with bigger rewards.
- The Hollow Grove's clearing has been redecorated.

### Fixed

- Wings and auras now play their animations in the Store previews and in Customise Character, instead of standing still.
- Albion's sea isles and caves no longer show stray walls, statues, helmets and black squares: the Lyonesse keep and its village now look as intended, with red roofs and stone walls, and the caves, castles and fortress have their proper rock and borders.

<!-- /vestara-client:0.33.1 -->

<!-- vestara-client:0.33.0 -->
<!-- source-archive-sha256:4ba12f547c356f6a2e5f1c6c9e2da886ee3092e8cb5f8af3c825fc86248a2dbd -->
<!-- source-content-sha256-v1:acee53b56618722eb63e392d9e2aef795c1498ddcc31031231a304a2d995d76e -->
## 0.33.0 — 2026-11-29

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.33.0)

### Added

- Two of Albion's sunken hunting grounds can now be reached: a cave mouth on Albion's south beach leads down to the orc warren, and Ferryman Cadoc now rows to Gull Rock, a little islet with a way down into the ruined caves (Boatman Ifor rows you back).
- Albion's far-flung hunting grounds are now whole: the great walled fortress has its upper floors and the dungeon beneath it, and the purple caverns, the lava cave, the ruined caves and the sea keep have all their floors, with monsters to match.

### Fixed

- The minimap that comes with the game is up to date again: it shows Albion, its isles and caves, and the other map changes of the last month.

<!-- /vestara-client:0.33.0 -->

<!-- vestara-client:0.32.0 -->
<!-- source-archive-sha256:9694b4deccfcc1cb5f6865f11a1642c806198cfe342c20bd42397669c46b6285 -->
<!-- source-content-sha256-v1:d044d66cf6d5734f6735b236821d2b64eabe15f21e92b38182b1814df32c594f -->
## 0.32.0 — 2026-11-28

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.32.0)

### Added

- Dave, a friendly hill giant by Camelot's gate, has a problem: Evil Dave. He looks exactly like Dave, took Dave's lunch and his favourite rock, and now lurks on the plains west of Albion. Sort him out (from level 100) and earn the title The Real Dave.
- Meet Billson and his corgi Reg in Camelot's hall, south of the tournament ring. Reg is starving (he says), so bring him something to eat. Billson himself is happiest with a beer in his hand: buy him one and he might tell you what he has heard around town.
- New quest from level 300, The Green Knight: Sir Gawain never paid his debt in the Green Knight's beheading game, so you go in his place. Strike the blow at the Green Chapel south of Albion, then spend three days hunting with Lord Bertilak and his lady in the green wood. Keep your word in every exchange: the return blow shows how honest you were, and a guest who lies every day may not keep their head. Earn the title Faithful Knight, Knight of the Green Girdle, or worse.
- Sir Gawain in Camelot now gives 14 hunts for Albion's creatures, from level 100 up to the radiant knights at level 500, shown in the task window. Run up to three at once. The first time you finish a hunt it pays experience, gold and task points. Finish more to rise from Squire to Knight of Camelot (a title, and 5% more damage to Albion's creatures) and Champion of Camelot (a title and the Radiant Templar outfit).
- New quests on Albion's isles: free Tintagel from the Lantern Mother (level 150, Sir Bors), give Tam the Drowned peace on Lyonesse (200, Old Meg), close the Morning Star's log in Stormkeep (250, Harbour Master Elwyn) and free Sir Agravaine on Gorre (450, Sir Galahad). Free all four to become Warden of the Isles: a title, and Albion's creatures deal you 5% less damage.
- King Arthur's Beyond the Chasm continues, now from level 600: learn what the light made of his knights, give them rest in the Fallen Table raid, and hear from Merlin what really answered Excalibur. Finish it to become a Lightbreaker: a title, 3% more damage for good, and the hall of portals beyond the chasm opens for you.
- Small jobs in Albion from level 100: chase off the wolves for Hob, bring Old Meg her fish, and take Sir Bors' supplies to the boatmen on the isles. Sir Dinadan holds duels in the tournament ring: beat all three of his fighters to become Champion of the Lists.
- Albion is open! From level 100, King Tibianus in Thais sends you across the sea as his envoy, to find his son, Royal Ambassador Royrin Elver, and greet King Arthur of Camelot. The royal ship in Thais harbour sails there for envoys only. Albion is built for heroes of about level 400, so expect to die if you go early: go to explore, and stay close to Camelot.
- Albion is a real town: 83 houses to rent, including farmsteads with their own yards, cheap flats and the Pendragon Hall guildhall. Finish The King's Envoy and Royal Ambassador Royrin Elver can make you a citizen.
- Meet the legends of Camelot in Albion: Merlin (potions and runes), Sir Bedivere (weapons and armour), Sir Percival (archery), Sir Gareth and Sir Ector (food), Sir Lucan (bank), Sir Galahad (healing), Sir Bors (tools and general goods), Queen Guinevere, Sir Gawain, Sir Dinadan at the tournament ring and Lady Lynette, along with guards and townsfolk.
- New quest, Camelot's Needs: help King Arthur's people and Sir Kay, Camelot's seneschal, will buy nearly all your loot in one place.
- The town crier in Thais now calls for royal envoys.
- New hunting grounds around Albion: a walled island castle, an island keep and hamlet, a storm-battered sea keep, a cliff island with caves, a great walled fortress, a fortified coast town, an orc warren, Merlin's library under Camelot, purple rock caverns, a lava cave and a ruined cave complex. Five of them can be reached through the portals in the heavenly hall beyond the chasm.
- Ferryman Cadoc in Albion harbour rows you to the isles of Gorre, Lyonesse, Stormkeep and Tintagel for 200 gold, and a boatman on each isle rows you back.
- New raid: The Hollow Grove, for four players of level 150 and up, resets daily. Hollowbark, a rotted grove guardian, binds players together with roots, spreads growing spore patches and sprouts seedpods. Burn the pods next to him to weaken him, or they grow into treelings that heal him. Gives gear for your level, gold, tokens and experience up to level 260.
- New raid: Ghazbaran's Proving Ground, for five players of level 250 and up, resets weekly. The demon general switches between a brute stance with a cleave the tank must turn away and a caster stance raining hellfire, dooms a challenger the group must stand with, and calls two lieutenants who must die together. Gives gear for your level, gold, tokens and experience.
- New raid: The Knights of the Fallen Table, for six players of level 600 and up, resets weekly. Three of King Arthur's knights, hollowed out by the silver light, fight at once and take angel forms when wounded. Each knight that falls heals and strengthens the others, so bring them down evenly, and interrupt Sir Lamorak's false grail. Gives level 400 to 600 gear, gold, tokens and experience.
- The skills window has a new Quest Bonuses section that lists the permanent boosts you have earned from quests. Hover over a bonus to see which quest it came from.
- New quest: Rectrix Marmalade at the Edron Academy has an examination for players of level 400 or higher. Defeat Ferumbras in his raid with the hard trials set to Hard or harder, then report back to her for 5% more damage with spells and runes for good, 100,000 gold, a Ferumbras doll, the achievement Top of the Class and its title.

### Changed

- The Radiant Templar outfit is no longer sold in the store. It is now the reward for becoming Champion of Camelot. If you already bought it, you keep it.
- Ferumbras hits much harder: faster, stronger bolts, a heavier melee and stronger mechanics, plus Arcane Attrition, a steady drain on the whole party for the entire fight. Bring a healer unless your group is very well geared.
- The False Ascension is harder too: the Envoy and Lucifer drain everyone's health throughout the fight, and their marked attacks, Counterfeit Halo and Hollow Benediction hit harder. Bring a healer and stack four on the blessed player to be safe.
- The game's art, sounds and data files are now protected in the client. Because of this, this update downloads them once more, so it is larger than usual.
- Cyclopedia houses: selecting a house now shows a picture of it as it looks in the game, floor by floor, like in Tibia; click the picture for a larger view. The floor plan is still one click away with the Plan button. Houses in Albion and Camelot show their floor plan for now.

<!-- /vestara-client:0.32.0 -->

<!-- vestara-client:0.31.0 -->
<!-- source-archive-sha256:02ca10016839a85efcbc3454afdd326480fe4942ae8177f4e2a5bb2419c5df92 -->
<!-- source-content-sha256-v1:dad01f2c827241b7e04208b4f46e2e2d1486fe8a760af4fd9cd7688e58c13270 -->
## 0.31.0 — 2026-11-28

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.31.0)

### Added

- After 4 hours of hunting the game reminds you to take a break and go for a walk outside, and again every 4 hours after that. Training doesn't count, and a pause of 15 minutes starts the count again.
- Premium accounts get 10% more experience from hunting.
- Master cooks can make a trailblazer's stew (30 minutes of stamina) and master alchemists a stamina extension (60 minutes, once every 12 hours). Together they restore up to 90 minutes of stamina a day, and only up to 39 hours: the bonus above that still comes from resting offline.
- A tier 3 Restoration Font now fills your stamina to the full 42 hours once a week, when you are missing at least 3 hours.
- Store: wings and auras are now shown animated on your own character, walking, when you open an offer, so you can see exactly what you are buying. Outfit and mount previews walk smoothly too.

### Changed

- Bestiary milestones now give twice as much experience, so hunting many different creatures pays off more than farming one spot. Bestiary and task board experience are now halved at low stamina, like hunting; with no stamina left, milestones and task rewards wait until you have rested.
- Items need their required level again: gear, weapons and ammunition show the level on them, and you can only equip them once you reach it. Gear you already wear above your level stops working until you reach it, so get your gear from content at your level.
- Stamina is back. Hunting uses it and it refills while you are logged out, a minute for every minute offline (three times faster than in Tibia), so if you rest about as long as you play you stay near full. With more than 39 hours left premium players earn 50% more experience, at 14 hours or less everyone earns half, and at 0 hunting gives no experience.
- Raids: Ironjaw now gives less experience as you level and none from level 100, since he is easy to beat alone by then; his gold, tokens and items are unchanged. Ferumbras and The False Ascension give much more experience: 4 levels' worth at level 400 for Ferumbras and 5 at level 800 for The False Ascension, with at least 1.5 and 2 levels' worth at any higher level.
- Customise Character: wings and auras now play their animations in the preview and are no longer cut off at the edges.

### Fixed

- The in-game "What's new" card no longer shows stray symbols such as "Â·" in the patch notes.

<!-- /vestara-client:0.31.0 -->

<!-- vestara-client:0.28.0 -->
<!-- source-archive-sha256:f6a990231226dcc2cc438901e84537b4db628f3d5f5fa14aea7f5acabb95c99d -->
<!-- source-content-sha256-v1:4337d5d6a460a211ca2a44db3e0081c646d90629d4ece0ceb35d83fb320e59a5 -->
## 0.28.0 — 2026-11-25

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.28.0)

### Added

- All attribute perks are now in the game (the numbers are bought ranks), and the attribute tooltip marks the ones you have as active. Strength: Pack Mule (100) gives 10% more capacity, Shake It Off (250) makes drunkenness from monsters wear off 25% sooner, Pursuit (400) slows a fleeing monster you hit by 25% for 2 seconds, and Butcher (600) gives a 10% chance of an extra creature product from monsters you kill in melee.
- Dexterity perks: Fleet-footed (100) makes you 10% faster out of combat, Careful Aim (250) gives a 15% chance to get the arrow or bolt back when a shot hits, Steady Aim (400) gives better hit chance on targets 4 or more squares away, and Long Stride (600) brings the extra speed back 5 seconds after your last fight, without waiting for the battle sign to go.
- Arcane Magic perks: Thrifty Caster (100) gives a 10% chance not to use up a rune charge, Attuned (250) gives 25% more mana from wand and rod attacks, Second Nature (400) makes support spells 30% cheaper, and Arcane Sight (600) lets you see invisible monsters.
- Nature Magic perks: Hardy Blood (250) gives each tick of poison or burning on you a 20% chance to end it, Mending Touch (400) makes healing a party member with a spell or rune also cure one damage-over-time condition, and Long Reach (600) lets your healing spells and runes reach one square further.
- Vitality perks: Second Wind (100) gives back a little health every 2 seconds while you are fed and out of combat, Thick Skin (250) makes damage over time hurt you 15% less, Survivor (400) makes you lose 10% less experience and skills when you die, and Favoured (600) makes blessings 10% cheaper.
- Intelligence perks: Clear Mind (100) gives back a little mana every 2 seconds while you are fed and out of combat, Efficient (250) makes support spells 20% cheaper (with Second Nature at most half price), Appraiser (400) makes NPCs pay 5% more gold for what you sell, and Tactician (600) gives a free prey wildcard every day.
- Luck perks: Lucky Find (250) gives a 2% chance that a monster's gold is doubled, Second Chance (400) gives a 25% chance to get the gold back when a stone fails, and Fortune's Favour (600) gives one extra catch-up each month on the daily reward track.
- Five level 270 amulets from Tibia 15.33: the flamingo amulets of valor (Knights, Reavers), precision (Paladins, Nightblades), destruction (Sorcerers, Chronomancers, Warlocks) and nature (Druids, Chronomancers), and the swan amulet of balance (Monks). They come from the Ferumbras raid. Cledwyn enchants one for 5 silver tokens (or use !refill), and an enchanted amulet gives its skills and protection for 3 hours of wearing.
- The guardian ring from Tibia 15.33 can now come out of the first raid.
- The task shop now also sells prey wildcards (5 for 800 points), the charm expansion (50,000) and the permanent third prey slot and third hunting task slot (75,000 each), so you can earn everything the Store sells for power by doing your daily and weekly tasks.
- The Store sells wings and auras: 75 wings and 65 auras under Cosmetics, 870 Tibia coins each. The outfit window shows them moving, so you can see what you get before you wear them.
- Some of the finest wings and auras can't be bought: each raid has its own, and a win can give you one you don't have yet, with a better chance after every win without one. The achievement milestones now give new wings too: Fern Frond, Frost Crystal, Ember Hawk and Mirror Pane Wings.
- Chronomancers get their own endgame gear: golden aeonic versions of the soul, sanguine and moonsilver mage pieces (from level 400). They drop for Chronomancers in place of the Druid and Sorcerer pieces, shoot holy, strengthen Chronomancer spells, and pieces you already carry change into them when you log in, keeping their upgrades and affixes.
- Aeonic sets: the soul, sanguine and moonsilver sets give Intelligence and Vitality, make Delayed Time store more of every spell hit (up to 5% more) and make Collapse and Paradox collapse harder (up to 20% more).
- Druids can now change shape as part of their normal spells: Wolf Form (utani bestia) from level 35 and Bear Form (utamo bestia) from level 55, no mastery needed. In a form your attack spells, attack runes and Magic Shield are locked, a wolf or bear can't heal others, and your wand rests; you fight with claws and beast spells instead. Cast the form again to return. You can stay in a form as long as you like.
- Wolf Form is for fighting one monster up close: a Monk's health, a claw every second, and Momentum. Rend (exori bestia) and Pounce (exevo bestia) build Momentum, Savage Flurry (exori gran bestia, level 60) spends it on a string of bites, and Pack Howl (utito bestia, level 90) makes you faster and lets you and your party deal 5% more for 8 seconds. Pounce is ready again at once when the monster you pounced on dies.
- Bear Form is for tanking: a Knight's health, 15% less damage taken, and Grit, which builds when monsters hit you. Maul and Roar work as before (Roar now every 12 seconds); Thrash (exori gran bestia, level 75) hits everything next to you and turns your Grit into healing; Ironhide (utito bestia, level 100) cuts the damage you take by 30% for 6 seconds.
- Vestaran caches: Elite monsters sometimes and Mythic monsters often drop a Vestaran cache. Open it for a piece of equipment from monsters of that strength, never common and sometimes much better. Caches only drop for characters near the monster's level (the gap is wider for stronger monsters, and endgame monsters drop them for everyone). A cache keeps the strength it was found at, and caches can be traded.
- Trinkets: the arrow slot is now the trinket slot. Twenty trinkets, from a milk tooth at level 8 to a lit rift lamp at level 650, each with its own protection, regeneration or speed, and they roll rarity and affixes like other equipment. They drop rarely from fitting monsters (more often from Elites and Mythics), can come out of Vestaran caches, and every raid can give one.
- Trinkets from level 100 up have an active effect: use them from the trinket slot for a heal, mana, a burst of speed, a slow, an earth blast, or a trade-off like more damage dealt and taken for a while. Each has its own cooldown, and two trinkets can't be used within 10 seconds of each other.
- The moon mirror, starlight vial, sun catcher, bone fiddle and conch shell horn are trinkets now: they keep their protection and roll rarity like the others. Arrows and bolts no longer fit the arrow slot; keep them in a quiver.
- Skill passives: from 60 in a weapon skill your hits with that weapon deal 1% more, rising to 6% at 120 (2% at 80, then 1% more every 10). Magic level does the same for spells: up to 6% for mages, up to 3% for paladins and monks and 2% for the others, scaled to how fast each reaches magic levels. Shielding gives a 1% to 6% chance to block a melee or ranged hit completely.
- Action bar profiles: keep a different set of action bars for each mastery build. Right-click an action bar slot to make a new profile (a copy of the bars you have), switch between profiles, rename or delete them. Each character has its own profiles, and you can set a key to step through them in the hotkey options.
- Quest markers: NPCs now show a ! when they have a quest or task for you to start, and a ? when you have a task ready to turn in to them. Everyone sees their own markers. You can turn them off in the options (Interface, "Quest markers beside NPCs").
- Druids get a third shape: the Grove Guardian (utura bestia, level 80), a leaf golem that heals. It is slow and cannot attack, but it keeps Heal Friend, Nature's Embrace and Mass Healing. Standing still builds Sap, up to 5; each Sap makes your heals on other players 4% stronger, and every step loses one. It has a Monk's health; attack spells, attack runes and Magic Shield are locked as in the other forms.
- Grove Guardian moves: Lash (exori bestia) roots a monster within 4 squares and weakens it. Pollen Burst (exevo bestia) heals you and party members within 3 squares over 6 seconds. Sheltering Canopy (exori gran bestia, level 90) makes you and party members within 2 squares take 15% less damage for 5 seconds. Deep Roots (utito bestia, level 110) roots you in place for 6 seconds with full Sap and 30% stronger heals on others.
- Druid masteries: a fourth attunement, Ancient Grove (the Grove Guardian gathers Sap faster; at rank II Pollen Burst cures poison and bleeding), and a fourth capstone, Heart of the Grove (Deep Roots covers every party member in sight with a ward of up to 8% of their health). Permafrost now also makes Wolf Form's Rend chill monsters, and Blight makes monsters that hit your Bear Form poisoned and lets Maul root them.

### Changed

- The Store no longer sells potions, runes, casks, kegs or blessings: NPCs sell them for gold, and !bless still works. The Global Elite Boost Token is gone from the Store too.
- Global experience, loot and skill boost tokens now cost 100 coins. Each boost can be queued for at most 6 hours; a token that would go past that stays in your backpack until it fits.
- The old tournament items are in the Store for everyone at lower prices: the Cerberus Champion and Jousting Eagle mounts and the Dragon Slayer and Lion of War outfits under Cosmetics, and the baby pets, dolls, gilded replicas and furniture under Houses \> Collectibles.
- The old wings are gone; they never sat right on every outfit. If you had earned achievement wings, you get their new versions when you log in.
- Training weapons: exercise shields are gone, because every training weapon now trains your shielding too. A shield you still have becomes the exercise weapon of your vocation (with its charges) when you use it.
- NPCs no longer sell training weapons for gold. Trainers and shops sell them only to Champions of their land, for gold or silver tokens: 35 for an exercise weapon, 125 for a durable one, 1000 for a lasting one. Say 'training weapons' to them. The Store still sells them.
- Reaver, Blightbringer: a poison you keep at full stacks now bursts every 8 seconds at half strength without ending, so the capstone also works on the monster you keep hitting and on bosses. Before, the burst only came when the poison ran out.
- Nightblade, Shadowdancer: while you fight a boss, the empowered backstab with its 2 extra Marks comes back by itself every 10 seconds. Before, it needed a kill, so it did nothing in a boss fight.
- Paladin, Oathbreaker: the second, death-damage strike of your basic attacks now also hits up to 2 monsters standing next to your target.
- Druid masteries, Wilds: the Wolf Form and Bear Form nodes are now Pack Hunter (Rend hits more monsters, Momentum lasts longer) and Ursine Bulwark (a wider, longer Roar, and party members next to your bear take up to 10% less damage). Feral Frenzy now gives Momentum back after a Savage Flurry and makes Thrash heal more. Beast Hide is gone: a form gives you more health instead. Every Druid's mastery points were refunded for a free respec.
- Druid masteries, Ice: Frostbite no longer adds critical chance. Instead your ice spells deal up to 3% more for each Chill on the monster, and when a chilled monster dies its Chill jumps to the nearest monster, so a kill no longer throws your setup away. In return, the collapse of Winter's Heart's Blizzard deals 100/125/150% (was 150/200/250%).
- Druid beast moves: Rend, Pounce and Maul hit a little softer than before, because claws, Savage Flurry and Thrash now add to them. In a form your own healing spells heal 80% as a wolf and 60% as a bear. The Feral Totem gem now raises every beast move and the claws.
- Reaver talents hit harder: Soulreaper lasts up to 10 seconds and gives up to +40% damage (was 8 seconds, +25%), Death's Echo strikes again for up to 90% (was 60%), Rotting Aura deals up to 35% of the abomination's hit (was 25%) and Flesh Cleaver up to +70% (was +50%).
- Sorcerer Chain Lightning: an arc that has no new enemy to jump to and returns to one it already hit now deals 30% of its damage instead of half.
- Warlock minions can no longer be attacked: monsters ignore them and nothing hurts them, so none of their damage reaches you any more, they no longer wither when you run out of mana, and nobody bumps into them. A minion now only goes when you sacrifice it. The cost of an army is the mana it holds back.
- Warlock minions have their own names: Bone Thrall, Gravewretch and Deathsworn Champion (warriors), Ossuary Sentinel, Marrowhulk and Grave Wyrm (guards), Hollow Marksman (archer), Hexbound Acolyte, Cryptlord and Pactbound Wraith (mages).
- Warlock minions learn new abilities as you level: warriors Cleave (40) and Executioner (100), guards Bulwark, which makes you take less damage while they stand near you (30), and Shield Bash (80), archers Volley (90), and mages Hex Bolt (100) and Death Nova (140). Minions hit a little harder, and your first minions no longer fall behind the later ones.
- Warlock talents and gear that worked on the old minion damage got a new job: Bound Souls and the Soul Anchor gem make your army hold back less mana, Grave Patience makes sacrifices hit harder, and Lord of the Legion's third rank gives +25% minion damage. Dark Communion's drawback is now that the army holds back 10% more mana.
- The practising students at the Edron Academy now wear caster robes in many hand-picked colours instead of often appearing as an elf, a dwarf or an orc.
- Adventure Guide: when you track a hunt, the arrow and the map mark now point at the way in to the hunting ground (the stairs, hole or ladder that leads into it) for the whole way, instead of a spot in the middle of the hunt that could lie under the sea. The steps on the card still describe how to get there.

### Fixed

- The moonsilver weapon mastery bonus now also works for the Reaver's harrowed, the Warlock's accursed and the Chronomancer's aeonic moonsilver weapons, as it does for the originals.
- The sphere outside Ahau's lever room in Iksupan now takes characters of level 250 or higher on into the deep undercity, and the undercity is now home to Iks Yapunacs, Mitmah Scouts and Mitmah Seers (it was empty). Characters under level 150 trying the Iksupan entrance in Tiquanda are now told why it won't open.
- Logging out inside Professor Ypsilon's replication chamber no longer leaves you locked in the empty room when you log back in: you are put outside the door.
- The Goblin King trial on Rookgaard works again: the lever starts the fight and the door to the rewards opens. The Goblin King is now much tougher but hits very softly, and every so often he raises a reflect: hitting him then does him no harm and sends half of the damage back to you, so watch for his shout.
- The False Ascension now takes parties of 6 to 8 players, one per plate, and the raid window says so (it said up to 6).
- Reaver, Nightblade, Chronomancer and Warlock spells and stances now play spell sounds, borrowed from the classic spells that fit them best.
- The Cyclopedia map no longer shows a black screen for houses in Albion and Camelot (and other Vestara areas): "Show on map" now shows the map there too.
- Raid warning squares now disappear the moment the attack lands instead of lingering for up to three seconds, so it is easier to tell which squares are still dangerous when a boss layers attacks. Ferumbras's Lesson in Division beam now runs straight and matches its picture.
- Fog no longer has square holes in it where walls, trees or rocks stand outdoors.
- Rain no longer seems to fall upwards while you walk south, and it now falls in forests and among rocks, bushes and statues; before, every tree kept the rain off its square.
- Spell pictures now match the squares they hit: the Warlock's Bone Wave, Soul Lash and Void Spike were drawn one square short of where they strike, and the Reaver's Grave and Rime waves left their two front corner squares without a picture although they hit there.
- A locked door with no key north of Kazordoon's lower halls (around 32657, 31965, 8) is now open to everyone.
- The door to the Haunted House cellar in Venore (Dream Courts) is now open to everyone, quest or not.
- After using an affix stone, the item's tooltip now shows its new affixes straight away, also when the item is in your backpack.
- Changing your character's name no longer wipes your hotkeys, keybinds and action bars: they move to the new name the next time you log in. This works for every name change made after this update.

<!-- /vestara-client:0.28.0 -->

<!-- vestara-client:0.27.0 -->
<!-- source-archive-sha256:b51fae61dc8091600fc12d7fb765d68d3c1d13b22974f82fffea264be3ec78b0 -->
<!-- source-content-sha256-v1:c674ffb1ad2adbf2b929fd4278b3dd0877e2c71fb9be604f17f570e75f6bcca9 -->
## 0.27.0 — 2026-11-24

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.27.0)

### Added

- Homestead: your house becomes a working home. Open the new Homestead window (house button) for a summary of your house, your hirelings, your banked hireling work time, your storage, and what needs your attention.
- Your first hireling is free: own a house or live in one as a housemate, open the Homestead window inside it, place a bed, then name your hireling and claim it.
- Hireling jobs: cook, smith, artisan, alchemist and gardener. Give a hireling a bed, a job and a work order in the Hirelings tab and it repeats one recipe you know from your homestead storage, slower than you would, even while you are offline. What it makes goes back into storage, and you earn a little profession experience from it.
- Hireling work time is earned by playing: every hour you hunt banks four hours of hireling work, up to three days. A working hireling also needs gold in your bank for its wage.
- Hirelings live in your house where everyone can see them: they walk between their station, your storage barrel and their bed, take the stairs and open doors. The Hirelings tab shows what each one makes, its progress, and why one is idle.
- Manage a hireling from the Hirelings tab: rename it (Hireling Name Change in the store), change its outfit (ten plain outfits in any colours, plus store dresses for hirelings that stand still) or dismiss it for good.
- Homestead stations: furniture sellers sell a storage barrel, kitchen, forge, artisan bench, alchemy bench, trophy hall, steward's desk and compost bin. Unwrap one in a house you live in; the Stations tab lists them and their upkeep.
- Stations can be upgraded to tier 2 and 3 with crafted kits. Upgraded stations are bound to you and cost a small weekly upkeep; an unpaid station pauses and is never lost. Losing a house never loses stations: they go to your inbox.
- A storage barrel raises your homestead storage from 1,000 to 5,000 goods, more at higher tiers.
- Housemates: a house owner can take in other characters from the Housemates tab. They use the house and its stations and keep their own hirelings and storage. Removing a housemate takes three days' notice.
- Portal nexus: a house station that takes you to cities and remote places you have found on foot, for about the price of a boat ticket. The Pocket Portal can be attuned to your house to take you home, with a 30-minute wait between trips.
- Restoration font: a house station that refills your health and mana, and at higher tiers removes harmful conditions.
- Professions: Mining, Herbalism, Skinning, Farming, Cooking and Crafting are new skills from level 1 to 100, beside Fishing. The new Professions window shows your levels, what you can gather and where, and a recipe book.
- Gathering: ore veins and plant patches stand around the four homelands. Ore needs a pick in your backpack. Rich nodes glow near you and are marked on your minimap; a worked-out node recovers after a few minutes.
- Skill checks: mining shows a timing bar (press Space or click as the marker meets the bright zone) and herbs are picked by holding and releasing inside a drifting band. You always get the material; a Perfect gives more experience, a Miss almost none. Better skill and tools widen the zone.
- Streaks: Perfects in a row give up to three extra materials each and make the next bar harder. Every ten in a row gives a chunk of experience. A Miss, a minute without a strike, or stepping away from the bar ends the streak.
- High-quality (HQ) materials, marked with a gold star, come from Perfect results. They work in any recipe; tick "Use high-quality materials first" to cut the failure chance, and a craft made wholly from HQ materials gives better results and more experience.
- Work steadily: a switch in the Professions window turns the timing bars off. You then gather one common material every ten seconds for a quarter of the experience, with no rare finds.
- Skinning: use a knife on the corpse of a mammal, reptile, amphibian, bird, dragon or werecreature and tap Space at each notch on the bar. The killer and their party skin first, and each corpse once. Bigger creatures give better hides; the old skinning finds still drop, more often with a clean cut.
- Leatherworking at the artisan bench: tan hides into leather and make skinning knives, the gatherer's satchel, the angler's creel and the skinner's roll. Tool shops sell a basic skinning knife.
- Crafting: use a forge or artisan bench in your house. Smelt ingots and make better picks, sickles and rods, the gear forge's essences, exalted cores, protection scrolls, prism shards, jeweler's augers, attunement stones and station upgrade kits.
- From Crafting level 20 every recipe needs a rare part that only adventuring brings: a geode found while gathering, silver and gold from dangerous veins, or parts from Elite and Mythic monsters, bosses and raids. A failed craft keeps the rare part.
- Some recipes are learned from recipe scrolls. A learned recipe is yours for good; a scroll you do not need can be traded.
- New for the Exaltation Forge and gem shrines, made by crafters: forge flux (a tempering flux adds 15 points to one enhancement's chance, a masterwork flux makes it certain), jeweller's resin (combine two gems instead of three) and the gem cutter's kit (choose the gem a reroll gives).
- The gear forge accepts a crafted protection scroll to keep an item's tier when an enhancement fails.
- Gems now have their own pictures by colour and grade, from chipped to radiant.
- Farming: work the garden of your house by hand. Dig a plot with a garden hoe, sow seeds from your seed pouch, water it with a garden watering can and harvest with a garden scythe. Crops grow while watered, even while you are offline.
- Seeds and farming tools are sold by the furniture sellers. Seeds go into your seed pouch (100 of each kind) and a harvest sometimes gives one back. Better hoes, scythes and watering cans are made at the forge.
- Watering and harvesting show a timing bar, new crops open as you level, and six rare crops can only be grown by your own hands. Your first 15 harvests each day give four times the Farming experience.
- You can work up to 30 garden plots by hand, in your own house or one you live in as a housemate. A house owner can clear the garden of trees, bushes and stones with the right tools.
- Hireling gardeners tend plots for you: use an empty plot, choose Gardener and pick a crop. A gardener sows, waters and harvests 12 plots (more at Farming 30, 60 and 100) and its harvests go to your homestead storage. Gardeners never grow the rare crops.
- Garden stations: a compost bin makes fertiliser for one more item from a plot's next harvest, a sprinkler keeps nearby plots watered, and a scarecrow makes Perfect harvests give back seeds more often.
- Garden decorations from the furniture sellers: hedges and topiary, shrubs, trees and a pet corner with dog beds, kennels, pools and toys. Finer pieces need a Farming level to buy.
- Giant crops: from Farming 60 a Perfect pumpkin or melon harvest can grow a giant one, a decoration for your garden. Some crops grow a quarter faster in the right climate; looking at the plot tells you.
- Offerings: some creatures, people and shrines want crops. Use an offering basket from a seed seller on them to earn favour; a full favour bar unlocks a reward such as a mount, an outfit or a garden decoration.
- Fishing log: a new Fishing window lists 128 fish in 39 named waters. A caught fish shows its picture, bait and your heaviest catch; one you have not caught shows only its shape, its water and a clue.
- Fishing now asks you to react: click the marker or press Space when a fish bites, then reel it in by holding and releasing to keep the fish inside your catch bar. Rarer and heavier fish fight harder. If you do not react you still catch a plain fish now and then.
- Every named fish bites in its own water under its own conditions: time of day, weather, bait, rod and fishing skill. Choose your bait in the Tackle tab of the Fishing window.
- Shoals appear now and then in a named water for ten minutes as a ripple everyone can see. Rare fish bite far more often there, and epic and trophy fish bite nowhere else.
- A perfect catch lands a high-quality fish and gives double fishing skill progress. Rare, epic and trophy fish carry their weight, the angler's name and the day they were caught, and each fish's page shows the biggest catches on the server.
- Twelve trophy fish stay a mystery in the fishing log until the first player lands one. A landed trophy is announced to the whole server and can be mounted as a wall plaque in your trophy hall.
- New tackle: reinforced, deepwater and master angler's rods, and new baits: flies, ice jigs, spoon lures and glow lures (tool shops and Crafting) and grubs found while picking wild plants.
- Weekend fishing contest every Saturday and Sunday: each species counts once at its best catch. The most points and the heaviest catch each win a title, a dated house trophy and rare tackle.
- Sell your fish to any innkeeper from the Tackle tab: common and uncommon fish at a fixed price, rare and epic fish by weight.
- Cooking: use the kitchen in your house to cook 40 meals. Simple dishes can also be cooked at any campfire or public oven; better dishes need fish, meat or garden crops and give one bonus for an hour of play.
- One meal, one elixir, one weapon oil and one tonic can be active at the same time; the Cooking tab of the Professions window shows what is running and for how long.
- Weapon oils, elixirs and tonics are made at the alchemy bench: an hour of extra damage, critical chance or life leech from an oil, the combat concoctions as elixirs, and tonics that help with gathering, fishing or profession experience.
- Feasts: cook a feast from four of the same meal and lay it out beside a lit party campfire. Everyone in your party nearby gets that meal's bonus, a little stronger, for an hour.
- Expeditions: send a hireling from an expedition lodge for 2, 4 or 8 hours to a region you have visited. It comes back with a pack of that region's ores and plants, sometimes a rare find; collect it from the Expeditions tab.
- Guilds with a guildhall share goods from the new Guild tab of the Homestead window, can pay towards five levels of a hall upgrade that makes members' hirelings work better there, and share the hall's portal nexus and feast hall.
- Factions: the Crown, Carlin, the Elder Folk and the Desert. Earn reputation by hunting in their lands, finishing Task Board tasks there and handing in tavern orders, and climb five ranks from Stranger to Champion. Open it from the new Chronicle window.
- Tavern orders: every day each faction's innkeepers ask for one cooked dish that suits your Cooking level, for gold and reputation.
- Faction rank rewards: buy recipe scrolls and house station kits (workbench, restoration font, expedition lodge and portal nexus) from Factions in the Chronicle window while you are in one of the faction's cities.
- Diaries: up to forty tasks for each of the four lands in four tiers, from Easy to Elite. Each finished tier gives a title, reputation and perks there, such as cheaper boats and more from gathering.
- Nemesis monsters: an ordinary monster that kills a player in a fair fight may rise as a named nemesis with Elite traits, announced to the whole server. It grows stronger with every kill and fades 12 hours after its last one. Slay it for a gold bounty.
- New achievements, titles, Collection Log pages and diary tasks for every profession, including titles at level 100. Hover a skill's name in the Professions window to see its highscore.
- The Task Board has one profession task a day beside the hunting tasks, and two of the weekly deliveries can ask for fish you are able to catch.
- Gatherer's weekend: a new weekend event with 50% more materials from mining, herbs and skinning, shoals twice as often and 50% more profession experience.
- The Adventure Guide and new tutorial tips introduce the homestead, professions, fishing, meals, factions, diaries and nemesis monsters, with small rewards for trying each.
- Banners and sounds for professions: a first catch, a heaviest catch, a level that opens new recipes and long Perfect streaks show a banner or a small notice, and gathering, fishing and crafting have their own sounds.
- The store has a new Homestead section under Houses: a storage barrel and a kitchen, 12 hours of hireling work time, a hireling name change, Garden Expansion (10 more plots) and Large Seed Pouch (300 seeds of each crop).
- Every level up now shows a small "Level up" card with a sound, and every skill advance and magic level a smaller one. Milestone levels keep their big banner. Turn the cards off in Options \> Interface \> Moments.

### Changed

- Each hireling service you bought (banker, cook, steward, trader) is now a contract you can give to one hireling. Until you give a hireling a job, your hirelings keep every service you bought, as before.
- The hireling cook contract now costs 250 coins, like the other contracts. If you paid 900, the 650 coins difference has been returned to your account.
- On an account with several homesteads, the character you choose first gets everything its hirelings make; your other characters get 75%, 50% and then 25%. You can change the first character once every 30 days.
- Jean Pierre's dishes and the gourmet dishes with a lasting bonus now count as your meal: they keep their bonus, last an hour of play and replace the meal you had. Dishes that heal at once are unchanged.
- Combat concoctions now last one hour of play, only one can be active at a time, and they share a 10-minute wait instead of a day for each kind. Kooldown-Aid shares that wait.
- Amplification concoctions now add their bonus together with your other damage bonuses instead of multiplying them, so characters with many bonuses gain a little less from them than before.
- Hireling names follow the same rules everywhere: 3 to 18 letters with at most one space, and offensive words and staff titles are refused.

### Fixed

- A bed you place in your house no longer disappears when the server restarts.
- Spaces in the game's interface text were so narrow that some labels ran together. They are now wide enough to see.
- The Bank window no longer works at a hireling that has no banker service.
- The Store button now brings the Store to the front when it is open behind another window, instead of closing it out of sight.
- Several Adventure Guide rewards waiting at login now share one "Rewards ready" card, and reward cards no longer keep new tutorial tips from appearing.
- Some windows (Exaltation Forge, Calendar, Mentor, Titles, Legacy, Boss hard mode, Discoveries and others) showed stray symbols instead of dots and dashes. They now show plain punctuation.
- An item you receive is no longer lost when your backpack is full: a raid reward or a campfire kit that fits neither your backpack nor your store inbox is now put at your feet.
- Selecting an item in the Exaltation Forge could leave the window on "Loading...". It now shows the item.

<!-- /vestara-client:0.27.0 -->

<!-- vestara-client:0.26.0 -->
<!-- source-archive-sha256:9044ddc14d8227e57370544896c6150c46611d36536f47e87d090062166e8ea1 -->
<!-- source-content-sha256-v1:12ab1611a50829e988f4e285eb894717634700b4a1cf3e6cac678816ad54d114 -->
## 0.26.0 — 2026-11-15

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.26.0)

### Added

- The beta race: six permanent Beta titles, each for the next three accounts to do it. Beta Frontrunner (reach level 200), Beta Vanguard (reach level 500), Beta First to the Feast (defeat Ironjaw), Beta Sealbreaker (defeat Ferumbras), Beta Myth Made Real (find a mythic item) and Beta Chosen (find a divine item). For the raids, a place goes to a whole party. Say !betatitles to see which places are still open.
- Beta titles stay with your account for good. Beta Pioneer and any beta race title you win are given to every character on the account, including characters you make after the beta ends.
- 59 new titles to earn from achievements. Your first, Rookie Adventurer, comes when you leave Rookgaard. The rest are for real feats, such as Monster Hunter (25,000 kills), Deathless (level 100 as a Hardcore character), Table for One (Ironjaw on your own) and The Completionist (a full collection log). Achievements you already have give their title the next time you log in.
- The Achievements window now says which achievements give a title. A few secret achievements hide a title of their own.
- New Grandmaster achievement, Solo Bolo: defeat Ferumbras on your own. It gives the title Ferumbras Solo Bolo.
- Titles are now shown above your character's name for everyone nearby. Open the new Titles window (in the Character buttons, or say !titles) to wear one of the titles you hold, or to take it off again.
- Titles are coloured by how rare they are, in the colours of item rarities: from grey Common titles such as Trolltrasher (level 50) through green, blue, purple and orange up to red Mythic and white Divine ones such as Exalted (level 1000) and Eternal. The Titles window lists yours, rarest first.
- Prefer a quieter screen? Untick "Show the titles of other players" in the Titles window. Your own title stays visible to you and to everyone else.
- Warlock army preference: Occultists and Warlocks can set the army they want in the spellbook (bottom left): how many warriors, guards, archers and mages. While an army is set, every monster that rises fills it, whatever spell you used. Clear it to go back to Auto.
- Monsters a Warlock has hit now show a small icon of the minion they would rise as if they died now.
- New gear line: Minion Damage (up to 8%), for Warlocks who build around their minions. It rolls on wands, spellbooks, helmets, armour, amulets and rings that Warlocks can wear.
- Warlocks now see their minions as small icons above their character, one per kind (warriors, guards, archers, mages and the Undead Dragon) with how many of each are up. Like the other stack icons, each can be set to Mine, Everyone or Off.
- New option: Summon names (Options, Interface). Turn it off to hide the names above summons such as Warlock minions and familiars; their health bars stay.
- Shadow Sprint (Nightblade, level 20, utani sica): the Nightblade's own haste. For 20 seconds you run a little faster than a mage's Strong Haste, for 80 mana.
- New Calendar window (in the Progression buttons): see this month's events, weekend bonuses, weekly raid resets and today's boosted creature and boss, and claim your daily reward from anywhere in a protection zone, such as a temple or depot. The calendar shows server time, so everyone sees an event on the same day.
- Daily rewards are now a monthly track that fits the month (28 to 31 days). Every day you claim takes you one step along it, and missed days never set you back. Rewards grow through the month, from potions, runes, prey wildcards and exercise weapons to Resonance Gems, socket gems, prism shards, jeweler's augers, Affine Exchange Gems and an Alloy Reforge Gem.
- The last day of the month holds the grand reward: choose a Rarity Ascension Sigil or a flawless gem in the colour you want. Claim every day of a month to earn the new titles Faithful (1 month), Steadfast (3), Devoted (6) and Evergreen (12).
- Missed a day? A Daily Reward Catch-up from the store claims a missed day on top of today's reward, up to 2 a month.
- New Mentor window (in the Social buttons). Veterans of level 50 or higher get a mentor code to share; a new player enters it before level 30 and becomes their recruit.
- Mentor and recruit are both rewarded when the recruit reaches levels 20, 50 and 100: a cape for each of you at every step (Scholar Capelet, Academic Gown Cape, Banner Sigil Cape) plus bonus experience, prey wildcards, campfire kits, a Resonance Gem and an Affine Exchange Gem. Claim them in the Mentor window.
- Mentors earn a badge that grows with recruits who reach level 100: the titles Mentor (1 recruit), Trusted Mentor (3) and Grand Mentor (10). A mentor can guide up to 10 recruits at a time; mentor codes only work for new accounts.
- Hardcore characters: pick the Hardcore mode when you create a character. A Hardcore character has one life and is self-found. On its first death it becomes a normal character for good and keeps everything it has.
- Hardcore rules: no trading, market, parcels, letters, bank transfers or blessings; only cosmetics and services from the store; no taking items other players leave on the floor or in houses, and no looting kills that are not yours or your Hardcore party's. Raids are open to everyone: Hardcore characters can raid with normal characters.
- Hardcore characters cannot attack or be attacked by other players, unless both are in guilds at war with each other. In a party with normal characters they gain no experience outside raids.
- Say !hardcore to see the Hardcore ladder and the memorial of fallen characters. Everyone online is told when a Hardcore run ends. New achievements for reaching levels 20, 50, 100 and 200 as a Hardcore character.
- Legacy rank: the achievement points and Collection Log slots of all characters on your account add up to an account rank, from Newcomer to Eternal (10 ranks). Characters are counted from their next login.
- Legacy ranks unlock for every character on the account: a title for each rank, four capes (Plaid Travel Cloak, Rune Banner Cape, Royal Ermine Cape, Starry Night Cape) and 5%, 10% and 15% off boat and carpet fares. Other players see your rank when they look at you.
- Shrines of Legacy: the shrines in depots show your rank, your next perks, your characters, your world firsts and the Hardcore memorial. A shrine in a house shows its owner's legacy to visitors. You can also say !legacy.
- Boss hard modes: pulling a boss lever now opens a window to choose the difficulty: Normal, Hard or Nightmare with one click, or tick up to 4 Elite traits yourself and the boss has exactly those. Everyone who goes in with you is told before the fight, and the boss shows its traits over its head. Pulling the lever a second time starts a normal fight straight away.
- Hard mode pays the whole team: more experience, a higher loot chance and better item rarity, and more the harder the combination (up to +150%). Majors pay more together than apart. At most 2 traits may raise the damage you take, and four traits always include a minor one.
- Raids and dungeons have hard modes too: when the party leader queues, the same difficulty window opens. The ready check shows the traits before anyone accepts and every boss of the run has them. Winning gives that much more experience and gold and that much better odds on the raid's items, rare items and mount; from +40% the equipment is rare or better, from +100% epic or better.
- Hard mode stays with bosses that change shape during the fight, such as Anomaly, Ferumbras, Urmahlullu or the Thorn Knight: every form has the traits you chose, and the kill counts when the last form falls. Hard and Nightmare now use traits that matter on a boss (more health and damage, healing from its hits, mana drain, rage at low health). Regenerating is no longer offered for bosses, and Frostbound is not offered in Ashes of Ferumbras.
- Every raid has a Nightmare reward of its own: a cape and a title on your first win at Nightmare or harder. The Ironjaw Feast: Fur Pelt Cape and Uninvited Guest. Ashes of Ferumbras: Rune Ring Cloak and Ashwalker. The False Ascension: Solar Ruff Cape and Lightbreaker.
- Seven new achievements for defeating bosses in hard mode, up to Grandmaster for 25 kills with four traits.

### Changed

- Warlock minions: the last spell you hit a monster with now decides what it rises as, not the killing blow. Hits from your minions, your wand and damage over time no longer change it, and a curse no longer always wins: cast the spell for the minion you want last.
- Detonate (Warlock): the sacrificed minion now yells, charges into your target and explodes when it reaches it, instead of exploding where it stood. Without a target it still explodes on the spot.
- Instant Reward Access is retired and has become the Daily Reward Catch-up. Unused Instant Reward Access charges and daily reward jokers are gone. The Daily Reward Shrines are no longer sold in the store; the reward shrines in depots and houses are now Shrines of Legacy.
- Missing a day now resets your resting-area regeneration bonuses, as there are no more jokers. Your place on the monthly reward track is kept.
- Occultists and Warlocks can now cast Strong Haste, like every other mage.
- The Intelligence tooltip in the attribute window now also shows how much extra damage your summons get from your Intelligence.
- New characters now start on Rookgaard wearing their starter equipment (club, shield and armour) instead of finding it in their backpack. The same goes for the gear the Oracle gives you for your new vocation: it is put on straight away, and what you were wearing moves into a new backpack with your supplies, so nothing is lost.
- Cipfried now offers his 5 bonus attribute points as soon as you greet him: just say yes. If you leave Rookgaard without them, the Oracle hands them over, and characters who already left without them get them the next time they log in.
- On Rookgaard, reaching level 8 now brings you to the Oracle straight away, even in the middle of a fight. This only happens to characters without a vocation.

<!-- /vestara-client:0.26.0 -->

<!-- vestara-client:0.25.0 -->
<!-- source-archive-sha256:9127309f437600fe638bd141832f7540c577e3e2c85bed0c2182ca0479db561a -->
<!-- source-content-sha256-v1:0897dd713b8b083a934fb643082125d345dde1bdea9ea6a196f02d02317af00e -->
## 0.25.0 — 2026-11-14

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.25.0)

### Added

- A new vocation: the \*\*Occultist\*\*, chosen at the Oracle and promoted to \*\*Warlock\*\*. Occultists are death mages whose kills rise as their minions, and how a monster dies decides what it becomes: a curse makes a mage, a bone spell a guard, a piercing shadow spell an archer. Every blow your minions take is paid from your mana, so a big army leaves you less to protect it. Sacrifice a minion before it falls for a burst of power.
- Occultist spells: Wither from the start and Drain Life at level 8, then Hex, Bone Wave, Soul Lash, Blood Siphon, Plague, Void Spike, Death Grasp, Wraith's Call and the big area spell Grave Tide at level 100. Detonate sacrifices a minion for a burst of death, Corpse Explosion blows up a corpse on the floor, Blood Pact trades health for mana, and at level 150 Wyrmcall raises an undead dragon.
- Warlock stances, once promoted: Dark Communion (your minions deal 10% more and you 4% more, but keeping them alive costs 10% more mana) or Bone Shroud (8% less damage taken, 5% less damage dealt).
- From level 51 the Warlock has its own mastery tree: Legion (more and stronger minions), Hex (curses and bleeds that spread), Pact (a cheaper tether and a stronger Blood Pact) and Blood, crowned by the Gravelord, Plaguebringer and Hemomancer capstones. Blood Oath turns the Warlock into a blood mage without minions: every spell changes, costs health instead of mana and builds Bloodlust for more damage.
- Occultists use the Sorcerer's wands and all mage armour, drink the mages' potions, heal with the Sorcerer's healing spells and summon their own familiar. The Sorcerer spell teachers teach their spells: ask them about warlock spells. Warlocks get their own accursed versions of the Sorcerer's endgame gear, with set bonuses for Vitality, Intelligence and minion damage.
- The Warlock has its own Wheel of Destiny on the Sorcerer's layout, with its own spells and three revelations: Death Toll (a death hit on everything around you, harder on cursed or bleeding monsters), Avatar of Death and Necromantic Mastery (stronger minions). Its own crafting gem, Soul Anchor, makes hits on your minions cost less mana.
- The Cyclopedia badge for having every vocation on your account now also needs an Occultist: accounts that had it lose it until an Occultist on the account reaches the required level.
- 70 new gems. Every vocation gets gems that change its own spells and skills: longer Windfury chains, a third Split Arrow, an extra Chain Lightning arc, more Shatter shards, a stronger Raking Combo, slower fading Souls, more Static stacks, a wider Collapse and more.
- New gems for every vocation too: attack speed on a kill streak, against a lone enemy or when hurt; more damage against low-health targets, bosses and fresh targets; overkill that spills onto the next monster; ice, energy, earth, holy and death conversion; banes and wards against dragons, demons, undead and magical creatures.
- Spell, defence and support gems: shorter long cooldowns, cheaper attack spells, a free empowered spell every 8th cast, a cleanse, shorter paralysis, standing-still armour, thorns, faster regeneration, speed out of combat, a party damage banner, stronger heals on others and a gem that lets a tank take part of a friend's damage.
- Two gems of which only the best copy counts: Avatar's Spark casts your next attack spell twice every 90 seconds, and Rampage rewards 15 kills in 20 seconds with more damage and attack speed. Five corrupted moonsilver gems with big upsides and a real cost drop only in moonsilver areas.
- 14 new resonances: put the right two gems in one item for an extra bonus. Ask the Gem Cutter for the full list.

### Changed

- Gems now favour your vocation: part of the gems that drop for you are your own vocation's gems, and gem shrine rerolls, token trades and Task Board gems never give you another vocation's gem.
- Intelligence now also makes your summons hit harder: familiars, the Reaver's abomination and every other summon gain a little damage for each point of Intelligence you have.

<!-- /vestara-client:0.25.0 -->

<!-- vestara-client:0.24.0 -->
<!-- source-archive-sha256:50d940ea6f1852b125cf37440537eb9b8c1b86adafd12c4b2bd940234c1f8211 -->
<!-- source-content-sha256-v1:1fd7baeca05798081be9272adace008cde7ec3aed6ef75151a22ab12f9e561c0 -->
## 0.24.0 — 2026-11-14

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.24.0)

### Added

- The Imbuement Assistant is now the Gem Cutter: she buys spare gems (from 500 gold for a chipped gem to 60,000 for a radiant one), explains sockets and resonance, and can appraise the resonances of the gear you carry.
- The Imbuement Tracker is now the Gem Tracker: it shows the gems you wear and how strongly each counts after duplicates, your active resonances, and when Last Rite, Last Stand and Martyr's Ward are ready again.
- In the forge's Sockets tab, gems that would make a resonance with a gem already in the item are marked, and the tab lists every resonance pair.
- New tutorial tips explain essences, the forge, upgrades, tier protection, gems, gem shrines, resonance and socket tools the first time you come across them.
- 11 new achievements for the forge and gems, from Apprentice Smith (your first enhancement) to Forgemaster (forge tier 9), plus the Crown Jewel feat.
- Gem resonance: two gems in the same item can now work together and unlock a bonus, shown in gold in the item's Sockets section. Nine to start, for example Searing Wounds (Hemorrhage and Ember: your bleeds also burn), Kindled Volley (Ricochet Lens and Ember: bounces also burn) and Undying (Last Rite and Martyr's Ward: after Last Rite saves you, you get the shield at once).
- A resonance is as strong as the weaker of its two gems, and the same resonance on more than one item only counts once.
- Chronomancer: whenever Delayed Time catches up with a monster by itself, you move 10% faster for 3 seconds. It refreshes with the next catch-up and adds to your other hastes.
- Chronomancers can now learn Strong Haste (utani gran hur) at level 20, like Sorcerers and Druids.
- The forge now shows what happened to your item: a golden burst when an enhancement succeeds, a shudder and a puff of smoke when it fails (with a crack when the item loses a tier), and salvaged gear shakes, breaks apart and disappears.

### Changed

- Chronomancer: the spenders come much earlier, so you can collapse Delayed Time from the start. Collapse is now learned at level 12 (was 30) and costs 40 mana, Paradox at level 40 (was 60) and costs 140 mana.
- Chronomancer: Sundial Strike is now learned at level 65 (was 80), and Dilation Field hits harder, so the levels between 55 and 80 keep up with the Sorcerer.
- Gems, prism shards, jeweler's augers and mythic forge slivers no longer drop for characters without stamina, like other loot.
- Salvaging now clearly warns you when the item has a forge tier, forged upgrades or epic or better rarity, and the first enhancement that could drop an item a tier asks you to confirm. Removing a gem shows its fee on the button.
- Salvaging an item with gems in it now tells you beforehand that its gems come back to you unharmed.

### Fixed

- Chronomancer: Hour Wave and Clock Hand now deal damage. They hit nothing before; they now strike in front of you, in the direction you face.
- Skills that are slow to train for your vocation no longer stop at 37. This affected club, sword, axe and distance fighting for mages and characters without a vocation, club, axe and distance fighting for Reavers, and other skills with the same training speed. Characters that were stuck there can train on normally.

<!-- /vestara-client:0.24.0 -->

<!-- vestara-client:0.23.0 -->
<!-- source-archive-sha256:4437945c0934175701a960e59eea55a980f32a1acc770e02c7bcc2aae92f7bbf -->
<!-- source-content-sha256-v1:8fe92ff7ab5be5d6c91c3eb35c219cebad4e8c5b39490c01cc000e8e253c904b -->
## 0.23.0 — 2026-11-14

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.23.0)

### Added

- Elite and Mythic monsters now have 18 different traits, such as Vampiric, Volatile, Warded, Blinking and Gilded. Their traits are written above them in their tier's colour, so you can see what you are up against before you attack. The battle list tooltip and looking at the monster explain each trait.
- Stronger Elites can have up to three traits and stronger Mythics up to four; in starter hunts they have one simple trait. Traits are minor (more health, faster, poison) or major (they change the fight), and a monster never has more than two traits that raise its damage. The harder its traits, the more experience, loot chance and item rarity it gives; looking at it shows what its traits are worth.
- Collection Log: a new window (in Progression) with a slot for every rare drop of ordinary monsters, the unique drops of lever bosses and other bosses, the Elite and Mythic backpacks and the raid trophies. A slot fills the first time you get the item yourself.
- A new Collection Log slot gets its own pop-up, a journal page that opens with the item pressed into it and a wax seal, and its own sound. It always shows at the top: other banners that appear at the same time line up below it instead of overlapping.
- The Collection Log has bad luck protection: the longer a monster or boss gives you nothing new for your log, the better your chance of one of its missing items. Elite and Mythic backpack drops are always one you are still missing.
- 25 new achievements: 14 for defeating Elite and Mythic monsters with many, dangerous or different traits, 10 for your Collection Log (first slot, 10 and 50 slots, every backpack, finished boss pages and filling 25%, 50%, 75% and 100% of it) and one secret one.
- A new vocation: the \*\*Chronomancer\*\*, chosen at the Oracle and promoted to \*\*Chronarch\*\*. Chronomancers are mages who bend time with holy magic. Every spell they land leaves Delayed Time on the monster: a few seconds later it hits again by itself, or the Chronomancer collapses it early for more damage. Collapse before the monster dies, or the delayed part is lost.
- Chronomancer spells: builders from level 8 (Tick, Hour Wave, Clock Hand, Time Ripple, Sundial Strike and the big area spell Temporal Cascade at level 100), spenders that collapse Delayed Time (Collapse on one monster from level 30, Paradox on everything around you at 60), and control spells that slow what chases you (Slow Time, Dilation Field).
- Rewind (Chronomancer, level 45) takes you back to where you stood a few seconds ago and heals the health you lost since, up to 30% of your maximum health.
- Chronomancer stances, once promoted: Overclock (8% more damage dealt, 10% more damage taken) or Borrowed Time (a quarter of every hit you take arrives over the next 4 seconds instead of at once, and a fifth of that part never arrives; 5% less damage dealt).
- From level 51 the Chronomancer has its own mastery tree with three paths, Delay (more time in every pool, for packs), Dilation (slows that pay off) and Haste (faster fuses, spenders and mana), plus Sand nodes for Rewind on any path, crowned by the Epoch Weaver, Stillkeeper and Quickener capstones.
- Chronomancers use the Sorcerer's wands, the Druid's rods and all mage armour, drink the mages' potions, heal with the Sorcerer's healing spells and summon their own familiar. The Sorcerer and Druid spell teachers teach their spells: ask them about chronomancer spells.
- A new red gem for Chronomancers: Temporal Weight makes the damage you store as Delayed Time up to 15% higher. It drops like the other gems, most often from magical and extra-dimensional creatures.
- The Chronomancer has its own Wheel of Destiny on the Sorcerer's layout, with its own spells and three revelations: Time Fracture (collapses every Delayed Time around you at once), Avatar of Time and Temporal Mastery (more of every hit is held back in Delayed Time).

### Changed

- The Cyclopedia badge for having every vocation on your account now also needs a Chronomancer: accounts that had it lose it until a Chronomancer on the account reaches the required level.
- Elite and Mythic monsters are now as tough as the creature they are: Elites and Mythics in starter hunts are much easier than before, and only stronger creatures can roll the most dangerous traits. Mythics still appear everywhere, starter hunts included.

### Fixed

- The login screen and the Launcher now show how many adventurers are online on the live server. The count was already there, but the live server never answered the question.

<!-- /vestara-client:0.23.0 -->

<!-- vestara-client:0.22.0 -->
<!-- source-archive-sha256:50ec432ce3a2767b5681c49caf065a78c3add5c37318bb2c9c5119429c74a1df -->
<!-- source-content-sha256-v1:b365b54ef42a7c9451b4d5cd241e6650c0194f73ec36f8864b7df5620a65e9f8 -->
## 0.22.0 — 2026-11-13

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.22.0)

### Added

- Task Shop: new goods for your Hunting Task Points. An extra daily task (up to two a day), potions by the hundred, affix stones (Resonance, Affine Exchange and Alloy Reforge Gems), forge essences and exalted cores, random gems, prism shards, jeweler's augers and the three multitools.
- Adventure Guide and Task Hunt: 23 late-game hunting grounds, from the Feyrist nightmare caves and the Dream Courts to the Secret Library, Gnomprona, the Soul War and Rotten Blood. High-level characters now get daily and weekly tasks for creatures of their own level, and the Bestiary's "For your level" list knows them too. These grounds do not have step-by-step routes yet.
- Adventure Guide: "Reach level" rewards now go on after level 100, at fifteen milestones up to level 2,000. They pay gold and now and then affix stones, exalted cores or socket materials. Milestones you have already passed can be claimed straight away, three at a time.

### Changed

- Daily tasks are now truly daily and worth doing: you can do three a day (the day starts again at the server save), and each pays the full experience of the creatures you hunted for it, several times more than before. The Task Hunt window shows how many you have done today.
- Weekly tasks pay more experience: every task now gives the full experience of its creatures instead of half, at your experience rate. Weeks that are already running are raised as well.

<!-- /vestara-client:0.22.0 -->

<!-- vestara-client:0.21.0 -->
<!-- source-archive-sha256:c63f37d5e07b8edf0c92922032bcd4109cc6e4212cc0b299fe77d68f6569b672 -->
<!-- source-content-sha256-v1:62d99c6f7d2998e5e0a1fc20e064b999f7e2c2ac47dbddd62351bc3666d7e160 -->
## 0.21.0 — 2026-11-13

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.21.0)

### Added

- You can now salvage gear you don't need at the Exaltation Forge. It breaks down into essences, the forge's new upgrade material: the item's stars decide which essence you get and its rarity how much. Rare and better items can also give an affix stone.
- At forge tiers 3 and 6 you now choose a permanent upgrade for the item: Refine one of its affix lines, or Imprint a new attribute on it. At tier 6, every kind of forgeable item can instead take an upgrade of its own, such as a stronger Momentum, extra physical resistance or an extra ricochet target. Your choices appear in a new Forged section of the item's tooltip.
- Items with 9 or more stars can reach forge tier 9 and gain a unique effect, such as Last Stand (survive a killing blow once every 4 hours), Twin Cast, Volley or Fleetfoot. Only one forged unique effect works at a time.
- Anvils now let you salvage gear too. An anvil in your own house does everything the Exaltation Forge does, so you can enhance, upgrade and salvage at home.
- The anvil is now house furniture: buy it for 850 coins in the store, or for 25,000 hunting task points from the Task Board shop or Walter Jaeger, and unwrap it in your house.
- Mythic monsters now drop forge slivers.
- Gear now has gem sockets. Every weapon, armor, helmet, legs, boots, shield, spellbook, ring, amulet and quiver gets from 1 socket up to a maximum set by its stars and type (up to 6 on moonsilver gear). Items you already own get theirs the first time you look at, equip or carry them. Sockets are shown in a new Sockets section of the tooltip.
- Gems drop from monsters. Stronger monsters drop better grades, elite and mythic monsters drop gems more often, and many monsters drop gems that suit them: dragons drop Draconic Ward and Ember, undead drop Undead Bane and Last Rite. Corrupted False Halo gems drop only from moonsilver monsters.
- 13 gems to start: Hemorrhage, Deep Roots, Hexweaver, Ricochet Lens, Ember, Undead Bane and Marked for Death (red), Draconic Ward and Martyr's Ward (green), Last Rite, Predator and Pack Leader (blue), and the corrupted False Halo. Each comes in five grades, from chipped to radiant. Wearing the same gem more than once gives less from each extra copy, and only one Last Rite counts.
- Set, remove and combine gems in the new Sockets tab of the Exaltation Forge or an anvil in your house. Setting a gem is free; taking one out costs gold depending on its grade, and the gem comes back unharmed. Three gems of the same kind and grade combine into one of the next grade. Salvaging an item, or giving away its forge tier, returns its gems.
- Red sockets take red gems, green take green and blue take blue; rare prismatic sockets take any gem. Prism shards (recolour an empty socket) and jeweler's augers (one try per item, 50% chance, to add a socket) drop from elite and mythic monsters and raid bosses.
- The forge tier 3 upgrade has a new choice, Open: make one of the item's sockets prismatic.
- Token traders take part in gems: Yana now sells prism shards for 10 gold tokens and jeweler's augers for 25 gold tokens (her imbuement material bundles are gone), and Cledwyn finds you a random flawed gem of the colour you choose for 5 silver tokens.
- Imbuing shrines are now gem shrines. Use one to combine three gems into the next grade, or pay gold to reroll a gem into a random other gem of the same colour and grade. The store sells gem shrines for your house.
- Last Rite and the forged Last Stand share one save: after either one saves you, both wait for their cooldown.
- The journal's Places page is much bigger: besides cities and hunting grounds you can now discover villages, islands, landmarks, caves and dungeons, boss lairs and wild regions such as the Plains of Havoc, over 200 places in all, each group with its own count.
- In the Cyclopedia Houses tab, selecting a house now shows where it is: its town, how far it is from the temple and in which direction, and a "Show on map" button that opens the map at the house entrance.
- Selected houses now show a floor plan of their rooms with the walls, the doors and the entrance marked. You can switch between floors, and the size, beds, floors, rent and type are listed next to it.
- The login screen now shows how many adventurers are online, next to the green dot at the top. The dot dims when the game server cannot be reached.
- New option "Weapon swing animation" (Options \> Graphics \> Effects): switch off the weapon that appears beside an attacker and swings on every melee attack, if you prefer attacks without it. It is on by default.
- At the Oracle you now choose your vocation and your home town in a window: pick a vocation, pick a town (the ones recommended for that vocation are listed first) and confirm. The buttons act directly, nothing is typed into the chat. Talking to the Oracle still works as before.
- The vocation window now also tells you which titles each vocation's capstones lead to, such as Berserker, Blademaster or Guardian for a Knight.
- New achievement "A Wider World" for leaving Rookgaard and reaching the mainland.
- Adventure Guide: every milestone now shows what it pays as pictures (gold, potions, the weapons you can choose from), and a dot on the Adventure Guide button tells you when a reward is waiting to be claimed.
- When you complete an Adventure Guide milestone, a card now tells you which one, what it pays and to press Claim reward. Rewards still unclaimed are mentioned once when you log in.
- Adventure Guide: the troll caves near Thais, Edron, Venore and Ab'Dendriel and the Amazon Camp near Venore are now tagged "New player friendly" and listed first for characters below level 20.
- Nightblade: new spell Assassinate (exori max sica, level 200). One heavy strike on the enemy next to you that always counts as a backstab, every 18 seconds.

### Changed

- The Exaltation Forge has been reworked and has a new window. Instead of fusing two copies of an item, you now enhance a single item with essences, gold and, at higher tiers, exalted cores. Each tier is harder to reach than the last.
- From forge tier 4, a failed enhancement drops the item one tier, unless you protect it by paying double the gold or spending an extra exalted core. Below tier 4 a failure only costs the materials.
- Moving a forge tier to another item now costs gold and essences instead of dust, and the item's forge upgrades move along with it. The item giving its tier is still destroyed.
- Forge dust is no longer used and monsters no longer give it. The dust you have, including the dust you spent raising your dust limit, turns into gold in your bank the next time you log in.
- Imbuing has been replaced by gems. Imbuement scrolls no longer work and are no longer sold, and imbuements still on your items are removed, without a refund, the next time you log in or equip the item.
- Finding a hunting ground, village, island or landmark now shows a small notice coloured by the kind of place instead of the big city banner. Several finds close together share one notice, and boss lairs are only written into your journal so nothing pops up during a fight.
- The champion statues have been taken out of the Thais temple for now; they will return at a later date. Town criers still tell you who the champions are.
- The Rookgaard tutorial now follows one clear path: walking and talking, the village, then Huntsman Fargas's first task. Tips about using things, fighting and looting only appear once you have a task and something to fight.
- The tutorial arrow on the map is much larger, brighter and bounces more, so it is hard to miss.
- Huntsman Fargas's tasks: the route card now appears as soon as you accept a task, and its arrow leads you step by step: the stairs to Fargas, the sewer grate for the rats, the way back up, and the stairs again. Each of those spots is also marked on the map itself.
- Huntsman Fargas's bug task now leads to the loose stone pile north of the village, explains how to open it with a shovel and how to leave with a rope, and marks a safe square to fight from so the bugs cannot surround you.
- Arriving on the mainland, the tutorial now sends you straight to the Adventure Guide and then to the daily and weekly tasks, before it explains your vocation, your spells and the layout.
- Adventure Guide: the rotworm caves near Thais and Edron are now recommended from level 12 and listed after the troll caves, because rotworms hit too hard for a character fresh off Rookgaard.
- Druid beast forms hit much harder: Rend, Maul, Pounce and the Primal Avatar's Stampede deal about 2.4 times their old damage, so the beast moves are worth using next to your ordinary spells.
- Beast Hide is stronger. Wolf Form's hide now absorbs 80%, 90% or 100% of a Magic Shield by rank (was 35%, 45%, 55%), Bear Form's 115% or 130% (was 85%, 100%) and the Primal Avatar's 175% (was 150%).
- Shifting into a beast form can grant a fresh Beast Hide every 14 seconds, the same wait as Magic Shield (was 20 seconds).
- Druid: the Elemental Synthesis stance now also strengthens the beast moves (Rend, Maul, Pounce and Stampede), which got nothing from it before.
- Sorcerer: Tempest calls down more lightning on bigger groups. It now strikes two to four bolts every half second, depending on how many enemies are around you (up to 24 bolts, was always 12), still at most 3 per enemy.
- Monk: Tiger's Fury comes back sooner (10 seconds of rest instead of 15) and its extra claw on every basic attack hits for 75% of the attack (was 50%).
- Paladin: Oathbreaker now makes every basic attack strike a second time with death damage, for 20%, 28% or 35% of the attack by rank. Like your other death damage, it drains life.
- Nightblade: Cutthroat and Eviscerate deal 20% more damage, and Eviscerate is ready again after 6 seconds instead of 10.
- Nightblade: Ambush hits twice as hard and is ready again after 12 seconds instead of 14. Dagger Storm deals 20% more damage.

### Fixed

- Upper, Middle and Lower Spike can now each be discovered separately.
- The Launcher now shows how many players are online next to "Server online" more reliably, and no longer drops the number when the server is briefly too busy to answer.
- Rain now falls at a steady pace. It no longer races, stalls or seems to rise when you walk north or south, and it no longer streams sideways while the weather changes.
- The "World First" banner is now easy to read: its caption is now dark lettering on an ivory plate instead of pale gold on gold, and banners without a picture no longer have a glow washing out their text.
- Adventure Guide: "Coming up" is no longer empty for high-level characters. It now lists the things you haven't done yet that didn't fit in the short list above, followed by what opens at later levels.
- The Oracle's vocation window can now be reopened after you close it: say hi to the Oracle again, or ask for the vocations. Before, you had to walk away and come back.
- Vocation window: the Sorcerer and Druid now face the wave they cast and stand right behind it, the Monk wears the Monk outfit, and the Monk, Reaver and Nightblade show spells they really have (Flurry of Blows, Eldritch Sweep, Blade Fan).
- Adventure Guide: it no longer says "1 done" right after you arrive on the mainland. Only milestones you have completed are counted.

<!-- /vestara-client:0.21.0 -->

<!-- vestara-client:0.20.0 -->
<!-- source-archive-sha256:526b607a7da9c5544dae22dd78312a34d2823b33fb7cc4d89e841adb194f4a5f -->
<!-- source-content-sha256-v1:8873922d9602ce5e08ffc2dcd91fecb812e8282f34c6292f7e63d32f6e932126 -->
## 0.20.0 — 2026-11-13

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.20.0)

### Added

- The Launcher now shows whether the game server is online and how many players are playing.
- The Launcher has a Discord button, and keeps a log you can copy from the Activity panel when you need help from the team.
- At the Oracle, a new overview shows what every vocation does before you choose: how it fights, its first spells, how masteries shape it later, and a small scene of the vocation casting one of its spells.
- The Adventure Guide now pays rewards. When you finish a goal in "What to do next", such as your first hunt or reaching level 10, 20 or 30, press Claim reward for gold and useful items. At level 20 you pick one weapon for your vocation.
- On Rookgaard, the guide now leads you through Huntsman Fargas's tasks one step at a time: to Fargas, to the monsters (rats first, down the sewer grate in the village), and back for your reward and the next task. A counter shows your kills.
- You can read tutorial tips again: use "Read earlier tips" on any tip, or the Earlier tips button in Options \> Interface \> Tutorial.
- New tutorial tips: pushing creatures and players, rope and shovel, potions, and the bank and depot. On Rookgaard, a tip after your first kill shows the two spells you already know, Practise Fire Wave and Practise Healing; another shows your vocation's first spells once you choose one.
- When you pick an early hunt in the Adventure Guide and have few potions, the route stops at your town's potion seller first.

### Changed

- Launcher downloads continue where they stopped when your connection drops, and no longer give up after 30 minutes on a slow connection. Progress shows the size, speed and time left.
- Installing the game for the first time is faster, and updates need much less free disk space.
- The Launcher rests while you play: its animated background stops while the game is running, and it checks for new updates by itself when you come back to it.
- Launcher error messages are clearer, for example when you are offline or your disk is full.

### Fixed

- The Bestiary pop-up no longer has a see-through strip along its top.
- Bows and crossbows no longer show a melee swing when you attack; staves and fist weapons show the right one.
- The Launcher window now fits on small or zoomed-in laptop screens.
- The Launcher tells you when the game could not start, instead of saying it started.

<!-- /vestara-client:0.20.0 -->

<!-- vestara-client:0.19.0 -->
<!-- source-archive-sha256:15905f4e18c79c5cac924e4c5a4fa0b09da61aa7616ad858011064a2ca4ce77c -->
<!-- source-content-sha256-v1:ebd3ed0eff28f1734e1404075eb38e720c3a4d9cf721c4289f617dbbe348e578 -->
## 0.19.0 — 2026-11-13

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.19.0)

### Added

- New Auction House in the market window: sell an item from your depot for gold or Tibia Coins. Choose whether players can bid, set an optional minimum bid and buyout price, and pick 1, 3, 7 or 14 days. A small listing tax is paid when you list, growing with the price and the duration.
- Auction House bidding: your bid is held from your bank or your transferable Tibia Coins, and comes straight back if someone outbids you or buys the item out. The highest bid wins when the time is up and the item arrives in your inbox. Items that get no bids return to the seller's inbox.
- Hovering an item listed in the Market or the Auction House now shows its full tooltip, with its exact rarity, affixes and tier, just like in your backpack.
- Houses are now auctioned in the Cyclopedia (Houses tab). Pick a town, see which houses are free, rented or on auction, and bid with the gold in your bank. The auction runs 7 days from the first bid and is settled at the daily server save; the highest bidder wins and pays about the second-best bid (only the rent if nobody else bid).
- House owners can move out, keep their house, or transfer it to another character for a price from the Cyclopedia. The new owner accepts or rejects the transfer there, and the gold is held safely until the transfer day.
- New characters who reach level 8 on Rookgaard without a vocation are now brought straight to the Oracle (once they are out of a fight), with a tip explaining how to choose a home town and a vocation.
- The Oracle now gives advice on which home town suits each vocation best for a first trip to the mainland: ask the Oracle for "advice". Every town is still on offer.
- Tutorial tips can now point things out on the screen: a gold box and a gently bouncing arrow show the people and places a tip talks about, and a small arrow points at the buttons it mentions. A new Rookgaard tip shows you around the village.
- New tutorial tips explain Spell Echo the first time one of your spells echoes, and equipment sets the first time you pick up a set item.
- The Cyclopedia Items tab now shows which creatures drop an item and how often, right under the item's details.
- Campfires: buy a campfire kit in the Task Board shop and light it on a free street square of a major city (not in houses, depots or temples). It burns for 10 minutes. Stand close for a minute (a small countdown shows next to the global boosts) and you get +3% experience from monsters for 30 minutes.
- Rested experience: log out in a house or a protection zone and you slowly become rested, up to 30% of a level over about 20 hours. While rested, monsters give +10% experience until it is used up. Rested and campfire together never give more than +10%.
- Sounds from Tibia: spells, weapon hits, creature noises and death cries now play, quieter the farther away they are, along with the sea, birds, wind and caves of the place you are in, all the official Tibia sounds. Each kind of creature has its own voice. Change or turn them off under Options \> Sound (Sound effects, Ambient sounds).
- Music from Tibia: each city plays its own Tibia theme a few seconds after you arrive, then stays quiet for a while, like on Tibia. Feyrist, Marapur, Gray Beach, Rookgaard, Dawnport and the countryside around Thais have their own themes too, and the royal throne rooms and boss lairs play their music as soon as you walk in. Turn it on or off under Options \> Sound (Music).
- Weapon swings: auto-attacks now show the weapon swinging at the target, like on Tibia: swords, clubs, axes, bows, crossbows and bare fists each have their own animation, seen by everyone nearby. Fist weapons now make a sound too, and rods sound different from wands.
- Hunt summary: back in a city after ten minutes or more away, a small card shows how long you hunted, the experience gained, your balance, your best drop and what you slew most. Click it to open the Hunt analyser. You can turn it off under Options \> Interface.
- Friend moments: when a friend (on your VIP list, with you on theirs) reaches every 10th level, finds a mythic item, beats a boss or raid for the first time, or comes back after a week away, you get a quiet line in the Server Log and their name glows in your VIP list. Never during a fight. You can stop sharing yours under Options \> Interface.
- After-raid card: when your party wins a raid, a card shows who dealt the most damage to the boss, who healed the most, whether nobody fell, and who cleared it for the first time. The raid window's Last run button shows it again.
- Journal chapters: your journal is now split into chapters by level, each with a short summary of the cities reached, bosses beaten and more. Very old minor lines (hunting grounds, repeat raid clears, lesser drops) are folded into their chapter's summary, so the journal never grows too large.
- Character list: the hero card now shows a small picture of the city each character was last in, behind the hero, with the name kept easy to read.
- Spend points: after a milestone level, or when five or more attribute points are waiting, a small card offers a Spend points button that opens your skills.

### Changed

- The launcher and the login screen play the usual Vestara music again.
- The launcher and the login screen are back to the Vestara campfire.
- The login screen's "Did you know?" tips now come from a much larger set covering Vestara's own systems and classic Tibia basics.
- !buyhouse, !leavehouse and !sellhouse now point you to the Cyclopedia Houses tab. Your bid limit and first rent are taken from your bank when you bid and returned right away if you are outbid. Each character can own one house and bid on one house at a time.
- Catch-up is back, gently: characters below 70% of the highest level gain up to 50% more experience, less the closer they get, and none from 70% of the top up. Skills and magic level work the same way against the best in that skill. It doesn't add to the low-level bonus; the larger of the two counts.
- The action bars have a new Vestara look in both the classic and immersive layouts: green slot frames that brighten when you hover, a gold frame on equipped items, and clearer hotkey labels and cooldown numbers.
- The page buttons at the bottom of backpacks now match the Vestara style.
- The Cyclopedia Items tab is easier to read: a taller category list, a clear highlight on the selected category and item, and new filter buttons.
- The Cyclopedia Houses tab has a cleaner look, and the house you select is outlined in gold.
- The Prey window's slot titles are now gold, and the time left on a prey bonus is easier to read.
- NPCs who mention your recent great deeds now do so once per town instead of once per NPC, remember it after a server restart, and also notice world firsts and mythic kills.
- The Adventure Guide's route tracker now leads you step by step, like a levelling guide: each step says which way to go, how far and what to look for ("Go north-east for about 80 steps to a ladder and climb up it"), and the next step appears once you have taken it. A steady arrow points straight at the next stairs, ladder, hole or boat captain, and a second line says where the hunting ground lies. Routes are walked on the real map for almost every hunting ground, including journeys by ship.
- Route tracker: the next spot and the hunting ground are now marked on the minimap. When they are too far away to be on it, the marks sit on the minimap's edge in the direction to walk.
- Adventure Guide: "Mark on map" is now "Show on map" and opens a route map instead of the full-screen world map: the area around the place, a flag on the hunting ground, your own position, and for a tracked route a dotted trail, a numbered pin for every step and the list of steps beside it. Click a step to see it on the map. The route card has a Show on map button too.

### Fixed

- House rent is now charged when it is due; until now a server restart reset it.
- The right-click menu no longer offers "Use" on things that can't be used, such as plain chairs, walls and decorations. Anything a quest or script lets you use, doors, beds, levers, books and the like still show it.
- The login screen now shows today's boosted creature and boss and the event calendar (the coming weekend events and any special events). They update each time you log in, so the first login of a day fills them in.
- Travelling by boat or carpet with the Travel window works again: pressing Travel on a destination now takes you there straight away, without typing the destination and "yes" in the chat. You can still type them if you prefer. The window now counts the gold you carry and have in the bank, opens again when you say hi, and closing it no longer stops your character from walking with the arrow keys.
- The Bank window now does what you ask straight away: Deposit, Withdraw, Transfer and Change no longer type the words in the chat over and over. The banker answers in the chat, the window shows the answer and your new balance. You can still type to the banker if you prefer.
- Using the NPC conversation buttons, including the More list, no longer stops your character from walking with the arrow keys.
- The Bestiary pop-up works again: it shows the creature's picture, whether it is a new entry, an update or a completed entry, and how many kills the next stage needs.
- The Store window has a close button again, at the top right.
- Highscores: hovering over or clicking a category no longer leaves it highlighted, categories no longer get stuck while loading (an empty one now says no one is ranked yet), and the "All vocations" filter is back.
- Fixed the game client crashing after you died, or when you equipped several pieces of gear in a row, such as putting on a full set.
- Route tracker steps no longer get cut off at the edge of the card (for example the town to say to a boat captain).

<!-- /vestara-client:0.19.0 -->

<!-- vestara-client:0.18.0 -->
<!-- source-archive-sha256:cf6620cd9cdd5d18047433e43fe1598bb6e3317eda75a9c04560143d5743b943 -->
<!-- source-content-sha256-v1:561d687fa697399dbce6543a20a419f6b0942ece73c0d764fb3f6cfb6fcff0cd -->
## 0.18.0 — 2026-11-12

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.18.0)

### Added

- The Outfits window has a new look: preview, addons and colours on the left, your outfit, mount, wings, aura, effect and shader in the middle, and every look you own on the right, with a search. Star favourites to list them first, and save presets that keep your whole look.
- The Store has been redesigned: a home page with featured, popular and sale offers, offer cards with clear badges, a large preview, pack sizes and quantities that show exactly what you get and the total, and purchases completed inside the Store. Search works as you type, and offers can be sorted.
- The Battle List has a new look: buttons to show monsters, players and NPCs with their counts, filters and sorting (closest first by default), distance and health in each row, vocations, party stripes, gold elite and violet mythic frames, and red and green rows for your target and followed creature. Party members under 50% health gently pulse while sorting by health.
- NPC trade and player trade have a new look. NPC trade lists one item per row, says why a row can't be traded, shows the total, weight and gold after the trade, and lets you type or step the amount. Player trade shows both offers with counts and tells you what to do next.
- Item rarity marker: in Options, choose how rare items are marked: an outline, a coloured slot frame, a soft glow, coloured corners, or off. Each style is shown on a sample item.
- New: the Adventure Guide (sidebar button). It lists hunting grounds for your level and vocation with what each is best at, their monsters, weaknesses, what to bring and the loot worth taking. Track route shows the way step by step, with an arrow and a minimap mark.
- Adventure Guide: What to do next shows one clear next step, more things worth doing now and what opens later, including the basics many guides start with, such as a rope and shovel, the bank, Rashid and the djinns.
- Task window: NPCs that give tasks (Grizzly Adams, the Spike gnomes, Bigfoot's Burden and more) open a window with your tasks, progress, rewards and buttons to start, cancel and turn in. Grizzly Adams also shows your Paw and Fur rank and bosses. Typing still works.
- NPC conversations: buttons under the NPC chat show what you can say, such as Trade, Mission or the places a captain sails to. Captains and other travel NPCs open a travel window with every destination and price, and bankers open a bank window to deposit, withdraw, transfer or change coins.
- Minimap: a label shows which floor you are looking at, and the coordinates of the spot you point at.
- New: the Task Board (sidebar button Task Hunt). Three daily tasks are picked for your level and vocation; finish one for experience, gold, Hunting Task Points and bonus bestiary kills. Reroll with tokens (one free each day), abandon a task for free, and get new tasks for free once you outlevel them.
- Task Board: weekly kill and delivery tasks with a points multiplier up to x8, and a Task Shop with the Falconer outfit, the Antelope mount, trophies and a falcon pet. A Task Tracker window shows your progress, and the Task Hunt button shows a dot when a reward waits.
- Cyclopedia map: search for towns, NPCs and your map marks, and the map moves to the spot on the right floor.
- Entering a major city shows its name with a short animation; the first visit reads City discovered with a count of the 15 cities. Your first visit to each Adventure Guide hunting ground shows its name too. Logging in inside a city does not show it.
- Bestiary: a card slides in when you first kill a creature, unlock more details or complete an entry. Vestara's own creatures now have entries, a For your level button lists the creatures that suit you, a creature's page lists its hunting grounds, and the search finds any part of a name.
- Attribute perks: 100 bought ranks of Nature Magic make food last 25% longer, and 100 of Luck give 5% more gold from monsters. Ranks from gear do not count. A banner celebrates each perk you unlock.
- Banners for the big moments: level 20 and every 50th level, a raid starting, won or failed, your first kill of any boss, a finished task (with the creature you hunted), a completed quest, a set step or complete set (with rings rippling from the pieces), an affix stone result and a new best hit.
- Rare drops: a Legendary or better item shows a banner with its picture in its rarity's colour, for you and party members nearby. Several drops at once share one banner, and the corpse keeps flaring until the item is taken.
- More banners: when you earn a mastery point (the Masteries button shows the points waiting), when you kill an elite or mythic creature (each with its own death effect), when your Market offers sell, and for world firsts, which everyone online sees: the first to reach level 100, 200 and so on, or to beat a raid boss.
- Combat feedback: Spell Echo, Heal Echo, Ricochet and the mastery Cleave show a short word over the target when they trigger. Critical hit numbers are larger and brighter, and the edges of the game view turn softly red below a quarter of your health.
- Upgrades: gear in your bags and corpses shows a small green arrow when it is better than what you wear on every stat they share. A higher rarity alone does not count. A switch in Options turns the arrows and gear comparison on or off.
- Forge and affix stones: the item glows in its rarity's colour when a fusion, transfer or stone succeeds, and fades grey on a failure. Banners play short, quiet sounds that follow the interface sounds option.
- New: the Journal (sidebar button). The Timeline lists what your character has done, from cities and hunting grounds to milestone levels, boss kills, raid clears, quests, achievements, the best drops and the first time you wore a great item. Places and Lore fill as you explore.
- Towns: criers greet you by your latest deed, call out the weekend event and raid victories, and show the board of recent deeds or the champions. Each crier town has a notice board by the temple, statues of each vocation's highest character stand in Thais, and other NPCs may mention your deeds.
- Guilds: online guild members are told when a member defeats a boss for the first time, clears a raid or finishes a quest.
- Session summary: logging out shows what the session came to: time, experience, levels, best drop, tasks, quests, places, hardest hit and deaths. The exit window has a Session button for it.
- Death window: it shows the last hit you took, the damage of your final 12 seconds and where it came from, with clear text and Respawn and Log out buttons.
- Cyclopedia: the Character tab opens on your character sheet: title, level progress, attributes, strongest masteries, combat stats, gear rarity, sets and last deaths.
- Highscores has a new look: categories, one-click vocation filters, a podium with the top three in their outfits, your own row marked and Jump to me.
- Items of Uncommon rarity or better remember where they were found, for example "Found on a dragon lord, 12 Nov 2026, by Sir Galahad", even after a trade or a Market sale.
- Fame: give another player fame from their inspect window, once a day from level 50. Everyone sees a character's fame when inspecting them.
- After an update, a What's new card shows its notes the first time you log in, and a short note tells you what happened since you were last here: a new task week, a weekend event and your guildmates' deeds.
- Notifications share one column at the top of the game view, in both layouts. Banners, achievement pop-ups, Bestiary updates and the login note line up and wait their turn instead of covering each other.
- Immersive layout: share your layout as a code with Copy layout code, and load someone else's with Use a layout code. New players pick a starting layout (Minimal, Standard or Everything) from small previews, and the layout menu shows the presets again any time.
- Tutorial tips: new cards introduce the Adventure Guide, the Task Board, your promotion at level 20, the Journal, elite creatures, fame, dying, and Lock windows with Ctrl+Alt.

### Changed

- Immersive layout: windows snap more gently and not over a side panel, moving the minimap no longer drags the panels below it, and with Lock windows on you can still move a window by holding Ctrl+Alt as you drag.
- Achievements: the unlock pop-up stays about 25 seconds (shorter when other notifications wait). Click its x to close it, or click it to open your achievements.
- Attributes: ranks cost more the higher an attribute goes (1 point each up to 200 ranks, 2 up to 300, and so on), and each rank does more: 0.08% damage or healing, up from 0.05%. All your points are returned on your first login to spend again.
- Attributes: Vitality and Intelligence raise maximum health and mana by a share of your own (0.04% health and 0.03% mana per rank), so they are worth the same to every vocation.
- Monsters have more health the higher the level they are meant for (about 13% more at level 100, 23% at 300, 32% at 600), with that much more experience and a matching chance of a second loot roll, so experience and loot per hour stay the same. Bosses and Vestara's own monsters are unchanged.
- Gear: Strength, Dexterity, Arcane Magic and Nature Magic lines go up to 100, down from 150, as each rank is worth more; owned items keep their roll quality. Early sets that gave Vitality or Intelligence now give health or mana directly.
- Reaver: Soul Rend gains 4% damage per Soul instead of 8%, and your abomination hits harder to make up for it.
- Nightblade: distance fighting on Paladin gear counts as sword fighting for you, and tooltips show it that way.
- Quest Log: a progress bar, ticked quests and missions, and pinned or hidden quests that are remembered.
- VIP list: online count, add and show-offline buttons, online players first, offline players in grey and notes on hover.
- Hotkeys window (Ctrl+K): every hotkey says in plain words what it does and can be searched, changes save as you make them, and Reset all asks first.
- Blessings window and Supply Stash: blessing names on hover, a count of active blessings, a Get blessings button, and number boxes with - and + and quick amounts instead of sliders.
- Pop-up boxes and choice windows: the confirming button is on the left, labels fit, errors have a red title, the selected option is clearly highlighted, and typing boxes take the cursor straight away. The chat's channel list highlights your choice too.
- Prey: the tracker shows each creature, bonus and time left with a time bar, and the Prey window explains every button and shows an active prey's bonus and time left.
- Books and letters show who wrote them and when, with a character counter.
- Cyclopedia: tab names on hover, an empty houses message, and placeholder texts replaced.
- Smaller windows tidied up: Bug report, Unjustified Points, the Imbuement tracker, the Loot splitter, Weapon Proficiency and the Daily Reward wall read more plainly.
- Options window redesigned: every page in one list, clear headings, a search for any setting, arrow buttons with values instead of long sliders, and hover help. Reset and restart and clearing an action bar ask first. Interface scale and text sizes go in 10% steps.
- Market: a clearer layout, with full item names, a taller category list, For sale and Wanted lists, labelled gold and coins, and no cut-off buttons.
- Quick loot window: clearer buttons, tooltips on every slot and plain help text.
- Skills window: Ricochet Targets shows (cap) in gold at your limit. Analyser charts use the Vestara greens.
- Task Board: easier to read, with clearer buttons, tabs, banners, counts and rewards.
- Sidebar buttons have plain names on hover. The Journal button shows a dot for new entries, and the Skills button while attribute points wait. Leaf ornaments are gone from the Dungeons & Raids and Achievements windows.

### Fixed

- Immersive layout: a panel placed under a side panel's windows stays under them instead of pushing them below it.
- Outfits: changing your outfit keeps your wings, aura, effect and shader; unticking Ride mount really makes you walk; locked wings, auras and effects can't be worn; and a crash when wings came off a preview is fixed.
- Outfits window: the search always filters, the window opens with what you wear, and Enter in the search no longer applies and closes.
- Store: mount pictures show on the home page, the coin check matches the server, Get Coins explains how to get coins, and categories with sub-categories no longer open empty.
- Quest Log: the second quest no longer always shows unfinished, symbols in the search work, and filters stay applied.
- VIP list: login and logout notifications work again.
- Blessings window: the History view works, the promotion text is right and penalty percentages show correctly.
- Prey tracker: the third slot is no longer cut off, and unlocked slots show again.
- Unjustified Points and the Imbuement tracker no longer cause errors or pile up hidden items.
- Options: Control Buttons names are readable, clearing right bar 3 no longer clears right bar 1, and drop-down lists open again.
- Market: categories keep working after an error.
- Map marks: the Description label no longer overlaps the text box.
- Quick loot: the search filters your loot list, and clearing a list asks first.

<!-- /vestara-client:0.18.0 -->

<!-- vestara-client:0.17.0 -->
<!-- source-archive-sha256:003aa0191e432f9d01fe5d742c0b71dcf428ec580f6311d4aff3d6ead2ec94e2 -->
<!-- source-content-sha256-v1:4e0d7f6a0a8fece38cb06bea433b2f33932d28ae3f5655d3c91957f6a02d39d4 -->
## 0.17.0 — 2026-11-09

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.17.0)

### Added

- New raid: The False Ascension, the moonsilver dungeon beyond Albion (level 800+, a party of six, weekly). Take six of the plates around the fountain and pull the lever to face the Envoy of the Heavens, then what wears his halo: Lucifer, the False Light.
- Moonsilver bag: the raid's reward bag. Open it for a piece of moonsilver equipment for your vocation.
- Auric moon sigil: use it on a moonsilver weapon for a 5% chance to turn it stellar. A stellar weapon is always Divine with the most affix lines it can hold. Your first clear of The False Ascension always gives one.

### Changed

- Nightblade: new animations for Cutthroat and Eviscerate (crimson slashes), Feint (a steel arc), Ambush (a shadow streak along the dash) and Phantom Rush (a speed blur at every dash and a crimson double slash on each hit). Dodging with Evasion now shows a speed blur too.

<!-- /vestara-client:0.17.0 -->

<!-- vestara-client:0.16.0 -->
<!-- source-archive-sha256:fd225142cbbb312a0d43bd9f8bde4f888a35134800ff45b235e4786e6a034cdd -->
<!-- source-content-sha256-v1:fdce2f8235977a3316f38c5d06d2b68638fdecca4ae96f1faaaed893d178436b -->
## 0.16.0 — 2026-11-07

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.16.0)

### Added

- A new vocation: the \*\*Nightblade\*\*, chosen at the Oracle and promoted to \*\*Phantom\*\*. Nightblades fight up close with daggers, and an offhand dagger in the shield hand adds a second strike to every basic attack. A hit on a monster from behind, or on one you have Exposed, is a backstab: a sure critical hit that also leaves a Mark on it.
- Nightblade spells: builders leave Marks (Cutthroat, Throwing Stars, Blade Fan, Star Volley, and Thousand Cuts at level 90), spenders pop up to 3 Marks per monster for big damage (Eviscerate from level 12, Dagger Storm on a group, and Phantom Rush at 100, five dashes from back to back). Feint, Ambush and Smoke Bomb expose monsters, Smoke Bomb's vanish hides you from every monster but bosses, and Evasion dodges hits.
- Nightblade stances, once promoted: Lightning Reflexes (your basic attacks come 25% faster, but you take 10% more damage) or Substitution (every hit has a 12% chance to miss you, but you deal 5% less damage).
- From level 51 the Nightblade has its own mastery tree with three paths, Shadow (exposing and vanishing), Storm (lightning that your spenders discharge) and Edge (bleeds and fighting face to face), crowned by the Shadowdancer, Stormblade and Duelist capstones.
- Nightblade gear: daggers and offhand daggers drop from monsters from the early levels up to Ferumbras, and the endgame swords (soul, sanguine, moonsilver and more) come as Nightblade daggers when a Nightblade gets them. Nightblades wear the Paladin's lighter armour; its most important pieces have shadowed versions with sword fighting instead of distance. Five Nightblade sets add bonuses to backstabs, Exposed and Phantom Rush.
- The Nightblade has its own Wheel of Destiny, with its own spells and two revelations, Death Blossom and Avatar of Shadows. Nightblades heal with the Knight's healing spells, drink the same potions as Reavers and summon the Paladin's familiars for now.
- Reaver masteries: two new nodes for your abomination. Rotting Aura makes it damage every monster next to it every 2 seconds while you fight. Flesh Cleaver turns every third hit of your abomination into a cleave that hits harder and also hits the monsters in a cone behind and beside its target.

### Changed

- The Cyclopedia badge for having every vocation on your account now also needs a Nightblade: accounts that had it lose it until a Nightblade on the account reaches the required level.
- New music plays in the launcher and on the login screen: Fireside ballad nightblade.
- The launcher and the login screen show new artwork: Nightblade launch.
- Gear that comes in a Knight and a Reaver version now drops in the version for whoever gets it: a Knight always gets the Knight piece and a Reaver the harrowed one. Monster loot follows the corpse's owner, boss rewards and reward bags the player who gets them. Gear you carry also switches to your vocation's version when you log in, in both directions, keeping all its bonuses and upgrades.
- Reaver weapons now gain weapon proficiency as fast as Knight weapons.
- Reaver, Blight Stance: the poison is stronger and faster, a quarter of each hit over 4 seconds (was 15% over 6 seconds), so it pays off before monsters die. When a poisoned monster dies, every stack of its poison now jumps to the 2 nearest monsters, instead of one stack to one monster.
- Reaver, Bone Ward: the ward now soaks 40% of every hit for 10 seconds until it has absorbed its full amount, instead of eating whole hits at once, so it lasts through a fight instead of one or two hits.
- Reaver: players and monsters can now walk through the Raise Abomination undead; it no longer blocks corridors.
- Reaver, Raise Abomination: your abomination can no longer be hurt or killed and no longer runs out of time. It stays with you until you die or log out (or leave it far behind). Monsters ignore it, so it cannot tank for you. Feeding it Souls still makes it stronger up to 20 growth; each growth adds a little less damage than before because it no longer resets.
- Reaver, Withering Wave: the wave now starts on all 3 squares in front of you, so it hits the whole front of a group of monsters instead of just the one straight ahead. It is a little stronger, deals 10% more for every other monster it hits (up to 40% more), and every monster it hits deals 10% less damage for 5 seconds (5% for bosses).
- Reaver masteries: Grave Pact (a longer-lasting, tougher abomination) is gone now that the abomination never dies, and Flesh Cleaver takes its place. All Reaver mastery points are refunded once when you log in, for a free respec.
- Small client updates through the Launcher are now much faster. Game files that did not change are no longer copied and checked twice, so a minor patch takes a few minutes or less instead of up to 20. The Launcher updates itself to this version first.

### Fixed

- Reaver, Blight Stance: a monster dying with several poison stacks now spreads all of them, not just one.

<!-- /vestara-client:0.16.0 -->

<!-- vestara-client:0.15.0 -->
<!-- source-archive-sha256:c14eed90032a7fbae9e5b286039d1633bee8babe9840a8366762dc6cf4445769 -->
<!-- source-content-sha256-v1:5934d9202818e0a29a4c3557302dba2bdf527c8a9016ba8d55ed29ba905a55e0 -->
## 0.15.0 — 2026-11-06

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.15.0)

### Added

- Immersive layout: a new "Immersive panel opacity" slider in Options \> HUD makes the windows, minimap, equipment, panel buttons and chat see-through (30% to 100%), so they block less of your view. The action bars and the health and mana bars stay solid, and the classic layout isn't affected.
- New raid: \*\*Ashes of Ferumbras\*\* (level 400+, up to 5 players, weekly reset). Join it from Dungeons & Raids. Ferumbras walks in to greet you before the fight begins. Bring a Knight or Reaver to hold him, keep moving out of his marked attacks, and when he chants EXEVO GRAN MAS OPUS, only the tiles right behind the pillars are safe. Rewards include level 300-500 gear for your vocation and a very rare Ferumbras' hat.
- Ferumbras achievements: beat him fast, with a small party, without a tank, or without being hit by a single marked attack; survive his ultimate again and again, outrun his seeking orb, and win his hat. Two more are secret.

### Fixed

- Immersive layout: a window you open on the right (or left) no longer appears hidden under the side action bars. The side bars now move beside the windows as soon as a window opens in an empty side panel, and back when the last one closes.
- Gale Slash's second slash now deals your weapon's element too (for example fire with a fire sword), just like the first slash, and your gear and Wheel bonuses for Front Sweep now count for it as well. Before, it was always plain physical.
- Quivers and a few starter items no longer list "Nones" among the vocations that can use them; quivers now just say paladins.

<!-- /vestara-client:0.15.0 -->

<!-- vestara-client:0.14.0 -->
<!-- source-archive-sha256:d867acfb69ae750d4448a0af99da4fd33a8f8dbe7720e3714e0690a67cec0945 -->
<!-- source-content-sha256-v1:5bd9506e66a61f07275b011ae9f717676a3569e29bf3088358d78d7603834c20 -->
## 0.14.0 — 2026-11-05

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.14.0)

### Added

- 11 new outfits in the store, each with both addons and for 750 coins: Northland Raider, Orbweaver, Snowmane Champion, Lizard Masquerader, Hooded Sellsword, Bone Shaman, Nightwing Knight, Pelt Hunter, Emberwing Ascendant, Gloomwing Duelist and Nightveil Assassin.

### Changed

- Reaver masteries no longer tie you to one stance. Lingering Chill and Frostwarden now also slow monsters outside Rime Stance, Virulence and Blightbringer also poison outside Blight Stance, Frostwarden's and Blightbringer's other effects, Permafrost (on monsters you slowed) and Contagion work in every stance, and Soulreaper starts at 10 Souls in any stance, with its life leech (changing stance no longer ends the Reaper form). Each path is still strongest in its own stance.
- All Reaver mastery points have been refunded once, so you can rebuild your tree for free with the new rules. You get a message about it at your next login.
- The Reaver's Soulreaper form now turns you into the Duskwing, with Shadow Smoke Wings, instead of the violet Grim Reaper.
- The Duskwing outfit has been removed from the store. It is now reserved for the Soulreaper form, so characters who owned it no longer have it as an outfit.

### Fixed

- Rain, snow and the other weather now also show on house roofs and on the ground right around houses when you're outside. Before, the roofs and a strip of one or two squares around many houses stayed clear.
- A new character no longer starts with another character's action bar. With per-character hotkeys, its first bar now comes from its vocation's default (or starts empty).
- Four of the new store outfits (Pelt Hunter, Emberwing Ascendant, Gloomwing Duelist and Nightveil Assassin) can now actually be bought and worn. Before, the server didn't know them.
- Fixed a game crash that could happen when an elite or mythic monster with its glowing outline came into view, for example after changing floors.

<!-- /vestara-client:0.14.0 -->

<!-- vestara-client:0.13.1 -->
<!-- source-archive-sha256:9b6c0aabc1a7ea359c8ebf78fcdb5fb4f4471aa82df7e9e17c32ad304edee529 -->
<!-- source-content-sha256-v1:448308e7412e56ee06ad4a6716cb9d047464eb76cb9d6f32a639065ea4588b3c -->
## 0.13.1 — 2026-11-05

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.13.1)

### Changed

- For the Reaver's launch week, the launcher plays a Reaver version of the Fireside Ballad too.

### Fixed

- The launcher's animated wallpaper no longer flashes black for a moment when its animation starts over.
- Every bag you covet can be opened now. Some bags looked and were named the same as the normal one but were a different item, and nothing happened when you used them.

<!-- /vestara-client:0.13.1 -->

<!-- vestara-client:0.13.0 -->
<!-- source-archive-sha256:fac31ae079fe659a0700ac1d8bf8f7815be7f76b135913a0f9d3396a0713b57f -->
<!-- source-content-sha256-v1:cccd24c98d5cbcd35a35a7b3d4f895ee5f567177018a440715fe883616b5480c -->
## 0.13.0 — 2026-11-05

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.13.0)

### Added

- A new vocation: the \*\*Reaver\*\*, chosen at the Oracle and promoted to \*\*Harbinger\*\*. Reavers fight up close with a sword (one-handed with a shield, or two-handed), mixing steel with dark magic: every swing and kill gathers Souls to spend on heavy strikes, and Souls can raise a stitched abomination that fights beside you.
- Once promoted, a Reaver picks one of three stances that changes its element: Grave (death and life leech), Rime (ice that slows monsters) or Blight (earth poison that spreads); picking a stance locks the other two for 15 seconds. From level 51 the Reaver has its own mastery tree, with the Soulreaper, Frostwarden and Blightbringer capstones.
- Reavers use Knight swords, shields, armour and jewellery and the gear Knights and Paladins share, and can roll their death, ice, earth and magic bonuses on swords. They have their own spell icons, their own Wheel of Destiny (the Knight's layout with Reaver spells, the Reaper's Toll and Avatar of Souls revelations, and the Knight's guardian gems), a "Hide reavers" button in the battle list and a familiar wrapped in soul wisps. The Knight spell trainers teach Reaver spells.
- Reavers get their own endgame gear: "harrowed" versions of the soulcutter, soulshredder, soulwalkers and soulbastion, the sanguine blade, razor (both also grand) and legs, and the moonsilver battle visor, epee and claymore (also stellar). They're black and grey with a green glow, only Reavers can wear them, and their spell bonuses name Reaver spells (Soul Harvest, Soul Rend, Avatar of Souls).
- The Knight versions of these pieces are Knight-only from now on; any a Reaver already owns turns into the Reaver version on login, keeping its bonuses and upgrades. Wherever the Knight piece drops, the Reaver version takes half of its chance.
- The harrowed pieces have their own set bonuses: \*\*Harrowed Soulbound\*\* (2 pieces: dropping below 35% health spends all your Souls on a ward worth 4% of your maximum health plus 1.5% per Soul), \*\*Harrowed Sanguine\*\* (2 pieces: sword hits can rend, giving an extra Soul and a wound in your stance's element) and \*\*Harrowed Moonsilver\*\* (2 pieces: your abomination deals 25% more damage, its hits can crack a line through the ground in your stance's element, and kills near it make it grow).
- Weather now changes across the world: sunny days, drizzle, rain and the occasional thunderstorm in the cities, heat haze and sandstorms in the deserts, snow and blizzards where snow lies on the ground, and lasting fog over the Plains of Havoc, the Ghostlands and the swamps. Rain and snow stay outside, never inside buildings. You can switch weather off completely, turn the effects down, switch off lightning flashes and set the weather volume under Options \> Graphics \> Effects.
- A new coin: the \*\*crystal ingot\*\*, worth 100 crystal coins (1,000,000 gold). It weighs only 1.00 oz, far less than the 10.00 oz of 100 crystal coins, so carrying and trading large amounts of gold is much easier. Use a stack of 100 crystal coins to turn it into an ingot, or use an ingot to change it back. Your gold pouch turns 100 crystal coins into an ingot by itself, bankers and shops pay out large sums in ingots, and you can pay with ingots anywhere you can pay with coins.

### Changed

- For the Reaver's launch week, the login screen plays a Reaver version of the Fireside Ballad.
- To celebrate the Reaver's arrival, the launcher and the login screen show new animated Reaver artwork for the launch week.
- Kinetic Armor now builds up against weak monsters too: every monster hit that lands stores at least 4/5/6% of your shield power (by rank), so a few weak hits are enough for a full wave. The wave's limit is unchanged, so it hits bosses no harder.
- If the game crashes, it now always writes a crash report and tells you which two files to send to the team, so crashes can be found and fixed.
- The Master Class badges now need a character of every vocation on the account, Monk and Reaver included.

### Fixed

- The sanguine legs' Fierce Berserk critical damage bonus now works. A spelling mistake meant it never applied.
- Reward bags (Bag You Covet, Bag You Desire, Primal Bag) always open now. If the reward can't get a rarity, you still receive the item instead of an "unavailable" message.
- Elite and mythic monsters no longer lose their outline and \[ELITE\]/\[MYTHIC\] tag after you change floors or walk out of view and back.
- The basket with puppies from Tom Govern's quest can now be moved and carried. If you finished the quest but never got to keep the basket, Tom gives you one the next time you talk to him. The Zaoan chess box that couldn't be picked up can now be carried too.
- The character list now always names Monks, Exalted Monks, Reavers and Harbingers correctly.
- Monks can now use lightest magic missile runes, like every other vocation.
- Animated wings and other back cosmetics no longer stand still when you face certain directions.
- Monks can now do the Elemental Spheres quest: Arkulius gives them the energy sphere mission and the gem machine accepts their amethysts, like for Knights.
- The Wheel of Destiny's default preset and preset sharing, and the weapon proficiency window's vocation check, no longer break after the Market has been loaded.

<!-- /vestara-client:0.13.0 -->

<!-- vestara-client:0.12.0 -->
<!-- source-archive-sha256:1ce67149058bf73c6774f2e9621da1569ca1c97a1d77af423612fae9a9a84b3c -->
<!-- source-content-sha256-v1:a6171c35599c31a5717a869fe16bfc7a2c629bedb7485b866696c87640ec8e23 -->
## 0.12.0 — 2026-11-04

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.12.0)

### Added

- Quick loot can now loot items from your skipped list anyway when they drop at a rarity you choose, and an 'Always loot rarity' setting loots anything at or above that rarity, whatever your loot list says.
- Hovering an item or spell on the action bar now shows its tooltip: item details, or the spell's words, level, mana, cooldown and what it does.
- Spells can now be dragged from the spellbook onto multi-action buttons and onto hotkeys in the Hotkeys window.
- The character list now shows the level a character logged out with, plus how many levels it gained since you logged in.

### Changed

- Monks can now take the Knight's place in old quests built for one player of each of the four classic vocations: the Desert Dungeon, the Elemental Spheres, the Pits of Inferno fire paths and the Kilmaresh vocation teleports.
- The server now saves and restarts every day at 10:00 (Central European time), with a warning every minute from five minutes before.
- Rare drops that have no rarity of their own, like the Bag You Desire, Bag You Covet, boss dolls and figurines and mount items, now show in the mythic loot colour so they stand out.
- Dragging an action bar slot onto another slot now swaps the two (also between bars, and multi-action buttons as a whole) instead of overwriting it. Hotkeys stay on their slots.

### Fixed

- Some boss and monster attacks used to skip Monks entirely. The special attacks of Gaz'haragoth, Tenebris, Eruption of Destruction and Prince Drazzak now hit Monks too, and the skill-draining attacks of Lisa and Walkers now lower a Monk's fist fighting and shielding.
- Mawhawk's last-stand explosion ("Better flee now.") now actually hurts the players who stay close, as it should. Before, it never damaged anyone.
- The dead bureaucrats in the Pits of Inferno no longer stop talking when a Monk tells them their vocation.
- Opening the Achievements window no longer crashes the game.

<!-- /vestara-client:0.12.0 -->

<!-- vestara-client:0.11.0 -->
<!-- source-archive-sha256:021cbdcfefef94a05820ab9382fc07b395292f15cd003bf1b6276677069f18af -->
<!-- source-content-sha256-v1:5caf3bead7dffc50bcfd6213de073921b4713cc0798a229fd9243d36022a95b3 -->
## 0.11.0 — 2026-11-03

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.11.0)

### Added

- Right-click a monster on the map or in the battle list to add it to, or remove it from, your Bestiary Tracker.
- Weekend events: every weekend, from Friday's server save until Monday's, one bonus is active: +50% experience, double bestiary kills, +50% loot or 50% faster monster respawns. It is never the same bonus two weekends in a row.
- The spellbook now explains what each spell does when you select it or hover over it.
- Tutorial tips: new characters get short tips as they play, first the Tibia basics in Rookgaard, then Vestara's own systems on the mainland, including a card about your vocation's mastery paths. Tips point at the button they talk about, never block play and can be skipped.
- Options \> Interface \> Tutorial turns tips on or off for each character and replays them. Characters made before this update start with tips off, and a one-time card shows how to turn them on.
- Achievements: a new Achievements window (Progression buttons) with 130 achievements from Easy to Grandmaster, covering hunting, bosses, raids, levels and skills, treasure, item modification, fishing and a few secret ones. Each one gives achievement points, and unlocking one plays a pixel-art pop-up with a medal and a Tibia firework (Grandmaster, milestones and server firsts get a little extra).
- Achievement reward track: reaching point milestones unlocks small permanent bonuses (up to +5% hunting experience, +15 movement speed and +3% skill training), five new wings for the outfit window and six badges, from Bronze Leaf to Grandmaster Sigil.
- Kills you made before achievements existed count toward kill achievements for creatures with a bestiary entry, and your level, skills and bank balance count straight away.
- Feats of Strength: Beta Pioneer for everyone playing during the beta, and server-first feats for the first character to reach level 200 and 500, the first party to beat Ironjaw, and the first mythic and divine finds.
- Inspecting another player now shows their achievement points and badge.

### Changed

- Soul War "Bag You Desire" now drops more often, with improved rates across regular monsters and bosses.
- Bag You Desire and Bag You Covet now use stronger endgame rarity weighting (8% Legendary, 3% Mythic).
- Stellar Moonsilver weapons now have a base +12% critical hit chance.
- Stellar Moonsilver weapons now include light vocation spell bonuses (for example Brutal Strike, Ethereal Spear, Greater Tiger Clash, Ultimate Energy Strike and Ultimate Terra Strike).
- Stellar Moonsilver caster weapons gained extra elemental magic levels to strengthen their spell scaling.
- Moonsilver helmets now grant 7% resistance to all major damage types (physical, fire, energy, earth, ice, holy and death).
- Moonsilver helmets also received stronger vocation-focused flat stats.
- Critical hits now deal at most 1.8x damage (was 2.5x). Critical chance is still capped at 70%.
- Kinetic Armor now stores the damage of each hit as it comes in, before your armour and Guardian reductions lower it, so its waves hit harder. Each wave now clearly shows the whole star it hits: a ground shake on every tile, including the tips two tiles out north, east, south and west.
- Elite monsters now count as 2 kills towards the Bestiary, and Mythic monsters as 5.
- Empty potion flasks now vanish after drinking instead of filling your backpack. Type !flask off if you want to keep them (and !flask on to stop again).
- NPC shops now let you buy stackable items in large amounts at once (for example a full stack of 1,000), instead of at most 100 per purchase.
- Bag You Covet drops as often as Bag You Desire: 0.5% from Murcion, Chagorz, Vemiath and Ichgahal (the first three didn't drop it before) and 0.9% from Bakragore.

### Fixed

- Bag You Covet now keeps rerolling until it can apply a valid rarity-affix result, instead of failing the reward.
- Paladin Smites no longer land a second critical hit on top of an attack that already crit, so they stop hitting far harder than intended.
- Huntmaster's Arrow Volley now follows your target: every wave lands where the target is at that moment, instead of on the spot where it stood when you cast.
- Sets with a shield piece now count it as worn while you use a two-handed weapon from that set, so two-handed players can complete them.
- The Arcanist and Duskcloak store outfits now show the right look for male and female characters (they were swapped). If you own one, pick it again in the Outfit window.
- Spells, mastery effects and spell echoes no longer hit creatures on other floors or behind walls. Scorched Earth and Firewalker embers now only burn enemies standing on the burning ground.
- Backpacks and other windows in the side columns stay where you put them after logging out and back in, or restarting the game, in both the classic and immersive layouts.
- Moving back and forth in the Bestiary keeps you on the right page: going back from a creature returns to the list page you came from, and late or empty replies no longer replace what you are looking at.
- Charm point totals and charm prices now update straight away after unlocking, upgrading or clearing a charm, and the confirmation shows the real cost.
- Locked doors in Cobra Bastion, the Falcon Bastion castle, Bounac and the true asura area are now unlocked for everyone.
- Holding Shift over a backpack now compares it with the backpack you wear, like other gear. Necklaces and rings already compare.
- Looking at an item on the ground (Shift+click) now also shows its tooltip, like items in your backpack.
- Affix gems and other items without stats now show what they do in their tooltip.
- Fixed the interface sometimes staying greyed out until you restarted the client.

<!-- /vestara-client:0.11.0 -->

<!-- vestara-client:0.10.0 -->
<!-- source-archive-sha256:a0a80be10f395beffd2d944d865b3914cd2c449832c77f6ff78c695d1d907c52 -->
<!-- source-content-sha256-v1:c1c98c1e963e6d52b270c002ffd36031333c9fa1d85c2c960eb6b9c83479c084 -->
## 0.10.0 — 2026-10-31

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.10.0)

### Added

- Knight masteries: a new Guardian path. Kinetic Armor stores part of the damage you take while you guard with Protector and a shield, then releases it in a wave around you. The Unbreakable capstone makes you much harder to kill for a few seconds and lets your swings taunt.
- Monks now have a mastery tree with three paths built on the Virtues: Tiger (Justice) for fast clawing attacks that make enemies bleed, Water (Sustain) for healing and shielding your party, and Dragon (Harmony) for strong spenders and area bursts. A Balance column adds dodging, a more forgiving Serene and stronger heals.
- Monk capstones: Tiger Spirit (Tiger's Fury: faster attacks, and claws that hit every enemy next to you), Spirit of Water (stronger party heals and shields; Sustain counts as Serene in a party) and Dragon Ascendant (a spirit dragon strikes your target and every enemy around you). Each gives an inspect title: White Tiger, Tidecaller or Grandmaster.
- Monk spell arts: Double Jab becomes Tiger Rake (the target bleeds), Mystic Repulse becomes Tidal Palm (shields you and allies next to you) and Devastating Knockout becomes Dragon Fist (roots the target at 5 Harmony, not bosses). Spell arts cost 15% less mana.
- The stack display now shows Monk Rend and Tiger Spirit's Ferocity.

### Changed

- Knight masteries have been reworked into Blood, Tempest and Guardian paths plus the Iron column. Eldritch Knight and the weapon-specific specialisations are gone. All Knight mastery points have been refunded.
- Knight masteries: Row II is now a choice of one technique (Blood Burst, Cleave or Kinetic Armor), and Row III a choice of one fighting style (Relentless, Precise or Steadfast).
- Cleave now hits a U shape in front of you: harder beside your target, lighter beside you, and never behind you.
- Gale Slash is now a double slash: in front of you, then behind you a second later.
- Spinning Assault is now a single spin that makes everything it hits bleed.
- Gathering Storm no longer releases a burst. A full Storm starts Windfury instead.
- Retaliation now strikes back at your target only.
- Blood Burst now goes off every 2nd hit on a bleeding target and hits harder.
- The Protector stance now lowers your damage by 5% instead of 15%.
- The old Monk masteries (Attack Speed, Life Leech, Reflection, Heal Echo) are replaced by the new Monk tree. All Monk mastery points have been refunded.
- Monk weapons now roll the stronger two-handed weapon bonuses (attack and critical), since Monks can't use a shield. This applies to newly rolled bonuses.

### Fixed

- Monk: Spiritual Outburst's second hit at 5 Harmony now keeps the Harmony bonus.
- Monk: a Spell Echo of a Harmony spender now keeps the Harmony of the original cast.
- Monk: basic attacks now trigger set effects meant for every vocation (for example the Pirate set's Cutlass Trick).
- The Ethereal Monk set now gives +4% healing received, and the Orange Plasma Resonance set +2% basic fist damage, as described.

<!-- /vestara-client:0.10.0 -->

<!-- vestara-client:0.9.0 -->
<!-- source-archive-sha256:835dac7f40919c9372de3ac16aef0f66c6da4048a997972b645e22faffd871e7 -->
<!-- source-content-sha256-v1:66daa3917fd46022d1fcfc44f890edad7989ea50abaf7d27e41baa00719f01c9 -->
## 0.9.0 — 2026-10-31

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.9.0)

### Added

- Discord now shows "Playing Vestara" on your profile while the game is open, with your character's name and level once you log in, and what you're hunting or which town you're in. This needs the Discord desktop app, with activity sharing turned on in Discord's settings.
- The UI size setting (Edit layout and Options) can now make the interface smaller, down to 0.8x, for 1080p screens.
- New Sorcerer spell Meteor Storm (exori mas flam) for the Firewalker capstone: meteors rain down on your target for 3 seconds and set enemies burning.
- Oskayaat and the Murky Caverns beneath it are now full of monsters: werepanthers, weretigers, werecrocodiles and more.

### Changed

- The affix stones now each have their own colour so you can tell them apart at a glance: Resonance Gems are teal, the Affine Exchange Gem is pink, the Alloy Reforge Gem glows orange and the Rarity Ascension Sigil is gold.
- Divine items roll their bonuses a little higher, so a divine roll is never below a mythic one. Divine items you already own are raised to match, keeping how good each roll was.
- Knight masteries reworked to match the other vocations: Row II is now Open Wounds (more damage to bleeding enemies), Cleave, Withering Edge and Retaliation, and you can take all of them. Blood Burst and Soul Harvest moved down next to their capstones, and Bloodletter is gone. The capstones are unchanged. Your Knight mastery points have been refunded, so open the Masteries window to spend them again.
- Small interface text has a little more space between letters and numbers, so it is easier to read.
- Sorcerer burns now stack up to 6 times (8 with Pyromancy) instead of replacing each other; stronger fire spells add more stacks, and every new stack keeps the burn going.
- Firewalker makes your burns stronger, so standing in your embers hurts more.
- Tempest now crashes two bigger lightning bolts down every half second, with a heavier storm around you.
- Grimvale's full moon werecreatures now roam there every day.
- Deeper Banuta is open to everyone: the Blind Prophet takes you to Banuta and the deepest catacomb no longer needs the amphoras broken.
- Buddel always sails where you ask, so Tyrsung and the other Svargrond islands are always reachable.
- The Asura Mirror to the true asuras only needs level 250.
- Hairycles no longer gives the Shaman outfit.

### Fixed

- Moonsilver set effects such as Moonfall's starfall and Falling Star now actually damage the monsters they land on.
- Very long item tooltips, such as divine items with 7 bonuses, now fit on screen by spreading into two columns.
- Eldritch Knight: dying as the Harbinger no longer carries the form or your Souls over into your next login.
- Boss reward chest equipment now rolls a rarity (uncommon to mythic) like gear from normal monsters, with the boss bonus to rare odds.
- Fixed a server crash that could happen while monsters picked targets during busy fights.
- Fixed some quest chests (In Service of Yalahar, Royal Rescue and others) giving an error instead of their reward.
- Buff icons over characters no longer cover the skull, guild and summon icons.
- Large numbers in the Skills window (experience, hit points and the like) are no longer cut off.
- The Skills window can now be stretched to the full height of a side panel.
- Sealed doors that blocked hunting grounds now open: the Kilmaresh ogre cave and the catacombs below it, the Vengoth castle rooms, and several Yalahar side rooms.

<!-- /vestara-client:0.9.0 -->

<!-- vestara-client:0.8.3 -->
<!-- source-archive-sha256:1b93348be514774c567ba15d682110f62c332cb6bd7ef3d36798e1c1565c255d -->
<!-- source-content-sha256-v1:8376ba9a17fffe872e385099418c0ddce7287233aae5bd561834b53e317cf260 -->
## 0.8.3 — 2026-10-31

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.8.3)

### Changed

- Eldritch Knight: every melee swing and every kill gives a Soul. At 10 Souls you become the Harbinger, a Grim Reaper whose swings reap every enemy around you. The form also gives more damage, health, movement speed and life leech for 8/10/12 seconds. Kills during the form keep it going and summon the spinning Reaper on each victim.
- Soul Harvest: every 4th melee swing now releases a Soul Nova of death damage on every enemy next to you. You no longer need kills or Souls to trigger it.
- Cleave: hits the 2, then 4 tiles beside your target, then every tile around you at rank 3, all for 15% of your swing. The Masteries window shows the tiles again, and Cleave no longer hits in an L shape.
- Bloodletter: your attack spells now make every enemy they hit bleed, as the description says.
- Blood Frenzy is simpler: bleeds +20/30/40%, and the crimson Frenzy now gives +10/15/20% attack speed while it lasts, then ends in Rupture. Hemorrhage and the other small bonuses are gone.
- Blood Burst: every 3rd hit on a target bleeding from you bursts its blood onto the enemies around it. It no longer needs a bleeding enemy to die.
- Twin Cut: each sword swing has a 25% chance (33% at rank 2) to strike your target again, at 60% with a two-handed sword or 45% one-handed. It no longer chains.
- Earthshatter: Concussion now builds on you with every club hit, whatever you hit, so it isn't lost when a monster dies before the Shatter.
- Executioner: one-handed axes now execute and splash at 60% of the two-handed values, instead of higher than rank 1 two-handed.
- Withering Edge: your hits Wither the target, so it deals less damage and takes more damage from you. No more poison.
- Reaping Sweep: Exori's dark crescent hits 10% harder and heals you for part of the damage.
- All Knight mastery points have been refunded so you can try the new builds.

### Fixed

- Knight: fixed a bug where Knight area effects could set each other off over and over in a big pack and stall or crash the server.

<!-- /vestara-client:0.8.3 -->

<!-- vestara-client:0.8.2 -->
<!-- source-archive-sha256:a85c3dc5fce150b89eaadcc9af037f098b99c6b0fb489f5f6065a68178a57dcc -->
<!-- source-content-sha256-v1:6c7759e97e0b9e212e4da075de084ee1576d6ebf80729fccc55551bc06926562 -->
## 0.8.2 — 2026-10-30

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.8.2)

### Changed

- Unfortunately Vince, definitely not Dave, massively broke the Knight masteries, so I have had to undo the damage he did to save you all from One Punch Knights one-shotting the very universe as we know it.
- Knight masteries: a big power pass that brings Knights in line with the other vocations. The masteries now add to the Elite Knight's own spells and swings instead of burying them. There are fewer and smaller area effects, and extra swings no longer set off area effects. Your Knight mastery points have been refunded.
- Knight capstones (Blood Frenzy, Windfury, Eldritch Knight) now cost 5/9/13 points, the same as the other vocations' capstones.
- Twin Cut: at most two cuts (60%, then 45% with a two-handed sword), and only on your target. Crossing Cuts, Flourish and the Gathering Storm link are gone.
- Windfury: shorter chains (up to 4 swings) on your target, plus +4/7/10% attack speed. Every chain now ends in a Gale Burst that hits the enemies around you, and it grows with every swing in the chain. At rank 3, a full chain becomes the Eye of the Gale for an even bigger burst. Gale Edge and Cyclone are gone.
- Gale Slash is now a single whirlwind around you with no vortex or pull. Reaping Sweep no longer hooks enemies. Exori Mas (Seismic Wave) is the Knight's gathering spell.
- Eldritch Knight: smaller Reaper's Arc and Toll. Kills give 1 Soul, plus 1 for every 5th hit. The Harbinger lasts 5/6/7 s and reaps at 40%.
- Blood Frenzy, Blood Burst, Cleave, Soul Harvest, Gathering Storm, Retaliation, Executioner, Earthshatter, Bloodletter, Lacerate and Spinning Assault have lower values. Soul Nova and the Storm burst now hit only the tiles around you. Open the Masteries window to see each node's new numbers.

### Fixed

- Knight: Gathering Storm, Windfury and Twin Cut no longer pile area hits and animations on top of each other in packs.
- Mastery tooltips now wrap long text instead of running off the screen.
- Immersive layout: no more black bars at the sides of a maximised widescreen window. The map now fills the window edge to edge and still shows all 13 rows.

<!-- /vestara-client:0.8.2 -->

<!-- vestara-client:0.8.1 -->
<!-- source-archive-sha256:ee32951966c10148933ce72429bb81c7cc4d29203e9d4a22bf111c8f6dc3bee4 -->
<!-- source-content-sha256-v1:590da2764ed3aec9410d054e901e4ea9ca0b2fba55fefca0ee933fe952f9dfbe -->
## 0.8.1 — 2026-10-30

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.8.1)

### Added

- Blood Frenzy: Hemorrhage. Your melee hits deal 3/4/5% more for every bleed stack you have on the target. While frenzied your outfit turns crimson, Bloodlust pulses as it fills, and Rupture is easier to see.
- Eldritch Knight: the Final Harvest now has its own icon while the Harbinger walks, so your Souls count no longer seems to reset.

### Changed

- Knight masteries have been rebalanced. All Knight mastery points are refunded once: open the Masteries window to spend them again.
- Battle arts (Blood Burst, Cleave, Soul Harvest): master one, and take a second at rank 1 if you like. You can no longer take all three.
- Mastery area damage is smaller across the board (Cleave, Blood Burst, Soul Nova, Bloodletter, Gathering Storm burst), so packs no longer melt instantly. Each capstone now makes its own path's area damage stronger: Blood Frenzy +10%, Windfury +25%, Eldritch Knight +40%.
- Capstones cost 4/7/10 points instead of 5/9/13, and each has a clear job: Blood Frenzy for bosses, Windfury for small groups, Eldritch Knight for big pulls.
- Twin Cut goes off more often with smaller cuts, and Gathering Storm stacks make cuts more likely. Twin Cut and Windfury never chain at the same time, and extra swings no longer sweep Cleave (mastery or gear) unless you have Windfury.
- Windfury: fewer but heavier swings (up to 120% damage), at most 6 per chain, with its own whirlwind animation and a bigger Eye of the Gale.
- Eldritch Knight: Reaper's Arc drains life and heals you for a quarter of it. Reaper's Toll and Withering Edge now poison, and Blight is poison on the ground. Soul Nova and Final Harvest stay death damage.
- Eldritch Knight: Soul Nova no longer spends your Souls, so only the Harbinger does. Reaping Sweep now hits harder for every Soul you hold instead of spending them.
- Gale Slash is now a whirlwind around you (every tile next to you, the ring beyond at half damage), and its vortex follows you and pulls monsters in towards you.

### Fixed

- Immersive layout: the top and bottom rows of the map are no longer cut off, so you see as much of the map vertically as in the classic layout (and more to the sides).
- Eldritch Knight: Reaping Sweep, Reaper's Arc and the Harbinger no longer leave slash animations on the floor that never go away and pile up the longer you fight.

<!-- /vestara-client:0.8.1 -->

<!-- vestara-client:0.8.0 -->
<!-- source-archive-sha256:51a69006284a866b0d75101a714dc78226e8b736c0152e520d07c6a7cf8ba1ab -->
<!-- source-content-sha256-v1:4922d7e6fbaca2ca962faa7b1d84b765740c015b9c525907b362ffc255245767 -->
## 0.8.0 — 2026-10-30

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.8.0)

### Added

- Store: floors, carpets, furniture, potions, runes, exercise weapons, casks, kegs and boost tokens now have quick 1 / 5 / 10 / 25 buttons next to the amount box under the price, so you can buy several at once (up to 100) and see the total before you buy.
- Players and monsters now show small icons when they are hasted, magic shielded, strengthened or in a combat stance like Blood Rage, Protector or Sharpshooter. You can turn them off with "Show buff icons over creatures" in Options \> Interface.

### Changed

- Affix stones (rerolls and the other modification stones) can now be used on backpacks, necklaces and rings.
- Equipment you clean with a rust remover now rolls rarity and affixes, like equipment dropped by monsters.
- Equipment bought from the gold token and silver token traders now rolls rarity and affixes, like equipment dropped by monsters.
- On elemental weapons, a +attack affix now adds to the weapon's elemental damage instead of its physical attack (for example 5 attack + 48 fire with +12 attack becomes 5 attack + 60 fire).
- Elite and mythic monsters now always give forge dust when killed, like influenced and fiendish monsters: elite as much as an influenced monster, mythic as much as a fiendish one.
- Storm arrows (shatterstorm, firestorm, terrastorm, froststorm, thunderstorm) no longer hit an area around the target. Instead each shot ricochets to 2 more enemies, and their attack is raised: 45 for the elemental arrows, 40 for shatterstorm.
- Crystalline arrows: attack lowered from 65 to 55.
- Sorcerer fire masteries toned down: Kindle burns for 15/20/25% of the hit (was 20/30/40%), Pyromancy rank 2 stacks burns to 4 (was 5) and keeps cinders to 1 tile, and Combust adds 25% to detonated burns (was 50%).
- Knight masteries reworked. Your Knight mastery points have been refunded, so open the Masteries window to spend them again. The tree now has three paths (Blood, Tempest, Eldritch), each with its own way to hit groups of monsters, plus the Iron support column.
- Knight Blood path: bleeds burst onto nearby monsters when a bleeding monster dies (Blood Burst), Spinning Assault leaves a pool of blood, and Blood Frenzy now clearly shows when it starts and ends, heals you while it runs and ends in a bigger explosion.
- Knight Tempest path: Battle Rhythm gives Momentum, attack speed that stacks with every kill and lasts 12 seconds after your last one. New Gathering Storm builds up to a wind burst, new Gale Slash (Exori Min) leaves a whirlwind that drags monsters in, and Windfury's extra swings now also cut the monsters beside you.
- Knight Eldritch path: kills give you Souls. Soul Harvest turns them into a Soul Nova of death damage that leaves blighted ground (purple smoke) hurting monsters on it for 3 seconds, new Reaping Sweep (Exori) hooks monsters towards you, and Withering Edge adds death damage.
- Knight Eldritch capstone: the new Eldritch Knight replaces Oathkeeper: your swings reap a crescent of death damage, further with a two-handed weapon, and at 10 Souls you become the Harbinger, taking the form of a void-violet Grim Reaper that moves 10% faster and has 5% more health until it ends. Type !harbinger to switch its automatic start on or off. Eldritch Knights show their own title and icon when inspected and in party frames.
- Knight Iron column: Hold the Line makes you take less damage for every monster next to you, Retaliation strikes back at everything around you, Seismic Wave adds an Aftershock where it pulls monsters, and Shield Bounce now works without a shield and makes you tougher for every monster it hits.
- Knight weapon specialisations work with one- and two-handed weapons alike (one-handed a bit weaker) and each has its own way to hit groups. Swords: Twin Cut can chain and slashes nearby monsters. Axes: two-handed axes swing slower but harder, and Devastate can finish off weakened monsters. Clubs: every few hits a shockwave staggers the monsters around your target.
- Knight: Lacerate, Battle Rhythm and Cleave are a little weaker. Martial Focus, Berserker, Shield Wall, Rampage, Unbroken, Hemorrhage, Guarded Stance and Thorned Bulwark are gone, and the Knight's mastery spells now cost 15% less mana.
- Boss loot: the rare items from bosses with a reward chest drop much more often. A boss's rarest pieces (1% or less) now drop up to 10 times as often, so a solo kill gives one in roughly 1 of 10 kills instead of 1 in several hundred. Common boss loot is unchanged.
- The Bestiary creature page now shows two separate bars: Bestiary progress (stages and charm points) and XP Rewards (your next experience reward and your current XP bonus for that creature), each with a tooltip explaining it.
- Side panels now only change width while you hold Ctrl+Alt and drag their edge (Ctrl+Alt+double-click for the standard width), so they aren't resized by accident while you move bags and windows around. Hold Shift as well for any width.

### Fixed

- Prey bonuses now run out after their hunting time again, instead of lasting forever.
- You can no longer get stuck unable to move any items until you relog. Only the item open in the imbuement window (and the bag holding it) is locked while it is open.
- The stash now works whenever you stand at a depot, including right after logging in there or arriving by teleport.
- Paladin Sanctified Ground no longer stops you from looting bodies lying in it. The holy (or unholy) ground now shows as a pulsing effect instead.
- Sell All at an NPC now sells everything in one click instead of only the first item.
- An item's tooltip now shows a new or removed imbuement straight away, instead of only after relogging.
- Pressing Enter or Escape on the death window no longer risks freezing the client.
- Opening big item categories in the Cyclopedia (such as all weapons) no longer freezes the game.
- Client settings such as smart walk and your control scheme are now kept if the client crashes or you x-log.
- Moved or resized windows (skills, battle list and others) now keep their place after a client crash or x-log.
- Locking a window works again: locked windows and bags can no longer be moved or resized by accident, and stay locked after you log in again.
- Creatures you track in the bestiary or bosstiary tracker no longer disappear from the list at random.
- The global skill boost now shows its time left next to the other global boosts.
- Global XP, loot, skill and elite boosts are no longer lost when the server restarts.
- Party frames show each member's vocation icon again (a druid shows the leaf); their capstone still appears as the title under their name.
- Elemental weapons show their elemental damage in the item tooltip again (for example ATTACK 5 and FIRE 48).
- Item tooltips no longer call food, tools, potions and other ordinary items a "Weapon".
- Items linked in chat now show the same new-style tooltip as items in your backpack.
- Items you link in a private message now show their name in your own copy of the message, instead of "\[Item\]".
- Legendary items in the loot channel are shown in legendary gold, the same colour as their tooltip.
- The battle list no longer keeps showing monsters that are already gone while sorted by distance.
- Quest access announced in 0.6.3 now really works: quest-gated hunting grounds and boss routes open for your character the next time you log in. Quest rewards still have to be earned.
- Token traders show your token balance as tokens instead of gold.
- Pyromancy cinders no longer fly through walls or chain from kill to kill across a whole pack. They reach at most 4 nearby enemies in sight.
- Spinning Assault's bleeds no longer stop after the first tick when you don't have Lacerate.
- The classic layout shows the wider game view again (17 by 13 squares) instead of shrinking back to the old Tibia view after logging in. Monsters, spells and throws still use the classic range.
- The minimap no longer snaps back to your character during combat after you've moved it. It only recentres when you walk to another square.
- Runes can now really be put in a Multi-Action slot: the rune is added and the button keeps working. Before, adding a rune broke the whole Multi-Action button, and buttons broken this way work again after the update.
- The vocation icon at the end of the health bar (immersive layout) no longer turns into the last item you looked at.
- The rest of the interface no longer greys out while the supply stash is open, and the stash no longer pops back up after you close it right after withdrawing.
- The walking outfit at the top left of the character inspect window is a little smaller, so large outfits no longer stick out of their frame.
- The imbuement window now tells you why an imbuement couldn't be applied (for example missing items), instead of seemingly doing nothing.
- Bags that open again when you log in now come back in the same column, order and size you left them in, instead of wherever there was room.
- Windows you leave next to a side panel now move aside when you make the panel wider, instead of the panel and its windows ending up underneath them.
- Switching between your saved layouts (1-3) now also moves your windows (Skills, Battle List, bags...) to where you had them in that layout, and no longer stops half-way when the layouts have a different number of action bars.
- Monsters no longer respawn inside walls or rocks in hunting grounds whose spawn points were placed on them.
- If the game freezes and you close it, the launcher no longer refuses to start it again until you restart your PC: it offers to close the stuck game and start a new one.
- Dying and getting reconnected right away is safer: the death window no longer races the automatic reconnect, and the client is protected against the kind of endless loop that could freeze it after death.

<!-- /vestara-client:0.8.0 -->

<!-- vestara-client:0.7.0 -->
<!-- source-archive-sha256:5b4d27e2c91d37b64f360fc638927b1166eaac668c62c835e0296cd4b1a5f2c3 -->
<!-- source-content-sha256-v1:b7ab2bbdf7413b8835f6d56ac96b9bbd3c2feb20e3479816089da33199039383 -->
## 0.7.0 — 2026-10-29

Client 0.7.0

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.7.0)

### Added

- A new immersive layout: the game fills the whole window and shows more of the world, with health, mana and experience in a bar at the bottom and the chat and action bars over the game. Switch between it and the classic layout with Ctrl+. or the layout button next to Options.
- Edit layout (Ctrl+Shift+L): move and resize the health bar, chat, minimap, equipment, action bars and windows such as Skills or Battle List. Pieces snap neatly into place and never overlap. Save up to three layouts and set the size of the whole interface (handy on 4K screens).
- More action bars: up to three on each side of the screen and three rows at the bottom. The immersive layout keeps its own bars, so your classic hotkeys never change.
- Wider side panels in the classic layout: drag a panel's inner edge to make it up to twice as wide.
- Party frames: every member's health and mana in one block, even when they are off screen, with right-click options to message, follow or pass leadership. Party invitations now pop up with Accept and Decline buttons.
- Compact vitals: an optional portrait frame with your vocation icon, name, health, mana and experience.
- Lock windows so they can't be dragged by accident.
- A new login and character select by a quiet forest campfire. Your characters sit in one window beside a card for the one you choose, and characters with a capstone show its title (for example Crusader).
- Soft interface sounds on the login and character screens. Turn them off with "Interface sounds" under the speaker in the top bar.

### Changed

- New login music, Fireside Ballad, played much more quietly. The speaker in the top bar now controls only the music, with a volume slider when you hover it.
- Inspecting a player has a new look: their outfit, vocation or capstone icon, guild, equipment framed in each item's rarity colour and bars showing their skills at a glance. Hover any item for its full tooltip.
- The launcher plays a calm piece of Vestara music instead of the campfire sounds.
- New players start in the immersive layout. If you already play on Vestara, you stay in the classic layout until you switch.
- Account creation now opens in the middle of the screen, and the login screen no longer shows a YouTube panel.
- The server sends a wider area of the map, so you can see creatures further away. Monsters still notice and chase you from the same distance as before.

### Fixed

- Hotkeys and action bars: keys on slots 10 to 50 no longer clear other slots, Chat On and Chat Off use their own keys straight away, bars are no longer lost if the client closes while saving, and characters no longer share each other's bars.
- Windows such as the Battle List no longer go missing at login, and opening a window in a full column no longer closes others.
- Looking at a player shows their capstone title (for example "He is a Crusader.").
- Attributes no longer get stuck on "Loading...".
- Attacking a creature that is too far away now says "Too far away."
- The chat tabs always open in the same order, and the game window no longer flashes white when you switch back to it.

<!-- /vestara-client:0.7.0 -->

<!-- vestara-client:0.6.3 -->
<!-- source-archive-sha256:0177ef8cbae68ad9098cb5433569dbd057264ed256e5b63ba70baa3f06eb1f11 -->
<!-- source-content-sha256-v1:1cd85fea335e54dcd480d3fb6e219b68c871b398ee4a1aa857ce79771271243d -->
## 0.6.3 — 2026-10-28

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.6.3)

### Added

- Exaltation Forge rework, built around Vestara's rarity and star system:
- Items fuse with others from the same family (melee weapons, fist weapons, distance weapons, wands, armour, helmets, legs, boots), not only identical copies.
- An item's maximum tier equals its stars, so any forgeable item can now hold a tier, including custom Vestara gear.
- The success chance shows its full breakdown. Rarity, tier, stars, a matching item and cores all count, between 5% and 90%.
- Tier transfer works again and has a Full transfer option (higher cost, uses cores).
- New forge window with Fuse, Transfer, Convert and History tabs, cost preview including your bank gold, a confirm step and a result panel. If something can't be done, the forge tells you why.
- Onslaught, Ruse and Transcendence are 50% stronger. Convergence fusion has been removed.
- New item tooltips: a cleaner layout with rarity-coloured outlines, stat tiles, colour-coded roll bars and turquoise MAX rolls. Legendary, Mythic and Divine items each get their own animated effect.
- Hold Shift over a weapon or piece of armour to compare it with what you're wearing: per-stat arrows plus an "If you equip this" list of every gain and loss.
- Spellbook rework: categories, search, and spells split into ready to cast, unlocks later and other vocations. A details panel shows words, cost, cooldowns and requirements. Drag a spell onto your action bar to bind it, or double-click to cast.
- The spellbook shows only your own vocation's spells, plus a Mastery category with the spells your mastery tree has taught you (they disappear again if you reset the mastery).
- Inspecting a player with a mastery capstone shows their specialisation title (for example Crusader or Fire Sorceress) instead of their vocation.

### Changed

- Knight mastery Twin Cut: every sword swing now has a 20% chance to strike twice, instead of every 4th swing on the same target. Procs can happen back to back.
- Ricochet and Cleave no longer roll as item affixes. Existing ones are replaced with a fresh roll of the same quality. The mastery and set-bonus versions are unchanged.
- Quest access: almost every quest-gated hunting ground and boss route is now open to everyone, including boss chains such as the Falcon and Cobra Bastions, Goshnar's Megalomania, Bakragore, the Pale Worm and the Asura Mirror. Quest rewards (outfits, addons, items, mounts, achievements, experience) still have to be earned.
- Gnome city teleports, Feyrist shrines, the Elemental Spheres and the astral carvings no longer use up crystals, gems or pearls.
- Every character has postman privileges (mailbox doors and the postman travel discount).
- Several sidebar, chat and minimap buttons have a new look.

### Fixed

- Loot containers: swapping or re-equipping your main backpack no longer clears your loot and obtain container assignments for bags you still carry.
- Loot filter: your skipped and accepted loot lists are saved right away, so a crash no longer loses them.
- Item tooltips no longer get stuck on screen.
- Hirelings: saved immediately (a crash can no longer lose one), recalling with a full store inbox no longer leaves an unrecallable hireling, and outfit and Cook fixes.
- Hirelings can be bought from the store again; hireling renames and sex changes work.
- Hero of Rathleton pipes and teleports, the Formorgar Mines hoist and the Farmine/Zao carpets let players through again.
- Seeing a scorcher, chiller or simple jo staff no longer makes your map drift out of sync with the server.

<!-- /vestara-client:0.6.3 -->

<!-- vestara-client:0.6.2 -->
<!-- source-archive-sha256:e3144fc3dfff6a920886014d13ff9d94df8be636ae4fd1a9f453cff5a7872dbd -->
<!-- source-content-sha256-v1:95d2d3ef06b285068793a880852962c1a8780b8817e7addfd9643d10f8c8310e -->
## 0.6.2 — 2026-10-27

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.6.2)

### Changed

- The game map now also draws the ring of tiles just outside your screen, so the edges no longer show artefacts while you walk.
- The launcher's sound is now instant to mute, fades out when you minimise the launcher or press Play, and fades back in when you return to it, even while an update is downloading.
- The launcher no longer plays a sound when you press Play.
- Elite and Mythic monsters drop rare items more often: only items rarer than 1% are boosted, the rarest up to 3.5x from Elites and 8x from Mythics. Common loot is unchanged.
- Special backpacks drop more often: 10% from Mythic monsters (was 2%), and Elite monsters can now drop them too (1%).

### Fixed

- The chat cursor no longer jumps back to the start of the line after you type a space.
- Runes (and any other object) can be bound to a Multi-Action slot again, whatever the button already shows.
- Desktop and Start menu shortcuts now show the new Vestara icon after the launcher updates, without reinstalling.

<!-- /vestara-client:0.6.2 -->

<!-- vestara-client:0.6.1 -->
<!-- source-archive-sha256:b06ecca1eeae74db52aae0db74a20396aabc8d4ef194eaf95c6e33cb4748667e -->
<!-- source-content-sha256-v1:af7efc6ed34eb7a836122f56872e94d481f39e5dc34121cfdcadf9fc20e548a3 -->
## 0.6.1 — 2026-10-27

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.6.1)

### Added

- New Vestara logo: the pixel-art stone gate, now on the launcher, the game client and the installer.
- A redesigned Setup wizard for new players. Download it from https://github.com/Vick-Tibia/vestara-downloads/releases/latest/download/Vestara-Setup.exe
- Store: choose how many to buy. Item offers such as boost tokens and exercise weapons have an Amount box in the purchase confirmation (up to 100 at once).

### Changed

- New experience rates, as voted by players: 5x up to level 100, 4x up to level 250, 3x up to level 500 and 2x after that.
- All weapon skills (fist, club, sword, axe, distance and shielding) and magic level now train at 2x speed.
- Catch-up XP and the extra low-level XP bonus have been removed, so the rates above are what you get. Boosted creatures, prey and XP boosts still apply on top.
- The launcher now plays the quiet sounds of a campfire in the night forest, and the login screen plays Campfire Folk.
- Raid rewards reset at the daily server save instead of 10:00.
- The store's "Most Popular First" sort now lists the offers players buy most at the top.

### Fixed

- The launcher no longer fails to open with "Invalid launcher slot." after updating. If yours still won't open, download and run Vestara-Setup.exe from the link above: it installs over your launcher and keeps your game, settings and hotkeys.
- Shields, spellbooks and two-handed weapons (bows, crossbows, katars) now count towards their set bonus, for example the Crown shield in the Crown Oath set.
- Clicking "Weapons: All" in the Cyclopedia no longer freezes the client or disconnects you.
- Sorting the battle list by health no longer leaves dead creatures behind in the list.
- The store's sort order works, and "Newest First" is spelled correctly.
- The Quest Tracker no longer opens by itself on every login, and closed analyser windows stay closed, even after the client crashed.
- Hovering over the Reward Wall no longer leaves old text overlapping the new text.
- The stance highlight on your action bar keeps animating while the stance is active.

<!-- /vestara-client:0.6.1 -->

<!-- vestara-client:0.6.0 -->
<!-- source-archive-sha256:b5180756c87fd1980aa8c68a2a3d6bc7fe154b38cd34e26d7b0cbf24b2e1be1e -->
<!-- source-content-sha256-v1:56363fa2fe71686f12759af569b61fb867b89661faee369de7275a54b94bc899 -->
## 0.6.0 — 2026-10-27

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.6.0)

### Added

- A new look for the launcher: the campfire glade comes to life with drifting embers, fireflies and soft campfire music.
- Music controls in the launcher: click the speaker to mute, hover over it to set the volume.
- The login screen now shows your party gathered at the campfire, with new upbeat music, March of the Brave.

### Changed

- Music in the launcher and on the login screen now starts at 50% volume. If you never changed your music volume, it is lowered to 50% once.
- The launcher's What's new now shows the latest update, including server updates.

### Fixed

- The launcher shows your client straight away after an update instead of appearing empty while old versions are cleaned up.

<!-- /vestara-client:0.6.0 -->

<!-- vestara-client:0.4.2 -->
<!-- source-archive-sha256:2c4395cac0ec7a876d79386c9860ee64e6413072723201f13988c207fc70a8a1 -->
<!-- source-content-sha256-v1:465ca0e9fe142ac67fed2f7ac6dbf86d6d87c92ad329ac3f61a7350911b1da00 -->
## 0.4.2 — 2026-10-26

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.4.2)

### Fixed

- The game no longer opens a black console window next to the client when it starts.

<!-- /vestara-client:0.4.2 -->

<!-- vestara-client:0.4.0 -->
<!-- source-archive-sha256:ecdd68c49998da151cf11aa921dba53774242bdcb384476665d7562a515d549a -->
<!-- source-content-sha256-v1:c4464c8a5b9940e0ab3778e811fdcd7c38f9b89c70128838b920be22e3d1125f -->
## 0.4.0 — 2026-10-26

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.4.0)

### Added

- 40 new outfits and the winged Duskwing outfit, available in the store.
- The store now also sells mounts, prey packs and multitools.
- Yasir buys the radiant and moonspawn creature drops that no other merchant takes, including moonspawn tentacles and headpieces.

### Changed

- Store offers show the real item pictures, and buying is faster.
- Imported outfits are now store outfits instead of being unlocked for every player.

### Fixed

- Opening item offers in the store (such as Consumables and Boosts) no longer crashes the client, the store no longer locks up after opening, and the XP boost opens the right page.
- The Goblin King is visible again.
- The Goblin King doll and the pocket portal can no longer be worn as legs, and other custom items now use the right equipment slot, stacking and container behaviour.
- Radiant and moonspawn creatures drop loot again.
- NPC replies that span several lines are no longer lost, and Cledwyn's dialogue works again.
- NPC token shops show prices and your balance in tokens instead of gold.
- Item tooltip stars no longer appear in other tooltips.
- Front Sweep's Wheel of Destiny augment now deals damage in its larger area.

<!-- /vestara-client:0.4.0 -->

<!-- vestara-client:0.3.0 -->
<!-- source-archive-sha256:99b8fea7fbc7c90340cf112828b2ac2416c47223845b011a633a71d1f892e7bb -->
<!-- source-content-sha256-v1:96a2870500357ddf8dfe7286031ceff49783629fd792eab512aee7cdd585b326 -->
## 0.3.0 — 2026-10-25

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.3.0)

### Changed

- Dungeons & Raids: a new window to queue with your party, a ready check before entering, and a reworked Ironjaw raid with new rewards.
- Item modification window for affix stones, with a preview of what the stone can roll before you confirm.
- Chat item links: Alt+click an item in your inventory, a backpack or the trade window to link it in chat. Hover the link to see the item's tooltip.
- Inspect other players to see their equipment and skills.
- Item star ratings from 1 to 10, shown with the item's rarity.
- Adventurer's menu: the compass button next to Options lists every window by category. Use the star to choose which shortcuts stay on your sidebar.
- The sidebar shortcut buttons are now grouped by category.
- Active stances are highlighted on your action bars.
- The new retail spells, with their own icons, learned automatically or from spell trainers.
- Superior and distilled mana potions and five storm arrows, sold by the usual potion and arrow merchants.
- NPC shops show item stats when you hover an item.
- Vocation rebalance following retail 15.25 and 15.30: Wheel of Destiny perks, spell values and augments for every vocation. Masteries were adjusted to match.
- Weapon proficiencies use the retail 15.33 values.
- Affixes only roll stats the wearer can use, wands and rods get caster lines, and percent health/mana, attack speed and spell echo have caps. Existing items are re-rated automatically.
- The skills window shows the maximum health and mana from your gear and your spell echo. Affix amounts are shown in their real units.
- The built-in bot now offers healing and potion support only. Cave, target and attack automation are no longer available.

### Fixed

- Your attack square stays on the target after the first hit.
- Prey, bestiary, kill tracker and analyser windows reopen when you log in.
- Bag windows keep their size when the server refreshes them.
- The minimap no longer snaps back after you drag it.
- Toggling a stance repeatedly no longer crashes the client.
- Classic controls: left+right click to look works reliably.
- Ranged weapon tooltips colour only the attack number.
- Daily reward item weight is shown in oz.
- Global boost icons are centred on the game view.
- Quick loot finds the corpse more reliably, and exercise weapons find the dummy on the tile you click.
- The djinn fortress entrance doors open for everyone.

<!-- /vestara-client:0.3.0 -->

<!-- vestara-client:0.2.1 -->
<!-- source-archive-sha256:1448096cdbdf05e23077ac9ed28b813b11552ae6088966d1bdd27856a058680d -->
<!-- source-content-sha256-v1:093c3a2a749d347c94ce9804569c701cda700e0bd833d934487439386fbf086c -->
## 0.2.1 — 2026-10-24

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.2.1)

### Added

- The Vestara look: restyled windows, tabs, buttons and fonts across the client, and a new window icon.
- A new login screen with background art, campfire music, embers and falling leaves.
- The full world map is now on your minimap from your first login. Everything you have explored yourself and your map marks are kept.

### Changed

- Hotkeys are now per character. Each character keeps its own hotkeys, action bars and Ctrl+K hotkeys, loaded automatically when it logs in. A new character starts from its vocation's preset. You can turn this off in Options, Controls, under Per-Character Hotkeys.

### Fixed

- Hotkeys no longer reset after logging out and closing the client.
- Action bar changes are saved right away, so they survive a crash or a forced close.
- Closing the client no longer runs into an error in the market window.

<!-- /vestara-client:0.2.1 -->

<!-- vestara-client:0.2.0 -->
<!-- source-archive-sha256:a6dd89830d774f8d7a560d25cd575e7d5ab20bcc4559a19ce6c38049f47454dd -->
<!-- source-content-sha256-v1:97bf983623162f06240b487acb87a39adaff539eff56ceec9099b1e0fdf5f5a3 -->
## 0.2.0 — 2026-10-24

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.2.0)

### Added

- Masteries window, opened from its own toolbar button: talent trees for Knights, Sorcerers, Paladins and Druids, with attunements, spell changes and capstones.
- Stack display: mastery stacks and effects show as small icons above creatures and players. Choose Mine, Everyone or Off for each kind in its settings.
- New mastery spells in the spell list: Arrow Volley, Wolf Form, Bear Form, Beast Strike, Beast Cry, Blizzard, Overgrowth and Primal Avatar.
- New looks: the Druid's spirit wolf, grove bear and primal avatar shapes, the corrupted Avatar of Light, and sanctified and unholy ground.

### Changed

- Item tooltips show the affix tier in the item title.
- Spell icons in round talent-tree slots are drawn round.

### Fixed

- Hotkeys are saved reliably when you edit them, go offline or close the client.
- Item tooltips no longer show a forge tier as affix tier 1.

<!-- /vestara-client:0.2.0 -->

<!-- vestara-client:0.1.5 -->
<!-- source-archive-sha256:552092e8662f0e01d901bedefda24cfbbdad18fb244fb2c22ef7abf2833947e7 -->
<!-- source-content-sha256-v1:b2562b69ba20655471fbfc4973553e8e9f7f89853eba70fbb61967c406d2f745 -->
## 0.1.5 — 2026-10-22

Client 0.1.5 - Client version in the window title

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.1.5)

### Fixed

- Restored the published client version in the window title, for example Vestara Client 0.1.5.
- Future Publisher releases automatically display the version entered during publishing.

### Preserved

- The title is set by the generated startup wrapper; the supplied original startup and all other retained source files remain unchanged.
- Uses the same supplied build as 0.1.4, with the same minimal privacy and launcher-compatibility exclusions. No gameplay modules, bot features, connection settings or developer controls are changed.
- Launcher-managed settings, hotkeys and maps remain separate from client release files.

<!-- /vestara-client:0.1.5 -->

<!-- vestara-client:0.1.4 -->
<!-- source-archive-sha256:552092e8662f0e01d901bedefda24cfbbdad18fb244fb2c22ef7abf2833947e7 -->
<!-- source-content-sha256-v1:b2562b69ba20655471fbfc4973553e8e9f7f89853eba70fbb61967c406d2f745 -->
## 0.1.4 — 2026-10-22

Client 0.1.4 - Preserve the supplied client

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.1.4)

### Fixed

- Replaced broad client pruning with minimal exclusions to prevent packaging from removing supplied client features and supporting files.
- Preserved the original startup script, module loading order, bot/mod files, connection settings, complete assets, DLLs and runtime extras such as bin contents.
- Kept launcher-managed player settings and logs separate through a small startup bootstrap, while retaining the original startup script unchanged.

### Changed

- Only explicit privacy exclusions and compatibility constraints of existing launchers are applied. Every excluded or generated file is recorded during preparation.
- This release repackages the same supplied source build as 0.1.3 with the new preservation rules; it does not claim a new executable build or additional server fixes.
- The more complete client package increases the first-install download size. Existing compatible launchers continue to use changed-file downloads where possible.
- Players can open Vestara Launcher, check for updates and choose Update client. Their launcher-managed settings, hotkeys and maps remain separate from client release files.

<!-- /vestara-client:0.1.4 -->

<!-- vestara-client:0.1.3 -->
<!-- source-archive-sha256:552092e8662f0e01d901bedefda24cfbbdad18fb244fb2c22ef7abf2833947e7 -->
<!-- source-content-sha256-v1:b2562b69ba20655471fbfc4973553e8e9f7f89853eba70fbb61967c406d2f745 -->
## 0.1.3 — 2026-10-22

Client 0.1.3 - Restore packaged client features

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.1.3)

### Fixed

- Restored the Bot button, cave bot and full vBot scripts that were incorrectly excluded during player-client packaging.
- Restored the supplied mod profiles, text editor, buttons, item selector and task module files.
- Restored the final startup loading stage for higher-priority game modules, including attributes, proficiency, item lock, health circle and wheel.
- Kept the bundled minimap initialization and separate player settings location without enabling bot restrictions.

### Changed

- Publishing now stops for unreviewed runtime modules or missing module dependencies/scripts instead of silently dropping them.
- This release corrects packaging of the existing 0.1.2 source build. It preserves its executable and game content; no new server build is required.

<!-- /vestara-client:0.1.3 -->

<!-- vestara-client:0.1.2 -->
<!-- source-archive-sha256:552092e8662f0e01d901bedefda24cfbbdad18fb244fb2c22ef7abf2833947e7 -->
<!-- source-content-sha256-v1:b2562b69ba20655471fbfc4973553e8e9f7f89853eba70fbb61967c406d2f745 -->
## 0.1.2 — 2026-10-22

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.1.2)

### Changed

- Item Progression and Affix Balance
- Added a full Item Power Tier system (T1-T10) to spread affix power across gear progression.
- Affix roll strength now scales primarily with item power tier, so low-tier/common gear no longer rolls endgame-level values as often.
- Added per-tier limits for how many affix lines can roll on an item.
- Added item-power gating for high-impact affixes (such as cleave/ricochet/spell-echo/attack-speed), so they unlock later in progression.
- Added tier overrides for key endgame brackets:
- Moonsilver weapons: Tier 9
- Stellar Moonsilver weapons: Tier 10
- Item look text now shows tier in the name line (example: Leather Armor T1).
- Cleave can now roll on weapons and shields above a certain tier.
- Cleave cap increased by 2 so players can now cleave in a U shape around their character with maximized cleave. (Knight and Monk)
- Existing Item Migration (Non-Destructive)
- Ran a full item sweep across player-owned inventories (including offline data paths) to apply new affix metadata.
- Legacy high-roll lines from earlier balancing eras were preserved (not deleted but nerfed), and marked as legacy where above new caps.
- Equipment Requirements and UX
- Removed level-based equip/use gating for items.
- Level requirement text was removed from item descriptions and market detail UI fields to avoid confusion.
- Combat and System Hardening
- Cleave behavior was unified to prevent overlapping/duplicate processing paths.
- Affix-derived movement speed and capacity bonuses now use cache refreshes for better runtime performance.
- Catch-up XP was implemented. Players will receive scaling XP bonuses depending on how far away they are from the highest level on the server up to 70% of their level.
- Catch-up XP refresh logic was moved away from repeated DB querying in hot XP flow.
- Stamina was disabled. To compensate for the removal of happy hour experience we've implemented catch-up bonuses. Additionally, global XP tokens are increased by 10% overall.
- Elite/Mythic Currency Changes
- Rebalanced elite/mythic bonus token drops:
- Gold Tokens: now drop at 50% chance, with 1-2 count.
- Silver Tokens: added at 50% chance, with 1-2 count.
- Gold and silver token drops are non-exclusive (both can drop on the same kill).
- Gold coins, platinum coins and crystal coins dropped by elite and mythic monsters were reduced significantly -- currently monitoring whether additional reduction is required.
- Rechargeable Ring/Amulet Affix Preservation
- Fixed recharge paths that could wipe affixes when converting between uncharged/charged item IDs.
- Recharging now transforms the same item instance for supported silver-token recharge gear, preserving rolled affixes/custom item state.
- Applies to rechargeable sets handled via:
- Cledwyn enchant flow
- !refill talkaction
- Final Notes:
- You will find your gear significantly weaker than before. This is intended. In the current meta there was far too little difference between having low level items VS high level items. To compensate for this fact level requirements are no longer, it now pays to take risks and hunt strong monsters for high level items.

<!-- /vestara-client:0.1.2 -->

<!-- vestara-client:0.1.1 -->
<!-- source-archive-sha256:0af0279089c2f2ad95e961848a3d489e03c66adb5aaf793564303ca2129b7ac2 -->
<!-- source-content-sha256-v1:2cbd5726ce118479e4ed4a0e3d89805f86c870b1ac187a60e41edb650f013fc5 -->
## 0.1.1 — 2026-10-22

Client update

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.1.1)

### Changed

- Updated player client with loot rarity
- Some minor fixes and gold change fixes

<!-- /vestara-client:0.1.1 -->

<!-- vestara-client:0.1.0 -->
<!-- source-archive-sha256:0af0279089c2f2ad95e961848a3d489e03c66adb5aaf793564303ca2129b7ac2 -->
<!-- source-content-sha256-v1:2cbd5726ce118479e4ed4a0e3d89805f86c870b1ac187a60e41edb650f013fc5 -->
## 0.1.0 — 2026-10-21

First launcher player release

[Release and downloads](https://github.com/Vick-Tibia/vestara-downloads/releases/tag/client-0.1.0)

### Added

- Install, update and repair the Vestara client through the launcher.
- Includes the current server connection settings, game assets and sounds.

### Changed

- Player settings are stored separately from the development client.

<!-- /vestara-client:0.1.0 -->
