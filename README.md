# BACKROOMS: ENDLESS NIGHTMARE

[![BACKROOMS: ENDLESS NIGHTMARE — a first-person horror game that runs in your browser](assets/cover.jpg)](https://backroomsendless.netlify.app)

**A first-person 3D horror game that runs in your browser — on computers, phones and tablets.**

### ▶️ Play now: **[backroomsendless.netlify.app](https://backroomsendless.netlify.app)**

You were walking down an ordinary hallway when the world slipped. Now there is only the hum of
fluorescent lights, damp carpet and rooms that go on forever. Six endless chapters, nine creatures,
flooded floors, twenty notes, ten tapes and four endings — and nothing to download: textures,
lighting, creature models, voices, the music and **every sound are generated in your browser**
when the game starts.

**Version 1.0** — the first public release.

🤖 This game was developed with AI — see [Made with AI](#-made-with-ai).

> ⚠️ **Version 1.0 is an early release and is not fully stable yet.** You may run into bugs, visual
> glitches, crashes or low frame rates, especially on phones, tablets and older computers. If
> something goes wrong, reload the page: your progress is kept at the last checkpoint. What changed
> in each version is shown in the game itself, under **What's New** in the main menu.

---

## 📚 Contents

- [✨ Features](#-features)
- [🚀 Getting started](#-getting-started)
  - [Requirements](#requirements)
  - [First launch](#first-launch)
  - [Main menu](#main-menu)
  - [Starting a game](#starting-a-game)
- [🎮 Controls](#-controls)
  - [Keyboard and mouse](#keyboard-and-mouse)
  - [Touch controls (phones and tablets)](#touch-controls-phones-and-tablets)
- [🚪 The six chapters](#-the-six-chapters)
- [🔦 Surviving](#-surviving)
  - [The screen (HUD)](#the-screen-hud)
  - [Flashlight](#flashlight)
  - [Stamina, running and jumping](#stamina-running-and-jumping)
  - [Sanity and hallucinations](#sanity-and-hallucinations)
  - [Hiding](#hiding)
  - [Swimming and diving](#swimming-and-diving)
  - [Camcorder and night vision](#camcorder-and-night-vision)
  - [Map, compass and path guide](#map-compass-and-path-guide)
  - [Notes, tapes and the radio](#notes-tapes-and-the-radio)
  - [Supplies](#supplies)
  - [Pause, photo mode, death and checkpoints](#pause-photo-mode-death-and-checkpoints)
- [👻 Creatures (spoilers)](#-creatures-spoilers)
- [🎬 Endings (spoilers)](#-endings-spoilers)
- [🏆 Achievements, statistics and the Bestiary](#-achievements-statistics-and-the-bestiary)
- [🔧 Settings](#-settings)
- [💾 Saving your progress](#-saving-your-progress)
- [📱 Phones and tablets](#-phones-and-tablets)
- [📜 What's New (changelog)](#-whats-new-changelog)
- [🌐 Publishing your own copy](#-publishing-your-own-copy)
- [📁 Project structure](#-project-structure)
- [🧩 Technical notes](#-technical-notes)
- [🩺 Troubleshooting](#-troubleshooting)
- [🤖 Made with AI](#-made-with-ai)
- [📄 License](#-license)

---

## ✨ Features

- **Six endless, seed-generated chapters** that look and play nothing alike: **The Backrooms**,
  **Dreampools**, **Eternal Suburbia**, **Playrooms**, **Liminal Hotel** and **Dead Mall**. Finish a
  chapter to unlock the next one. Each has its own layout, props, creatures, lighting, ambience and
  music.
- **Several floors** in most chapters: terraces and galleries above the Dreampools, a mezzanine and
  a flooded service floor in the hotel, a two-storey mall with escalators, storm cellars under the
  suburb, raised play decks and crawl tunnels in the Playrooms, and a darker level below the
  Backrooms.
- **Water in every chapter:** pools, flooded rooms and corridors, backyard pools and a splash zone.
  Wade, float, dive, hold your breath, climb out at the edge — and ride the old water slides.
- **Nine creatures** with their own senses and rules, a **sanity** system with hallucinations, a
  **camcorder** that shows the truth, an emergency **radio**, chalk, glowsticks and an automatic
  **map** that knows which floor is above or below you.
- **A flashlight you can see in your hand**, with a soft, wide beam that also lights the sides of the
  room and light shafts drifting through the dusty air.
- **A hand-held walk**: the view dips, sways and jolts with every step, more so when you run.
- **Footsteps for every floor** — carpet, tile, stone, concrete, wood, grass, foam mats, metal and
  ball pits — with heel and toe, scuffing soles, rustling clothes and the gear in your pockets.
  Creatures that hunt by sound hear the difference.
- **Supplies** worth searching for: batteries, almond water, chalk, glowsticks, first-aid kits,
  energy drinks, keepsakes and abandoned bags.
- **20 notes, 10 subtitled audio tapes, radio broadcasts, 4 endings, 29 achievements**, detailed
  statistics, best times and a **Bestiary** that fills as you document entities on camera.
- **A VHS mode** that records the picture onto a simulated videotape and plays it back: soft detail,
  bleeding colour, tape noise, wobble, a rolling tracking band and head-switching noise.
- **Graphics:** floor and ceiling lightmaps, soft contact-hardening flashlight shadows, volumetric
  light, parallax surfaces, planar reflections, deep water with ripples and caustics, an underwater
  view, ambient occlusion (GTAO), eye adaptation, bloom, film grain, motion blur and MSAA/SMAA
  anti-aliasing.
- **Sound:** 3D positional audio (HRTF), sounds muffled behind walls, a reverb for each chapter and a
  procedural horror score that swells with danger and chases.
- **Easy / Normal / Nightmare** difficulty, **One Life** mode, shareable **map seeds**, automatic
  **checkpoints** and an optional **path guide**.
- **Photo mode**, **save export / import**, a **photosensitivity mode** and **touch controls** for
  phones and tablets.

---

## 🚀 Getting started

Open **[backroomsendless.netlify.app](https://backroomsendless.netlify.app)**, wait for the game to
prepare its textures and sounds, then click (or tap) to start.

The first start takes a little longer, because every texture and sound is generated in your browser.
They are kept in the browser afterwards, so later starts take only a moment.

### Requirements

- A computer with a keyboard and mouse, or a **phone or tablet** (touch controls, played in
  landscape).
- An up-to-date browser: **Chrome / Edge 96+** or **Firefox 114+** (recommended), or
  **Safari 16.4+**. The game needs WebGL 2, JavaScript modules and module Web Workers.
- Hardware acceleration turned on in the browser.
- 🎧 **Headphones** are strongly recommended: 3D positional sound is the best way to locate the
  creatures.
- The game is demanding. A dedicated graphics card helps on computers; on phones a recent device is
  recommended (phones start at a 50% resolution scale).

### First launch

The first time you open the game, a **welcome screen** introduces the place, gives a few survival
tips and explains that version 1.0 is an early release.

**What's New** opens the in-game changelog; **Enter the Backrooms** takes you to the main menu. The
welcome screen appears only once. When the game is updated to a new version, the changelog opens by
itself the next time you start, so you can see what changed.

### Main menu

| Menu entry | What it does |
|---|---|
| **Start Game** | Starts a new run from the first chapter (you can pick any unlocked chapter on the next screen). |
| **Continue** | Loads your last checkpoint. The line below it shows the chapter, the difficulty and when it was saved. |
| **Select Chapter** | Starts a new run from any chapter you have unlocked. |
| **Achievements & Statistics** | Achievements, statistics, best times, tapes, endings and the Bestiary. |
| **Graphics Settings**, **Audio Settings**, **Controls** | See [Settings](#-settings). |
| **Save Data** | Export or import your progress and manage the generated game data. |
| **Full Screen** | Phones and tablets only (on a computer, use the browser's full screen: **F11**). |
| **Quit Game** | Asks for confirmation, then leaves the game. |
| **v1.0 · What's New** | The version number at the bottom opens the changelog. |

The menu runs over a slowly drifting view of the Backrooms, with a VHS overlay (scanlines and a
PLAY indicator) when VHS mode is on.

### Starting a game

On the **Start Game** or **Select Chapter** screen you choose:

- **Chapter** — only the first chapter is open at the start; finishing a chapter unlocks the next one
  for good, and the transition screen tells you when a new chapter opens. Locked chapters are greyed
  out and show which chapter to finish first. To open every chapter at once, turn on
  *Controls → Unlock All Chapters*. Each card shows a snapshot of your last visit once you have played
  it.
- **Difficulty**
  - **Easy** — creatures are rarer and slower, batteries last longer, sanity drains slowly, and you do
    not die when your sanity reaches zero.
  - **Normal** — the intended experience.
  - **Nightmare** — more frequent, faster creatures with sharper senses, and fewer items. The first
    contact is fatal.
- **One Life** — death ends the run: the checkpoint is deleted and only **New Run** remains.
- **Seed (map code)** — the same seed generates the same maps, so you can share it with a friend.
  Leave it empty for a random one. The pause screen shows the seed of the current run.

Every chapter starts with a title card. Click (or tap) to begin.

---

## 🎮 Controls

### Keyboard and mouse

| Key | Action |
|---|---|
| **W A S D** | Move |
| **Mouse** | Look around |
| **Shift** | Run (uses stamina and makes noise; lasts much longer while something is chasing you) |
| **Space** | Jump (uses extra stamina; the landing can be heard; impossible while exhausted). In water: swim up |
| **Ctrl / C** | Crouch (slow and quiet; crawl through low gaps and tunnels). In water: dive |
| **E** | Interact: doors, items, lockers and wardrobes, phones, radios, slides. **Hold** it for music boxes and to step into the fountain |
| **F** | Flashlight on / off |
| **R** | Change the battery |
| **Q** | Drink almond water (health, stamina, sanity) |
| **H** | Use a first-aid kit (+40 health) |
| **Z** | Drink an energy drink (full stamina, and running tires you far less for 20 seconds) |
| **G** | Draw a chalk arrow on a wall or a mark on the floor |
| **X** | Throw a glowstick (a safe island of light in the dark) |
| **V** | Raise / lower the camcorder |
| **N** | Night vision (camcorder raised; drains the flashlight battery) |
| **Mouse wheel** | Camcorder zoom, map scale |
| **T** | Radio on / off |
| **M** | Map |
| **K** | Stop the playing tape / replay the last tape |
| **Right mouse button** | Hold your breath |
| **Tab** | Show the objective |
| **P** | Photo mode |
| **ESC** | Pause |

Keys are read by their **physical position**. On an AZERTY keyboard use **Z Q S D** to move, **A**
to drink and the **comma** key for the map.

> **Full screen:** press **F11** (**Fn + F11** on some laptops, **Ctrl + Cmd + F** on a Mac); press
> it again to leave. **Ctrl + W** closes the browser tab, so crouch with **C** to be safe — while
> you have saved progress, the game asks before the tab is closed.
>
> **Pause:** ESC pauses the game and opens the menu; ESC again closes the menu. Then click or press
> any key to take control of the mouse again (browsers do not allow ESC itself to do that).

### Touch controls (phones and tablets)

Phones and tablets without a mouse or trackpad get touch controls automatically. Hold the device
sideways.

| Control | Action |
|---|---|
| **Left half of the screen** | Drag to move (push further to walk faster) |
| **Right half of the screen** | Drag to look around |
| **USE** | Interact. **Hold** it for music boxes and to step into the fountain |
| **RUN** | Run on / off (stops when you stop moving or run out of stamina) |
| **JUMP** | Jump. In water: hold to swim up |
| **CROUCH** | Crouch on / off. In water: hold to dive |
| **LIGHT** | Flashlight on / off |
| **BREATH** | Hold your breath (hold) |
| **Item strip** (top) | Tap an item to use it: battery, almond water, first-aid kit, energy drink, chalk, glowstick |
| **CAM** / **NV** | Camcorder / night vision (NV appears while the camera is raised) |
| **− / +** | Camera or map zoom (shown while the camera is raised or the map is open) |
| **MAP**, **RADIO**, **TAPE** | Map, radio, stop the playing tape |
| **Top-left corner** | Tap to show the objective |
| **❚❚** or the back gesture | Pause |

See [Phones and tablets](#-phones-and-tablets) for more tips.

---

## 🚪 The six chapters

Every chapter is endless and generated from the seed: the further you walk, the more of it is built
around you. The first chapter is open from the start; finishing a chapter unlocks the next one (or
turn on *Controls → Unlock All Chapters*).

### 🟨 1. The Backrooms — Endless Yellow Rooms

Damp carpet, buzzing fluorescent lights, office clutter, server racks, missing ceiling tiles with
dangling, sparking cables, half-flooded rooms a step down, and stairs to a darker concrete level
below. Rolling blackouts plunge whole areas into darkness.
**Goal:** follow the deep hum of the maintenance door to the exit.

### 🏊 2. Dreampools — Warm Water, White Tile

A pool complex on several floors: tiled halls, terraces and galleries joined by stairs, pools of
every depth, water slides you can ride, a sauna, crawl-through gaps and a flooded basement.
**Goal:** swim down to the glowing drain at the bottom of the deep pool and open it.

### 🏡 3. Eternal Suburbia — The Street That Never Ends

A night street of identical houses with yards, fences, cars and sodium streetlights. You can walk
into the houses, swim in backyard pools and climb down into storm cellars.
**Goal:** find the one house with its lights on and answer the ringing phone.

### 🧸 4. Playrooms — After Closing Time

Ball pits, play towers with raised decks and slides, crawl tunnels, padded rooms, giant blocks, a
splash zone with mushroom fountains, party tables, nap rooms, an arcade — and dolls that move when you
look away.
**Goal:** wind down the three music boxes, then leave through the staff door.

### 🏨 5. Liminal Hotel — Check-in Is Forever

Red corridors of identical rooms, a grand lobby with a mezzanine, chandeliers and a piano, an indoor
pool and a flooded service floor below.
**Goal:** collect your room key from the front desk and take the freight elevator.

### 🛒 6. Dead Mall — Attention, Shoppers

Two floors of open, shuttered and looted stores joined by escalators, a food court, a fountain under
the skylights and flooded lower corridors.
**Goal:** choose one of four exits — each leads to a different [ending](#-endings-spoilers).

---

## 🔦 Surviving

### The screen (HUD)

The game screen is styled like a found videotape:

- **Top left** — your current objective (press **Tab** to show it again).
- **Top centre** — the compass strip. It shakes when creatures are near and when your sanity is low.
- **Top right** — the VHS **PLAY** indicator and the tape counter (in VHS mode).
- **Bottom left** — the flashlight battery. The health, sanity, stamina and breath bars appear next
  to it as soon as they are no longer full.
- **Bottom right** — your supplies with their keys: batteries, almond water, chalk, glowsticks,
  first-aid kits and energy drinks.
- **Centre** — interaction prompts such as *[E] Open the door* or *[E] Hide*.

### Flashlight

You hold the flashlight in your right hand. Its beam has a bright centre, a wide corona and a dim
spill that lights the sides of the room, and it shows as a shaft of light in the dusty air. The
battery drains while the light is on: change it with **R** when it runs low (the light starts to
flicker first). Some creatures are drawn to light, others are driven away by it — read the
Bestiary.

### Stamina, running and jumping

A full stamina bar lasts about **19 seconds of running** and refills quickly while you walk or stand
still. When something is chasing you, adrenaline makes it last up to **three times longer** (about a
minute). A jump costs a tenth of the bar. Once the bar is empty you are **exhausted**: slower, loud,
and unable to run or jump until it has recovered to 30%. You only gasp for breath when your stamina
runs out or when you are terrified.

### Sanity and hallucinations

Darkness, blackouts, chases and the sight of creatures wear your mind down. Light, hiding, tapes and
almond water restore it. As your sanity drops you get fake sounds, fake notifications, breathing
walls, double vision and **hallucinations** in the corners of your eyes. At zero you die (except on
Easy).

### Hiding

Lockers and wardrobes are your safest place. Press **E** next to one to climb in, and hold your
breath with the **right mouse button** when something comes close. Being seen climbing in does not
help — get out of sight first.

### Swimming and diving

Walk down the steps or step off the edge. Where the water is deep you float at the surface: **Space**
swims up, **C** dives, and underwater you swim where you look. Under the surface you hold your breath
automatically (the breath bar shows how much is left); stay down too long and you start to drown.
Push against the edge (or press **Space** there) to climb out. Splashes and strokes can be heard.

### Camcorder and night vision

Raise the camcorder with **V**. It records a VHS picture with a counter and zoom (mouse wheel), and
**it shows the truth**: hallucinations do not appear on the recording, and the Mimic's disguise
glitches. Filming an entity documents it in the [Bestiary](#-achievements-statistics-and-the-bestiary).

**Night vision** (**N**, camera raised) lets you see in pitch darkness, but it drains the flashlight
battery. Creatures do not see it as light.

### Map, compass and path guide

The **map** (**M**) draws the places you visit and your chalk marks automatically. In chapters with
several floors, paler areas are above you and darker ones below; stairs are drawn with an arrow
pointing up, water in blue and crawl tunnels hatched.

The **path guide** (*Controls → Path Guide*, off by default) computes the route to your goal through
the maze: the direction of the next turn on the compass, an on-screen marker with the goal's name and
distance, or glowing arrows flowing along the floor.

**Chalk** (**G**) lets you mark your own way: an arrow on the wall you face, or a mark on the floor.
**Glowsticks** (**X**) leave a green island of light; some creatures will not enter it.

### Notes, tapes and the radio

**20 notes** and **10 audio tapes** are scattered across the chapters and tell the secrets of the
place and its creatures. A tape plays as soon as you pick it up — the game keeps running, with
subtitles — and can be replayed from *Achievements → Tapes*.

The emergency **radio** (**T**) crackles when it is on, and the static grows with nearby danger.
Every chapter has broadcasts (subtitled). Some of them are not real. The radio in the Dead Mall's
security office can be tuned to a frequency of your choice.

### Supplies

Batteries, almond water, chalk and glowsticks lie on floors, tables and shelves.
**First-aid kits** (**H**) heal 40 health. **Energy drinks** (**Z**) refill your stamina and make
running far less tiring for 20 seconds. Abandoned bags hold two or three random supplies, and every
chapter hides **keepsakes** to collect.

### Pause, photo mode, death and checkpoints

**ESC** pauses the game. The pause screen shows the run's seed, difficulty and time, and gives access
to the settings, photo mode, the Bestiary, the last checkpoint and the main menu.

**Photo mode** (**P**, or *Photo Mode* on the pause screen) freezes the game and gives you a free
camera around your position: **WASD** and the mouse to move, **Space / C** up and down, **Shift**
faster, the wheel to zoom. **1–4** choose a filter (natural, black & white, VHS, sepia), **H** hides
the help, **Enter** saves the picture as a PNG file, and **P** or **ESC** returns to the game.

When you die you can **continue from the last checkpoint**, start a **new run** or return to the
main menu. Checkpoints are saved automatically at the start of a chapter, after important progress
and every 45 seconds at safe moments.

---

## 👻 Creatures (spoilers)

<details>
<summary>Click to reveal the creatures and how to survive them</summary>

- **The Pale One** (Backrooms, Liminal Hotel): tall, thin and silent. It watches you from afar and
  attacks if you stare at it for too long or shine your flashlight in its face. Run, get behind a
  door, or hide in a locker without being seen.
- **The Watcher** (every chapter): a silhouette standing far away in the dark. It vanishes when you
  look — but next time it appears a little closer.
- **The Blind Hunter** (Liminal Hotel): no eyes; it hunts by sound. Running, slamming doors and fast
  breathing draw it in. When it comes near, stop, crouch and hold your breath, or hide in a wardrobe
  without being seen.

- **The Mannequins** (Dead Mall) and **the dolls** (Playrooms): they do not move while you look at
  them. They come closer when you look away and when the lights go out.
- **The Burnt Man** (Liminal Hotel): crawls out of the vents and goes for **light**; the air shimmers
  with heat around it. Turn off the flashlight and get out of its sight.
- **The Grinning One** (Backrooms blackouts, Eternal Suburbia, Playrooms): only its teeth and eyes glow
  in the dark. It approaches while you stay in darkness. Keep your flashlight on it and it backs off
  and disperses — but the light melts your battery.
- **The Hound** (Eternal Suburbia, Dead Mall): hunts by sight and cannot open doors. Once it notices
  you it circles you, growling. Turn your back or run and it attacks. Face it and back away.

- **The Mimic** (Backrooms, Dreampools, Dead Mall): disguises itself as an item (battery, almond water,
  glowstick). Reach for it and it attacks and snatches one of your items. Sometimes it follows you
  invisibly, copying your footsteps. The camcorder gives both away.
- **The Drowned** (Dreampools): lives only in deep water. It drifts below the surface, follows
  swimmers from beneath (faster when you splash) and pulls you down: your breath and health drain
  while it holds you. Shine your flashlight in its face to make it let go, then get out of the water.

</details>

---

## 🎬 Endings (spoilers)

<details>
<summary>Click to reveal the four endings</summary>

The Dead Mall has four exits, and each one leads to a different ending:

- **Endless Loop** — ride the dead escalator up toward the skylight. You return to the Backrooms.
- **The Copy** — open the back door in the service area that someone keeps knocking on.
- **Stillness** — step into the fountain (hold **E**).
- **Awakening** (true ending) — tune the radio in the security office to **33.3 MHz**. You must have
  found at least **5 tapes**, or the voice will not recognise you. Wrong channels listen to other
  things.

Endings you have seen are listed under *Achievements → Endings*.

</details>

---

## 🏆 Achievements, statistics and the Bestiary

The **Achievements & Statistics** screen in the main menu has five tabs.

- **Achievements** — 29 achievements, some of them secret.
- **Statistics** — play time, distance walked, deaths, batteries and almond water used, chalk marks,
  entities recorded on camera, keepsakes found, chases escaped and the **best time** for every
  chapter.

- **Tapes** — listen again to the tapes you have found.
- **Endings** — the endings you have seen.
- **Bestiary** — every entity you have met. Raise the camcorder while one is in view to document it:
  its entry then shows the picture you took, where it lives, how it behaves and how to survive it.
  Entities you have only glimpsed show a silhouette.

Chapter times are always recorded. When a chapter ends, the transition screen shows your time and
whether you set a record. With the **Speedrun Timer** (*Controls*) on, the chapter and total run
time are also shown during play. Once you have visited a chapter, its card shows a snapshot of your
last visit.

---

## 🔧 Settings

### Graphics

Shadows (4096 px flashlight shadow), textures, view distance (112 m), ambient occlusion, fog and
lighting are always at maximum. The game runs at your screen's **native resolution** by default, and
every change applies instantly.

| Setting | Options | What it does |
|---|---|---|
| Resolution Scale | 50% – 100% (default 100%; 50% on phones and tablets) | Internal render resolution. Lower is faster; the image is upscaled to native resolution with sharpening |
| Anti-Aliasing | Off / SMAA / MSAA 4× + SMAA (default) / MSAA 8× + SMAA | MSAA smooths geometry edges with multiple samples; SMAA softens the remaining edges |
| Sharpness | 0% – 100% (default 50%) | Contrast adaptive sharpening. With VHS mode on it works as the tape deck's sharpness control: the light and dark halos along edges |
| FPS Limit | 30 / 60 / 120 / Unlimited | |
| Field of View | 60° – 100° | |
| Brightness | 60% – 160% | |
| FPS Counter | On / Off | Shows the frame rate, draw calls and the internal / native resolution |
| Motion Blur | Off / Low / Medium / High | While turning the camera and running |
| Film Grain | On / Off | Real-film grain: strongest in the mid-tones and shadows, changing 24 times a second |
| VHS Mode | Off / Light / Heavy (default) | Records the picture onto a simulated VHS tape and plays it back: soft detail, smeared and slightly late colour, edge halos, tape noise and dropouts, wobble, a tracking band that rolls through now and then, head-switching noise along the bottom edge and a PLAY indicator. The menus also get scanlines and a PLAY indicator |
| Bloom | On / Off | |
| Chromatic Aberration | On / Off | |
| Vignette | On / Off | |
| Head Bob | On / Off | A hand-held walk: the view dips with every step, sways and rolls from foot to foot, jolts on each footfall and on landing, and trembles slightly like a held camera |
| Photosensitivity Mode | On / Off | Softens fast-flashing lamps, flashlight flicker, flashes and bursts of static, and stops the flickering titles and pulsing effects in the menus |

If the frame rate is low, first lower the **Resolution Scale** to 70–80% or set anti-aliasing to
**SMAA**.

### Audio

Master volume, ambience, effects, **radio & tapes**, **music** (on / off and volume), interface
sounds and **3D audio (HRTF)**. *Test Sound* plays a sound on the left and then on the right, so you
can check your headphones.

### Controls

Mouse (or touch) sensitivity, invert vertical axis, crouch mode (hold / toggle), **compass**,
**path guide** (off / compass / marker / trail), **subtitles**, the **speedrun timer** and **Unlock All
Chapters** (opens every chapter without finishing the ones before it; your own progress is kept). The full
list of keys is shown at the top of the screen.

---

## 💾 Saving your progress

Progress is saved automatically in your browser:

- Notes and tapes found, endings seen, achievements, statistics, best times, deaths and play time.
- Graphics, audio and control settings, and the last chosen difficulty and One Life choice.
- Your Bestiary pictures and the chapter snapshots.
- **Checkpoint** — saved at the start of a chapter, after important progress (room key, music box,
  note, tape) and every 45 seconds at safe moments. The difficulty, seed and run time are stored too.
  **Continue** in the main menu and **Continue from Checkpoint** on the death screen load it. In One
  Life mode the checkpoint is deleted when you die.

Saves belong to one browser and one site address. Clearing your browser data deletes your progress.
**Save Data** in the main menu moves it:

- **Export Save File** downloads your progress, settings and checkpoint (plus your Bestiary pictures)
  as a `.json` file.
- **Import Save File** loads such a file in another browser or on another computer. It replaces the
  progress there after you confirm, and the page reloads.
- **Downloaded Game Data** shows how much space the generated textures and sounds take in the
  browser (about 120–150 MB) and can clear it; it is simply generated again on the next start.

---

## 📱 Phones and tablets

The game runs on phones and tablets with touch controls (see the
[table above](#touch-controls-phones-and-tablets)). Touch devices are detected automatically; add
`?touch=1` to the address to force touch controls (for example on a touchscreen laptop) or `?touch=0`
to force keyboard and mouse.

- Hold the device **sideways**. A phone held upright shows "turn your device sideways" and pauses the
  game; tablets can also be played upright.
- Where the browser allows it, the first tap switches to **full screen**; the **Full Screen** button in
  the main menu and the pause menu toggles it. On iPhone, add the page to your Home Screen to play in
  full screen.
- The Android back button, the back gesture and the iOS edge swipe pause the game (or step back in the
  menus) instead of leaving the page.
- Phones start at a **50% resolution scale**. If the game is slow, set anti-aliasing to SMAA or Off and
  turn off motion blur and bloom.
- Every text that names a key ("[E]", "right click"…) shows the touch button instead.

---

## 📜 What's New (changelog)

The changelog is part of the game: open **What's New** from the bottom of the main menu (or from the
welcome screen). It lists every version, newest first, with its date and what changed.

For maintainers: the changelog entries live in `js/i18n/en.js` under `changelog.versions`. To publish
a new version, add a new entry **at the top of that list** — its `version` becomes the version shown
in the game, and players who had seen an older version are shown the changelog once on their next
start. Also update `<meta name="version">` and the fallback number in the main menu footer in
`index.html`.

---

## 🌐 Publishing your own copy

The game is a fully static website: there is no build step, server code or database. The folder is
published exactly as it is. The official copy is at
**[backroomsendless.netlify.app](https://backroomsendless.netlify.app)**.

### Netlify

- **Netlify Drop:** open [app.netlify.com/drop](https://app.netlify.com/drop) and drag the whole folder
  onto the page. To update, drag the new folder onto the site's **Deploys** tab.
- **From Git:** *Add new site → Import an existing project*, choose the repository, leave the *Build
  command* **empty** and keep the *Publish directory* as `.` (`netlify.toml` already says so). Every
  push then updates the site.

`_headers` sets the security and cache headers on Netlify.

### GitHub Pages

1. Create a repository on GitHub and upload the **whole folder** (`index.html` must be at the top level
   of the repository).
2. Open **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, select your
   branch (for example `main`) and the **/ (root)** folder, then **Save**.
3. After a minute or two the game is live at `https://<your-name>.github.io/<repository>/`.

The `.nojekyll` file tells GitHub Pages to serve the files as they are. All paths in the game are
relative, so it works from a repository sub-folder address; `404.html` finds its way back to the game
on both kinds of address.

### Notes

- File names are case-sensitive on both hosts. If you rename a file, update its paths with exactly the
  same spelling.
- Make sure **every folder is uploaded**, including `lib/` (the bundled Three.js and fonts). After
  publishing, check that `…/lib/three/three.module.js` opens. If a file is missing, the game shows a
  "game files could not be loaded" notice.
- The `assets/` folder holds the README cover and banner; the cover is also the link-preview image.
  The game itself does not load them.
- Opening `index.html` by double-clicking it does not work: browsers do not load JavaScript modules
  over `file://`, and the game explains this on screen.

### Running it locally

Serve the folder with any static web server:

- **VS Code:** the *Live Server* extension → right-click `index.html` → *Open with Live Server*.
- **Node.js:** `npx serve .` and open the address it prints.
- **Python:** `python -m http.server 8080` → `http://localhost:8080`.

---

## 📁 Project structure

```
index.html              Page skeleton: every menu screen (welcome, What's New, settings…), the HUD
                        and the overlays (subtitles, notifications, achievements)
404.html                "Not found" page
css/style.css           Interface styles
netlify.toml, _headers  Netlify settings (publish folder, HTTP headers)
.nojekyll               Serves the files as they are on GitHub Pages
lib/three/              Three.js r187 (MIT license) and the add-ons the game uses (addons/)
lib/fonts/              Interface fonts with their licences: Eater, VT323 and Covered By Your Grace
                        (SIL Open Font License) and Special Elite (Apache License 2.0)
assets/                 README cover and banner (the cover is also the link-preview image)
js/
  main.js               Entry point, WebGL 2 check, error screen
  core/                 Game (state machine, main loop, runs, endings, photo mode), Settings
                        (difficulties), SaveSystem, Progress (achievements, statistics), Input
                        (keyboard, mouse and the virtual keys of the touch controls), device (touch
                        device detection), WorkerPool, AssetCache (generated textures and sounds
                        kept in IndexedDB), i18n (text lookup, touch variants of key names)
  i18n/en.js            Every text in the game: menus, the welcome screen, the changelog, notes,
                        tapes, broadcasts, endings… The "touch" section holds the touch-screen
                        versions of texts that name keys
  world/                Endless world generation (WorldGen; grid: cell flags, floor heights, stairs,
                        water levels), chapter styles (styles/: zoned Backrooms, Dreampools and
                        Playrooms on a maze, designed street, hotel and mall layouts), chunk mesher
                        with floor and ceiling lightmaps (ChunkMesher), geometry and prop builders
                        (geo, propGeo, propGeo2, propGeo3), light baking (Lighting), doors, lockers,
                        items and special objects (World, Props), A* pathfinding (Pathfinder),
                        chapter definitions (levelDefs)
  render/               Render pipeline (volumetric flashlight and lamp cones, lamp halos, GTAO,
                        PCSS shadows, motion blur, bloom, SMAA, CAS sharpening, eye adaptation,
                        underwater view, VHS tape emulation, film grain and night vision, automatic
                        fallbacks for effects a device cannot compile), planar reflections,
                        atmosphere (dust, footprints, sparks, glowsticks, flashlight bounce light),
                        procedural texture synthesis (TextureSynth, TextureSynth2), decal art,
                        material factory
  player/               Player (walking, swimming, diving, head bob), flashlight, the flashlight and
                        hand on screen (Viewmodel), inventory, sanity, camcorder, radio, tape player
  entities/             Creature models, AI behaviours, hallucinations, spawn manager (blob shadows,
                        dissolve effect)
  horror/Director.js    Tension director: blackouts, events, goal-driven escalation
  audio/                Sound and voice synthesis (SoundBank), 3D audio engine, ambience layers,
                        procedural music (Music)
  ui/                   Menus (UI: welcome screen, What's New, settings, achievements…), HUD, touch
                        controls (Touch: stick, look, buttons, full screen, orientation, back gesture),
                        map (MapView), path guide (Guide), Bestiary, chapter previews
  workers/genWorker.js  Background texture, geometry and sound generation
```

---

## 🧩 Technical notes

- **Endless world:** chunks within 112 m of the player are generated in Web Workers and arrive as
  merged geometry. The Backrooms, Dreampools and Playrooms grow from a maze with chapter-specific rooms
  and props; Eternal Suburbia, the Liminal Hotel and the Dead Mall use designed layouts (lots and
  houses, room bands and lobbies, store blocks and atriums) that repeat without end. Every grid cell
  has its own floor and ceiling height, stairs and water level, which gives the chapters their
  terraces, galleries, mezzanines, cellars, crawl spaces and flooded floors. A connectivity pass keeps
  every area reachable. Distant chunks are meshed with less detail and skip the reflection pass. The
  fog closes completely at the edge of the view distance, so no black void shows in the distance.
- **Light:** lamp light and soft shadows are baked while a chunk is built — into floor and ceiling
  lightmaps (about 0.3 m per texel, half-float, with a shared border so there are no seams) and into
  the vertices of everything else. Light stays on its own floor. Flicker, failures and blackouts are
  applied live in the shader.
- **Flashlight:** a shadowed spot light with contact-hardening (PCSS-style, 16-tap) soft shadows. Its
  beam pattern has a bright hot spot, a wide corona and a dim spill; the beam is raymarched through the
  shadow map (48 samples, denser near the lens) with forward scattering, so it shows as a shaft in the
  dusty air, and the light it throws on nearby surfaces bounces back as a soft fill. The flashlight and
  the hand holding it are drawn in their own pass after motion blur, so they never clip into walls;
  they are lit by the surrounding light, and the beam leaves from the lens and follows its sway.
- **Surfaces:** floors, walls and ceilings use parallax occlusion mapping up close (the height is
  stored in the normal map), so tile grout, bricks, siding and ceiling grids have real depth.
- **Water and reflections:** pools are drawn in two passes — a multiply pass absorbs light by depth and
  viewing angle (red first, so deep water turns teal), then an additive pass adds reflections and
  scattered light. Reflections are rendered with 4× MSAA in half-float precision; glossy floors blur
  them by roughness and stretch them vertically like a polished or wet floor. Underwater the view is
  tinted, blurred and wobbly, with a bright Snell's window overhead.
- **VHS mode:** the finished picture is encoded to a 640 × 480 YIQ "tape" with brightness and colour
  stored separately, then decoded with limited bandwidth, edge enhancement, chroma delay and noise,
  timebase wobble, a tracking band and head-switching noise.
- **Sound:** 112 sounds (hums, footsteps for every surface, breathing, creature sounds, radio and tape
  voices…) are synthesised in Web Workers at start-up. Positional sounds use HRTF, sounds behind walls
  are muffled and every chapter has its own reverb. The music is generated live with the Web Audio
  API.
- **Faster starts:** generated textures (stored as PNG) and sounds are kept in the browser's
  IndexedDB, so later starts and chapter loads read them back instead of generating them again. If you
  change how textures or sounds are generated, raise `TEX_CACHE_VER` or `SND_CACHE_VER` in
  `js/core/AssetCache.js` so that players' browsers drop their old copies.
- **Fallbacks:** if a graphics driver cannot compile one of the post-processing effects (the volumetric
  light, the final colour pass or the VHS tape) or the reflection blur, the game logs the error in the
  console and switches that effect to a simpler version instead of showing a black screen.
- **Performance:** the frame rate is lowered automatically in the menu and on the pause screen. The
  resolution scale and the anti-aliasing mode can be adjusted for performance.

---

## 🩺 Troubleshooting

| Problem | Fix |
|---|---|
| The game freezes, crashes or behaves strangely | Version 1.0 is not fully stable yet. Reload the page; your progress is kept at the last checkpoint. |
| "Open it as a website" notice | You opened `index.html` directly. Open the game from its address or through a static server (see [Running it locally](#running-it-locally)). |
| "Browser not supported" | Update your browser (Chrome / Edge 96+, Firefox 114+, Safari 16.4+). |
| "WebGL 2 not found" | Update the browser and turn on hardware acceleration in its settings. |
| No sound | Make sure you clicked the "Click to start" screen and that the tab is not muted. |
| The mouse does not turn the view | Click the game screen once (browsers need a click for pointer lock). |
| The view only turns while the left mouse button is held | The browser refused to capture the mouse, so the game fell back to drag-to-look. Click once more: normal mouse look returns as soon as the browser allows it. |
| Low FPS | Graphics Settings → lower the **Resolution Scale** to 70–80%, set anti-aliasing to SMAA, turn off motion blur. |
| I can't find my way | Controls → turn on the **Path Guide**. |
| A chapter is locked | Finish the chapter before it, or turn on **Controls → Unlock All Chapters**. |
| The first start takes a while | Textures and sounds are generated once and then kept in the browser; later starts are much faster. |
| My progress is missing in another browser | Saves belong to one browser and one address. Use **Save Data → Export / Import** to move them. |
| Flashing lights are uncomfortable | Graphics Settings → turn on **Photosensitivity Mode**. |
| Black screen or graphics error | Reload the page; if the graphics driver was reset, the game tells you. |
| Phone: "Turn your device sideways" | The game is played in landscape. Rotate the phone; if nothing happens, turn off the rotation lock. |
| Phone: low FPS or the page reloads | In Graphics Settings set anti-aliasing to SMAA or Off and turn off motion blur and bloom; close other apps. |
| iPhone: no sound | Check the volume and tap the screen once. On iOS 16 and older, the silent switch mutes web pages. |
| Touch controls on a touchscreen laptop (or none on a tablet with a mouse) | Add `?touch=0` (keyboard and mouse) or `?touch=1` (touch) to the address. |

---

## 🤖 Made with AI

BACKROOMS: ENDLESS NIGHTMARE was developed with the help of artificial intelligence. AI coding
assistants were used throughout the project — for the game code, the shaders, the procedural
textures, models and sounds, the in-game texts and this README — under the direction of the
game's author.

The game ships no AI-generated image or audio files: every texture, model, sound and piece of music
is generated by the game's own code in your browser when it starts. The cover and the banner of this
README were also drawn with code — a small procedural renderer in the game's style, with the game's
own fonts — so they are illustrations, not in-game screenshots.

---

## 📄 License

The game's own code and content belong to its author. Three.js in `lib/three` is distributed under the
MIT license (`lib/three/LICENSE`). The fonts in `lib/fonts` keep their own licences, which are stored
next to them: Eater (Typomondo), VT323 (The VT323 Project Authors) and Covered By Your Grace (Kimberly
Geswein) under the SIL Open Font License 1.1, and Special Elite (Astigmatic) under the Apache License
2.0.

---

<p align="center">
  <a href="https://backroomsendless.netlify.app"><img src="assets/exit.jpg" alt="Can you find the exit? Play now at backroomsendless.netlify.app"></a>
</p>
