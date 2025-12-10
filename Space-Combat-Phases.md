# Space Combat Phases

# Introduction
Phases appear automatically when **all combatants are ships or space-objects**. If any traveller/animal/robot is in the fight, phases hide and combat runs with normal initiative.

What you get:
- Phase banner in the combat tracker (shows current phase and 1/N indicator).
- GM buttons to move Previous / Next / Reset.
- Per-ship action/thrust counters under each ship row.

# Quick Start
1) Start a combat with only ships/space-objects.
2) Open the Combat Tracker.
3) GM uses ◀ Previous / ▶ Next / ⟳ Reset to move phases.
4) Watch the ship rows: minor/significant/reaction counts, or thrust counter if enabled.
5) If a non-ship joins, phases disappear automatically and combat continues normally.

# Phase Types (choose in Settings → Ship → “Ship combat phase sequence”)
- **Three Phase (Cepheus Engine)**: Declaration → Actions → Damage. Simple, matches CE turns.
- **Five Phase (Classic Traveller style)**: Detection → Range → Tactical → Attack → Damage Control.
- **Two Phase – Position Dynamic**: Manoeuvre/Position → Attack/Resolve; faster, abstracted.
- **Eight Phase – Looping (Cepheus Universal style)**: Extended loop with a defined loop-back point.
- **MGT2e Three Phase**: A three-step flow aligned with MgT2e pacing.
- **None**: No phases; standard initiative only.

# Using Phases at the Table
- GM clicks the phase buttons in the tracker header to move forward/back or reset.
- Per phase, the action counters under each ship can be clicked by the GM to spend/undo actions or thrust.
- When the last phase completes, advancing may start a new round (depends on the chosen sequence); action counters reset automatically at phase/round boundaries.

# Per-Ship Action/Thrust Indicators
- **Minor / Significant**: shows used/available; GM can click to spend or undo.
- **Reactions**: shows remaining (or just a used count when using “thrust pool for reactions” mode).
- **Thrust counter (optional)**: shows used/max with +/− buttons (GM only).

# When Phases Hide
- If any non-ship actor is present (traveller/robot/animal), the tracker hides phases and action buttons; combat proceeds with normal initiative.

# Settings to Know
- **Ship combat phase sequence**: pick your phase set (see above).
- (Optional/if present) **Strict phases**: enforce limits vs. advisory-only.
- (Optional/if present) **Show phases**: per-user toggle to hide the phase UI.

# Localization
Phase names and controls localize via `TWODSIX.Combat.*` and `TWODSIX.Combat.Phases.*` (e.g., Declaration, Actions, Damage, Detection, Range, Tactical, Advantage, Attack, Screen, Damage Control, Manoeuvre).

# Tips
- Keep combats “pure ship” if you want phases.
- Only GMs advance phases or click counters.
- If the phase banner is missing, confirm the combat is ships-only and the phase sequence isn’t set to “None.”