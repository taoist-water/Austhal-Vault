# Rules batch — The Blood Price once per Wound; Iron Conviction rewrite (nothing written yet)

```diff
diff --git a/a/1. Iron Core (Core Rules).md b/b/1. Iron Core (Core Rules).md
--- a/a/1. Iron Core (Core Rules).md	
+++ b/b/1. Iron Core (Core Rules).md	
@@ -133,7 +133,7 @@ Momentum must become a currency of Rule-Breaking and Action Economy. Players spe
- Shake It Off (Condition Clearance): As a Free Reaction at the start of their turn, the player spends 1 Momentum to immediately clear a physical condition like Ablaze, Anchored, or Rigor without having to waste their entire turn taking the Regroup action.
    
    
-  The Blood Price (Triage/Stress Mitigation): When an enemy's Impact equals or exceeds the player's Wound Threshold and is about to cause a physical Wound, the player can spend 1 Momentum to soften it by one step. A **Minor Wound** becomes **2 Dissonant Stress** instead (0 Wounds); a **Major Wound** becomes a **Minor Wound**. {+**Once per Wound:** a Wound that has already been softened cannot be softened again.+} **The Blood Price cannot touch Overwhelming Trauma** — it bypasses Wound Slots entirely, so there is no Wound to soften.
    

### Cost 2 Momentum: Breaking the Engine
diff --git a/a/6. The Marrow (Character Creation).md b/b/6. The Marrow (Character Creation).md
--- a/a/6. The Marrow (Character Creation).md	
+++ b/b/6. The Marrow (Character Creation).md	
@@ -602,7 +602,7 @@ As long as you speak the litany and bear your symbol, manifest these Prayers by

>Your sheer grit is terrifying.

* Mechanic: When you use **The Blood Price** (Iron Core, *Spending [-Momentum* —-]{+Momentum*), you may soften+} the[-1-Momentum softening of a-] Wound by [-one step:-]{+**two** steps for the same 1 Momentum:+} a {+**Major Wound** becomes **2 Dissonant Stress**. A+} Minor [-into-]{+Wound still becomes+} 2 Dissonant Stress, [-a Major into a Minor), you do not spend the Momentum.-]{+and Overwhelming Trauma still cannot be touched.+}

**Juggernaut**

```
