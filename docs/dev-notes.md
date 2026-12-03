# Festival Organizer: prototype notes

## Name (changed 14 November 2026)
- The game is now called **Festival Organizer**. Older notes and docs still say "Festival Tycoon".
- Reason: "Festival Tycoon" is already a released game on Steam (Johannes Gäbler / Future Friends Games, 2021).
- Other festival games to avoid confusing with: Festival Fever, Festivals - Headliners, AmplyVally, Wookland, Festival Forever.
- A web search found no video game called "Festival Organizer". This is not a trademark check. Before the Kickstarter, check the trademark registers (BOIP, EUIPO), domain names and social handles.

## Plan (decided 14 November 2026)
- This browser version is the test version (prototype). We keep building and testing on it for about a year.
- After that we look at moving the game to Unity and starting a Kickstarter.
- For the move to Unity, the game logic and data (visitors, booking, economy, weather, social feed, sponsors, campaign) can be rewritten in C#. The 3D models, lighting and menus will be rebuilt in Unity, using proper models (Asset Store or Blender).

## Links
- Current game page (Festival Organizer): https://claude.ai/artifact/U2RcX4GCTqu3yVK8eGEbyB
- Previous page, now public (same game, old name): https://claude.ai/artifact/UDnXLt1tYdqbDqGgmr4A3r
- Older public page (stops at the interface redesign): https://claude.ai/artifact/L4xExknxLbJxuXQwzsrcPR
- v1 (public link, original 2D version): https://claude.ai/artifact/T5DRN3fzUZq29qSZUv2pyU
- Single HTML file. The 3D engine is a custom WebGL2 renderer with no outside libraries. Since v16 it also holds four title-screen screenshots as embedded JPEGs (about 1 MB in total).
- Other project docs: social media and sponsors, stages and gear, worlds and campaign.

## Concept
A game like RollerCoaster Tycoon 1 and 2, but you run a music festival instead of a theme park. Since v20 the map is 72×72 tiles: the land you own has an irregular shape, and each world has its own layout (roads, rivers, harbour, mountains and so on).

## Title screen (v16, 16 November 2026)
- The game opens on a title screen instead of jumping straight into the last save.
- Background: a slideshow of four screenshots with a slow zoom, changing every 7 seconds. Two are Eddie's own screenshots of Field Day (14 November 2026: the overview and the main stage with the ducks); two are taken in the game (the campsite across the road at sunset, closing fireworks). Each has a caption and dots to jump between them.
- Menu set like a festival line-up, biggest first:
  - With a save: **Continue** (festival name, day and world), then **New game**, then Campaign · Sandbox · Tutorial · How to play · Settings.
  - Without a save: **New game**, then **Play the tutorial**, then Campaign · Sandbox · How to play · Settings.
- **New game** asks Campaign or Sandbox. **Campaign** opens the world picker with progress. Settings (difficulty, social feed) are remembered for new games.
- In the game, ☰ Menu → **Main menu** saves and goes back to the title screen. ☰ Menu also has Campaign and Sandbox.
- To swap screenshots later: replace the four entries in `SHOTS` in the HTML (JPEG, about 1600 px wide).

## Sandbox (v16)
- Any world, all unlocked. No goals, no winning, no game over.
- Budget: Normal (the world's usual budget), €1,000,000, or Unlimited (the money display shows ∞ and building is free).
- Land: Normal starting site, or Own all the land (everything for sale is yours from the start).
- Weather: Changes like normal, or Always sunny.
- The goal card shows "Sandbox" instead of a campaign goal. Sandbox games save and continue like any other game.

## Build menu (since v15, reorganised again 16 and 20 November 2026)
The dock has four quick tools (Inspect, Path, Move, Remove) and seven menus. Each zone opens a panel with tabs.
- 🎤 **Stages**: Stages · Tents · Lights & video · Sound · Lasers & pyro · Truss · Crowd control (crowd field, barriers, benches, light towers). See the stages and gear doc.
- ⭐ **Backstage**: Artist village (dressing rooms, catering, tour bus bay, green room, hair & make-up, hot tub, helipad) · Rider extras (wine bar, gym, Velvet Club) · Production (loading dock, road cases, forklift) · Crew (hire cleaners, security, medics; Crew Cabin)
- 🎪 **Infield** (everything on the festival grounds): Food · Drinks · Facilities (toilets, toilet block, bins, chill-out tent, merch, patio heater) · Sponsors
- 🏕️ **Outfield**: Campsite (pitches, showers, toilets, camp store, water, fire pit, heater, bin) · VIP & glamping · Parking & transport
- 🎨 **Decor** (since v26): Nature · Rocks · Tents & chill · Lights · Art & statues · Rides & fun (see v26 below)
- 🏞️ **Terrain**: Buy land · Zones (Festival · Backstage · VIP / press · Camping; own zone button until v41) · Water (dig or fill) · Paths & floors (since v34)
- 🔍 **Find** (since v41): search everything

## Gameplay (since v1)
- Building: paths and crowd field (click and drag to paint), stages, stalls, facilities and decorations
- Booking: 6 artists per genre × 6 genres (Rock, Techno, Hip-hop, Pop, Metal, Indie). Each stage has 6 daily slots from 14:00 to 02:00. Each act's fee is paid when its set starts. Hype drops when the same act plays every day.
- Visitors: each has a favourite genre, needs (hunger, thirst, toilet, energy), happiness, money and RCT-style thoughts. They find their way around the map, queue at stalls and turn down prices they think are too high.
- Staff: cleaners, security and medics (see v13).
- Economy: ticket price compared with how much the line-up is worth to visitors, stall prices, upkeep, a report at the end of each day, and a reputation that carries over between days.
- Goal: each campaign world has its own goal (see the worlds and campaign doc). The game autosaves to localStorage.
- Music: an optional Web Audio beat for the live stage closest to the middle of the screen, with a pattern per genre.

## Cheat codes
Type a code while playing, or enter it under ☰ → Cheats.
- MONEYBAGS: +€50,000
- SOLDOUT: 200 visitors arrive at once, whatever the ticket price
- PARTYTIME: every visitor's happiness goes to 100%
- CLEANSWEEP: all litter is gone and every toilet is clean
- FREEREFILL: everyone's hunger, thirst, toilet and energy needs are reset to full
- BIGSPENDER: every visitor gets €100 more to spend
- HYPETRAIN: every act is back to 100% hype
- LEGEND: reputation goes to 999
- NIGHTFALL: the clock jumps to 20:00
- EDDSHK: unlocks the secret headliner EDDSHK (★★★★★, no fee). Every visitor loves EDDSHK whatever their genre.
- SUNSHINE: clear skies right away, and the mud dries up
- RAINDANCE: starts a thunderstorm right away
- INFLUENCER: a famous influencer posts a viral rave review
- WORLDTOUR: unlocks every campaign world
- HEADLINER: a superstar starts touring right away, so you can bid on them
- ROADIE: unlocks all Gear 2 and Gear 3 stage gear

## Keyboard shortcuts (v35)
Space pause/play · 1 2 3 speed · WASD move · Q/E rotate camera · R/F tilt · +/- or scroll zoom · Z/X rotate item · Shift height · Ctrl snap on top · Ctrl+Z undo · G grid · H tent roofs · P photo mode · C fly-through · T stats · ? shortcut list · Esc cancel. The full list (with touch controls) is in ☰ Menu → Shortcuts.

## Building tools (v3)
- Z and X rotate a building while you place it (4 directions). Stages, stalls, toilets and the tent all face the way they're rotated.
- ✥ Move picks up a building you've already built and places it somewhere else. Right-click or Esc cancels.
- Anything you're placing or moving shows as a blue blueprint with an arrow for the direction it faces. It turns red where it can't go.

## Full 3D (v4)
- Custom WebGL2 engine: flat-shaded low-poly look, sun shadows (2048 shadow map with PCF), sky and ground ambient light, fog, and up to 24 coloured point lights.
- Day and night: the sun moves across the sky, there's an orange sunset around 18:30–20:30, then moonlight.
- Stages: an LED wall with a live equaliser in the genre's colour, truss with lamps, light beams that sweep the crowd, coloured light on the crowd that pulses with the BPM, and performers on stage.
- Up to around 1,200 people drawn in one batch. Fans bounce to the BPM and throw their hands up.
- Camera: hold the scroll wheel button (or right mouse button) and drag to spin 360° and tilt, Q and E rotate 90°, R and F tilt, scroll to zoom, Inspect-drag or WASD to move. Follow gives a close-up of a visitor. On touch, pinch to zoom and twist to rotate.

## More stalls and decorations (v5)
- Food: Food Truck, Pizza Oven, Frites Kiosk, Taco Truck, Ice Cream Cart
- Drinks: Beer Bar, Cocktail Bar, Coffee Cart, Juice Bar, Water Point
- Visitors like variety: they skip the kind of stall they used last time if there's another option nearby.
- Decorations: Palm Tree, Flower Bed, Hay Bales, Picnic Table, Fire Pit, Disco Ball, Neon Sign, Giant Inflatable Duck, Ancient Column

## Height placement and truss (v6)
- Hold Shift and move the mouse up or down to place decorations in the air (0.5 m steps, up to 24 m).
- Hold Ctrl (or Alt/Option on a Mac) to snap onto the top of whatever is under the cursor.
- Truss Tower and Truss Beam to build your own rigs.

## Sky, weather and the world around the festival (v7)
- Procedural sky with sun, moon, stars, moving clouds and lightning.
- Weather: Sunny, Fair, Cloudy, Rain, Thunderstorm and Mist, with effects on visitors (rain, mud, heat). Tents give shelter.
- Heras fencing around the site, and a backdrop that depends on the campaign world.

## Later versions (v8 to v12)
- v8: social media feed, buzz and sponsors
- v9: new interface (glass panels, build dock at the bottom)
- v10: new stage models, stage gear, Front of House, crowd barriers
- v11: four campaign worlds, moving backdrops, new entrances
- Renamed to Festival Organizer (14 November 2026)
- v12: sponsor items (banners, LED ad walls, Kroket Kings stand, Glitch routers), path furniture, barriers that connect

## v13: roadmap phase 1 (16 November 2026)
- **Camping**: weekend ticket (default €75, set at the gate) lets visitors stay for several days. Campers pitch tents, sleep on site, wake up in the morning and need showers or they start to smell and complain.
- **Safety**: hire security and medics. Drunk visitors can start fights, people can collapse from heat, drink or a crush at the front. Security patrols the busiest stage and breaks up fights; medics walk to people who collapsed.
- **Fireworks**: Fireworks Launch Pad (€2,500, €900 per show) fires a show at closing time.
- **Ponchos and umbrellas**: when it rains, visitors buy them at the merch stand (€7).
- **Artist wishes**: ★★★ acts have 1 wish, ★★★★★ acts have 2. Unmet: the act plays grumpy and may post about it; ★★★★+ acts can cancel.
- **Headliner auctions**: from day 3, every 3 days a made-up superstar tours. Bid against rival festivals in the Line-up panel.
- **Tutorial** (8 steps) and **Settings** (Difficulty, Social feed strictness).
- **Balance pass**: campaign goals raised to Polder 700 / 560, Beach 1,100 / 640, Eifel Ring 1,300 / 680, Ancient City 1,600 / 720.

## v14: land, road, bridges and the camping meadow (16 November 2026)
- **Bigger map** (60×60). The land you own has an irregular outline, and the Heras fence follows it. Around it is land FOR SALE (red and white signs) and a plot in one corner that is not for sale.
- **Public road** along the east side, with cars driving on it (they join the main road by the car park). You can't build on it.
- **Bridges**: drawing a path over water makes a wooden bridge (€60 per tile). Over the road it makes a footbridge with ramps and blue railings (€150 per tile). Cars drive under it, visitors walk over it. Removing a bridge tile turns it back into water or road.
- **Camping meadow**: a light green field with wildflowers on the other side of the road. Pitches can only be painted here, and stages, stage gear and crowd fields are not allowed here. Campers only take pitches they can reach from the gate, so you need a footbridge first.
- **Campsite buildings**: Toilet Block (6 toilets, faster and gets dirty more slowly, €1,300) and Camp Store (€2,200: campers go there for breakfast, anyone can buy a snack, ponchos in the rain).
- **Terrain**: Buy land (drag over FOR SALE tiles; €40 per tile in the Polder, €60 Beach, €70 Eifel Ring, €90 Ancient City) and Water (dig or fill, €40 per tile).
- **New terrain per world**: Polder canal and pond, Beach lagoon and sea, Eifel Ring stream and forest, Ancient City ruins.
- **Old saves** move onto the new map automatically.
- Fix (same day): water was hidden under the backdrop ground in Polder, Eifel Ring and Ancient City.

## v15: menus by zone, artist village, crew, parking (16 November 2026)
- New build menu by zone (see "Build menu" above). The tutorial points to the new zones.
- **Artist village** (Backstage): Dressing Rooms (€1,600), Artist Catering (€1,800), Tour Bus Bay (€1,200). Three new artist wishes ask for these. With all three built, every act costs 10% less.
- **Crew Cabin** (Backstage → Crew, €1,100): each cabin makes cleaners, security and medics 12% faster, up to 3 cabins.
- **Car park** (Outfield, €8 per tile, painted like paths): each tile brings a few more visitors, up to +20% with 80 tiles. Parked cars appear as the crowd grows.
- **Shuttle Bus Stop** (Outfield, €2,500): about 8% more visitors every day.

## v16 to v21: worlds
Title screen, campaign and sandbox (v16), 12 worlds, the island harbour, per-world road layouts, the 72×72 map and the wild worlds (rainforest, Alps, volcano). See the worlds and campaign doc.

## v26: decorations (20 November 2026)
Decorations moved out of Infield into their own 🎨 **Decor** zone with six tabs. 38 new items; every one adds scenery (visitors nearby get a bit happier). Items marked "path" can also be placed on paths.
- **Nature**: Big Oak (2×2, €250), Birch (€60), Weeping Willow (2×2, €220), Cherry Blossom (€120, petals on the ground), Autumn Maple (€90, red, orange or yellow), Bamboo (€50), Bush (€25), Giant Mushroom (€400, glows at night). Plus the old Tree, Pine, Palm, Cactus and Flower Bed.
- **Rocks**: Boulder (€60), Rock Garden (2×2, €180), Stone Circle (2×2, €900), Rock Arch (2×1, €700), Glowing Crystals (€600). Rocks take the colour of the world (red in the desert, black at the volcano). Plus the Ancient Column.
- **Tents & chill**: Tipi (€300), Bell Tent (2×2, €600), Yurt (2×2, €800), Gazebo (2×2, €700, string lights at night), Hammock (2×1, €200), Beanbags (€150). Plus Picnic Table, Hay Bales and Fire Pit.
- **Lights**: Lamp Post (path, €120), Festoon Lights (path, 3×1, €200), Tiki Torch (path, €60, flickering flame), Paper Lanterns (path, €90), Glow Orb (€250, slowly changes colour), LED Arch (path, 3×1, €900, rainbow chase you walk under), Fairy-light Tree (€350, twinkles). Plus Disco Ball, Neon Sign and Flags. All lights switch on at dusk and light up the ground around them.
- **Art & statues**: Stone Giant Head (2×2, €1,500), Neon Skull (2×2, €1,800, glowing pulsing eyes), Retro Rocket (€1,400), Pink Flamingo (€250), Giant Robot (2×2, €2,000, blinking eyes and antenna), Rock-on Hand (€900), Golden Guitar (€1,100), LOVE Letters (3×1, €1,200, the selfie spot, lit at night), Art Cubes (€500). Plus Fountain and Giant Inflatable Duck.
- **Rides & fun**: Ferris Wheel (4×3, €6,000, upkeep €60, turns slowly, colour-chasing lights at night), Carousel (2×2, €3,500, upkeep €40, horses go round and bob up and down), Bubble Machine (€400, bubbles drift up with the wind).
- For now the rides are scenery: visitors don't ride them yet. Making them real rides (queue, ticket price, happiness) is a good next step.

## v27: gear levels, drawn tents and stage designs (20 November 2026)
- **Gear levels**: Gear 1 from the start, Gear 2 at rating 550, Gear 3 at rating 700. 20 new pieces: better lights (Beam Spot, Strobe Bar, LED Wall XL, Sky Tracker, Kinetic Light Grid), better PA (Pro Line Array, Sub Stack XL, Delay Tower, Stadium PA Tower), lasers (RGB Laser, Laser Bank), pyro (Spark Fountain, CO₂ Jet, Confetti Cannon, Flame Projector) and truss (Tall Tower, Goalpost, Arch, Circle, Totem). Gear 2/3 and pyro add "show effects" that make fans happier.
- **Tent tool**: the Club Tent and Big Top stages are gone from the menu. Instead you draw tents of any shape over stages and crowds (4 styles, €30 per tile). Roof peaks are generated automatically, the canvas glows with the act at night, visitors underneath stay dry, H hides the roofs.
- **Stage designs**: 9 designs per stage (Classic, Neon Night, Hellfire, Gold Glam, Chrome, Timber, Quarry Stone, Jungle, Ice Palace). Matching the act's genre makes its fans happier.
- Full details in the stages and gear doc.

## v28: backstage perks, loading docks and VIP glamping (20 November 2026)
**Backstage**
- **Loading Dock** (3×2, €2,500): a dock platform with a truck backed up to it. Links to the nearest stage like stage gear (+2 production) and marks it as having a dock. New artist wish: "A loading dock at their stage".
- Production dressing: **Road Cases** (€100) and a **Forklift** (€600).
- New artist village items: **Green Room** (3×2, €2,200), **Hair & Make-up** trailer with bulb mirrors (2×1, €1,200), **Artist Hot Tub** (2×2, €1,800, steams), **Helipad** with a parked helicopter (3×3, €6,000, landing lights at night).
- **Rider extras** (easter eggs, artists only): **Château Wine Bar** (€3,000), **Artist Gym** (€2,800), **Velvet Club**, a backstage strip club with a pink neon CLUB sign and velvet ropes (€5,000).
- **Perk discount**: every kind of perk built (green room, make-up, hot tub, helipad, wine bar, gym, Velvet Club) takes 2% off every act's fee, up to 12%. This stacks with the 10% full-village discount.
- New artist wishes, some only for certain genres: green room, hot tub, make-up (Pop, Hip-hop, Indie), helipad (★★★★★ only), strip club (Rock, Metal, Hip-hop), wine bar (Pop, Indie), gym (Hip-hop, Pop, Metal).

**VIP glamping (Outfield → VIP & glamping)**
- Units: Luxury Bell Tent (2 beds, €2,000), Glamping Tipi (2 beds, €2,400), Safari Lodge (4 beds, €3,600), Treehouse (2 beds, €4,500), Bungalow with plunge pool (4 beds, €6,500).
- **VIP glamping ticket** (default €249, set at the gate). About 1 in 8 arriving visitors considers it if a bed is free; they pay if the line-up is worth it. VIPs stay for the camping days, bring more money, start happier and smell much more slowly.
- **VIP Pool** (4×3, €7,500): VIPs go for a swim when it's warm or they're tired (+energy, +happiness). **VIP Champagne Bar** (€3,200): a pricey drinks bar anyone can use.
- **Sponsor branding**: in a glamping unit's panel, pick an active sponsor. Its flag flies on the unit, and the sponsor pays €35 per guest per night (paid at the end of each day) and gets happier.
- Glamping units glow warmly at night, brighter when guests are in; bell tents and tipis have fairy lights.

## v29: zoning, fences and press (20 November 2026)
Like zoning in SimCity: 🚧 **Zones** in the dock. Drag to paint zones on land you own (€3 per tile; Festival zone is free and opens an area up again).
- **Backstage zone** (red): artists and crew only, visitors never walk in. Black 1.6 m privacy fence.
- **VIP / press zone** (yellow): only VIP wristbands (glamping guests and VIP day upgrades) and press. Black fence with gold posts and rail. VIPs and press get a small happiness boost while inside.
- **Camping zone** (green): campers only, day visitors stay out. Low wooden rail fence. Inside a camping zone you can paint pitches on normal grass, not only on the meadow.
- **Festival zone**: open to everyone (the default).
- Fences build themselves along every zone edge. Where a path crosses the edge, a gate appears with two tall posts and a coloured sign bar (red staff, gold VIP, green camping). The zone colours show on the ground while a zone tool is selected.
- Visitors only path through zones their wristband allows. The tiles around the main entrance are always open, and anyone standing in a zone that gets closed can still walk out.
- **Private backstage**: when every artist village and rider building stands inside a backstage zone, every act costs 3% less (on top of the perk discount). New artist wish: "A private, fenced-off backstage area".
- **VIP day upgrade** (default €45, set at the gate): once a VIP zone exists, about 8% of day visitors upgrade if it's worth it to them.
- **Press**: from 12:00 to 17:00 a few journalists arrive each day (2, plus 1 per 400 visitors, up to 6). They have press passes for the VIP / press zone. When they leave they post a review (★★ to ★★★★½) on the social feed; a good review adds reputation, a bad one costs some. **Press Tent** (Outfield → VIP & press, €1,800): journalists file their story there, which makes them happier, and a press tent and VIP zone both nudge reviews up.

## v30: fence dressing (20 November 2026)
New tab 🎨 Decor → **Fences**. Drag along any fence (the outer Heras fence or a zone fence) to dress it; each item snaps against the fence edge of its tile by itself (on a corner tile, rotate with Z/X to pick the other side). Items don't block walking.
- Hedge (€40), Bamboo Screen (€45), Planter Box with grasses and flowers (€60), Rock Border (€35, colour follows the world), Ivy Wall with little flowers (€50), Festival Fence Wrap in pink and purple stripes (€30), Sponsor Fence Banner (€50, needs a sponsor, counts as sponsor advertising), Bunting (€30), Fence Fairy Lights (€40, light up at night), Street Art Panel (€80, every one is different).
- **Rating bonus**: fence edges within 4 tiles of a path or field count. The bonus grows with how much of that fence is dressed and how many pieces you place, up to +60 festival rating. The Fences tab shows the current % dressed and bonus.

## v31: gate upgrades, entrance queue and gate decorations (20 November 2026)
Click the main entrance to open its panel.
- **Entrance queue**: arriving visitors now pass the gate at a limited speed. Extra arrivals wait in a queue outside; you can see the people standing between the queue rails. After about 20 minutes of waiting you get a warning; after 35 minutes people complain online; past 45 minutes people give up and go home (counted as turned away). Long waits make arrivals less happy; leftover queue goes home at 22:00.
- **Gate levels** (each needs the land next to the gate: owned and clear, 2 tiles deep; the tiles become an entrance plaza):

| Level | Lanes (tiles wide) | Capacity | Cost |
|---|---|---|---|
| Single gate | 3 | ~90/hour | start |
| Double gate | 5 | ~180/hour | €6,000 |
| Grand entrance | 7 | ~300/hour | €15,000 |
| Mega entrance | 9 | ~480/hour | €35,000 |

  Bigger gates get more ticket booths and queue lanes outside and a taller arch, and visitors walk in across all lanes.
- **Gate designs** (€1,500 × gate level to change): Classic (world style), Truss & banner, Castle, Tiki, Neon, Flower arch, LED mega arch (Grand entrance or bigger). The festival name shows on each design's banner.
- **Gate decorations** (buy once, can be switched off): Flag poles €800, Balloon clusters €600, Flower beds €1,200, Light-up arch €1,500 (twinkles at night), Sky dancers €900 (wobbling air dancers), LED screens €3,000 (animated, both sides), Flame towers €4,000 (fire bursts, more at night).
- **Gate look**: level, a custom design and each decoration add "look" points. Arrivals start happier (+1.2 happiness per point, "What an entrance!"), and the festival rating gets up to +30.

## v32: backstage entrance and the festival promenade (20 November 2026)
**Backstage Entrance** (⭐ Backstage → Production, 3×1, €4,000, upkeep €40)
- A second gate in the outer fence for crew, touring bands and deliveries. It must stand in a straight line against the outer fence on land you own (rotate with Z/X). The fence opens there; the gate has sliding mesh panels, a red CREW-style sign, a guard booth and a barrier arm.
- Newly hired crew start at the backstage entrance instead of the main gate.
- Without it, crew and deliveries share the main gate, which lets visitors in 15% slower. With it, the main gate runs at full speed (shown in the main entrance panel) and stall stock costs 5% less.
- Vehicles take turns driving up to it: a tour bus, a box truck, a catering van and a crew van. The barrier lifts as they arrive, and they have headlights at night.
- New artist wish for ★★★★+ acts: "A separate backstage entrance for the tour bus".

**Festival promenade** (replaces the car park outside the main entrance in every world except the island)
- A wide paved promenade from the road to the gate, lined with flags, lanterns and trees in planters. The entrance queue now stands on it.
- Left lawn: bike parking and a picnic area with parasols. Right lawn: three food trucks under festoon lights and big colourful WELCOME letters. Flower meadows along the edges; the lawn colour follows the world (sand in the desert, snow in the Alps, ash at the volcano).
- Warm lights on the promenade, food trucks and picnic area at night. The bus stop by the road stays.
- The Car park tool inside your site still works as before.

## v33: build mode (20 November 2026)
A **build bar** appears whenever a build tool is active (top centre on desktop, above the dock on phones). It shows the tool, its options, a live selection count with the cost, and ✕ to stop building (or Esc).
- **Selection modes** for every painted tool (paths, crowd field, pitches, car park, buy land, water, zones, tents, remove, and drag items like barriers and fence dressing):
  - ▭ **Area**: hold the mouse and drag a rectangle; it's applied when you let go. Default for most tools.
  - ╱ **Line**: drag a line. Paths make an L-shape (along the longest direction first); barriers and fence items make a straight row. Default for paths, barriers and fence items.
  - 🖌 **Brush**: the old tile-by-tile painting.
  - While dragging, the tiles light up and the bar shows e.g. "6×5 = 30 tiles · up to €180". Esc cancels a selection.
- **Grid**: grid lines around the cursor while building (# Grid button or G).
- **Snap**: stalls and stages turn to face a path next to them by themselves (🧲 Snap button). Rotating yourself with Z/X or the ⟲ ⟳ buttons turns this off until you pick another tool.
- **Mobile**: tap a tile to put the blueprint there, adjust with ⟲ ⟳, then tap ✓ Place (tap elsewhere to move it first). One finger drags an area or line selection for painted tools; two fingers pan, pinch-zoom and twist-rotate the camera. Tapping the map closes the build tray so you can see where you build. Bigger 44 px buttons on phones.

## v34: path surfaces, raised paths and crowd floors (20 November 2026)
Pick them in 🏞️ Terrain → **Paths & floors**, or switch the surface with the icons in the build bar while the Path or Crowd field tool is on. Painting over an existing path or field changes its surface (you pay the new surface's price).

| Paths | €/tile | Rain |
|---|---|---|
| Sand path (the original) | 12 | dry |
| Paved tiles (2×2 pavers) | 20 | dry |
| Asphalt | 16 | dry |
| Dirt track | 6 | gets muddy (70%) |
| Boardwalk (planks) | 22 | dry |

| Crowd floors | €/tile | Rain |
|---|---|---|
| Grass field (the original) | 6 | gets muddy |
| Wooden floor | 18 | dry; fans say they love dry feet |
| Artificial turf (with line markings) | 12 | dry |
| Track mats | 10 | much less mud (30%) |

- Mud now depends on the surface: only grass fields, dirt tracks and (a little) track mats make visitors unhappy in the rain and turn brown on screen.
- **Raised paths**: ▼ / ▲ in the build bar sets the height for new paths (0–4, each step 0.35 m, +€8 per tile per level). Paint over a path to change its height. Raised paths get side walls; edges that drop more than one step or have no path next to them get railings. Paths one step apart join like stairs, so build a slope one level at a time. Visitors walk up and down smoothly, and benches, lights and other path items stand on top of the raised path.
- Surfaces and heights are saved.

## v35: rides, island gate, photo mode, fly-through, crowd effects, undo, save slots, stats (20 November 2026)
**Fixes**
- **Rideable rides**: the Ferris Wheel (€6 a ride, +14 happiness) and Carousel (€4, +9) are real rides now. Visitors who are happy, have money and energy take up to 2 rides a day; the ride needs a path next to it. Set the ride price in its panel (visitors refuse if it's too expensive). Riders show up in the gondolas and on the horses. Ride income has its own line in the finances.
- **Island entrance**: gate designs, decorations and the entrance queue now show on the island too (at the site entrance behind the harbour gate).
- **Backstage vehicles** stop before water, mountains or buildings in front of the backstage entrance, and only appear parked if there's no room to drive.

**Making it look great**
- **📷 Photo mode** (P or ☰ Menu): hides the whole interface and pauses the game. Panel with time of day (06:00–01:30), zoom, tilt and rotate sliders, 7 filters (None, Warm, Cool, Punchy, Vintage, Mono, Dream), "crowd moving/frozen", an optional name tag (festival · world · Festival Organizer) and 📸 Save screenshot (a PNG). The camera can go much closer and lower than normal. Esc exits and puts the clock back.
- **🎬 Fly-through** (C or ☰ Menu, day or night tour): letterbox bars, a title card with the festival name, then 7-second camera moves past the entrance, the 4 biggest stages, rides and showpieces, the campsite and a final wide shot; it loops until you press Esc or any key. Made for recording a trailer with a screen recorder.
- **Crowd effects at night**: every 48 seconds or so a stage plays a "slow song": about half the crowd holds up phone lights; rock, metal and indie crowds use lighters with flickering flames. During normal songs at techno, pop and hip-hop sets, about 1 in 5 fans waves a coloured glow stick.

**Quality of life**
- **↶ Undo** (Ctrl+Z, or ↶ in the build bar): undoes the last build action (painting, placing, removing, demolishing, gate upgrades), up to 15 steps, and refunds the money. Only for today's building.
- **💾 Save & load**: 6 named save slots (with world, day and time), overwrite and delete with a confirm click, plus Export to file / Import file (JSON) for backups and testers. The autosave after each day still works as before. Screenshots and exported saves go through the artifact's download permission (the viewer confirms each save).
- **📈 Festival stats** (T or ☰ Menu): graphs over the days for visitors, profit per day (bars, red for a loss), rating, buzz and cash at the end of each day (cash is recorded from v35 on).
- **⌨️ Shortcuts** (? or ☰ Menu): all keyboard and touch controls.
- **Tutorial**: now 11 steps. New: "Build faster" (Area/Line selection and undo), "Zone a backstage" and "Check your entrance".

## v36: a more diverse audience and crowd moments (21 November 2026)
**Who the visitors are**
- Every visitor now has an age (about 45% 18–25, 35% 26–40, 14% 41–55, 6% 56–72), a gender (about half women, half men, a few non-binary) and a style that follows their favourite genre. The visitor panel shows it, e.g. "Metalhead, 34".
- New look parts on the 3D people: long hair, bun, mohawk, bald heads, beards, caps, bucket hats, beanies, flower crowns, sunglasses, backpacks, skirts, shorts with bare legs, coloured trousers (denim, black, khaki, white, grey, olive, leather), and slimmer or broader builds.
- Genre styles: metalheads in black with long hair and beards; rockers in black and denim; ravers in black or white with sunglasses and bucket hats; hip-hop fans in caps, bright shirts and oversized fits; pop fans colourful with skirts and flower crowns; indie kids in earthy colours with flower crowns, beanies and bucket hats. Some young fans have dyed pink, blue, green or purple hair; most visitors over 50 have grey or white hair and dance a bit less wildly.

**How they dance (per genre)**
- Techno: jumping on the beat, arms up on the drop. Pop: swaying left to right and clapping. Hip-hop: bouncing with one arm pumping. Rock: nodding along with the horns up. Metal: full headbanging. Indie: gentle swaying.

**Crowd moments** (every 12–37 seconds per stage with at least 6 fans; shown in the stage panel as "Crowd: 🔥 …")
- Metal: circle pits, walls of death, crowd surfing and mosh pits. Rock: circle pits, crowd surfing, jumping, mosh pits. Techno: everyone jumps, crowd surfing, hands left to right. Hip-hop: jumping, hands left to right, crowd surfing. Pop and indie: hands left to right, clap-alongs, jumping.
- **Circle pit** (needs 18+ fans): the crowd opens a ring and runs around it. **Wall of death** (18+ fans): the crowd splits into two sides, waits, then charges into each other and moshes. **Crowd surfing**: one fan is lifted flat over the heads and carried to the front while the people under them put their hands up.
- Fans who love the act get extra happiness during a moment and think things like "CIRCLE PIT!! 🤘" or "That wall of death was INSANE." Older fans sometimes watch the pit from a safe distance.

## v37: better graphics (21 November 2026)
Real ray tracing isn't practical in a browser (and would be too slow with 1,000+ visitors); that's for the Unity version (HDRP ray tracing on RTX-class PCs). Instead the browser version now fakes the look with post-processing:
- **Bloom**: anything that emits light (LED walls, lasers, neon, LED arch, fire, sun glints) glows, much stronger at night. Rendered in HDR (16-bit) where the browser supports it, with 4× anti-aliasing.
- **Soft shadows**: 16-sample rotated soft shadow edges (High/Ultra); Ultra uses a 4096 shadow map.
- **Ambient occlusion**: walls and the sides of objects get darker near the ground, so things look planted.
- **Sun highlights** on surfaces facing the sun.
- **Water**: rippling normals, sky reflection that gets stronger at shallow angles (Fresnel), and sun glints.
- **Sun rays** (High/Ultra): light shafts from the low sun, strongest in mist and fog, only when the camera looks towards the sun.
- **Colour grading**: slightly more saturation and contrast, soft highlight roll-off, and a vignette (stronger in photo mode and fly-throughs).
- **Tilt-shift** button in photo mode: blurs the top and bottom so the festival looks like a miniature.
- **Graphics quality** in ☰ Menu → Settings (remembered in the browser): Low (no post effects, simple shadows, 1× resolution), Medium (bloom, grading, vignette; default on phones), High (adds soft shadows and sun rays; default on computers), Ultra (sharper shadows). If the browser can't do the effects, the game falls back to the plain image automatically.

## v38: new main menu and Oma's Backyard tutorial (21 November 2026)
**Main menu**
- Same screenshot slideshow behind it, now with sweeping coloured light beams and an animated equaliser along the bottom (both off when the system asks for reduced motion).
- With a save: a big pink **Continue** card (festival name, world, day, ▶ Play).
- Three mode cards: 🗺️ **Campaign** (progress bar, "x of 12 done · next: …"), 🧱 **Sandbox**, 👵 **Tutorial** (highlighted when there is no save yet: "New here? Start here!").
- Small buttons: 💾 Load game (save slots), ⚙️ Settings, 📖 How to play, ⌨️ Shortcuts. On phones the cards stack.
- The old "New game" step is gone: you pick Campaign or Sandbox directly.

**Tutorial: Oma's Backyard** (its own map, not part of the campaign; no goal, no game over; €60,000; always starts sunny)
- The festival is held in Oma Truus's giant backyard: a mown lawn with stripes, a tall hedge, Oma's brick house with Oma waving from the window, Gnome Gerrit (a huge garden gnome with a fishing rod), giant sunflowers, a laundry line with giant socks and undies, a shed with a sleeping ginger cat on the roof, a giant watering can, a garden table with a giant teacup, a trampoline and a garden pond. Visitors think things like "Is that garden gnome... looking at me?".
- Oma is the guide: a speech panel with her avatar, step counter and progress bar. Info steps have a Next button; the others continue by themselves when done, with the right dock button glowing and the camera moving to the right spot.
- 20 steps: welcome → look around (camera) → lay a path (Line mode) → crowd field → stage (blueprint, Z/X) → book an act → food → drinks → toilets → bins → ticket price at the gate → open the gates → meet a visitor → hire a cleaner → social feed → decorate → backstage zone → undo → finish the day (report and stats) → "You're a festival organizer!" with a button to start the campaign or keep playing.

## v39: tutorial becomes "Summer of '69" (21 November 2026)
The giant-backyard props didn't fit the game's scale, so the tutorial map is now a 1969 farm festival at normal scale (inspired by the famous 1969 farm festival; the game doesn't use that festival's name or logo, because the name is a trademark, which matters for a commercial release and the Kickstarter).
- Map "Summer of '69 Farm" ☮️, festival name "Peace & Music". Rolling green hills, a red dairy barn with a silo, a white farmhouse, split-rail fences, hay bales, grazing cows, wheat fields, a giant peace sign mown into the field surrounded by flowers, a rainbow hand-painted sign, dozens of colourful hippie vans parked on the slopes, tents and campers sitting on the hillside, and a pond inside the site.
- Visitors in this map dress like 1969 hippies: colourful and earthy shirts, denim, long hair, beards, flower crowns, the odd beanie and sunglasses, skirts. They think things like "Peace, love and music, man!" and "I hitchhiked all the way here."
- Oma Truus now tells the story: in August 1969 she hitchhiked to a dairy farm and helped run the biggest festival anyone had seen. Her lines were updated to match.
- Replaces the "Oma's Backyard" map from v38 (same 20 steps).

## v40: tutorial in five levels (21 November 2026)
The main menu's Tutorial card opens a level picker (progress saved in the browser, "x of 5 levels done"). Each level is its own map, told by Oma Truus through the decades, and explains *why* things matter, not just what to click. Levels 2–5 start with a small festival already built by grandson Kees (path, crowd field, Main Stage with six acts booked, food, bar, two toilets, bins, a cleaner), so each level can focus on its topic. At the end of a level: "Next level ›" or keep playing.

**Oma's pocket money (tutorial only):** when cash drops below €4,000, Oma gives €25,000 (at most once every 90 game minutes) with a funny message.

| Level | Map | Topic and steps |
|---|---|---|
| 1 | Summer of '69 Farm ☮️ | The basics (the 20 steps from v38/v39) |
| 2 | Avalon Valley '85 🌀 (English valley: hedgerow patchwork, a hill with a stone tower, cottages, sheep, a stone circle, a stream; rainy) | Crowd control and safety: why size matters → grow the crowd field to 140 tiles → front barrier → security → medic → Front of House → second stage → book a third genre → rain arrives (Oma triggers it): wooden floor or a tent → run the day |
| 3 | Airfield Rave '92 ✈️ (abandoned military airfield: runway as a ready-made asphalt path, arched hangars, control tower, old jets, fuel tanks, barbed-wire fence) | The show: why production matters → 3 lights → gear levels (Oma unlocks all gear here) → lasers/pyro → stage design → tent → wait for night → crowd moment → photo mode |
| 4 | Harbour Docks '05 🚢 (container port: sea, quay, cargo ship, gantry cranes, container stacks, warehouses, lighthouse; camping meadow) | Money: finances panel → ticket price → why sponsors → sign a sponsor → place a sponsor item → merch stand → 20 pitches + shower → glamping unit → run a profitable day |
| 5 | Moon Base 2069 🌙 (under an air dome: grey regolith, craters, glass domes, rockets, solar farm, rover, the Earth in the sky, no birds) | Going big: why bigger is better (the growth loop) → backstage + VIP zones → full artist village → backstage entrance → gate upgrade → headliner auction (Oma calls one in) → social buzz → stats after a full day → graduation, then the campaign |

- All five maps can also be picked in **Sandbox** (not in the campaign).
- Real festival names aren't used (trademarks); the maps are "inspired by" their era.

## v41 — Menu fine-tuning, roads and backdrop fixes
**Menus**
- 🔍 Find: search every buildable item (dock button, 🔍 in the tray, or the "/" key).
- ⭐ & recent row in every build tab (last 8 used plus favourites). Right-click or long-press an item to favourite it. Saved in PREF.recent / PREF.fav.
- 🚧 Zones merged into 🏞️ Terrain (Terrain → Zones). The dock is one button shorter.
- Locked items are sorted to the end of each tab.
- Hover info cards on build items: cost, upkeep, size, what it sells, scenery, and what it needs (path in front, rating, sponsor).
- Clickable top bar: cash → finances, crowd → crowd overview (needs, genres, ages, campers/VIP/press, top thoughts), rating → rating breakdown (happiness, base, litter, dirty toilets, buzz, fence dressing, entrance; stored in S._rp), buzz → social, weather → forecast and climate.
- 👁 View modes (V key, or the 👁 button): happiness, litter, crowd density, zones, mud, with a legend bar.
- 🔔 Inbox: the last 50 messages, with category filters (money, safety, artists, sponsors). Messages with a 📍 move the camera there (crush warnings, rider complaints, gate queue).
- Stage panel tabs: Line-up / Show / Look / Safety. Gate panel tabs: Tickets / Gate / Look. Built with `<!--T:name-->` markers in renderPanel.
- ☰ Menu grouped into Game / Tools / Help.
- Phones: the build tray is a bottom sheet (swipe down to close, bigger tabs); the top bar shows only cash, crowd and rating, with ▾ for the rest.

**Roads and backdrops**
- The main road outside the entrance is no longer endless: it ends in a roundabout at each end (x −72 to N+72; Harbour Docks 8 to N+62, so it stays out of the sea).
- Public roads that leave the map end in a roundabout too (Polder, Avalon, City, Docks, Desert…). Cars now drive a loop: on the right lane, around the roundabout and back (lanePath / pathAt, LIVE.main / LIVE.pub). Ring and Island keep their own traffic.
- Backdrop items keep clear of roundabouts (nearRB in inArrival).
- Harbour Docks: the container ship was rotated 90° (it stuck into the land); now it lies along the quay with a bow and waterline. No more container stacks on the road.
- Avalon Valley: the tor tower sat floating next to the hilltop; it now stands on the top with its base sunk into the hill.
- All 17 maps were checked from three angles.
- **v41b (docks fix):** the west side of Harbour Docks is open sea again (no quay strip there, which had left cranes and trees standing in the water). The container ship is now moored along the north quay next to the container yard, under three gantry cranes that reach over it. The thin edge lines in the water along the map border are gone.

## v42: new stalls, stall styles, terraces, action & stunts (21 November 2026)
**Every food, drink and merch stall has a new model**, and the Infield menu is reorganised: Food · Drinks · Terraces · Merch & shops · Facilities · Sponsors. Old saves keep their stalls (same types, new look).
- Food trucks are rounded retro trucks with windows and a chrome skirt; the coffee cart is a three-wheel tuk-tuk; kiosks get plank cladding, a counter, a menu board and a lit name sign.
- **New food**: Noodle Bar 🍜 (red pagoda hut with lanterns, €800) and BBQ Smokehouse 🍖 (2×2 timber shed with a smoker, barrels and a smoking chimney, €1,800).
- **New drinks**: Tractor Beer Trailer 🚜 (green tractor pulling a beer trailer with taps, €1,600), Container Bar 📦 (shipping container with a roof deck and parasols, €2,200) and Double-decker Bus Bar 🚌 (bar downstairs, open deck upstairs, the fastest bar, €3,800).
- **New shops**: Record Store 💿 (€1,100, €20 a record, with a spinning giant record) and Tattoo Studio 🖋️ (€1,500, €40 a tattoo, once per visitor, red neon sign).

**Stall styles** (in each stall's panel): 🟫 Standard → ✨ Deluxe (+90% of the stall's price) → 🤪 Crazy (+220%).
- Deluxe: LED strip, planters, fairy lights along the awning, flags and a small version of the stall's prop on the roof. +3 happiness per sale, buyers pay up to 12% more, a bit of scenery.
- Crazy: a giant prop on the roof (giant burger, pizza slice, fries, taco, ice-cream cone, beer mug, cocktail with umbrella, coffee cup, orange, T-shirt, noodle bowl with chopsticks, pig, skull…), a neon frame and two flame torches. +7 happiness per sale, buyers pay up to 28% more, more scenery. Buyers comment on the look ("That stall is completely crazy, I love it!").

**Terraces** (Infield → Terraces, or "Add a terrace" in a food/drink stall's panel, which finds a free spot next to the stall that touches a path): Bar Terrace ⛱️ (deck, tables, parasols, €700), Beer Garden 🍻 (long tables, benches, festoon lights, €1,100), Chill Lounge 🛋️ (sand, rug, beanbags, palm, €900). People who buy at a stall within 5 tiles of a terrace get +3 happiness and often go and sit there (+30 energy, +6 happiness). Tired visitors also use them to rest.

**Action & stunts** (🎨 Decor → Action & stunts, inspired by punk/skate and country-motor festivals): Skate Spot 🛼 (quarter pipe, fun box, rail, free), Skate Halfpipe 🛹 (free, under-36s take a turn, animated skaters), Mechanical Bull 🐂 (€5 a go, bucking bull with a rider), Motocross Jump Show 🏍️ (two dirt ramps, riders jumping and backflipping, free to watch), Wall of Death 🌀 (wooden drum, bikes racing round the wall, €6), Monster Truck 🛻 and Car Wreck Tower 🚗 (scenery). All rides now use one shared ride system (any item with a ride value).

## v43: clickable messages and a cleaner phone layout (21 November 2026)
**Clickable messages**: every pop-up message that has something to do with it shows a › and can be clicked (also in the 🔔 inbox):
- Messages about a place (crush at a stage, a fight or a collapsed visitor, a stall that needs a path, an unhappy act's rider) move the camera there and open that building's panel.
- Otherwise the text decides: entrance queue → gate panel, dirty toilets → the dirtiest toilet, sponsors and online posts → Social, acts, headliners, cancellations and riders → Line-up, fights/medics/hiring → Staff, money → Finances, weather → forecast, litter → litter view.

**Phones (screens up to 820 px)**
- One slim top row: cash · crowd · rating (▾ for buzz and weather), pause/play/fast, and ☰. Line-up, Money, Social, Staff, Inbox, View and Sound moved into the ☰ menu (a "Festival" row at the top); a pink dot on ☰ means unread messages. Only the 2 newest messages show.
- Picking an item closes the build menu, and while building everything else hides: only the top stats row and the build bar at the bottom (☰ back to the menu, ✕ stop, rotate, snap, grid, ✓ Place). After placing a single item (stall, toilet, decoration…) the menus come back with the build menu open on the same tab. Paint tools (paths, fields, zones…) stay on until you tap ☰ or ✕.
- Opening a building's panel closes the build menu so they don't overlap.

## v44: traffic and the sky (21 November 2026)
- **Vehicles**: real cars (cabin, windscreen, rear window, wheels, headlights and tail lights), vans, yellow buses with windows, and **trucks** (cab + box trailer in six liveries, 6 wheels). The road outside the entrance runs 11 vehicles, the public road 6.
- **Hot-air balloons** drift around every world (not the Moon): rainbow patchwork, striped, a smiling girl with a flower and sneakers, and a cow (3–4 free balloons per world).
- **Sponsor balloons** (special shapes, appear while the sponsor is signed): Kroket Kings giant kroket with a face, Hopwater beer bottle, GreenLoop cup with straw, VoltUp energy can with a lightning bolt, Glitch phone with a glowing screen and apps, Polderbank piggy bank. In sponsor colours; burners flare now and then, the envelope glows at night.
- **Zeppelin** in the colours of your newest sponsor, circling high above the site, with a lit gondola and a blinking nose light at night.

## v45: new stages and stage upgrades (21 November 2026)
Inspired by Eddie's photos of big rock, pop and country-fun festivals (all names in the game are made up).
**New stages** (🎤 Stages → Stages; they have built-in production, so they start with a better show):
- 🧠 **360° DJ Tower** (4×4, €9,000, acts up to ★★★★): a round deck the crowd stands all around (no "back of the stage" penalty), two ring LED screens with equalisers, four truss legs, a top ring with the stage name and PA on all four sides, and a giant inflatable on top: brain, skull, disco ball (throws light spots at night) or duck (choose in the Look tab). Beams in all directions.
- 🎡 **Circus Stage** (6×4, €16,000): red and white big-top peaks with flags and string lights, striped side wings, a gold-and-red painted arch with a checkered strip, bulbs and the stage name, and a centre LED wall.
- 🌙 **Arch Shell Stage** (7×5, €24,000): a giant curved shell roof with striped wooden ribs along the front edge, two side screens on stands, flown PA and a lamp truss.
- 🏟️ **Mega Stage** (9×5, €45,000, Gear 2): a huge centre LED wall, two IMAG side screens showing the live camera (the performer at the mic, in the genre colour), a white roof with a lit fire-pattern banner showing the stage name and the naming sponsor, a lighting grid with fixtures, 10-box line arrays, road cases, a drum riser and subs, and sky beams at night.

**For every stage (Look tab)**
- **Stage name**: type your own (up to 18 characters); otherwise the first big stage is MAIN STAGE and the others get names like SUNSET STAGE, THE PIT, NOVA STAGE, HANGAR. The name shows on the screens between sets.
- **Naming sponsor**: pick a signed sponsor; it pays every day (€300–€1,130 depending on the stage size), and its name shows on the Mega Stage banner.
- **Screens between sets**: the LED walls cycle through the stage name, WELCOME, RESPECT EACH OTHER, DRINK WATER, LOOK OUT FOR EACH OTHER and HAVE FUN (or sponsor adverts). During a set the new stages show the act's name above the equaliser.

**Gear and extras**
- 🗼 **LED Delay Tower** (🎤 → Sound, Gear 2, €6,500, 2×2): truss tower with a speaker hang, an LED cube showing the act name or messages on all four sides with red light rims, moving heads that sweep the sky, and flame bursts with smoke every few seconds during ★★★★+ acts at night. It counts as a Front of House for a stage up to 16 tiles away.
- 🗼 **Drop Tower** ride (🎨 Decor → Rides & fun, €9,000, €6 a ride): the gondola rises slowly and drops fast; chasing rainbow LEDs at night.
- 🌈 **LED Ferris wheel**: fit LED lights in the Ferris wheel's panel (€4,000) for rainbow light chases at night.
- **Arches** (🎨 Decor → Arches; put them over a path): Tiki Arch (PARADISE), Saloon Arch (SALOON), Circus Arch (CIRCUS, with bulbs that light up at night).

## v46: Dream Stage builder and PA fixes (21 November 2026)
**🏰 Dream Stage (build your own)** — 🎤 Stages → Stages, 10×6, €30,000, Gear 2, any act. Inspired by big themed EDM festival stages. Select it → Look tab → **Open the stage builder** (each change is built at once and costs the price shown):
- **Facade** (€8,000): fairy-tale castle (towers with cone roofs and lit windows), jungle temple (stepped pyramid with plants), crystal dome, giant open book, space station (huge ring), tree of life.
- **Centrepiece on top** (€5,000): none, giant mask, all-seeing eye with rays, crescent moon with stars, ringed planet, phoenix wings, crown.
- **Side wings** (€4,000): none, waterfalls (animated falling water), giant flowers, pillars, LED fins, fantasy trees.
- **Front towers** (€3,000): none, LED towers, flame cannons (flame bursts during sets at night), crystals, obelisks.
- **Screens** (€2,000): centre, wide, or centre + two IMAG camera screens.
- **Colours** (€1,000): royal gold, emerald forest, ice palace, sunset, neon night, ancient stone.
- **Night glow** (€1,500): glowing outlines on the facade.
- 🎲 **Surprise me** (€8,000) picks a random design; 📷 **Show me the stage** moves the camera to it.
- Every piece adds production (show bonus up to +22), on top of the stage's own +10. The stage name is painted on the front of the deck.

**Fixes**
- Stadium PA Tower: the line array now curves forward, away from the truss, and the sub sits in front of it (the truss ran through the speakers).
- Delay Tower: the pole now stands behind the speakers with a bracket, instead of running through them.
- Arch Shell Stage: the flown PA hangs behind the lamp truss instead of through it.

## v47: light design, haze and tent colours (21 November 2026)
**Light settings** — select a Moving Head, Beam Spot, Light Bar, Sky Tracker or Laser (panel: 🎛️ Light settings), or a stage (Show tab: 🎛️ Stage lights, for the stage's own lamps):
- **Colour**: 🎵 Act (follows the genre, as before), 🌈 Rainbow (cycles), 9 swatches (red, amber, yellow, green, cyan, blue, purple, pink, white) or any colour with the colour picker.
- **Beam**: Narrow, Medium, Wide.
- **Gobo** (pattern projected on the floor): Open, Dots, Star, Ring, Breakup (rotating).
- **Effect**: Sweep (as before), Static (fixed beams), Ballyhoo (fast and wide), Chase (beams light up one after the other), Pulse, Strobe.
- Stage panel: **Copy to all lights at this stage** copies the stage's settings to every light linked to it.

**🌫️ Haze Machine** (🎤 → Lasers & pyro, €600): links to the nearest stage. Puffs of haze come out of the machine and soft haze layers hang in front of the stage (tinted by the act's colour); all beams, gobos and lasers of that stage show up brighter (×1.4). Two machines make the haze thicker. The Show tab says whether a stage has haze.

**🎨 Custom-colour tents** (🎤 → Tents → Custom Colours): pick two colours with the colour pickers in the build bar and drag to draw. Painting over an existing tent recolours it for free. Each tent keeps its own colours (saved).

## v48: changeovers, power, permits, promo, sound, poster and challenges (21 November 2026)
**⏱️ Changeovers and stage hands**
- Between two sets on the same stage the crew swaps the backline. Time needed: 14 + 6 × stars minutes (first set of the day: line check only, 8 + 2 × stars); rock/metal +5, techno (DJ) −6. 15 minutes fit in the break; anything longer makes the act start late. The LED wall shows CHANGEOVER with a progress bar and crew rolling cases on stage.
- 🎒 **Stage hands** (Backstage → Crew, €350, €18/hour, black shirts) walk to the stages; changeovers go faster (×1/(1+0.5 × stage hands per active stage)); a loading dock saves another 25%. Example: a ★★★★★ rock act after another act takes 49 min with no crew, 25 min with 2 stage hands.
- Late start ≥10 min: a message (click goes to the stage), its fans in the crowd lose some happiness; ≥20 min for ★★★★+ acts: a negative post online. The Line-up tab shows the changeover times.

**⚡ Power**
- Every site has a 90 kW connection (old saves: enough for what they already had + 15%; tutorial 600 kW, sandbox 300 kW). Use: stages 2 kW per tile, stage gear 1.5 × its production, food/drink stalls 6, rides 10–20, glamping 4, VIP pool 15, artist perks 5, shops 3.
- New **Backstage → Power** tab: Generator (60 kW, €1,500, €120/day), Big Generator (220 kW container, €4,500, €300/day), Grid Connection (400 kW, €12,000, €60/day, quiet). Generators smoke, hum (with sound on) and make visitors right next to them less happy. Cables run over the ground from the nearest generator to stages and big users.
- Not enough power: stages first, then stage gear, then stalls, then the rest. Unpowered stages can't play (⚡ Blackout! message, boos, unhappy fans), unpowered stalls turn people away, unpowered lights stay dark. 👁 View → ⚡ Power colours what has power.

**📜 Permit** (new 📜 button)
- New campaign games start with a Small event permit: max 400 people on site at once, music until 01:00. Medium (€6,000, needs 1 emergency exit): 700 people, until 02:00. Large (€15,000, needs 2 exits): 1,100 people. Old saves, tutorial and sandbox get the Large permit.
- When the site is full the gate stops letting people in (Sold out message). Music after the curfew: €1,000 fine and the police stop all stages. Stages within 4 tiles of the edge of your land playing at 23:00: €250 fine each (neighbours).
- 🚪 **Emergency Exit** (Infield → Facilities, €900) must stand on the edge of your land.

**📣 Promo** (new 📣 button): Marketing campaigns that stack: flyers (€600, +6%, 3 days), social ads (€2,000, +14%, 3 days, buzz), radio (€5,000, +22%, 4 days), motorway billboards (€9,000, +25%, 7 days), TV (€25,000, +50%, 5 days, buzz). **Announce tomorrow's line-up** (free, once a day): +12% visitors tomorrow, buzz and a hype post. **Online pre-sale**: every night people buy tickets for the next day at 85% of the ticket price (share grows with marketing and the announcement), paid at once and guaranteed to come. Marketing and fines show in the finances.

**🔊 Sound** (with sound on): crowd noise that grows with the crowd near the camera, rain, wind, generator hum, a cheer when an act starts, boos at a blackout, screams at the drop tower.

**🖼 Poster & season card** (☰ → Tools): a festival poster in your world's colours with your festival name, headliners big, the rest smaller, stage names and sponsors; and a season card with days, visitors, best day, average rating, profit, stages and the most-played act. Both can be saved as PNG.

**🏆 Challenges** (Sandbox screen): Mud Festival (rain every day, 5 days, score = visitors × rating), Budget Fest (€10,000 start, 5 days, score = money/10 + visitors × 5), Sold-out Sprint (1,000 visitors in one day, faster = more points). Best scores are kept in the browser.

**Health**: saves now carry a version number (48). A 4-day automatic run of the tutorial levels before and after this update gave similar visitor and money numbers (the game logic runs at 0.2–0.7 ms per step). How to play has new sections for changeovers, power, permits, promo and design.

## v49: drone shows (21 November 2026)
**🛸 Drone Show Pad** (🎤 Stages → Lasers & pyro, 2×2, €6,000; not on the camping meadow). At **23:00** the drones take off from the pad and fly a show of about 30 game minutes above it, then land again.
- **Drones**: 100 (€1,000 per show), 200 (€1,500) or 300 (€2,200). More drones = sharper shapes and a bigger effect.
- **Program**: click up to 6 shapes in the order you want: spinning ring, heart (beating), star (turning), smiley (blinks), spinning globe, music note, waving flag, festival name, tonight's headliner (the most famous booked act), sponsor name (first active sponsor), your own text (up to 20 characters, typed in the panel) and THANK YOU. Default: ring → heart → festival name → headliner → star → THANK YOU. Long texts split over two lines.
- **Colours**: rainbow, pink & cyan, white, gold or sponsor colours. Drones twinkle.
- Smooth flights between shapes (they fly from shape to shape), the whole formation always turns to face the camera so text is readable, and it lights up the ground below at night.
- **▶ Preview the show** plays the full program in one minute, any time of day.
- Effect: everyone on site +8 to +13 happiness (more drones = more), thoughts like "Did those drones just write the festival name?!", buzz and a viral post; sponsors are happier (more when their name is in the show). Turn a pad off in its panel. The day report shows "Drone show: flown". Works together with the fireworks at 00:30.

## v50 — Menus reorganised (published 1795303371-2e7d)
- Build dock now has 9 zones: 🎤 Stages (Stages · Tents · Crowd control) · 💡 Show (Lights & video · Sound · Effects · Sky shows · Truss) · 🍔 Food & drink (Food · Drinks · Terraces · Shops · Sponsors) · 🚻 Facilities (Toilets & bins · Comfort · Power · Safety) · ⭐ Backstage · 🏕️ Camping (Campsite · VIP & press · Parking & transport) · 🎡 Fun (Rides · Action & stunts · Arches) · 🎨 Decor · 🏞️ Terrain (incl. zones).
- Bench removed from Crowd control (the item type stays so prebuilt campaign benches still work).
- Mobile: dock is now Inspect · Path · Remove · 🧱 Build. Build opens a 3-column zone grid (+ Move, Find); zone trays have a ‹ back button. Tray is a full-width bottom sheet.
- Tutorial pointers and How to play texts updated; on mobile tutorial highlights point to 🧱 Build / the zone tile.

## v51 — Scaling (published 1795308261-f20b, 22 November 2026)
**Object sizes**
- Visitors, staff and performers are 20% smaller (PSC = 0.8), so stalls, toilets, buses and stages have more believable proportions (a food truck is now about 1.4× a person, a double-decker about 2×). Raised hands, lighters and crowd surfing scale with them.
- When zoomed far out, people are drawn up to 30% bigger again so the crowd stays readable.

**Interface size** (☰ → Settings → Interface size): Auto · Small (85%) · Normal · Large (115%) · Extra large (130%).
- Auto: normal on phones and laptops, 115% from 1800 px wide, 135% from 2400 px (4K/TV).
- If the top bar or dock would no longer fit, the size is lowered automatically until it fits (phones are capped around 104–108%). Camera ⟲ ⟳ buttons hide on screens 821–1420 px wide (Q/E still work).

**Performance**
- People outside the view are not drawn (frustum culling); zoomed in this cuts drawn people by 70–90%.
- Zoomed far out (camera distance 60+), people skip the shadow pass (except on Ultra).
- Measured: the simulation step stays around 1–4 ms with 3,000 visitors on site.

**Bigger festivals**
- Up to 3,000 visitors on site at once (was 1,100).
- Two new permits: Major festival licence (2,000 people, 3 exits, 2 medics, €35,000) and Mega festival licence (3,000 people, music until 02:30, 4 exits, 3 medics, €70,000). Sandbox starts with the Mega licence.
- New gate level: Stadium entrance (11 lanes, about 900 visitors an hour, €70,000).
- **Map size**: Normal 72×72, Large 96×96, Huge 120×120. Pick it in Sandbox or when you start a campaign world. In the campaign a bigger map multiplies the visitor goal and budget (×1.5 Large, ×2 Huge). The map size is saved with the festival; older saves stay 72×72. World layouts, roads and backdrops scale with the map; fog and the camera's max zoom-out scale too.

## v52 — Website and band creator (published 1795313444-b2c4, 22 November 2026)
The artifact link now opens a **website**; the game moved to **play.html** in the same artifact (same saves). Files: index.html (website), play.html (game), img/shot1-4.jpg (title-screen screenshots).

**Website sections**: hero with Play button · the game (4 screenshots, 3 feature blurbs) · how it works (make your band → write your rider → play the festival) · Band creator · Community line-up · Review bands (owner/editors only) · footer. Fonts Anton + Rubik; dusk violet #231a3a, pink #ff3d8b, yellow #ffd23a.

**Band creator** (one band per account; sending again updates it):
- Band name, genre (6 game genres), home town, since, bio (400), up to 6 members (name + role), poster colour + text colour, logo (cropped to 256×256 JPEG).
- Track: any audio file; the page decodes it, the player drags a 30-second window over the waveform, and only that clip is kept (mono 22 kHz WAV with fades, stored as base64 text in the artifact's assets). The full song never leaves the player's computer.
- Rider: up to 2 of the game's 19 backstage wishes (the strip-club wish is left out on the website) + up to 3 fun rider lines shown in the game.
- Rights checkbox required. Live poster preview next to the form. Draft saved in the browser.

**Review** (owner/editors): table of all sent bands with who sent it, rider, Play, stars ★1–5, Add to game / Take out / Delete (click twice; also deletes the uploaded files).

**Data** (artifact db): `bands/{userId}` written by the sender (Contributor or higher) or admins; `lineup/{userId}` = {on, stars, at}, admins only. Assets: Contributors may upload.

**In the game**: every 2 minutes the game reads approved bands and adds them to the artist list (fee = 80% of a normal act with the same stars). Line-up shows the logo, "🎸 Community band · home town", the fun rider lines; their rider replaces the random wishes. When the camera is near their stage with music on, their own 30-second clip loops instead of the generated beat. Title screen has a "🌐 Website & band creator" button.

**Limit**: only signed-in people the page is shared with as Contributor (or Editor) can send bands; Viewers and outside visitors can look but not send. A public band portal for everyone needs real hosting (later, with the PC/Unity version).

## v53 — Festival-style website, LED backdrops, links, EDDSHK PROJECTS (published 1795314742-a1a9, 22 November 2026)
**Website redesigned as a real festival site**: sticky bar with a yellow Play now button (the "tickets" button) · hero night photo of the Dream Stage with huge FESTIVAL ORGANIZER and facts row (open air · 12 worlds · up to 3,000 visitors · free in your browser) · yellow scrolling ticker · pink Line-up poster (Community stage on top with approved player bands, then 3 tiers of example in-game acts) · Stages rail (Main Stage, The Castle, The Circus, Brainwave) · Experience grid (food & drinks, drone shows, rides & stunts, camping) · Festival map (aerial shot + legend) · "Play at Festival Organizer" band application · Community bands wall · Info FAQ · in-game partners strip · footer with the EDDSHK PROJECTS logo. All photos are new renders from the game (img/*.jpg).

**Band creator additions**
- LED wall backdrop: upload an image; the site crops it to 16:9 and turns it into 48 × 27 LED pixels (stored in the band doc as hex). Live LED-panel preview next to the poster. In the game the backdrop fills the stage's LED wall during their set (all stage types), instead of the equaliser.
- Links: SoundCloud, Bandcamp, Spotify, Instagram, YouTube, Website (https only). Shown on the community wall, in the band pop-up and in the game's Line-up.
- Clicking a community band in the line-up opens a pop-up with poster, links, fun rider and Play their track.

**EDDSHK PROJECTS** (Eddie's developer label; slogan "fuck your subscription")
- Open source under the MIT License, © 2026 EDDSHK_PROJECTS (LICENSE.txt in the artifact). Band-creator content (names, logos, backdrops, music, links, rider text) is excluded and stays with the bands; in-game brands and band names are made up.
- Logo (house style, 22 November 2026, version 1795315143-7d03): black-and-white like Eddie's artwork — his EDDSHK glitch wordmark from the link page, melting into long pixel-sorted drips, on a white-to-black split gradient with difference blending (black letters on the white half, white on the black half), grey horizontal smear lines on the left, a few sliced/shifted rows, film grain; P R O J E C T S and FUCK YOUR / SUBSCRIPTION in widely spaced Inter (like the FINALLY / FORMED cover). Files: img/eddshk-projects.jpg (1600×900, website footer) and img/eddshk-projects-mark.png (white on transparent, game title screen). Made with Python/numpy (logo/make.py, seed 93).

## v54 — Large and Huge maps without roads through the site (24 November 2026)
- On Large (96) and Huge (120) maps the public roads inside the map are removed: Dutch Polder, North Sea Beach, Eifel Ring, Ancient City (east road) and Tabernas Desert (the L-shaped road). The festival land now runs to the east edge, and the camping meadow sits on the east side of the land (desert: west side). The main road outside the entrance stays.
- Balearic Island's land on big maps no longer has the old cut-out for the road side.
- Backdrops grow with the map: windmills, villages, farms, houses, rocks, mountains, cows and trees start further out (DXT = 0.75 × (N − 72)), and the Eifel Ring race track around the site scales with the map, so nothing stands on or right next to the bigger land.
- Normal 72×72 maps are unchanged. Saves already started on a Large/Huge map keep their old roads; start a new festival to get the new layout.
- Checked: all 17 worlds at 120×120 from above and from two angles; 72 and 96 compared.

## v55 — Build on water (24 November 2026)
- 🛟 **Pontoon** (🏞️ Terrain → Land & water, €90 per tile): paint a floating wooden deck onto water you own (ponds, canals, lagoons; not the open sea). A pontoon counts as normal land: stages, bars, crowd fields, paths, everything can go on it. It has float barrels and plank sides where it meets the water; no reeds or banks around it. Removing an empty pontoon tile with the bulldozer turns it back into water (remove paths/fields on it first). Saved with the festival, works with undo.
- New 🎡 Fun → **On the water** tab (these go only on water):
  - 🦢 **Swan Pedalos** (3×3, €2,800, €5 a ride): a jetty with a sign and three swan pedal boats paddling around; riders show up in the swans. Needs a path next to it.
  - ⛲ **Water Jet Fountain** (1×1, €900): floating fountain with a jet and spray, lit in changing colours at night.
  - 🏮 **Floating Lanterns** (1×1, €150): three paper lanterns bobbing on the water, glowing at night.
- A floating main stage on a lake is now possible: draw a pontoon, put the stage and crowd field on it, connect it with a path bridge.

- **v55b fix (connections):** bridges over water or lava now slope down at their ends where they meet a path, crowd field or pontoon on land level (no more 26 cm step); a 1-tile bridge between two banks is a low flat gangway. Visitors walk up and down the slope smoothly. Where a pontoon touches land there is a wooden edge beam and mooring posts.

## v56 — A living world: roads, arrival and backdrop (24 November 2026)
**Roads**
- No more roundabouts or dead ends: the road outside the entrance and the public roads through the site run on to the horizon and fade into the haze (cars turn around far out of sight). Harbour Docks: the road ends at a port gate with a barrier.
- Roads now have white edge lines, centre dashes, kerbs, grass verges and street lights; the main road has sidewalks on both sides. Kerbs open for the promenade, the taxi rank, the bus bay, the car park and camping drives and where side roads join.
- Zebra crossing with flashing orange beacons from the promenade across the road. More traffic, spread over the whole road.

**Arrival (every world except the island, which keeps its harbour)**
- Themed welcome arch over the promenade with your festival name: brick gate with a little windmill (Polder), surfboards (Beach), chequered gantry with start lights (Eifel Ring), Roman columns with torches (Ancient City), castle towers (Rhine Valley), hedge arch (Metro Park), mine headframe with winding wheels (Coal Mine), western ranch gate with skull and cacti (Desert), bamboo (Rainforest), snowy chalet beam (Alps), lava-stone tiki gate (Volcano), airlock ring (Moon), rainbow and a hippie van (Summer of '69), stone trilithon (Avalon), hangar truss with a plane (Airfield), stacked containers (Docks).
- Real gate kit by the fence: Wristbands exchange marquee, Lockers, Bag check gazebo with tables, Info kiosk, First aid tent.
- Road side: taxi rank with three taxis, shuttle bus bay with a shelter and SHUTTLE sign. A shuttle bus drives in, stops and drives on every ~45 seconds.
- Life: people walk in from the bus bay, the taxis, along both sidewalks and over the zebra crossing to the queue (more when the queue is long); after 22:00 they walk out again. A balloon seller and a selfie group at the WELCOME letters. Street lights glow at night.
- The lawn colour matches the world (sand, snow, ash…).

**The world around the site**
- Outside car park (right) and camping field (left) across the road, with rope fences, gravel drives and P / CAMPING signs. They fill up with cars and tents as your crowd and campers grow (not on the island or the Moon).
- Railway line in the distance behind the car park (13 worlds) with a station platform named after the world; trains run past (steam train in the Desert, Summer of '69 and Coal Mine; overhead wires in the green worlds).
- Horizon: wind farms with turning blades (Polder, Beach offshore, Eifel Ring, Rhine, Airfield, Avalon), church-spire villages, power line pylons, city skylines (Metro Park all around, Docks, Ancient City, Beach hotels, Airfield), cooling towers with steam (Coal Mine), domes with beacons (Moon).
- Tractors driving in the fields (Polder, Avalon, Summer of '69, Rhine), and a jet with a contrail crossing the sky every minute or so.
- Backdrop fields and dunes keep clear of the road, the outside fields and the railway.
- Checked: all worlds at 72 and the island/desert/polder at 120; frame time about the same as before.

## v57 — Clean roads and a playable car park and camping outside (24 November 2026)
**Render fixes**
- While the world around the site is built, every raised object (trees, houses, rocks, windmills, cows, hedges, fences, dunes…) that would stand on a road, the railway, the outside fields or the arrival plaza is left out; big hills are only dropped if their centre is on it. Field patchwork and desert dunes keep clear of them too. Windmill sails follow their windmill. The Coal Mine's third headframe moved off the car park.
- Checked all 17 worlds along both ends of the main road, the public roads and the outside fields at 72 and 120.

**Outside car park (🅿️)** — click it in the world, or 🏕️ Camping → "Outside the gate".
- Levels: Small 150 cars (start) → Car park 400 (€6,000) → Big 900 (€15,000) → Mega 1,600 (€32,000). The field grows on screen.
- Brings visitors: +5% / +9% / +14% / +20%, less with a higher fee (fee €0–20 per car, default €5; at €40 the bonus would be gone). When it's full, cars are sent away (message) and the bonus halves the next day; no car park = a warning.
- Income: about 38% of visitors come by car; cars × fee each day (finances line "Parking & camp store").
- Extras: Parking marshals (€800, €120/day, +25% capacity), Shuttle to the gate (€4,000, €150/day, +3% visitors), EV chargers (€3,500, €40/day, +€3 per car). Upkeep €30/day per level.

**Outside camping (⛺)**
- Levels: Small field 120 tents (start) → 300 (€5,000) → 700 (€14,000) → Mega 1,500 (€30,000).
- Weekend-ticket campers who don't fit on your own pitches now camp here (it also works with no pitches at all). They walk out through the main gate at night and back in the morning; the tents fill the field.
- Facilities: Toilet blocks (€2,500; without them campers wake up grumpy), Shower containers (€3,000; campers come back fresh), Camp store (€2,000; €4 per camper per day), Fire pits & chill area (€1,500; +4 happiness each morning), Light towers (€1,200). Each has daily upkeep; field upkeep €40/day per level. All facilities appear on the field.
- Messages about the car park or camping field open their panel when clicked.

## v58 — Zone the land across the road (24 November 2026)
- The land across the road from the entrance is now a zone grid (120 × 28 tiles on a 72 map, scaled with the map size). Paint it with the normal zone tools in 🏞️ Terrain → Zones, with Area, Line or Brush and undo:
  - 🅿️ **Parking zone (outside)** €4/tile: cars park in rows of two with an aisle (about one car per 3 tiles). The fence, a gravel drive from the road (the kerb opens there) and a P sign follow the shape you paint.
  - ⛺ **Camping zone (outside)** €3/tile: one tent per 2×2 tiles; campers who don't fit on your own pitches sleep here.
  - 🧹 **Clear outside zone** (free).
  - These zones only go across the road; the backdrop keeps the whole strip clear. While a zone tool is active the grid shows, with parking in blue and camping in green.
- Capacity comes from what you paint (no more size levels). Car park visitor bonus = cars/7000, up to +22%, less with a higher fee. Upkeep €0.40 per zoned tile per day plus extras/facilities.
- Panels (click a field, or 🏕️ Camping → Outside the gate) show tiles and capacity, the parking fee, extras (marshals +25% cars, shuttle, EV chargers) and camping facilities (toilets, showers, store, fire pits, light towers). Facilities stand on the first tent spots near the road (each takes 2 tent spots). "Paint parking/camping zone" buttons pick the tool and move the camera there.
- Existing games get the old fields painted as zones automatically.

## v59 — Build on the outside camping field
- The real campsite items can now be placed on the ⛺ outside camping zone across the road: Toilet Block, Toilets, Showers, Camp Store, Water Point, Fire Pit, Patio Heater, Bin, Lamp Post, Festoon Lights, Torch, Picnic table, Bench, Hammock, Beanbags.
- The 🅿️ car park takes bins, lamp posts, festoon lights, torches, toilets and water points.
- Placed items are stored in `S.oob` (outside the tile map). `canPlace` routes to `ogCanPlace` when the footprint is in the outside grid; the whole footprint must be one zone type and free. `addOut` places, the bulldozer removes with a 40% refund, and items are saved with S.
- Rendering: static geometry goes in the outside mesh (`geoAt` in bkOutside); the dynamic loop also covers S.oob, so fire pits flicker and lights glow at night.
- Gameplay: each item serves a number of campers (`OC_SERV`): toilet 12, toilet block 45, shower 35, water 80, store 300, fire pit 25, heater 15, lamp 30, festoon 40. `ocCov()` gives coverage per need and drives the morning effects (hygiene, toilet queue, chill bonus, thirst, lights). Store income is €4 × campers × coverage. Item upkeep is added to the daily outside upkeep.
- Tents keep a 1-tile margin around items, so each item takes some tent spots.
- The camping panel replaced the "buy facility" buttons with a needs checklist (serves X, % covered) and "place" buttons that select the tool and fly the camera across the road. Facilities bought in v58 saves still count.
- Test: t180.py (placing, overlap and stage refused, coverage, bulldoze, save/load).

- **v59b (glamping & scenery outside):** the outside camping zone also takes the glamping units (Luxury Bell Tent, Glamping Tipi, Safari Lodge, Treehouse, Bungalow), the VIP Champagne Bar and scenery (Tipi, Bell Tent, Yurt, Gazebo, Fairy-light Tree, Paper Lanterns, Hay Bales, Flower Bed, Bush, Birch, Palm). Outside glamping beds rent for €55 a night; the beds filled = beds × (visitors/600, 25–100%) × rating factor, added to "Parking & camp store". Rented units light up at night (b.occ). New "✨ Glamping & scenery" section in the camping panel with place buttons and beds rented last night. Test: t182.py.

## v60 — Walking routes and road crossings (25 November 2026)
Step 1 of turning the road into gameplay (walking routes + crossings). Planned next: real traffic (visitor cars, taxis, band tour buses and supply trucks driving to real destinations), jams with effects on visitors, bands and stock, a service road to the backstage entrance, marshals/police and delivery time windows, and a road closure permit.
- New tab 🏞️ Terrain → **Road & walking**:
  - 🚶 **Footpath (outside)** €6/tile: a zone you paint on the land across the road (zone 8), from the car park and camping field to the road. It is drawn as pavers, connects to the sidewalk, and the rope fence opens where a path touches a field.
  - 🦓 **Zebra crossing** €800 (takes about 1,500 people a day), 🚦 **Traffic lights** €3,000 (about 3,200; red/amber/green and walk/don't-walk lights cycle every 18 s), 🌉 **Footbridge** €9,000 (no limit; deck at 2.4 m with stairs along the road, blue railings and a WELCOME banner). Click on the main road to place one; ❌ Remove crossing refunds 50%. Rules: at least 5 tiles apart, not on a car drive; footbridges also need room for their stairs (not within 9 of the gate, the taxi rank or the bus bay). Using 🚦 Traffic lights near the entrance upgrades the existing zebra crossing there. Upkeep: €5 zebra, €20 lights, €30 bridge a day. Stored in S.cross and S.gateXing.
- **Routes** (ogRoute): from each field over the footpaths to the road, along the sidewalk to the first crossing walkers meet, across, and to the gate. The panels for the car park and camping field show the route (crossing, walking distance in metres) and how many people used that crossing yesterday, with buttons to paint paths and place crossings.
- **Walkers**: arriving drivers (10:00–18:20) and leaving drivers (after 22:00) walk the route, including up and over the footbridge; outside campers walk it in the morning and at night. Without a route, people jaywalk straight across the road.
- **Settings → Road traffic**: Off / Light (default) / Realistic (S.traffic, remembered in PREF).
  - No footpath from the car park: the car-park visitor bonus is ×0.88 (Light) or ×0.75 (Realistic); arriving drivers lose 3 or 5 happiness. Campers without a path lose 2 or 4 each morning. More than 30 jaywalkers a day gives a warning; on Realistic there is a chance of an accident (reputation −15).
  - Load per crossing each day = cars × 2.3 + outside campers on their route + 25% of visitors at the entrance crossing. If a crossing is too busy, people walk on to the next crossing that has room. Still over the limit (×1.6 on Light, ×1.0 on Realistic) = jammed: message, car-park bonus ×0.92 or ×0.8 next day, "Waited ages at the crossing" thoughts.
  - Walks over 90 m cost a little happiness; the footbridge sometimes gives "Great view" +1.
- Cars don't stop at the lights yet; that comes with the traffic step.
- Test: t190.py.

## v61 — One place for everything camping and outside (25 November 2026)
Before this there were three ways to do the same thing (menus, the panels' place buttons, Terrain → Zones). Now each action has one home:
- 🏕️ **Camping** menu, 4 tabs:
  - **Fields & paths**: Pitches (inside), ⛺ Camping zone, 🅿️ Parking zone, 🚶 Footpath, 🧹 Clear (across the road). The old inside Car park tool only shows in worlds without land across the road.
  - **Facilities**: showers, toilet block, toilets, camp store, water, fire pit, heater, bin, lamp post, festoon.
  - **Glamping & VIP**: glamping units, VIP pool, champagne bar, press tent.
  - **Road & transport**: zebra crossing, traffic lights, footbridge, remove crossing, shuttle stop. Across-the-road tools are hidden on the island and the Moon.
  - A status strip at the top: "Across the road: ⛺ tents used/room · 🚶 ✓ / no path | 🅿️ cars · 🚶 …". Clicking it opens that field's panel.
- 🏞️ **Terrain → Zones** now only has the festival zones (festival, backstage, VIP/press, camping). The Road & walking tab is gone (moved to Camping).
- **Same items everywhere**: everything from Camping → Facilities and Glamping, plus 🎨 Decor (nature, rocks, chill-out, lights, art) can be built inside or on the camping zone across the road (outItems(), built from the menus). Car park: bins, toilets, water, lights and trees.
- **Panels are status screens**: route, capacity, % of campers covered per need, beds rented, crossing load. They have shortcut buttons (🏕️ Build facilities, ✨ Build glamping, 🎨 Decorate, 🚦 Crossings, 🚶 Paint footpath) that open the right menu tab and fly the camera across the road (openBuild), instead of their own lists of items.
- Messages point to 🏕️ Camping → Fields & paths / Road & transport.
- Test: t195.py.

## v62 — Map overhaul phase 1: the engine (25 November 2026)
Plan (agreed 25 November): every map gets its own site shape, a landmark you can use, hills, its own ground and its own rule, in 3 phases: 1 engine, 2 the 7 green maps (Polder, Eifel Ring, Rhine, Metro Park, Summer of '69, Avalon, Docks), 3 the other 10. The per-map table is in the chat of 25 November: Polder ditches/dike/windmill bar; Beach strip/dunes/pavilion; Ring infield/grandstand; City ruins/amphitheatre stage; Rhine river+island/vineyard terraces/castle VIP; Park paths+lake/bandstand; Mine terraces+slag heaps/indoor mine hall stage; Island cliffs/coves; Desert canyon+oasis/western town stage; Jungle clearing/temple stage; Alps plateaus/ski lift+chalet; Volcano lava/crater viewpoint; Moon domes/dome hall; Summer of '69 slope/barn; Avalon valley+tor/stone circle stage; Airfield runway/hangars as tents; Docks quay/warehouse club. The gate position will also vary per map (phase 2/3, together with the new layouts).

**Terrain height (engine)**
- Heightmap on the tile corners (S.hv, saved as a string, 0.25 m steps, up to ~17 m). terrainH(x,z) follows the same triangle split as the ground quads; groundY = terrain + path/bridge height, so visitors and staff walk over hills.
- Static ground, paths, fields, fences, cables, tent poles, zone fences and litter are draped over the terrain (drapeMB/drapeUB, normals recomputed for sloped triangles). Buildings stand rigid on the highest corner of their footprint, with a stone foundation where the ground under them isn't level (bBase). Dynamic parts of buildings, performers and stage light cones get the same base; overlays and tent roofs (hub) are draped every frame. Picking (groundAt, building rays) follows the terrain.
- Rules: buildings need ground that varies at most 0.75 m under their footprint; walk-on items and paths/fields can't go on tiles steeper than 1.3 m; ponds only on level ground. Corners next to water, roads, lava, mountains, bridges, pontoons, the map edge and the entrance stay at 0 (terrainFix); prebuilt buildings get level ground.
- New tools in 🏞️ Terrain → Land & water: 📏 Level ground, ⛰️ Raise ground, 🕳️ Lower ground (€25 per tile, 0.5 m steps, drag an area). Not next to buildings, not at the entrance, not on water/roads. Works with undo.
- Higher ground is drawn slightly lighter.
- Demo: Summer of '69 now slopes up to the north (a natural amphitheatre) with a small hill; other maps stay flat until phases 2–3. TERRAIN[world] = generator function; terrainGen applies an edge fade.
- Speed: building the static map on a 120 map takes ~105 ms with terrain vs ~81 ms flat; dynamic per frame unchanged.

**Map rules** (WRULES, shown as a message when a map starts): Polder soft clay (mud ×1.5), Beach sand (no mud), Eifel Ring no neighbours (curfew +1 h), Ancient City heritage (no digging), Rhine more rain (×1.25), Metro Park metro (+10% visitors, curfew −1 h), Mine hard ground (mud ×0.7), Desert heat (thirst ×2, rain ×0.3), Rainforest rain ×1.6, Avalon rain ×1.5, Airfield mud ×0.6, Docks mud ×0.7; Island, Alps, Volcano, Moon and Summer of '69 have a descriptive rule for now. Hooks: mudF, thirst, newWeatherDay (rain/storm weights), curfew check, appeal().

**Landmarks and ground looks (frameworks)**: buildings with b.lm can't be removed or moved (lmGuard); WGROUND[world] can recolour the ground per tile. Both are filled in during phases 2–3.
- Test: t210.py.

## v63 — Hills continue into the world (25 November 2026)
Feedback: hills looked empty from the side; the world around the site has to follow them and be filled.
- The terrain no longer drops to 0 at the map edge: only the south side (entrance, road, fields across the road) stays level (southFade). On the other sides the same terrain function continues outside the map (outH/worldH, capped at 9 m, fading out 70–130 tiles from the map), so the hills run on past the fence.
- The whole backdrop is laid over those hills (drapeWorld): big ground triangles are split adaptively (down to ~2.6 m where there is height) and every vertex is lifted, so farms, fields, hedges, the barn and the peace sign sit on the slopes. Animals, tractors and other world life follow the hills too (drapeOut).
- Filled hills: hillFlora scatters trees (some in pairs), hedgerows, rocks and sheep over the raised land around the site; the big round backdrop hills (bkHill and the local hill helpers) get trees on their slopes (hillTrees, matching the low-poly blob surface).
- Trees and other nature items on a slope sink in a little on the low side instead of getting a stone foundation.
- Cost: only on maps with terrain (now Summer of '69): building the backdrop takes about 0.8 s in the headless test (it happens when the map loads and when you paint zones across the road).
- Test: t211.py.

## Ideas for next versions
Roadmap phase 2: see the roadmap doc. Also your own pixel art or sounds. Possible follow-ups: rideable Ferris wheel and carousel, a second entrance at the campsite, crew camping, a VIP area.
