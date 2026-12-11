# Rules batch — Iron Core: design note on flat modifiers (nothing written yet)

```diff
diff --git a/a/1. Iron Core (Core Rules).md b/b/1. Iron Core (Core Rules).md
--- a/a/1. Iron Core (Core Rules).md	
+++ b/b/1. Iron Core (Core Rules).md	
@@ -13,6 +13,7 @@
- Locked Stress paid for a Prayer that is currently **Flowing** cannot be targeted by the Reprieve or Religious Pursuit, and releases when the Prayer ends. Unlike Attunement it *is* reachable by alchemical override (Hardware, Alchemical Wares) — a Priest can force it open at a price, which is what those preparations are for. Locked Stress from a Prayer that has already resolved is clearable by the normal routes. Arcane **Sustain** commits no Locked Stress at all and is never subject to this rule.
- Difficulty is the **TN** of the check — Standard 8, Difficult 10, Extreme 12 (see *Tools for the Nameless*). Where the *situation* rather than the task favours or hinders a character, the GM grants **Advantage** or **Disadvantage** instead; on an opposed roll that is the only lever, since no TN exists.
- Advantage and Disadvantage do not stack. If you have multiple sources of Disadvantage, you still only roll 1 extra die and drop the highest. If you have both Advantage and Disadvantage, they cancel each other out entirely.
    {+- *Design note — flat modifiers.* Advantage and Disadvantage never stack; a flat bonus or penalty does, and stacking is what makes players hunt for modifiers. So a rule uses a flat modifier only where Advantage can't do the job: a value with no dice to move (Passive Notice's ±2), a number that isn't a roll (Wound Threshold, Stress Limit or Impact — Brace's +2 WT), or a penalty that is the only one that can ever touch that roll (Winded −1, which Breaking −2 replaces rather than adds to). Anything else reaches for Advantage, Disadvantage, a reroll or Impact first.+}
- Wounds Threshold Bypassing effects cannot target creatures of Scale +3 or higher without a weapon carrying Devastating or Siege.

# Dice Mechanics
```
