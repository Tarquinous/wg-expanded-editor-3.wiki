Not every possible tool is provided in this mod. Primarily because the tool is either completely obsolete, or there's no feasible way you could use it in an unmodded game (i.e. instant crashing).

* [Cutscene Editor](#cutscene-editor)
  * [Animations](#animations)
* [Map Editor](#map-editor)
  * [Units](#units)
  * [Terrain](#terrain)
* [Event Editor](#event-editor)
  * [Conditions](#conditions)
  * [Actions](#actions)
  * [Location Highlights](#location-highlights)

# Cutscene Editor

## Animations

These are not included because they are completely identical to already-available animations. Since these can apply to more than one unit, they're only left removed for units where the animations are identical.

* Walk types
  * angry_run
  * run_cushion
* Emotes
  * idle_crownbearer

# Map Editor

## Units

All of these units cause the game to instantly error if they are spawned or were placed onto a map and the map is played. This is down to a lack of suitable graphics. As a result, they are impossible to use.

* smoke_producer
* heal_area
* damage_area

## Terrain

This terrain causes the game to instantly error if used placed on a map. This is down to a lack of suitable graphics.

* City

# Event Editor

## Conditions

Each of these conditions are entirely obsolete, providing no additional functionality to `Dev: Number of Stars` (Map variant).

* `Dev: Number of Stars` (Campaign variant)
* `Dev: Number of Stars after victory`

## Actions

This action does nothing. It has no code, and was only a placeholder.

* `Player: Reveal Fog of War`

## Location Highlights

This graphic is identical to `btn_primary`, making it obsolete. This is not to be confused with `btn_primary_below`, which is different.

* `btn_primary_low`

