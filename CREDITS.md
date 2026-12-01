# Dream House — Staging preview

A separate, playable preview of the "real-life" home experience. It **does not touch** `stitch-lilo-app` or `our-little-world`. It reuses three assets copied from `stitch-lilo-app/public/home-v1` (the two resident characters and the concept supercar).

```
cd dream-house-staging
npm install          # first time only
npm run assets       # first time only: downloads the CC0 models/textures/HDRIs (~170 MB)
npm run dev          # http://127.0.0.1:5190
```

### Desktop app (Electron)

```
npm run app        # build, then open the game in its own window (fast GPU path, no background throttling)
npm run app:dev    # open the window on the running dev server (npm run dev) with hot reload
npm run dist:win   # build a portable .exe and an installer into release/
```
F11 fullscreen · F12 dev tools · Ctrl+R reload.

## What's in it

| Room | What works |
|---|---|
| The villa | A real modern two-storey villa ("Modern Coastal Hillside Villa", Visthétique) on a garage level, set into its own raised hill garden with stone retaining walls, forecourt off Maple Street, front steps, back terraces and pool. Ground floor: entrance & floating stairs, open-plan living + kitchen + dining, dance room. Upstairs: master bedroom with dressing room, master bath, gaming room. Walk every level: the U-shaped stairs link garage → ground floor → upstairs, doors swing open as anyone approaches |
| Front garden | Golden-hour arrival on the forecourt, lamp posts, garage door, steps up to the entrance |
| Living room & cinema | Big screen on the villa's TV wall plays **your own movies** (file from this PC or a direct link), ambilight, sit on the L-sofa for cinema mode (lights dim), tower speakers, live fire in the built-in fireplace |
| Kitchen & dining | The villa's island kitchen, induction hob → **Ramen Time cooking contest**, drinks from the tall units, kettle that brews tea with steam, bar stools, dining table with food you can eat |
| Master bath | Real fixtures (freestanding tub, wall-hung toilet, floating vanity with sconces, shower fixture), walk-in rain shower with water particles, steam, glass fogging and mirror fogging; **working mirror reflection** |
| Master bedroom | Upholstered bed — sleep or nap (time skips, sunrise), ceiling fan, bedside lamps, wardrobe in the dressing room (character creator) |
| Gaming room | Console corner (TV with animated menu, velvet sofa) → **Kart Grand Prix**, **Kombat Club**, **Track Day**. Two PC battlestations with **per-key RGB keyboards** (wave / breathe / static / reactive / off), RGB fans, curved monitors; customise keycaps, mouse, RGB colour and wallpaper. Ukulele you can strum |
| Dance room | LED floor, mirror ball, 4 moving-head lights with beams, haze, DJ booth with spinning decks, 4 big speakers whose cones pump to the bass. Built-in house track, or **load your Spotify playlist** |
| Garage | BMW M4 GT3 (start engine, headlights, horn), S 1000 RR, **R1 on a spotlit turntable** → ride it on the track, motorised roller door, workshop; stairs up to the house |
| Entrance & stairs | Foyer by the stone wall with the smart-home tablet, landing upstairs |

**Smart home:** every room has motion sensors (you and the residents trigger them), lights fade on and off by themselves, and doors swing open as anyone approaches. Press **Tab** (or use the hall tablet) to override any room (auto / on / off), dim it, change warmth, set the time of day, or start party mode. **M** shows a live floor plan with smart-light levels and where the residents are.

**Residents:** Lilo and Stitch live their routines (chopping in the kitchen, gaming, dancing, wrenching in the garage). They walk room to room through doors, and you can walk up and talk to them.

**Controls:** WASD walk · Shift run · mouse look (click to capture) · E interact · Tab smart home · M map · T time +1h · F2 graphics (Auto/Ultra/High/Balanced/Performance) · F3 FPS counter · H hide help · Esc close panels / quit games.

**Open world:** walk out of the front door onto Maple Street — Rosewood Park (fountain, deer, Sophia), Old Town and Harbour Quarter shops, Harbour Lofts (walk-in loft), suburbs, the brownstones on Harbour Road. Look at a vehicle and press **E** to get in (M4 Widebody and R1 on the driveway; Porsche 930, Mercedes 190E, M4 GT3 and S 1000 RR at the kerb on Maple Street — positions in `PARKING` at the top of `src/world/drive.ts`): W throttle · S brake/reverse · A/D steer · Space handbrake · L lights · F/E get out.

**Everyday life:** sit on any sofa, armchair, chair, stool or ottoman (E; E/Space/W to stand). Pick up food in the kitchen and dining room (E), eat it bite by bite (click or F), put it down on any surface (G); eaten food restocks after two minutes. R1 paint shop in the garage.

## Engine & rendering

- **Babylon.js 9.38** (same engine and version as `stitch-lilo-app`, so the code can merge back without a rewrite). PBR materials, image-based lighting from HDRIs, ACES tonemapping, bloom, SSAO2, FXAA, film grain, vignette, chromatic aberration, PCF sun shadows, mirror textures, GPU particles, thin instances.
- Each room's lights only shade that room's meshes (`includedOnlyMeshes`), which keeps ~25 dynamic lights fast and stops light leaking through walls.
- House audio is synthesised with WebAudio (party track with analyser-driven lights, shower, footsteps). Vehicles use real engine recordings: every vehicle has its own bank of seamless loops at measured rpm in `public/audio/<vehicle>/`, pitch-shifted and cross-faded by rpm, with throttle-dependent filtering, overrun loops, turbo spool/wastegate (930), lift-off pops (M4s) and gear whine (GT3) — see `src/engineSound.ts`.

## Assets & references (all free to use)

| Source | Licence | Used for |
|---|---|---|
| [Poly Haven models](https://polyhaven.com/models) | CC0 | ~60 furniture and props: chandeliers, sofas, gothic bed, grandfather clock, stove, console, gamepads, tool chest… (1k textures) |
| [Poly Haven textures](https://polyhaven.com/textures) | CC0 | Herringbone parquet, marble, plaster, wood, concrete, asphalt, grass; streets: [asphalt_pit_lane](https://polyhaven.com/a/asphalt_pit_lane) (Dimitrios Savva) road surface, [concrete_pavement_02](https://polyhaven.com/a/concrete_pavement_02) (Charlotte Baglioni) pavements/kerbs, [leafy_grass](https://polyhaven.com/a/leafy_grass) (Charlotte Baglioni) recoloured into the lawn + hedges |
| [Poly Haven HDRIs](https://polyhaven.com/hdris) | CC0 | IBL: `venice_sunset` (golden hour), [`kloofendal_48d_partly_cloudy`](https://polyhaven.com/a/kloofendal_48d_partly_cloudy) (day), [`kloppenheim_02`](https://polyhaven.com/a/kloppenheim_02) (night), `brown_photostudio_02`; visible skies (2k): [`kloofendal_48d_partly_cloudy_puresky`](https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky), [`kloppenheim_06_puresky`](https://polyhaven.com/a/kloppenheim_06_puresky), [`kloppenheim_02_puresky`](https://polyhaven.com/a/kloppenheim_02_puresky) (Greg Zaal, Jarod Guest); IBL day/night HDRIs by Greg Zaal |
| [Khronos glTF Sample Assets](https://github.com/KhronosGroup/glTF-Sample-Assets) | CC-BY 4.0 / CC0 (see each model) | GlamVelvetSofa, SheenChair, ChairDamaskPurplegold, CommercialRefrigerator, CarConcept (supercar, © Darmstadt Graphics Group, CC-BY 4.0) |
| [Quaternius](https://quaternius.com) Animated Men/Women via `stitch-lilo-app` | CC0 | Lilo & Stitch residents + fighters, drivers, rider |
| Blender Foundation — *Big Buck Bunny* | CC-BY 3.0 | Sample film in the cinema |

### Real vehicle and prop models (Sketchfab)

Downloaded as GLB with your Sketchfab account, originals kept in `assets-src/sketchfab/`, optimised copies (2K WebP textures, deduplicated) in `public/models/sketchfab/`. `src/vehicles.ts` rigs them: real length, wheels on hub pivots, front wheels/forks steer, head and brake lights.

| Model | Author | Licence | Used for |
|---|---|---|---|
| [Yamaha R1](https://sketchfab.com/3d-models/yamaha-r1-7b3343ad0c0f4cbe94238c734e1b731a) | ejsnowy | CC BY 4.0 | Garage turntable, Track Day ride |
| [BMW S1000 RR](https://sketchfab.com/3d-models/bmw-s1000-rr-1873aed292d6465694119bd81860a0c2) | VTX_car | CC BY-NC-SA 4.0 | Garage |
| [2025 BMW M4 GT3 EVO (G82)](https://sketchfab.com/3d-models/2025-bmw-m4-gt3-evo-g82-113f83dd87064697a5ec2511d280b9d5) | ddiaz-design | CC BY-NC-SA 4.0 | Garage |
| [BMW M4 Widebody Modified](https://sketchfab.com/3d-models/bmw-m4-widebody-modified-4738e45152e144abac79da2a2b9a4c49) | VTDAT23 | CC BY 4.0 | Driveway, drivable |
| [F1 Helmet Austrian GP 2018](https://sketchfab.com/3d-models/f1-helmet-austrian-gp-2018-4c655f55a60a4600a21a90f47edae638) | VTX_car | CC BY-NC-SA 4.0 | On the R1's seat |
| [Loft 16 interior](https://sketchfab.com/3d-models/loft-16-interior-6fcba30b42d94581b068b448b6da85a2) | dasy444 | Sketchfab Free Standard | City loft |

| [FREE 1975 Porsche 911 (930) Turbo](https://sketchfab.com/3d-models/free-1975-porsche-911-930-turbo-8568d9d14a994b9cae59499f0dbed21e) | lionsharp | CC BY 4.0 | Maple Street, drivable |
| [Mercedes 190E EVO 1982](https://sketchfab.com/3d-models/mercedes-190e-evo-1982-3d-model-free-15e5576f4b724f2db357165caed3492b) | betier | CC BY 4.0 | Maple Street, drivable |
| [Sophia Animated 003](https://sketchfab.com/3d-models/sophia-animated-003-animated-3d-woman-dc448c3be0e74f96a55fb475a13433cf) | renderpeople | CC BY 4.0 | Neighbour by the park fountain |
| [An Animated Cat](https://sketchfab.com/3d-models/an-animated-cat-aec25699660043a29595f9572149d1e8) | Evil_Katz | CC BY 4.0 | By the fireplace |
| [Golden Retriever Dog](https://sketchfab.com/3d-models/golden-retriever-dog-996d7f56b3e64a4cbeca0434b5811632) | trisams_ | CC BY 4.0 | Front garden |
| [Realistic Animated Doe](https://sketchfab.com/3d-models/realistic-animated-doe-3d-model-b6172618aa304473a4cf7b9246c0a218) | WildMesh_3D | CC BY 4.0 | Deer herd in Rosewood Park |
| [Realistic chicago buildings](https://sketchfab.com/3d-models/realistic-chicago-buildings-c4a3993ef1e84e6d9d5a15c78da88aae) | 99.Miles | CC BY 4.0 | North skyline |
| [London, Kinnaird House](https://sketchfab.com/3d-models/free-london-kinnaird-house-ff13d8c9407f4796886a689a758dc862) | 99.Miles | CC BY 4.0 | Harbour Road |
| [Low Poly classical New York City homes](https://sketchfab.com/3d-models/low-poly-classical-new-york-city-homes-449d873dcca0409bb73b6b801ff36bed) | 99.Miles | CC BY 4.0 | Harbour Road brownstones |
| [Vintage lamp post](https://sketchfab.com/3d-models/vintage-lamp-post-56f6dcb3865144cd84e049ca6a736fae) | dasmodal | CC BY 4.0 | Driveway gate + front steps |
| [Modern Coastal Hillside Villa](https://sketchfab.com/3d-models/modern-coastal-hillside-villa-7aa1124e2f0a4013a16f61404deb8259) | Visthétique (visthetique) | CC BY 4.0 | **The house**: two-storey villa over a garage level, its hill garden, terraces, pool, kitchen, L-sofa, dining set, stairs (vegetation, Porsche and outdoor sink removed; split into rooms at load) |
| [Modern Bathroom](https://sketchfab.com/3d-models/modern-bathroom-9ba7e0a094694335bd8f4656611c0676) | dylanheyes | CC BY 4.0 | Master bath: freestanding tub, wall-hung toilet, vanity + sconces, shower fixture, bath mat |
| [Modern Kitchen](https://sketchfab.com/3d-models/modern-kitchen-9843a830b96142a9a53f45f25304d93c) | dylanheyes | CC BY 4.0 | Induction hob in the villa kitchen (Ramen Time) |
| [Soho bed](https://sketchfab.com/3d-models/soho-bed-3d-model-97e361e8beda4112ac5b1b5bcd388cdf) | bertosalotti | CC BY 4.0 | Master bedroom |
| [Modern Wooden Wardrobe](https://sketchfab.com/3d-models/modern-wooden-wardrobe-aff452c30e724283ae2c4f17297e0ef7) | M4nt1core | CC BY 4.0 | Dressing room (character creator) |
| [Monstera Deliciosa Potted Mid-Century plant](https://sketchfab.com/3d-models/monstera-deliciosa-potted-mid-century-plant-1ab9bf841df04c07b1819be596327629) | ChubbyPanda | CC BY 4.0 | Dining, bedroom, foyer |
| [[FREE] Pothos Potted Plant - Money Plant](https://sketchfab.com/3d-models/free-pothos-potted-plant-money-plant-e9832f38484f4f85b3f9081b51fa3799) | AllQuad | CC BY 4.0 | Bath, gaming room, living, landing |
| [Towel](https://sketchfab.com/3d-models/towel-d33491d3eaf845a78028afa842bf9970) | maestronoov | CC BY 4.0 | Master bath |
| [Vintage Living Room Furniture Pack](https://sketchfab.com/3d-models/vintage-living-room-furniture-pack-game-1c30b758a8624600818547d4634b47ad) | RenendStudio | CC BY 4.0 | (downloaded, not placed yet) |

### Other assets

- **Characters & animations:** [Universal Base Characters](https://quaternius.itch.io/universal-base-characters), [Universal Animation Library](https://quaternius.itch.io/universal-animation-library) and [Library 2](https://quaternius.itch.io/universal-animation-library-2) by Quaternius — CC0. Source zips in `assets-src/quaternius/`, game files in `public/people/`.
- **Food:** Poly Haven CC0 models (apple, pear, bananas, kiwi, avocado, lime, croissant, burger buns, carrot cake, strawberry chocolate cake).
- **Motorcycle engine sound:** real recordings from Freesound, all CC0 — [Kawasaki ZX-6R start](https://freesound.org/people/Sclolex/sounds/211668/) (Sclolex), [S1000R road test](https://freesound.org/people/Joe.L85/sounds/578059/) (Joe.L85), [Kawasaki Ninja burnout](https://freesound.org/people/Hurry_Joe33/sounds/428191/) (Hurry_Joe33), [Sportsbike flyby](https://freesound.org/people/richwise/sounds/361403/) (richwise). Cut into rpm loops in `public/audio/bike/` (`src/engineSound.ts`). The S 1000 RR bank (`public/audio/s1000rr/`) is cut from the same S1000R road test.
- **Car engine sounds** (loops pitch-flattened and cut into `public/audio/<car>/`; raw clips in `assets-src/audio/`):
  - Porsche 930: ["vehicle car porsche 911 revving engine motor boxer"](https://freesound.org/people/jerry.berumen/sounds/772802/) by jerry.berumen — CC BY 4.0 (idle, revs, start-up); ["porsche_911.wav"](https://freesound.org/people/mharo/sounds/55727/) by mharo — CC0 (street pull). Turbo whistle/wastegate synthesised.
  - Mercedes 190E: ["Mercedes-Benz 190E – engine and exhaust sound"](https://commons.wikimedia.org/wiki/File:Mercedes-Benz_190E_-_engine_and_exhaust_sound_(YouTube_hqtXFWBBU64).opus) by Luciano's Classics (YouTube), Wikimedia Commons — CC BY 3.0 (idle, low revs, start-up); ["Interior Rally Racing Car"](https://freesound.org/people/efksound/sounds/193679/) by efksound — CC BY 3.0 (inline-four top end).
  - BMW M4 Widebody: ["BMW M3 (G80) Competition with Fi Exhaust – engine and exhaust sound"](https://commons.wikimedia.org/wiki/File:BMW_M3_(G80)_Competition_with_Fi_Exhaust_-_engine_and_exhaust_sound_(YouTube_qv_a5bJeFPg).opus) by FiExhaust (YouTube), Wikimedia Commons — CC BY 3.0 (S58 idle + pull; also the GT3's start-up); ["BMW M4 Competition – engine and exhaust sound"](https://commons.wikimedia.org/wiki/File:BMW_M4_Competition_-_engine_and_exhaust_sound_(YouTube_cURoZmhp53c).opus) by LA VLOGS (YouTube), Wikimedia Commons — CC BY 3.0 (launch-control pulls); ["AUDIO M4 WAV"](https://freesound.org/people/Andreabarata/sounds/335345/) by Andreabarata — CC0 (cold start).
  - BMW M4 GT3: ["BMWM3_01.wav"](https://freesound.org/people/ikbenraar/sounds/415276/) (BMW M3 racing on an airstrip) by ikbenraar — CC BY 4.0 (idle, pulls, overrun). Straight-cut gear whine synthesised.
  - Pops & crackles (both M4s): ["BACKFIRE.ogg"](https://freesound.org/people/CeebFrack/sounds/105351/) by CeebFrack — CC0; ["car pass by – afterfire crackle"](https://freesound.org/people/klankbeeld/sounds/873008/) by klankbeeld — CC BY 4.0.

The NC (non-commercial) licences are fine for a personal app; they'd need replacing before selling anything. The Ducati Panigale V4R, the Patribikes YZF-R1 and the Flying Witch have downloads disabled by their authors, so they can't be used.

### More realistic humans (next step)

[Quaternius Universal Base Characters](https://quaternius.com/packs/universalbasecharacters.html) plus the [Universal Animation Library](https://quaternius.com/packs/universalanimationlibrary.html) (CC0, glTF, 120+ animations including dances, sitting and fighting) would be a big realism upgrade for the residents and fighters. They're a manual download from itch.io (~120 MB).

## Known limits of this preview

- Spotify: the embed plays full tracks only when you're logged in to Spotify in the same browser. Browsers don't expose Spotify's audio to the page, so with Spotify the lights follow the room's tempo instead of the actual song.
- Movies: the browser must support the codec (MP4 H.264/AAC and WebM are safe; many MKVs aren't).
- Desktop + keyboard/mouse first. Mobile controls aren't in this preview.
