# Objectives
This doc page uses a 'reference' style rather than a tutorial style. Concepts are not linked, so think of this as a set of explanations about different features in QuickEdit.

### Objective type
Whether the objective completes on the death of an NPC or on a different event. Allows "Kill" or "Event-based".

## Kill objective
When "Kill" is selected in `Objective type`, this section appears.

### Target
The target NPC's name or UUID. Names are fuzzy-searched (effectively, they are run through QuickSearch).

### Activate on
When the objective should appear in the HUD. Allows "Always active" (objective is always shown), "Previous objective" (objective is shown after the previous one in the list is completed) or "Custom index" (objective is shown after the objective at position X in the list is completed).

### Activate on: "Custom index" -> Activate after objective at list position
The position in QuickEdit's list (starting at 1) of the objective to show after.

### Exit node
Whether the objective is an exit node. Depending on Mission Configuration, this either causes the objective to enable exits upon completion, or to enable exits when this and all other exit nodes are completed.

### Secondary objective
Whether the objective is secondary/optional. Secondary objectives are not required for finishing missions (that is, the game engine doesn't count them in its internal exit-enabling logic).

### Hidden target
Whether the target is hidden in Instinct, ET-style. Unconscious hidden targets cannot be hidden in boxes or closets - they have the same rules as Elusive Targets.

## Flow-based objective
When "Flow-based" is selected in `Objective type`, this section appears.

### Flow editor
Main article: [the Flow editor](https://github.com/hitman-resources/quickedit-docs/wiki/The-Flow-editor)

### Activate on
When the objective should appear in the HUD. Allows "Always active" (objective is always shown), "Previous objective" (objective is shown after the previous one in the list is completed) or "Custom index" (objective is shown after the objective at position X in the list is completed).

### Objective text
The text shown in the HUD and the objective briefing.

### Objective icon
The icon shown next to the objective text in the HUD.

### Marked targets
The targets that should be marked in Instinct and shown on the map. These targets cannot be hidden in containers while unconscious, and are treated as normal targets by the game engine.

### Exit node
Whether the objective is an exit node. Depending on Mission Configuration, this either causes the objective to enable exits upon completion, or to enable exits when this and all other exit nodes are completed.

### Hidden objective
Whether the objective is hidden from the HUD and the mission briefing.

### Secondary objective
Whether the objective is secondary/optional. Secondary objectives are not required for finishing missions (that is, the game engine doesn't count them in its internal exit-enabling logic).

### Display as kill objective
Whether the objective is displayed like a contract target.

## Common
These exist for both objective types.

### Briefing image
The image used for the objective in the mission overview.

### Create Objective
Adds the objective and its briefing image to QuickEdit.