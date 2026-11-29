---
description: "Put your random map into Age of Empires II: DE as a local mod with an optional generated map icon, save one generated map as a scenario, and optionally test it live in the running game through AoE2Control."
---

# Deploying and live testing

When your map is ready to play, AoE2RMSIDE can copy it into a local mod that
the game lists under custom maps. It can also save one generated map as a
scenario for the game's scenario editor and lobbies. If you have AoE2Control,
it can start the map in the running game for you.

All of this is optional. The [preview](preview.md) and
[map tests](map-tests.md) work without the game, and you can always copy your
files by hand.

| Feature | Needs a linked game folder | Needs AoE2Control | Needs the game running |
|---|---|---|---|
| Preview and map tests | No | No | No |
| Map icon | No | No | No |
| Deploy a mod | Yes | No | No |
| Deploy a scenario | Yes | No | No |
| Live test | Yes | Yes | Yes |

## Deploy your map as a mod

1. Choose **File → Deploy… → as Mod…** (Ctrl+Shift+B), or right-click the
   map's editor tab and choose **Deploy as Mod…**.
2. Check the settings in the dialog:
    - **RMS source:** the map to deploy. The list shows your open `.rms` and
      `.rms2` files.
    - **Mod name:** the name of the mod folder. The IDE suggests the map's
      file name without its extension, or the name you last deployed that
      map under for the profile. Use the arrow next to it to reuse the name
      of an earlier export. A name you type or pick stays until you close
      the dialog, also when you change the map or the profile. The name
      `random-map-scripts` is refused: that local mod folder is the working
      folder many scripters edit in place, and a deployment would make its
      maps read-only in the IDE.
    - **User profile:** the game profile to install the mod for. The IDE
      suggests one.
    - **Target directory:** the folder the mod folder goes into. The folder
      button next to it opens it in Windows Explorer.
    - **Map icon** (to the right of the fields): see [Map icons](#map-icons)
      below.
    - **Enable mod** (next to **Deploy Mod**): leave it on to have the IDE
      turn the mod on in the game's mod list for that profile. It changes
      only this mod's entry, and the IDE remembers the choice.
3. Look through the file tree. It shows which files the mod will
   contain.
4. Press **Deploy Mod**.

After deploying, the confirmation shows the mod's folder. **Open Mods
Folder** shows it in Windows Explorer; **Finish** (or Enter) closes the
confirmation.

The game shows a new map and its icon only after it restarts. Restart the
game after deploying. With **Enable mod** off, enable the mod yourself in the
game under **Mods → My Mods**, then restart the game. If the game was running
while you deployed, it may undo the change when it closes. If the mod is off
after the restart, close the game and deploy again. If the IDE cannot read the
game's mod list, it leaves the list unchanged, tells you why, and the mod is
still deployed.

The mod is written to the game's local mods folder:

```text
%USERPROFILE%\Games\Age of Empires 2 DE\<profile>\mods\local\<Mod name>\
```

The dialog's **Target directory** shows the `mods\local` folder the mod goes
into and lets you copy it. The folder button to its right opens that folder in
Windows Explorer, so you can quickly reach your local mods. Before your first
deployment for a profile the folder may not exist yet; the button then opens
the closest folder above it in that profile. After deploying, the confirmation shows the mod's
own folder, which you can copy too.

### What goes into the mod

- your map (`.rms` or `.rms2`);
- the include files your map uses from your own folder;
- the XS files your map loads with `#includeXS`, in the mod's
  `resources\_common\xs` folder under the name your `#includeXS` line uses,
  which is where the game looks for them;
- the `info.json` file the game needs for a local mod;
- the map icon, if you choose one.

Nothing else is copied. Map tests, reports, settings and other files in your
folder stay out of the mod. The game's own include files and XS files are not
copied either, because every player already has them.

If one of your XS files has syntax errors, the IDE does not deploy. The
dialog names the file and line, for example **start.xs has XS syntax
errors**. Fix the errors listed in Problems, then deploy again. Live tests
check the same before they change anything in the game.

If the preview does not already show the selected map, opening the dialog
generates it. That way the IDE deploys the files the map used.

If the game itself crashes on the map with the selected settings, the dialog
says **The game crashes on this map**, with the cause and the fix, and the
IDE does not deploy. If only another seed or other lobby settings lead to a
[known game crash](writing-scripts.md#known-game-crashes), the dialog warns
"With another seed or other lobby settings the game can crash on this map",
and the deploy button reads **Deploy Anyway**.

If a mod with the same name already exists, the IDE asks before replacing it
(**Replace existing mod?**, confirmed with **Replace Mod**). The question opens
over the deploy dialog, which stays open behind it, dimmed and blurred like
the rest of the window.

### Play it in the game

In the game's lobby, set the map style to **Custom** and pick your map. If it
does not show up, see
[the FAQ](faq.md#common-problems).

## Deploy your map as a scenario

A mod holds your script, so the game generates a new map from it in every
match. A scenario holds one finished map instead: the map the preview shows,
with its terrain, elevation and objects. Use it to look at that map in the
game's scenario editor, to touch it up by hand, or to play the same map again
with friends.

1. Choose **File → Deploy… → as Scenario…**.
2. Check the settings in the dialog:
    - **RMS source:** the map to deploy. The list shows your open `.rms` and
      `.rms2` files.
    - **Scenario name:** the name of the scenario file. The IDE suggests the
      map's file name and the seed, for example `arabia-12345`. Use the arrow
      next to it to reuse an earlier name.
    - **User profile:** the game profile to save the scenario for. The IDE
      suggests one.
    - **Target directory:** the profile's scenario folder. You can copy it,
      and the folder button next to it opens it in Windows Explorer.
3. Look through **Scenario contents**: the map's size and seed, the players
   with their civilizations, the number of objects, the script effects, and
   the XS script if your map loads one.
4. Press **Deploy Scenario**.

The scenario is written to your profile's scenario folder:

```text
%USERPROFILE%\Games\Age of Empires 2 DE\<profile>\resources\_common\scenario\<Scenario name>.aoe2scenario
```

After deploying, the confirmation shows the file's path, which you can copy.
**Open Scenario Folder** shows it in Windows Explorer, and Output notes what
was deployed. If a scenario with the same name already exists in the profile,
the IDE asks before replacing it (**Replace the scenario?**).

If the preview does not already show the selected map, opening the dialog
generates it. A scenario is only made from a finished map: not from a run
that failed or was stopped, and not while a run is paused at a
[breakpoint](preview.md#breakpoints).

### What goes into the scenario

- the map: its size, and every tile's terrain, elevation and terrain layer;
- every object on the finished map: the objects your script places, forest
  trees, terrain decorations and cliffs, each with its position, owner and
  facing;
- the players: their number, colors, teams and the starting age;
- a short text in the scenario's instructions with the script's name, the
  seed, the map size, the player count, the game mode and the AoE2RMSIDE
  version, so the file says what it was made from.

The players' civilizations are not stored. Every player is set to Random, so
each player picks a civilization in the lobby, and the lobby's starting
resources apply. The starting units and buildings stay the ones the map was
generated with, for the civilizations **Scenario contents** lists. AI scripts
and special victory conditions are not part of the scenario.

If your map loads an XS file with `#includeXS`, the scenario names that file.
The file itself is not copied.

### Script effects

A random map applies its `effect_amount` and `effect_percent` commands when
the game starts. A scenario does not run the script. If your script has such
commands, **Deploy Scenario** asks **Keep the script effects?** first:

- **Turn effects into triggers** adds one trigger to the scenario that
  applies the effects at the start, in the order of your script.
- **Leave effects out** saves the map only.

### Open it in the game

Open the scenario in the game's scenario editor, or choose it under
**Scenario** when you create a lobby. The scenario uses the game's current
scenario format, so older game versions cannot open it.

## Map icons

The game shows a PNG with the same file name as your map as its icon in the
map list. AoE2RMSIDE can make that icon for you.

Turn on **Generate map icon** in the deploy dialog. The button and the icon
below it form one box: while generation is on, the button shows a check mark
and the whole box has a stronger fill. Clicking the icon itself also turns
generation on (see below). The IDE draws a
512×512 image from the generated map: the terrain, cliffs, trees, gold and
stone, walls and gates, relics, the monument of a King of the Hill game, and
a marker for each player's start. Other objects are left out, like
in the game's own map icons, unless you turn on **Minimap objects** (below).
The icon you see is the icon that is saved and deployed.

Point at the icon, or move to it with Tab, to show **Copy image** and
**Save image…** at its bottom. In the enlarged icon (below), the two buttons
sit in its top-right corner.

- **Copy image** puts the icon on the clipboard as a PNG, at 512 × 512 px,
  the size that is deployed. When the IDE uses your own PNG (see below), it
  copies that file's picture as it is.
- **Save image…** opens a small menu with the image sizes **256 × 256 px**,
  **512 × 512 px**, **1024 × 1024 px** and **1536 × 1536 px**. Every size is
  drawn fresh, so the larger ones stay sharp. The deployed icon is always
  512 × 512 px.

To copy or save the preview itself as it looks on screen, right-click the map
(see [Copy or save the map as an image](preview.md#copy-or-save-the-map-as-an-image)).

**File → Map Icon…** opens the map icon on its own, without deploying: choose
the map under **RMS source**, then preview, copy or save its icon with the
same tools as in the deploy dialog. It works without a linked game folder,
and it always draws the icon, also when your folder has a PNG of its own (see
below).

Click the icon to enlarge it. If **Generate map icon** is off, clicking the
icon turns it on. While the icon is enlarged, the deploy dialog is hidden;
it comes back unchanged when you close the icon. The buttons in the
bottom-left corner of the enlarged icon change how it is drawn:

- **Top-down view** / **Diamond view** draws the icon like the preview's
  perspective: the square-tiled diamond or the flatter 2:1 diamond.
- The look button switches between **Minimap colors** and **Texture colors**
  (the default), like the preview's
  [Look](preview.md#perspective-and-look).
- **Minimap objects** draws the objects as small squares, like the preview's
  [Minimap objects](preview.md#minimap-objects). While it is on, the trees,
  gold-and-stone, wall, and relic and monument graphics are switched off, and
  walls are drawn as squares too. The Town Center marks (small
  domed halls) are only drawn when the spawn markers are hidden.
- The elevation button cycles through **Elevation off**, **Terrain relief**
  and **3D elevation** (the default), like the preview's
  [Elevation](preview.md#elevation). In Top-down view it skips 3D elevation.

Below the enlarged icon you can also:

- choose the seed the icon is drawn from, roll a **Random seed** (the dice),
  or go back with **Use Editor Seed**;
- switch **Smooth terrain transitions** on or off;
- choose the spawn markers: each click on the marker button moves on from
  **Player squares** (the default) to **Nomad feet** to **No spawn markers**.
  The size next to it sets how large the markers are, as a share of the map
  width (with Minimap objects and no spawn markers, it sizes the Town Center
  marks instead);
- choose how trees, gold and stone, walls, and relics and monuments are drawn
  (below).

All choices are remembered for the next icon.

If your folder already has a PNG with the same name as your map, the IDE uses
yours by default. Turning on **Generate map icon** replaces it in the mod
only; your own file is not changed.

![The enlarged map icon with its options](images/map-icon.png)

### Trees, gold and stone

The last four buttons below the enlarged icon are **Show trees**, **Show
gold and stone**, **Show walls** and **Show relics and monuments**. Click one
to show or hide that kind of graphic; all four are on by default. The
graphics are drawn for AoE2RMSIDE in the style of the game's map icons; they
are not taken from the game. Walls, and relics and monuments, are described
[below](#walls-relics-and-monuments).

- **Trees** are drawn in groups. Each group shows the tree kind that grows
  there most, for example pine, palm or snow pine, or a plain tree when
  there is no better match.
- **Gold and stone**: each pile of mines is drawn as one graphic at its
  middle, a larger one for piles of five tiles or more.

The narrow arrow next to the trees and the gold and stone buttons opens a
small menu with the same three controls for that kind:

- an amount slider from **Fewer** to **More**. At **More**, nearly every
  object gets its own graphic. Toward **Fewer**, nearby groups merge, and at
  the end there is a single graphic for each kind (one tree, one gold,
  one stone) at the average position of all of them;
- a size slider from **Smaller** to **Larger**. It changes how large the
  graphics are, not where they stand;
- **Show under spawn markers**. Graphics are always drawn behind the spawn
  markers. By default, graphics that a spawn marker would cover are left
  out; turn this on to keep them.

The icon is drawn again when you let go of a slider.

Nothing in the icon crosses the edge of the map. A graphic that would stick
out is moved inward, or left out if it would have to move further than its
own size. Spawn markers are moved inward too, but never left out.

![The tree options of the map icon](images/map-icon-art-options.png)

### Walls, relics and monuments

- **Walls** are drawn as connected lines: stone walls in gray and palisades
  in wood, with a strip in the owner's color. Ends and corners get square
  towers, and gates get two turrets with flags in the owner's color. A
  corner tile the map leaves open is drawn as one closed corner.
- **Relics**: every relic gets a small relic picture.
- **Monument**: when the game mode is King of the Hill, a monument is drawn
  at the centre of the hill, where the game adds it. The King of the Hill
  game mode modifier draws no monument, and neither does a monument your
  script places itself.

The arrow next to **Show walls** (**Wall options**) and next to **Show
relics and monuments** (**Relic and monument options**) opens a size slider
from **Smaller** to **Larger**. For walls, it sets how thick they are and how
large their towers are. Relics and monuments are drawn over every other
graphic except the spawn markers.

!!! tip "Give your map a unique file name"
    If your map has the same file name as one of the game's own maps, the game
    may show the built-in map's icon instead of yours.

## Live testing with AoE2Control

Live testing starts your map in the running game with the seed and settings
from the preview. It saves you from setting up the lobby by hand each time.

### What you need

- A linked game folder.
- AoE2Control **1.1.0 or newer**, installed separately, and **1.1.5 or
  newer** for game version 101.103.57257.0. AoE2RMSIDE does not
  include it. Saxons, Varangians and Danes need AoE2Control **1.1.1 or
  newer** and a game version that has them. The lobby options (game mode
  modifiers, Turbo, Full tech tree, Antiquity and Solid farms) need
  AoE2Control **1.1.1 or newer** too; with an older AoE2Control a live test
  with any of them on stops before it changes anything in the game, and
  Output says "This AoE2Control version can't set lobby options".
- Age of Empires II: DE running, in single player. AoE2RMSIDE never starts
  the game for you and refuses to act in multiplayer.
- One of the verified game versions (see
  [Which game versions are supported?](faq.md#game-versions-and-compatibility)).
  Other versions are refused with "This game version is not supported for
  live testing."
- **Team Together** on whenever **Team Positions** is on. Team Positions
  alone is a preview setting; a live test with it stops with "Live tests
  need Team Together when Team Positions is on."

### Set it up

1. Open the Run options (the arrow next to the Run button).
2. Choose **Select AoE2Control** and select the AoE2Control executable
   (installing it: [Installation](../getting-started.md#installation)).
   (Without a linked game folder, this row offers **Select Game Folder**
   first.)
   The download button next to it opens the
   [AoE2Control releases page](https://github.com/aoe2control/AoE2Control/releases).
3. Turn on **Live test on run**.

A check mark on the button shows that live testing is on for your next
runs. Turning it on or off does not start a run, and leaves the current
preview and any run in progress untouched.

While AoE2Control is connected, the button beside it is **Detach
AoE2Control**. It disconnects from the game and keeps your selected executable
and **Live test on run** choice; the next live test connects again. Once it is
disconnected, the button becomes **Remove AoE2Control**, which clears the
selected executable.

### Run a live test

Start the game and press **Run** in AoE2RMSIDE. The IDE then:

1. generates the map in the preview first;
2. connects to AoE2Control, and checks AoE2Control and the game;
3. if a match is running, asks before ending it (**End and Replace Match**);
4. copies your map into its own live-test mod,
   **AoE2RMSIDE Managed Maps**, and the map's XS files into your profile's XS
   folder (see [below](#xs-files-in-live-tests));
5. selects the map in the game;
6. starts a Random Map game with your map, seed and settings;
7. checks that the match started with those settings.

If the game crashes on the map with the selected settings, the preview
refuses it and no live test starts. If only another seed or other lobby
settings lead to a known game crash, the IDE asks first (**The game can crash
on this map**): **Start Anyway** runs the live test, and **Cancel** stops it.

While this runs, a progress bar on the right side of the bottom panel bar,
before the **Preview game version** menu, shows one word for the current step,
such as **Connecting**, **Copying** or **Starting**. Point at the word or the
bar to see the step in full, for example "Starting the match (step 8 of 9)".
When the match is verified the bar fills and fades out. If the live test
stops, the bar disappears and Output says why.

![The live test progress in the bottom panel bar](images/live-test-progress.png)

The match starts with the whole map revealed, so you can compare it with the
preview. AoE2RMSIDE sets the lobby options from the preview (off when they
are off) and checks them after the start like every other setting.

A live test is a single-player game: you play the player in **P1**, and every
other player is a computer. While **Live test on run** is on, the players
menu shows this, and the next requested preview uses the same computer
players. A live test needs a player in P1. The live test's steps and its
result appear under the run's line in Output, for example
`Match verified with seed 1234`.

The live-test mod is separate from the mods you deploy yourself. The IDE
updates it for every live test. Do not edit its files; they are overwritten.
It never gets a map icon.

### XS files in live tests

The game looks for a map's XS files in its XS folders. Your profile has one:

```text
%USERPROFILE%\Games\Age of Empires 2 DE\<profile>\resources\_common\xs\
```

Before each live test, AoE2RMSIDE copies the XS files your map loads with
`#includeXS` into that folder, under the name your `#includeXS` line uses.
That way the game finds them even if the live-test mod is turned off in the
game's mod list. The Output line of the copy step names the files, for
example "The map's XS file start.xs is in your profile's XS folder too."

The folder is yours, so AoE2RMSIDE is careful with it:

- It only replaces or removes files it copied there itself, and only while
  they are unchanged. It keeps a small record of them for this.
- If the folder already has a file with the same name that AoE2RMSIDE did
  not put there, the live test stops before it changes anything in the game,
  and Output names the file, for example
  **start.xs already exists in your profile's XS folder**. Rename your XS
  file or remove the existing one. A file with exactly the same content is
  used as it is.
- If you edit one of its copies there, AoE2RMSIDE does not overwrite your
  edits: the live test stops and Output says so. Move your edits elsewhere or
  remove the file, then run the live test again.
- When your map no longer loads an XS file, AoE2RMSIDE removes its copy. A
  copy you changed is left where it is.
- Write `#includeXS` lines with the file name only, without a folder.
  Two different XS files that would get the same name are refused.

If the copy fails halfway, AoE2RMSIDE puts back every file it changed in that
live test.

### When something goes wrong

If anything goes wrong, the preview stays as it is and Output says what
happened and what to do, for example **AoE2DE is not running** with
**Start AoE2DE, then press Run again**. The technical message stays under
**Details** for bug reports. Common messages:

| Output says | What to do |
|---|---|
| **AoE2DE is not running** | Start AoE2DE, then press Run again. |
| **The AoE2DE window is not ready** | Open the game window (not minimized), then press Run again. |
| **The game stopped answering while the match started** | The game may be showing a message, such as a script error. Close it in the game, then press Run again. |
| **AoE2Control closed the connection without an answer** | The game may be busy or showing a message. Check the game window, then press Run again. |
| **AoE2Control is busy** | Wait a moment, then try again. |
| **This AoE2Control release is not compatible** | Select a compatible AoE2Control release. |
| **This AoE2Control version can't set lobby options** | Select AoE2Control 1.1.1 or newer, or turn the lobby options off. |
| **A live test needs a player in P1** | Open the players menu and put a player in P1. |
| **Some lobby settings were not restored** | Check the named settings in the game's lobby before your next game. |

See also the live test questions in the
[FAQ](faq.md#common-problems).

AoE2RMSIDE talks to AoE2Control through a local connection that any program
running under your Windows user can use, including requests that start or end
a match. See [RMS IDE Endpoint](../headless-mode.md#rms-ide-endpoint).

### Use the seed of the current match

With a linked game and AoE2Control selected, the Run options offer
**Use current match seed**. It copies the seed of the single-player match that
is running into the Seed field and locks it, so the preview shows the same
map.
