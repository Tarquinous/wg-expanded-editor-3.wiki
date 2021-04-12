This page documents the tools unlocked for the Event Editor through the mod.

# Actions
### UI: Show Dialogue Box (with Shout)
[[images/dialogue_with_shout.png]]

This is an expanded version of `UI: Show Dialogue Box', adding a new text row for typing in audio dialogue to be played when the dialogue box appears.
The text to type in refers to a 'shout' of the character to be played.

You can only use character shouts associated to the speaking character, for example you can only use Mercia's "Healing Aura!" shout when the portrait is of Mercia.

If a shout reference is invalid, it will simply produce no sound.

You can find a list of all shout references used here on the [[Character shouts page|Character shouts]]

### Dev: Set Match Seed
[[images/set-match-seed.png]]

This sets the seed for a match, pre-determining the RNG so long as actions taken are identical.

### Dev: Show Message
[[images/show-message.png]]

The input text will be output as plaintext to the game's 'console', a line-feed output on the bottom-right of the screen. Each message stays on-screen for several seconds. There is no text formatting available. Below is an example of how this output looks on-screen.

[[images/show-message_example.png]]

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