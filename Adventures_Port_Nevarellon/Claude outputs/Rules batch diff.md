# Rules batch — Devil's Mandate + Mend Flesh stragglers (nothing written yet)

```diff
diff --git a/a/8. Manipulating The Void (Spells).md b/b/8. Manipulating The Void (Spells).md
--- a/a/8. Manipulating The Void (Spells).md	
+++ b/b/8. Manipulating The Void (Spells).md	
@@ -1639,7 +1639,7 @@ Purify answers the rot after it takes hold. This is the older, quieter prayer 
- Fail: As Pass, and the Priest gains 1 Encroachment.
- Snake Eyes: The ward still holds, but convert the Locked Stress cost into an equal number of direct Wounds, and reset the Priest's Encroachment to 0.

**Special Interactions:** Same relationship to Purify that Shepherd the Dying has to [-Stabilize-]{+Mend Flesh+} — same problem, opposite timing (prevent vs. cure), not a strictly-better version of either.

## 1. The Domain of Strategy (The Cult of the Iron Horizon)
- **The Paragon:** *Saint Senecus the Unyielding*
@@ -2184,7 +2184,7 @@ Vael doesn't guard you from dying. He guards you from being afraid of it.
- Fail: As Pass, and the Priest gains 1 Encroachment.
- Snake Eyes: Convert the 1 Locked Stress into 1 direct Wound, per Toll in Flesh, and reset the Priest's Encroachment to 0.

**Special Interactions:** Distinct from the Rest in Peace Domain Tag — Rest in Peace only fires off a [-Stabilize-]{+Mend Flesh+} cast; this can be cast proactively on anyone, anytime.

**The Quiet Truth**
The Priest doesn't summon a vision. They just let the target see, for one second, exactly how small and mortal they are.
@@ -2284,7 +2284,7 @@ Vael doesn't fight death. He negotiates with it, on your behalf, before you can.
- Fail: As Pass, and the Priest gains 1 Encroachment.
- Snake Eyes: Convert the 2 Locked Stress into 2 direct Wounds, per Toll in Flesh, and reset the Priest's Encroachment to 0. The target is still Stabilized.

**Special Interactions:** Doesn't replace Triage or the Common Prayer [-Stabilize-]{+Mend Flesh+} — differentiated by timing (Reactor, free of the action economy) rather than by being strictly stronger.

**The Patient Dead**
Vael's whole philosophy in one ward: the dead have earned their rest, and the Priest intends to see they get it.
@@ -2334,7 +2334,7 @@ There's no violence in it. A hand on the brow, a held breath, and it's over. Tur
- Fail: As Pass, and the Priest gains 1 Encroachment.
- Snake Eyes: Convert the 3 Locked Stress into 3 direct Wounds, per Toll in Flesh, and reset the Priest's Encroachment to 0. The effect still occurs.

**Special Interactions:** A living target Incapacitated this way still enters the normal Bleed-Out track and can be saved by Triage or [-Stabilize-]{+Mend Flesh+} — this is a removal-from-the-fight tool against a resisting target, not a second unconditional execution. Explicitly Boss-exempt.

**The Long Silence**
Every sound dies at the edge of the zone. Everyone inside feels, all at once, exactly how alone they are.
@@ -2529,7 +2529,7 @@ Kaelen never got lost. She said the land only looks confusing to someone who has
- **The Paragon:** *Mother Elara of the Mud*
- **The Lore:** During a massive plague in the early days of Port Nevarellon, Elara was a destitute woman who walked into the quarantine zones. It is said she systematically absorbed the rot from the dying into her own body, enduring unimaginable agony so others could live.
- **Flavor:** Plain white habits, dove pendants. Prayers manifest as golden tears and warm glowing auras.
- **Domain Tag (Pure Martyrdom):** Cast [-*Healing/Stabilize*-]{+*Mend Flesh*+} -> Take 1 Locked Stress yourself to clear an additional Wound Slot on the target.
- **Domain Price (Embracing the Abyss):** the Priest clears 1 Locked Stress; the last character they healed gains a *Grey*.
### Novice Prayers

diff --git a/a/9. Beasts Monsters Mutants (Bestiary).md b/b/9. Beasts Monsters Mutants (Bestiary).md
--- a/a/9. Beasts Monsters Mutants (Bestiary).md	
+++ b/b/9. Beasts Monsters Mutants (Bestiary).md	
@@ -2128,7 +2128,7 @@ _______________________________
- **Special Actions (1):**
    - **Furnace Rebuke:** _Trigger:_ Declared when Malaphar wins a Clash as the Reactor (Defense) with a Margin of 3+ (Clean or better). _Effect:_ Malaphar deflects the player's blow with such friction that the player's weapon or hands burst into flames. The player instantly gains the Ablaze condition.
- **Momentum-Costed Abilities (2):** the two genuine exceptions in the retuned roster — both are free-standing bonus effects with no action economy or Margin gate available to lean on instead. Both are paid out of his **Momentum Bank of 4**, which is exactly the Vessel Limit they used to draw against.
    - **Cost 2 Momentum — The Devil's Mandate:** _Trigger:_ Declared as a Free Action on Malaphar's turn — genuinely stacks on top of his normal Strike, so the Momentum cost is the only thing limiting it. _Effect:_ Malaphar speaks a word of absolute authority, targeting one player. That player must pass a TN [-8-]{+10+} Resolve [-check at -2,-]{+check,+} or drop to their knees in submission (gaining the Prone and Anchored conditions).
    - **Cost 3 Momentum — Lair Action (Chains of the Undertow):** _Trigger:_ Declared at the absolute start of a combat round — outside any creature's turn entirely, so there's no action economy here either. _Effect:_ The veil tears, and chains of molten iron erupt. Every player must make an immediate, unopposed Melee or Dodge check against TN 8. Failure means they are violently dragged 10 feet toward Malaphar.

#### Phases
```
