This page documents the tools unlocked for the Event Editor through the mod.

# Actions
### UI: Show Dialogue Box (with Shout)
This is an expanded version of `UI: Show Dialogue Box`. The only change is it adds a fourth row labeled "Text", marked in magenta.
The additional row is a reference to an in-game sound file. The reference is based on the file names of sound files.

As far as is known, you can only use sound files associated to the speaking character.

If a sound file reference is invalid, it will simply produce no sound.

You can find a list of all sound references used here on the [[Sound files page|Sound files]]

### Dev: Set Match Seed
This sets the seed for a match, pre-determining the RNG so long as actions taken are identical.

### Dev: Show Message
The input text will be output as plaintext to the game's 'console', a line-feed output on the bottom-right of the screen. Each message stays on-screen for several seconds. There is no text formatting available.

Inputting multiple lines will push old ones up, but they will always disappear after a set time.

### Dev: Set Conditional Location Highlight

### Dev: Queue Force Tutoral

### Dev: Queue Force Action

### Dev: Play Groove Cutscene
Plays a full-screen banner animation of a character performing their Groove, similar to if they had actually activated their Groove. Note this will not actually perform any actions, it is purely a visual effect.

Not all Commanders have functioning text, in these cases instead showing `#MISSING#`. Of the playable Commanders, only Errol & Orla suffer this.

Some hidden Commanders (e.g. Villager) cause an error that returns the player to the Main Menu, softlocking matches permanently.

### Dev: Play Credits

### Dev: Force Tutorial

### Dev: Force Action

### Dev: Add UI Tutorial

### Player: Reveal Fog of War

Currently has no effect.

### Campaign: Add Cutscene

_Placeholder_

# Conditions

### Dev: Number of Stars

Checks the player's collected Stars against an integer value.

Stars are collected from official stages in Campaign, Arcade, and Puzzle modes. They cannot be awarded in custom content, so this will always refer to their progress in other areas of the game.

### Dev: Number of Stars after victory

Checks the player's collected Stars against an integer value, including any Stars they would earn if they completed the mission on the current turn.

Because custom stages cannot award stars without the use of mods, this is unlikely to have any functional difference from the `Dev: Number of Stars` condition.

# Misc.

### Units

### Dialogue Portraits

### Location Highlight