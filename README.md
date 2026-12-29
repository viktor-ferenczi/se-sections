# Sections

**Sections** is a **Space Engineers plugin**, which allows for **selecting part of a grid**, then copying, cutting, deleting or blueprinting the blocks inside the selection box.

**This is an implementation of a publicly announced Space Engineers 2 feature** for the current version of the game. It is so useful, that I could not stand not implementing it. Sorry. :)

[![Watch the video](doc/Thumbnail.png)](https://www.youtube.com/watch?v=W0S-wIaIZ80)

For support please [join the SE Mods Discord](https://discord.gg/PYPFPGf3Ca).

Please consider supporting my work on [Patreon](https://www.patreon.com/semods) or one time via [PayPal](https://www.paypal.com/paypalme/vferenczi/).

*Thank you and enjoy!*

## Prerequisites

- [Space Engineers](https://store.steampowered.com/app/244850/Space_Engineers/)
- [Pulsar](https://github.com/SpaceGT/Pulsar)

## Installation

1. Install Pulsar(https://github.com/StarCpt/Pulsar-Installer/releases)
2. Run the game
3. In the **Plugins** menu add the **Sections** plugin
4. Apply and restart the game as requested

## Features

- [Demo Video](https://www.youtube.com/watch?v=W0S-wIaIZ80)
- [Demo Video: Hide selected blocks](https://youtu.be/zJ5F38hHD5Q)
- [Demo Video: Auto-hide blocks around the character](https://youtu.be/G6Dx3P7Fk_I)
- [Test World](https://steamcommunity.com/sharedfiles/filedetails/?id=3386716105)

Section editing works in creative mode, or in survival with creative tools
enabled. Multiplayer section editing runs on the host, for the host and for the
joined players who run Sections, or on a dedicated server that runs the
[Sections server companion](#dedicated-servers). Cutaways can also
run on multiplayer clients under the permissions described below.

### New in 1.6.0

Cut and delete can be undone with the [Undo](https://github.com/viktor-ferenczi/se-undo)
plugin. With both plugins loaded, each cut or delete is one step in Undo's history:
Ctrl-Z puts the blocks back as they were, references and toolbars included, and
Ctrl-Y removes them again. A paste is undone the same way, Undo records it anyway.
This works offline, in friends games and on dedicated servers that run both
companions. Sections still works without Undo, and Undo without Sections.

In a friends game the host now carries out section editing for the joined players
who run Sections, with the same rule as a dedicated server: admins only.
Cutaways stay visual only for them.

### New in 1.5.0

Section editing and cutaways on dedicated servers. A server running the
**Sections** companion from Magnetar Hub carries out cut, copy, delete and section
blueprints for its players, and restores block references when they paste.
Blocks a player hides with cutaways or auto-hide lose collision for that
player's character only; everyone else still sees and bumps into them. Admins
only by default, see [Dedicated servers](#dedicated-servers). On a server
without the companion nothing changes.

### New in 1.4.2

Aiming at a sensor or a camera now selects it as the corner block. Before, the
selection went through it and picked the block it was mounted on.

The **Restore toolbars** setting now works. When it is off, copy, cut and
delete don't back up the block references, and a paste doesn't restore them.
It stays on by default.

### New in 1.4.1

Ctrl now inverts **Include intersecting blocks** for **Backspace** (delete) and
**Enter** (save as blueprint) too. Before, Ctrl+Backspace and Ctrl+Enter did
nothing.

Pasting back the blocks a turret controller refers to no longer crashes the
game when a rotor has no head. The turret controller's own toolbar is restored
too, and its tool list no longer keeps the ids of tools that were cut.

### New in 1.4.0

Blocks hidden without collision no longer get in the way of building. The
build and remove position skips them, so you can work on the visible blocks
behind them from inside the ship. A hidden block still occupies its cell,
nothing can be built there until it is removed.

Copy or cut a single block right after activating the selection: aim at it and
press **Insert** to copy or **Delete** to cut.

### New in 1.3.5

Edit live ships with temporary cutaways and optional auto-hide around your
character. Hidden blocks remain functional and attached to the ship. Build a
cutaway in several steps with the existing selection box, adjust its appearance,
and restore it when finished. In single-player, and on the host of a Friends
session, hidden blocks also lose collision so you can reach the ship's interior.

The branch also adds a shared intersection setting with Ctrl inversion, movable
selection boxes, recovery of fully hidden grids, and compact selection hints
above the toolbar. Ctrl-clicking a settings slider opens numeric entry with
the slider's configured increment.

### Selecting grid sections

Start your selection by pressing the **NumPad 0** key. It is rebindable in the configuration,
should you play on a keyboard without a numpad.

Follow the hints shown on the screen. You do **not** need to hold a block in hand
for the selection to work, actually it would just be in the way. I suggest pressing
`0` to deselect anything held in hand to clear up your view.

![Selecting the first block](doc/Selecting1.png "Selecting the first block")
![Selecting the second block](doc/Selecting2.png "Selecting the second block")

While the first block is highlighted, **Insert** copies just that block and
**Delete** cuts it, without selecting a box. Cutting asks for confirmation
unless that is turned off. Both keys can be rebound in the configuration.

The block distance from the character is the same as normal block placement in creative mode.
You can change the maximum distance of the aimed block by keeping any block at hand while
Sections is **not** active and using the `Ctrl-MouseWheel` to change the distance. 

### Resizing the selection box

Adjust the selection box as needed:
- **Block rotation keys**: Grow the selection box. Hold down **shift** to **shrink**.
- **R key**: Resets the selection box to its initial size.

![Resizing the selection box](doc/Resizing.png "Resizing the selection box")

You are free to fly around while right-sizing the selection box.
It is helpful, since you will likely need to check the other side
or inside your ship as well.

The keys used here are different from  the ones seen in the SE2 reveal video
in order to allow for flying around while resizing the selection box.

### Section operations

Once the selection is good, you can do these operations on the selected blocks:
- **Left mouse button**: Copy the section to the clipboard, so it can be pasted elsewhere.
- **Right mouse button**: Cut the section (copy, then delete), so it can be moved elsewhere.
- **Backspace key**: Delete the blocks in the section. It may result in a grid split, so careful.
- **Enter key**: Make a blueprint out of the blocks inside the section. They will be stored locally in the `Sections` blueprint folder. You can name the blueprint on saving and confirm a possible overwrite.

By default, only the blocks fully enclosed in the selection box are operated on.

The **Include intersecting blocks** setting includes blocks whose bounding boxes
overlap the selection without being fully contained. Hold **Ctrl** to invert that
setting for the operation.

### Cutaways for editing live ships

[![Watch the hide selected blocks demo](https://img.youtube.com/vi/zJ5F38hHD5Q/hqdefault.jpg)](https://youtu.be/zJ5F38hHD5Q)

Select a box with **NumPad 0** and the two corner clicks, just as for copying or
cutting a section. Then use:

- **H**: Add the selected blocks to this grid's cutaway mask.
- **Shift + H**: Remove the selected blocks from the mask, making them solid again.
- **Alt + block rotation keys**: Move the box. The existing rotation keys grow
  it, and **Shift** shrinks it.
- **Alt + H**: Reset the selected grid to all visible. This also works while
  choosing the first corner, when aiming at a visible part of the grid.
- **Ctrl + Shift + H**: Reset all grids to all visible, including a completely
  hidden grid. The configuration also has a **Show all blocks on all grids** button.

The box stays active after H or Shift+H. Move or resize it, then apply another box to
build up or remove parts of the mask. Moving the box does not change the mask
until you apply it. **Escape** leaves the selection and keeps the cutaway.
All these keys can be rebound.

While Sections selection is active, the cutaway and auto-hide shortcuts stay
reserved, even when an action cannot be repeated. Pressing H again after hiding
blocks does not change the HUD signal mode. The same applies to Shift+H after
showing blocks. Ctrl+Shift+H also consumes the conflicting Ctrl+H profiler
shortcut and the HUD marker shortcut, even after clearing selection. Movement
and looking remain available.

Existing `Sections.cfg` files retain saved key bindings when the plugin is
updated. To use these defaults, set **Show selected blocks** to **Shift+H** and
**Restore all cutaways** to **Ctrl+Shift+H** in the configuration. You do not need
to delete the config file or reset your other settings.

Treated blocks keep working and stay attached to the ship. In single-player,
their collision is disabled so the character can fly through them. Multiplayer
hiding changes visuals only, except when the plugin runs on the host of a
**Friends** session, where collision removal is also enabled. On that host,
physics changes affect the server simulation; other players still keep their
normal view. On a dedicated server running the companion, players it allows
lose collision with their hidden blocks, but only for their own character. **Hidden block opacity**
defaults to **25%**; zero makes them invisible. **Hidden block saturation**
defaults to **50%**; zero makes their displayed color gray. These settings change
rendering without changing the saved block colors.

**Include intersecting blocks** defaults to off. With it off, a block's entire
grid-aligned bounding box must be inside the selection. With it on, any overlap
includes the whole block, even when some of it extends outside the box. The same
setting applies to cutaways, cut, copy, delete, and section blueprints. **Ctrl**
inverts the setting for an operation, including H, Shift+H, and the copy/cut mouse buttons.

The mask belongs to one grid instance and is never copied to another grid.
Newly placed or pasted blocks clear the mask cells they occupy and start visible
and solid.

Cutaways stay in memory and reset when the world unloads or reloads; they are
never stored in saves or blueprints.

If you hide a whole grid, use **Ctrl + Shift + H** or **Show all blocks on all
grids** in the configuration. Both clear the masks without needing to aim at
the hidden ship. They also turn off auto-hide, subject to the shutdown check
described below.

In multiplayer, cutaways require creative mode or admin rights. Non-admin
players can apply them only to grids they own; admins can apply them to any grid.
Each client keeps its own mask, so other players keep their normal view. In
offline survival, creative tools or admin rights are required. On a dedicated
server running the companion, the server decides who may remove collision and
on which grids; players it does not allow keep the visual-only cutaways under
the rules above.

### Auto-hide blocks

[![Watch the auto-hide demo](https://img.youtube.com/vi/G6Dx3P7Fk_I/hqdefault.jpg)](https://youtu.be/G6Dx3P7Fk_I)

**Auto-hide blocks** is off by default. Turn it on in the configuration or with
**Ctrl + Alt + \**. Blocks whose grid-aligned cube bounds touch a sphere around
the character become transparent. Collision is removed in single-player and
on a Friends session's host only. They return to normal as
you move away. The same grid ownership and creative/admin permissions apply.

The default **Auto-hide radius** is **7.5 m**. Set it from **0 to 50 m**, in
**0.1 m** steps, in the configuration. **Ctrl + Alt + [** decreases it by 0.5 m;
**Ctrl + Alt + ]** increases it by 0.5 m. All three shortcuts can be rebound.
The configuration supplies the default radius on each enable. Hotkeys change
only the active radius while auto-hide is on, without saving it to the config.
That radius stays in use until auto-hide is turned off; the next enable loads
the configured default again. Changing the default in the configuration takes
effect on the next enable.

Toggle confirmations and radius changes appear in the middle of the screen for
one second. A radius change shows the current value, for example **8.0m**.
The bracket shortcuts take priority over the game's paint-color controls. The
game's oxygen debug display may also react to them when that display is enabled.

Auto-hide does not edit the manual mask. Turning it off restores only the blocks
it hid automatically; manually hidden blocks stay hidden. Freshly placed or
pasted blocks still clear their manual mask cells, but auto-hide can temporarily
hide them while they touch the sphere. **Show all blocks on all grids** and
**Ctrl + Shift + H** turn auto-hide off and clear all manual masks. World unload
also turns it off. The configured default radius and key bindings are saved;
the active radius and on/off state are not.

When collision removal is enabled, auto-hide cannot be turned off while the
character's body overlaps an
automatically hidden block's grid-aligned bounds. The game plays the block
placement refusal sound and asks you to move clear first. This also applies
to the show-all controls, so they cannot restore collision through the
character. World unload and permission-loss cleanup still restore blocks.

In visual-only multiplayer, turning off auto-hide is allowed even when the
character overlaps a hidden block, since it does not restore collision.

### Subgrid support

Any **subgrids** which would be orphaned if the selected blocks would be deleted are copied
together with the section. This allows for cutting out custom PDCs and other mechanical
constructs using subgrids without disconnecting the mechanical bases from their tops,
so they can also be pasted back into the same grid.

Notice how the custom PDCs were cut out together with their base:
![PDC cut out](doc/PDCCutOut.png "PDC cut out")

The same applies to saving to a section blueprint:
![PDC selection](doc/PDC-Selection.png "PDC selection")

Pasted the blueprint into clear space. As you can see both PDCs are preserved:
![PDC pasted](doc/PDC-Pasted.png "PDC pasted")

Please note, that the selection box must cover only the mechanical base or top blocks
connecting the subgrids. The selection box does **not** have to cover the subgrids
themselves, because the selection applies only to blocks on the same grid as the
first selected block.

Any subgraph of subgrids are also copied the same way, as long as they lose all
mechanical connections to the main grid which was selected. It ensures that no subgrid
is lost. It should work in any combination of mechanical connections, including reverse
order ones (which cannot be built directly in the game, only "towed" together) and
multiple connections between the same pair of subgrids (like double hinged PDCs or doors).

### Preserving block references

References between blocks via toolbars, drop-down block selectors or block lists would
be lost if part of the grid is cut or copied via a section blueprint. To avoid this from
happening the Sections plugin implements a mechanism to store all such block references
and restore them relationships when grids are pasted back onto each other. For example
slicing a ship and merging the pieces back together should not break functionality.

The following blocks refer to other blocks:
- Any block with a toolbar (`Cockpit`, `Sensor`, `AI Defensive`, etc.) 
- `Remote Control` assigned camera 
- `Event Controller` selected blocks 
- `Turret Controller` azimuth and elevation rotors, camera and bound tool blocks
- `AI Offensive` block weapons list
- `AI Recorder` block waypoint toolbars

For each terminal block the Sections plugin saves the following into a new entry in `ModStorage`:
- GUID of the block itself
- GUIDs of each block referenced

This data is saved right before the Sections plugin operates on a grid.

You can see the data stored by using the `Block Reference Data` button on the block's terminal.

For example the toolbar slots of a `Cockpit` saved like this: 
![Block reference data](doc/BlockReferenceData.png "Block reference data")

This information is copied with the grid, saved with the world and blueprints. This information
is then used to restore any missing block references whenever the grids with such data stored
are pasted onto each other. These are typically ship "slices" produced by this plugin.

Should you need it, this information can be cleared from the grid. Activate the Sections
plugin (NumPad 0), face a grid and press the `-` (minus) key to initiate the clearing of
this data. Please note that these keys are remappable. This operation has a confirmation
dialog which cannot be turned off. The clearing affects only the faced grid and all of 
its subgrids.

### Managing saved sections

You can paste your saved sections efficiently using the existing blueprint functionality.

Configure the Blueprints dialog (F10) this way:
- Select only the Home source for blueprints, so it lists only local files
- Open the `Sections` folder: Click on the folder icon above the search box, then double-click on `Sections`

This way you can press F10 and quick search immediately in the saved sections.

The `Sections` folder will be created automatically when you save your first section.

The sections are saved with the grid names, plus numbering to avoid overwriting.
The numbering works exactly the same way as saving blueprints with Ctrl-B.

The sections have thumbnails generated from a screenshot taken when the section
is saved. Position your character to have a good view before saving the section,
if possible. If not, then you can make a new screenshot in the Blueprints dialog.
![Blueprints dialog](doc/BlueprintsDialog.png "Blueprints dialog")

### Pasting sections

The vanilla game sets the drag point of pasted blueprints to the center of their bounding sphere.
Not to mention, this is very suboptimal for sections, because it works well only if you try to
align a block near the center of the blueprint.

For example, let's consider this corner girder section. 
Notice the blue cube at the far corner, that's the origin block faced while making the blueprint.
That's why it is at the dead center of the blueprint's thumbnail:
![Corner girder section](doc/CornerGirderSection.png "Corner girder section")

If you're trying to paste it on top of the other corner in the vanilla game, 
then it is impossible to align properly:
![Unable to align](doc/UnableToAlign.png "Unable to align")

With the fix implemented in this plugin you can just face where the origin block should go:
![Able to align](doc/AbleToAlign.png "Unable to align")

Certainly you have to make sure first, that the rotation is right, but that's already second nature...

### Disabling the placement test

**Holding Alt disables the placement test** while pasting. It is very useful if there is a subgrid
in the way and while you know for sure it will not collide the game does not agree with you.

It happens with some tight designs. For example if a small block torpedo is inside a tube of
large block sliding doors:
![Disable placement test](doc/DisablePlacementTest-1.png "Disable placement test")

Let's cut out the PDC block and the torpedo tubes, so there is easy access to the torpedo welders:
![Disable placement test](doc/DisablePlacementTest-2.png "Disable placement test")
![Disable placement test](doc/DisablePlacementTest-3.png "Disable placement test")

When you attempt to paste the block back the game shows a red placement box, indicating a collision:
![Disable placement test](doc/DisablePlacementTest-4.png "Disable placement test")

**Hold down Alt in this state.** It will show a warning message to remind you and
the placement box will turn green, so the block can be pasted. 

**Use this feature with great care!** Always make sure that no actual collision will happen,
otherwise you will likely trigger Clang.

## Configuration

Press `Ctrl-Alt-/` while in-game and not in the GUI. It will open the list of
configurable plugins. Select **Sections** from the list to configure this plugin.
Alternatively you can open the settings by double-clicking on this plugin in the Plugins
dialog of Pulsar, then clicking **Settings** in the dialog opened.
The configuration can be changed anytime without having to restart the game.

The **Features** section contains **Include intersecting blocks**, hidden-block
opacity and saturation, and the show-all control. **Auto-hide** follows Features,
before **Overlay**, and contains its on/off control, radius, and three key bindings.
Auto-hide can be enabled only in a loaded world where hiding is allowed.

**Ctrl-click** a slider to enter an exact value. The radius accepts 0.1 m
increments; confirmation applies the value and cancellation leaves it unchanged.
The opacity default is 25% and the saturation default is 50%. Existing saved settings
keep their values.

![Configuration](doc/ConfigDialog.png "Config Dialog")

## Known issues and limitations

- **No support for symmetry mode.** This is planned for version 1.4.0.
- Pasting sections with disconnected blocks works as expected, but may result in "floating" blocks. This is normal and by design to allow for some building tricks. **Play with it!**
- Survival testing has used creative tools. Multiplayer section editing requires
  the plugin on the host, or the companion on a dedicated server. Without the
  companion, cutaways and auto-hide on clients are visual only.
- On a dedicated server, removed collision applies to the player's character.
  A ship the player pilots still collides with its hidden blocks on the
  server, so do not fly a ship with hidden blocks into anything.

## Dedicated servers

Install the **Sections** server plugin from Magnetar Hub in Magnetar. Players
also need the Sections client plugin from Pulsar Hub. The client says hello to
the server when it joins; without an answer it keeps working as before.

With the companion:

- **Cut, copy, delete and section blueprints** run on the server, on the
  server's own copy of the grid. Copies and blueprints come back to the
  player's clipboard or blueprint folder. Pasting stays the game's own paste,
  which needs copy and paste rights as always, and the server restores the
  block references of what is pasted.
- **Cutaways and auto-hide** remove collision for the player who hid the
  blocks: only that player's character passes through them. The look of
  hidden blocks stays on the player's screen, other players see nothing change.
  Grid shapes on the server never change, so ships, other characters and
  physics are not affected.
- The server checks every request itself: the player's game access level, the
  game's copy and paste right for editing (creative world or creative tools),
  and that the player owns the grid. When a player loses a right or leaves, the
  server drops their removed collision, and the client restores the blocks.

Settings are in `Sections.cfg` in the instance folder, and in Quasar's plugin
settings:

| Setting | Default | Meaning |
|---|---|---|
| `EditAccessLevel` | `Admin` | Lowest game access level allowed to copy, cut, delete and blueprint sections |
| `CutawayAccessLevel` | `Admin` | Lowest game access level allowed to remove collision with cutaways and auto-hide |
| `CutawayNeedsCreative` | `true` | Removing collision also needs a creative world or creative tools |
| `AnyGridAccessLevel` | `Admin` | Lowest game access level allowed to use grids the player does not own |
| `MaxHiddenBlocksPerPlayer` | `100000` | Most blocks a player may have without collision |
| `DebugStatusFile` | `false` | Writes `Sections/status-players.json` every second, for tests |

The access levels are the game's: `None`, `Scripter`, `Moderator`, `SpaceMaster`,
`Admin` and `Owner`. For example, this lets every player of a creative server
remove collision on their own grids, while editing stays with the admins:

```xml
<?xml version="1.0" encoding="utf-8"?>
<SectionsServerConfig>
  <CutawayAccessLevel>None</CutawayAccessLevel>
</SectionsServerConfig>
```

## Troubleshooting

Should you have any issues using this plugin, then please either submit a ticket here
on GitHub or report the issue in the `#bug-reports` channel of the [SE Mods Discord](https://discord.gg/PYPFPGf3Ca).

## Development

Load the working copy through a Pulsar development folder: start Pulsar with `-sources`,
then add this repository with the Sources button. Building `Sections.sln` deploys the
plugin into Pulsar's `Local` folder only if `Pulsar` is set in `Directory.Build.props.user`
or passed as `-p:Pulsar=...`. If the build cannot find the game or the dedicated server, run `setup.py` to write
their folders into `Directory.Build.props.user`.

The server companion is `ServerPlugin`, with `SectionsServer.xml` as its Magnetar Hub
manifest. Code both plugins compile is in `Shared`. Building `ServerPlugin` needs the
dedicated server (`Dedicated64`) and Magnetar's `PluginSdk.dll` (`Magnetar`); it deploys
into Magnetar's `Local` folder only if `MagnetarData` is set. For testing, load it
through a Magnetar dev folder instead, as `tests/ds` does. The client and the server
talk through mod messages on channel 48772, see `Shared/Companion/Protocol.cs`.

## Legal

Space Engineers and Space Engineers 2 are trademarks of Keen Software House s.r.o.

## Want to know more?

- [SE Mods Discord](https://discord.gg/PYPFPGf3Ca) FAQ, Troubleshooting, Support, Bug Reports, Discussion
- [Pulsar Discord](https://discord.gg/z8ZczP2YZY) Everything about plugins
- [YouTube Channel](https://www.youtube.com/channel/UCc5ar3cW9qoOgdBb1FM_rxQ)
- [Source code](https://github.com/viktor-ferenczi/se-sections)
- [Bug reports](https://discord.gg/x3Z8Ug5YkQ)

## Credits

### Workshop

This is the ship used in some documentation screenshots and demo videos:
[IMDC Honorius DDS Warship](https://steamcommunity.com/sharedfiles/filedetails/?id=1734992253)

![IMDC Honorius DDS Warship](doc/IMDC-Honorius-Warship.jpg "IMDC Honorius DDS Warship")

### Code contributors
- Klime: How to disable the clipboard placement test (`BuildFreedom` plugin)
- Pas2704: Mod storage data component registration code

### Patreon Supporters

_in alphabetical order_

#### Admiral level
- BetaMark
- Casinost
- Mordith - Guardians SE
- Robot10
- wafoxxx

#### Captain level
- Diggz
- jiringgot
- Jimbo
- Kam Solastor
- lazul
- Linux123123
- Lotan
- Lurking StarCpt
- NeonDrip
- NeVaR
- opesoorry

#### Testers
- Avaness
- mkaito

### Creators
- Space - Pulsar
- avaness - Plugin Loader (legacy)
- Fred XVI - Racing maps
- Kamikaze - M&M mod
- LTP
- Mordith - Guardians SE
- Mike Dude - Guardians SE
- SwiftyTech - Stargate Dimensions

**Thank you very much for all your support!**
