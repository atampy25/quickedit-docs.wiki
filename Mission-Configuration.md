# Mission Configuration
This doc page uses a 'reference' style rather than a tutorial style. Concepts are not linked, so think of this as a set of explanations about different features in QuickEdit.

## Metadata
Basic data about the mission for display.

### Title
The title of the mission, shown in Destinations, the planning screen and used in save names.

### Briefing message
The message shown when you click the briefing in the mission overview.

### Tile image
The image shown in Destinations for the mission. Applied instantly upon uploading.

### Display type
Whether the mission should display as a Featured Contract or a mission. Featured Contracts can have any name you like, but objectives show up as 'complications'. With missions, a mission story codename (LOCR ID) is required.

## Gameplay Settings
The way the game treats the mission - how it plays.

### Allow saving
Whether the player is allowed to save the game.

### Location
The location the mission is set in - affects Destinations and the actual map that the mission plays in.

### Map features
Some locations support Map Features, which allow you to customise the location of your mission in various ways. You can select multiple by CTRL-clicking them.

### Enable time limit
Whether to use a time limit in the mission.

### Time limit (only shows when `Enable time limit` is checked)
The time limit for the mission. Uses H:M:S, M:S or S format. Disables the game's internal 'All objectives complete' logic, so an exit node is required or else the mission won't ever enable exits.

### Force a loadout
Whether the player is to start with a fixed loadout.

### Disguise to use (only shows when `Force a loadout` is checked)
The disguise the player is to start in. Accepts the custom values `Signature Suit`, `Knight`, `Stone` or `Lucas Grey` in addition to UUIDs.

### Items to start with (only shows when `Force a loadout` is checked)
The gear the player is to start with. Accepts UUIDs or item names. Quantities can be specified in the format `UUID, UUID x QUANTITY, UUID` (example: `9488fa1e-10e1-49c9-bb24-6635d2e5bd49, Coin x 5, 3f9cf03f-b84f-4419-b831-4704cff9775c`).

### Restrict available entrances (only shows when `Force a loadout` is **not** checked)
Whether the player can choose from all entrances or a specific subset.

### Available entrances (only shows when `Restrict available entrances` is checked)
The entrances the player is allowed to start in (in addition to the default Level 1 entrance).

### Require the player to use a specific exit
Whether the player can use any exit or only a specific one.

### Required exit (only shows when `Require the player to use a specific exit` is checked)
The exit the player is required to use. It is unknown how to get an exit's UUID, but if you have one, it can be used here.

### Extra bricks
Bricks are (usually) small additions to the map, mostly from escalations. These include difficulty bricks (remove cameras in Casual, add enforcers in Master, etc.) and proper map additions, such as a safe in Marrakesh. Uses format `BRICKPATH, BRICKPATH`.

## QuickEdit Settings
These control how QuickEdit generates your mission.

### Exit node logic
The logic exit nodes use. Can be set to 'Any' or 'All'. 'Any' enables exits when **any** exit node is completed. 'All' enables exits when **every** exit node is completed.

### Use a custom image list
Whether QuickEdit should use the default image list (causing your mission to be incompatible with all other missions using the default list) or a custom one (you'll need to make this yourself).

### Custom image list (only shows when `Use a custom image list` is checked)
The custom image list. Uses format `readablepath|GFXIpath, readablepath|GFXIpath`.

## Compatibility
Settings that affect how the mission functions when others are applied.

### Mission replaces
Which mission the custom one replaces - the replaced mission will be gone from the menu. This doesn't affect the custom mission at all.

Has an indicator below it, showing which other mods yours may be incompatible with (mods that replace the same mission).

## Save Configuration
Applies changes. The mission's tile image is applied instantly upon uploading, however.