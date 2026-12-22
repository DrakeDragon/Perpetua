# PERPETUA: The Endless Train

A mobile-first idle and incremental game about a civilization that lives on an ever-moving train. You begin in the Stone Age with one hide hut and a log sled, and ride through twenty eras of history and the future, then on into endless epochs beyond. Every car, every upgrade, the engine, the people on the roofs, the scenery, the animals and the weather all change with the era, so you can watch a civilization grow with your own eyes.

The game is a single self-contained file, `index.html`. All art is drawn with code (pixel art on an HTML5 canvas) and there are no images, libraries, or network calls. Your progress is saved in the browser's local storage.

---

## Contents

1. The idea
2. Quick start
3. The screen
4. Core loop
5. Cars
6. The engine
7. Eras and gating
8. Bosses
9. The civilization you can see
10. Trade routes and stations
11. Station activities (mini-games)
12. Random events
13. Tech tree
14. Leaders
15. Expeditions and relics
16. Supply chain
17. Daily goals, weather, festivals
18. Legacy and rebirth
19. Achievements
20. Story and the Terminus ending
21. Customization
22. Accessibility
23. Sound and music
24. Photo mode
25. Saving, offline progress, import and export
26. Pacing and balance
27. Tips
28. Files and how the game is organized
29. Known limits

---

## 1. The idea

The central idea is that a civilization is stuck on a train that never stops, and you can watch it grow. Nothing is abstract:

* The cars are the buildings of the settlement. Homes, kitchens, workshops, temples and labs are all separate cars.
* Upgrading a car changes how it looks. Every car has five visual looks per era, so upgrading it through the tiers visibly changes the car, inside and out.
* People walk on the roofs and wave to each other. They wear clothing from the current era.
* The scenery outside is a different place in every era, with its own sky, mountains, buildings, weather and wildlife.
* The game is meant to be very long. A near-perfect player takes well over a year of real time to reach the Terminus ending, and a normal player takes much longer.

---

## 2. Quick start

1. Tap the engine to stoke it. This gives a small amount of credits and a short speed boost.
2. Open the **Build** tab and build cars. Open the **Cars** tab and upgrade them.
3. Credits come in on their own, even while the game is closed (see offline progress).
4. When the cars and the engine are all fully upgraded for the current era, finish the era's distance and defeat the era boss in the **Explore** tab to enter the next era.
5. Use **A+** and **A−** on the scene, or **More, then Text size**, if the text is too small.

---

## 3. The screen

**Top bar (HUD).** Your credits and income per second, the current era and year, and a row of small chips:

* The settlement stage, the number of people, and the number of cars.
* Distance travelled.
* Train speed.
* Time of day and weather.
* How many cars are fully upgraded for this era.
* The **next goal** chip. It names the cheapest upgrade available and how long until you can afford it. Tap it to jump to that car or to the engine.
* A readiness chip when everything is ready for the next era.

**Scene.** The train in its world. Drag left and right to look along the train, use the **−** and **+** buttons to zoom, **Engine** and **Tail** to jump to either end, **A−** and **A+** to change text size, and the camera button for photo mode. Tap a car to select it. Tap the engine to stoke it. Tap a person on a roof to meet them. Tap a gift balloon when one floats by.

**Strip.** A mini-map of the whole train under the scene, and a scrolling row of thumbnails for each car. Tap a thumbnail to select that car.

**Car card.** When a car is selected, a card shows its name, tier and income, with Upgrade, previous and next buttons. Tap the small picture in the card to **look inside** the car at a large size.

**Tabs.** Build, Cars, Engine, Trade, Tech, Explore, Train, More. The tab bar scrolls sideways.

---

## 4. Core loop

1. Earn credits from your cars (income per second).
2. Spend credits on new cars and on upgrades.
3. More and better cars means more income, more housing, more food, more population.
4. Fully upgrade everything for the era, travel to the end of the era, and beat its boss.
5. Enter the next era, where new cars appear and the upgrade tiers open further.

Credits are also earned by stoking the engine, by trading, by station activities, by events, by expeditions, by daily goals, and by gifts.

A **speed boost** builds up as you tap the engine. While boosted, the train moves faster and income is higher.

---

## 5. Cars

There are **241 car types** across the 20 eras (11 to 14 per era), in five categories:

| Category | What it does |
| --- | --- |
| Housing | Gives your people room to live. Raises the population. |
| Food | Feeds the population. Raises the population. |
| Industry | Strong income. Workshops, forges, trade, labs. |
| Culture | Strong income. Theaters, temples, clubs, libraries. |
| Utility | Boosts the whole train. Examples: speed from fuel cars, an output bonus from radio rooms and hospitals, defense from cannon cars. |

Every car type has a name, a short description, its own colors, a roof decoration, and its own animated interior, with its own wall decoration and small animated creature or prop in the later cars. Interiors are drawn as small scenes (a kitchen with a stove, a library with shelves, a lab with glowing tubes, and so on).

**Upgrades.** Each car has levels. A level raises its income by 45% and costs more than the last. Every five levels the car gets a new look for the current era, and each era adds five more levels. Car levels are limited by the current era: only the top tier of an era can be reached until you enter the next one. A locked car shows a lock with the era that unlocks the next tier. A note on the Cars tab explains this.

**Buying.** The cost of a new car rises with the number of cars you own. Cars from earlier eras remain available to build.

**Tools in the Cars tab.** Filter by type, jump to a car number, upgrade the cheapest car, or upgrade the cheapest 10 or 50 at once.

**Look inside.** Tap the small picture in the selected car's card for a large animated view of its interior.

---

## 6. The engine

The engine pulls the train and sets its speed. Engine levels also go up to 100 (five per era, gated by era like cars). Every five levels the engine gets a new look, from a log sled with stone wheels, to steam locomotives, to maglev, to engines built from stars. Engine speed grows quickly with level. The engine also determines how fast you cover the distance needed to leave the current era.

---

## 7. Eras and gating

There are 20 named eras. After Transcendence the game continues into endless epochs (Epoch 2, Epoch 3 and so on), which reuse the far-future scenery in a cycle.

| # | Era | Year |
| --- | --- | --- |
| 1 | Stone Age | 40,000 BC |
| 2 | Bronze Age | 3000 BC |
| 3 | Classical Age | 100 BC |
| 4 | Medieval Age | 1100s |
| 5 | Age of Discovery | 1600s |
| 6 | Steam Age | 1880s |
| 7 | Gilded Age | 1900s |
| 8 | Art Deco Era | 1920s |
| 9 | Atomic Age | 1950s |
| 10 | Neon Era | 1980s |
| 11 | Cyber Era | 2040s |
| 12 | Solarpunk Era | 2120s |
| 13 | Space Age | 2300s |
| 14 | Cosmic Age | 3000s |
| 15 | Beyond Time | infinity |
| 16 | Xeno Contact | 3400s |
| 17 | Stellar Engineering | 4200s |
| 18 | Galactic Age | 6000s |
| 19 | Multiverse | unknown |
| 20 | Transcendence | Omega |

**To enter the next era you must do all of the following:**

1. Fully upgrade every car and the engine to the top tier of the current era. The Explore tab shows your readiness (for example 31 of 40 fully upgraded).
2. Travel the distance to the end of the era. Distance is time-based, so a fast engine helps, but you cannot skip the wait. Each era needs more distance than the one before.
3. Defeat the era boss.

If you reach the end of the era's distance without being ready, the train stops at the edge of the next era and waits. Your progress is never lost.

The look of everything changes: the sky, the celestial bodies, the mountains and buildings, the track, the weather, the animals, the clothing of your people, the cars, and the engine.

---

## 8. Bosses

Every era ends with a boss. Winning gives credits, a guaranteed relic and a permanent +2% income per boss defeated.

| Era | Boss |
| --- | --- |
| Stone Age | Sabertooth Alpha |
| Bronze Age | The Sand Serpent |
| Classical Age | Champion of the Arena |
| Medieval Age | Drake of the Keep |
| Age of Discovery | Kraken of the Deep |
| Steam Age | Rogue Locomotive |
| Gilded Age | Clockwork Titan |
| Art Deco Era | The Phantom Zeppelin |
| Atomic Age | Mutant Behemoth |
| Neon Era | Arcade Overlord |
| Cyber Era | Rogue AI Core |
| Solarpunk Era | Wildfire Colossus |
| Space Age | Martian Sandworm |
| Cosmic Age | Void Leviathan |
| Beyond Time | Clockwork Devourer |
| Xeno Contact | Xeno Hive Mind |
| Stellar Engineering | The Star Eater |
| Galactic Age | The Galactic Maw |
| Multiverse | Mirror Tyrant |
| Transcendence | The Final Dream |

Epochs after that have their own Epoch Guardians.

**How the fight works.** It is a short real-time tap battle.

* Tap **FIRE** to damage the boss. A bigger train hits harder. Boss health goes up with the era, so later bosses need more tapping.
* The boss attacks on a timer. A warning appears just before each hit.
* Tap **Shield** just in time to block the attack. A good block also counter-strikes for extra damage.
* Tap **Overcharge** for triple damage for four seconds. It then needs a cooldown.
* When the boss drops below half health it becomes **enraged** and attacks faster.
* If your train's hull runs out, you are beaten back, lose a little money, and must rest for 30 seconds before you can try again. Nothing else is lost.

---

## 9. The civilization you can see

* **People** walk along the roofs, stop to talk to each other, and wave. Their clothing matches the era, from furs to togas to suits to spacesuits to robes of light. How many people you see grows with your population.
* **Tap a person** to learn their name, their job (jobs change with the era) and something they are thinking about.
* **Rooftop homes and props.** Housing cars get small houses on their roofs. Other cars get rooftop props that fit their job: kitchens get chimneys, workshops get cranes, culture cars get banners and domes, and utilities get antennas and panels. On top of that, every one of the 241 car types has its own rooftop signature piece (one of 36 shapes: a flag, water tank, windmill, lantern, bell tower, dish, kite, greenhouse dome, clock tower and so on, in a hue unique to that car, plus a small topper that varies between groups of cars), so no two car types share a roof.
* **Settlement stages.** As your population grows the settlement is named: Camp, Hamlet, Village, Town, City, Metropolis, Megacity, Supercity, World City, and Planetary Civilization. The Train tab shows a progress bar toward the next stage.
* **Wildlife and traffic outside** change with the era. Dinosaurs in the Stone Age, then mammoths and sabertooths, camels, chariots, legions, knights, horses and carriages, cars and bikes, robot dogs, hover cars, mechs, alien beasts, glowing jellyfish, light wisps, glitch sprites and more.
* **Weather** includes rain, storms, snow, fog, sandstorms and meteor showers. Weather also changes your income (see section 17).
* **Day and night** cycle with sun, moon, stars and lit windows.

---

## 10. Trade routes and stations

Every five minutes of play the train arrives at a new **station**. Each station has a name, a type (Trading Post, Harbor, Hunting Grounds or Ancient Ruins) and a different price for each of five goods.

**Goods.** Food, Cloth, Metal, Luxuries and Tools. Their names change with the era (for example Furs, then Linen, Silk, Wool, Textiles, then Nanofabric).

**How trading works.**

* Buy goods where they are cheap and sell where they pay more. Open the **Trade** tab.
* Prices change at every station, and each good shows whether it will be dearer or cheaper at the next stop.
* Prices are built around your income, so trading stays worthwhile at every stage of the game, but are held steady for a dozen stops at a time so you can plan.
* Your cargo space grows with the number of cars you own and with the Commerce tech.
* Selling has a small fee, so a trade needs a real price rise to pay off.

---

## 11. Station activities (mini-games)

Each station offers one local activity, once per stop. The reward scales with your income and your Lore tech.

| Activity | How it works |
| --- | --- |
| Hunt | Tap the animals before they run off. |
| Fishing | Tap Reel when the white marker is inside the green zone. Three tries. |
| Repair | Watch the pattern of colored pads, then repeat it. It gets longer each round. |
| Dig | Three relics are buried in a grid. You have a limited number of digs. |

---

## 12. Random events

Every so often an event pops up and you choose between two options. There are 24 events, some funny, some risky. A few examples: a festival, a food shortage, a fire in a car, a stranger who wants to join, bandits, a lucky find, a storm, a wedding, a traveling merchant, sickness, a rival train, an old map, a lost child, a stowaway inventor, raiders, a flood.

Results include credits, temporary income bonuses or penalties lasting a few minutes, and sometimes new people. Some outcomes are random, and the odds are shown. The **Raiders** event gets easier with defensive cars (cannon and armor cars) and the Metallurgy tech.

---

## 13. Tech tree

The **Tech** tab has five branches of eight levels each. Research is bought with credits, costs more each level, and each level needs a minimum era.

| Branch | Effect per level |
| --- | --- |
| Metallurgy | +10% income |
| Engineering | 4% cheaper cars and upgrades |
| Medicine | +8% room for population |
| Commerce | +4% sell price and +20 cargo |
| Lore and Discovery | +8% reward from activities and events, +3% offline earnings |

---

## 14. Leaders

At the start of each new era your people vote for a **leader**. You are offered three candidates with a title (Chieftain, Elder, King, Governor, President or Overseer, depending on the era), a name, one **strength** and one **flaw**.

Strengths: +12% income, 10% cheaper cars, +12% trade prices, +15% population room, +25% expedition rewards, +25% event rewards.
Flaws: 6% less income, 8% pricier cars, 8% worse trade prices, 10% less population room, 20% smaller expedition rewards, 20% smaller event rewards.

Pick the one that suits how you want to play. The leader is shown in the Train tab.

---

## 15. Expeditions and relics

**Expeditions.** In the **Explore** tab you can send parties of people out to explore. They return later with credits and sometimes a relic, even while you are away from the game.

| Expedition | Time |
| --- | --- |
| Scouting Trip | 10 minutes |
| Foraging Party | 1 hour |
| Long Expedition | 4 hours |
| Epic Journey | 12 hours |

The number of parties you can send at once grows with your car count and Lore tech, up to six. Sending a party costs credits, and longer trips have a better chance of a relic.

**Relics.** There are 36 relics in six sets of six, one set for each stretch of history (for example Mammoth Tusk Carving, Illuminated Page, Atomic Badge, Sky Garden Seed, Time Shard, Mirror Leaf). Each relic adds 0.4% income forever, and relics survive rebirth. Bosses always drop one.

---

## 16. Supply chain

A civilization needs more than one kind of building. The game looks at what share of your train is each category (Housing, Food, Industry, Utility, Culture). Each category at **12% of the train or more** gives +5% income, for up to **+25%**. It starts once you have 8 cars. The Train tab shows a bar for each category with a hint about what each one is. There is no penalty for being unbalanced, only a bonus for variety.

---

## 17. Daily goals, weather and festivals

**Daily goals.** Each day gives three fresh goals picked from: travel a distance, earn credits, build or upgrade cars, make trades, play station activities. Complete all three to claim a reward. Claiming on consecutive days builds a **streak**, and the reward grows with the streak up to ten days. Goals scale with your income and speed so they stay reachable.

**Weather and income.**

| Weather | Effect on income |
| --- | --- |
| Sunny | +3% |
| Overcast | none |
| Rain | +6% |
| Storm | -10% |
| Snow | -6% |
| Fog | -3% |
| Sandstorm | -8% |
| Meteor shower | +12% |

**Festivals.** Limited-time seasonal bonuses of +10% income. Midwinter Festival runs December 20 to January 2, and Spooky Season runs October 25 to November 2. A banner appears in the Explore tab while one is on.

---

## 18. Legacy and rebirth

From the **Neon Era (era 10)** onward you can choose to **rebirth**: start again from the Stone Age with a lasting bonus.

* You earn **legacy points** based on how far you got.
* **You keep:** relics, achievements, legacy points and perks, settings, photo count and your Chronicle.
* **You lose:** cars, engine, research, trophies and credits.
* Each legacy point gives +3% income and +1% train speed forever.
* You can also spend points on perks: **Fast Learners** (research 6% cheaper per level, up to 5), **Seasoned Crew** (+5% income per level, up to 10), **Boss Slayer** (+10% boss damage per level, up to 5).

Later runs go faster, so rebirth is how the very long game stays fresh.

---

## 19. Achievements

There are 33 achievements, covering cars owned, population, eras reached, trades, activities, events, research, a first photo, and settlement stages. Each is shown as a pop-up when earned and has a reward.

---

## 20. Story and the Terminus ending

Every era opens with a short **story chapter** that adds to an ongoing mystery: the track was laid by someone, and it leads to a place called Terminus. A **Chronicle** in the Train tab records your key moments (new eras, bosses, relics, settlement growth, daily goals).

**Terminus.** When you leave the 20th era, you arrive at **Terminus**, the end of the line. You get a closing passage, a summary of your journey (time played, distance, people, cars, bosses, relics, trades, rebirths), a large credit reward and bonus legacy points. Then the game continues into the **Endless Epochs**, each with a new chapter.

---

## 21. Customization

* **Name your train** in More, Settings. The name appears in the Train tab and in the story text.
* **Paint your cars.** Ten colors for car bodies (on Stone Age and ancient cars it appears as a colored frame and stripe): Original, Brass, Crimson, Teal, Violet, Forest, Cobalt, Cyan, Magenta, Snow. 
* **Effects** can be set to Full or Light for slower phones.
* **Scene zoom** to see more or less of the train.

---

## 22. Accessibility

The game was designed with a player who struggles to read small print in mind.

* **Six text sizes**: S, M, L, XL, XXL and MAX (2.4 times). They scale all text. The scene HUD is capped so the game stays usable, the tab bar scrolls sideways, and at the largest size the top bar shows only the most important chips.
* **A− and A+ buttons** on the scene change the size at any time.
* **High contrast** mode makes text brighter and bolder.
* **Read aloud**. When turned on, the game reads out events, story chapters and important messages using the device's speech voice.
* Large touch targets throughout.
* Sound is off by default.

---

## 23. Sound and music

* Sound effects (off by default): building, upgrading, gifts, era changes and engine clacks.
* **Music** (off by default, needs Sound on). A soft procedural ambient track that changes with the era, with eight styles: Drums and ember, Cathedral road, Sails and steam, Brass and jazz, Neon highway, Green horizons, Open space, and Strange spires. It is generated live and needs no audio files.

---

## 24. Photo mode

The camera button on the scene takes a photo of your train in its world. In some viewers the Download link is blocked, so press and hold the picture to save or share it.

---

## 25. Saving, offline progress, import and export

* The game saves automatically in the browser's local storage.
* **Offline progress:** while you are away the train keeps earning, at about 70% efficiency plus 3% per Lore level, for up to 12 hours. The train also keeps travelling but stops at the edge of the next era if you are not ready. A welcome-back summary shows what you earned.
* **Export and import:** More, Settings has an export code you can copy and keep or move to another device, and a place to paste a code to restore it.
* Saves from older versions load safely. Unknown cars are removed on load, and missing fields are filled in.

---

## 26. Pacing and balance

The game is built to be very slow on purpose.

* Income is deliberately low, and the cost of each new car rises 14% for every car you own, and each upgrade costs 70% more than the last.
* Each era's required distance grows from the one before. The era distance is fixed in time terms, so money alone cannot rush it.
* To leave an era you must have everything fully upgraded **and** have travelled the distance **and** beat the boss.
* Based on a bot that plays almost perfectly, the first 20 eras take roughly 550 days of continuous play. The Stone Age takes about a week. Real players will take longer.
* After Terminus, each epoch takes weeks.
* Offline progress, expeditions, daily goals, and rebirth are built for check-in play: a few minutes a few times a day.

---

## 27. Tips

* Tap the engine often early on. It builds a speed boost and gives credits.
* Keep each car category at 12% or more for the supply chain bonus.
* Check the next-goal chip when you are not sure what to do.
* Trade in the cheap-then-dear direction the Trade tab suggests.
* Use the Raiders-ready cars (cannons and armor) if you want safer events.
* Save your best leader for the era where their strength helps most.
* Send expeditions before you close the game for the night.
* Fully upgrading all cars is required, so build a variety of cars and keep upgrading them evenly.
* After a boss loss, rest, then come back after a few upgrades.

---

## 28. Files and how the game is organized

The deliverable is `index.html`. Inside it, the code is organized into these parts:

| Part | What it does |
| --- | --- |
| data | Eras, car definitions, economy numbers, cost and income formulas, era distances |
| art_core, art_ancient, art_motifs, art_dsl, art_dsl2 | The pixel art engine: cars, engines, interiors. dsl2 holds the unique interiors for the long tail of cars |
| world | Scenery, parallax layers, sky, weather, animals and the scene for each era |
| game_state | Game state, simulation, saving, loading, offline progress, sound |
| game_render | Drawing the train, people, rooftop homes, particles |
| game_ui | HUD, tabs, panels, previews |
| game_extra | Accessibility, trade, activities, events, tech, achievements, photo mode |
| game_extra2 | Leaders, expeditions, relics, bosses, rebirth, story, daily goals, weather income, supply chain, paint, music, finale |
| game_main | The main loop and input |

The source is plain JavaScript with no dependencies.

---

## 29. Known limits

* The pacing numbers come from a bot that plays well, not from many real players. Expect to tune them after some real play.
* Trade prices and daily goal difficulty have not been tested against real players.
* The interiors of the 53 cars added later are built from a shared set of shapes, though each has its own wall decoration and its own small animated pet or prop.
* Paint also works on Stone Age and ancient cars, as a colored frame, stripe and light tint over their natural materials.
* Music is generated notes, not composed tracks.
* The photo Download link may be blocked in some viewers. Use press and hold.
* Leaderboards and app-store packaging are not included.
