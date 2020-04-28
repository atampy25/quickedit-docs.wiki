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

## Event-based objective
When "Event-based" is selected in `Objective type`, this section appears. Warning: this section will be overhauled soon!

### Complete on
The event in particular to use for the objective.

### Provide a target
Add a specific target for the event.

### Provide a target - Checked -> Exclusionary
Whether to complete/fail the objective on the target match or on non-target match.

### Provide a target - Checked -> Target
The specific target for the event.

### Activate on
When the objective should appear in the HUD. Allows "Always active" (objective is always shown), "Previous objective" (objective is shown after the previous one in the list is completed) or "Custom index" (objective is shown after the objective at position X in the list is completed).

### Objective text
The text shown in the HUD and the objective briefing.

### Exit node
Whether the objective is an exit node. Depending on Mission Configuration, this either causes the objective to enable exits upon completion, or to enable exits when this and all other exit nodes are completed.

### Failure event
Whether the objective completes or fails upon event (and target/non-target) match.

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