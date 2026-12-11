# Consolidation batch — for approval (nothing written yet)

## 1. Project doc  claude/working-manual.md  (NEW FILE)

```diff
--- /dev/null (new file)
+++ claude/working-manual.md
@@ -0,0 +1,65 @@
+# Iron & Marrow — Working Manual
+
+Read this at the start of every chat in this project. It holds the setup and workflow that earlier chats kept rediscovering. Design decisions live in the rules files and in `design-backlog.md`, not here.
+
+---
+
+## Where things live
+
+| What | Where | Notes |
+|---|---|---|
+| **Rules chapters** (source of truth) | `~/Documents/1_Campaign_Port_Nevarellon/Adventures_Port_Nevarellon/300 Iron and Marrow Master rules/aa_Master_rules/` | Numbered: `1. Iron Core (Core Rules).md` … `11. The Meat (Player Characters).md`, plus `A1` sheet PDF, `A2` enemy template, `A3`–`A5` playtests, `The Meat (Archive).md`. |
+| **Lore** (source of truth) | Same vault: `000 Atlas`, `100 Society`, `200 Cast`, `400 Meta`, `iron and marrow canon tracker.md` | Player characters are in The Meat, not `200 Cast`. |
+| **Git** | Vault = `taoist-water/Austhal-Vault` (synced by Obsidian Git, on the machine *undertow*) | Rules and lore are one repo. GitHub currently lists it as **public**. |
+| **Compiled rulebook** | `~/Documents/Iron & Marrow Rulebook/` (outside the vault) | `build/build.py`, `build/edits.py` (the approved cuts), `Character Sheets/`. Never edit the book by hand — rebuild it. |
+| **Website** | `taoist-water/ironandmarrow_site` (Quartz → ironandmarrow.online) | Separate repo. |
+| **Arena combat game** | `~/Arena_combat_game` | Separate vault; not part of this project unless asked. |
+| **Open items** | Project doc `claude/design-backlog.md` | The only backlog. |
+
+---
+
+## Getting access in a new chat
+
+- Folder access is **granted per chat** from the folder picker in the Claude desktop app. A folder connected to the project does **not** carry into a new chat on its own.
+- Phone chats reach the folders only while the desktop app is open on *undertow*.
+- The rules folder was renamed `300 Iron & Marrow Master rules` → `300 Iron and Marrow Master rules`. The picker can still show the old `&` name and `aa_Master rules` with a space; the real path is `…/300 Iron and Marrow Master rules/aa_Master_rules`. **List the directory before staging anything.**
+- The Rulebook folder is a separate grant.
+
+---
+
+## Editing workflow (rules or lore)
+
+Each step is a checkpoint; don't merge them.
+
+1. **List** the folder (`device_list_dir`) and note each file's `mtimeMs`.
+2. **Stage** the files (`device_stage_files`). Staged copies are read-only — copy them to a working folder (`/home/claude/batch/a` original, `/home/claude/batch/b` edited).
+3. **Edit** the `b` copies with a script that asserts each old string matches **exactly once**.
+4. **Diff** (`git diff --no-index --word-diff=plain a b`, or `diff -u` with `--label`). Send it. **Stop until TheTao says yes.** Rules and lore go in separate batches.
+5. **Re-check** with `device_list_dir` that no `mtimeMs` changed during the pause.
+6. **Commit** with `device_commit_files`, passing `expectedMtimeMs` for every file.
+7. **Verify:** clear the old staged copies, re-stage, and `cmp -s` each file against `b`. The bridge has once reported a write that didn't land — never skip this.
+
+Where `device_bash` is available, it replaces steps 2–3 and 6 (work in place on the files), but the diff → yes → verify checkpoints stay.
+
+**Known traps**
+- **Non-breaking spaces** (` `) sit at some line ends (e.g. the Brace line in Metal meet Flesh) and break exact matches. Use `cat -A` to find them.
+- The bridge **cannot delete** files; retire a file by replacing it with a pointer.
+- In shell commands, `~` inside quotes doesn't expand — use `$HOME`.
+
+---
+
+## Building the rulebook
+
+```
+cd "$HOME/Documents/Iron & Marrow Rulebook/build"
+python3 build.py "$HOME/Documents/1_Campaign_Port_Nevarellon/Adventures_Port_Nevarellon/300 Iron and Marrow Master rules/aa_Master_rules" "<…>/aa_Master_rules/A1. iron-marrow-character-sheet.pdf"
+```
+
+- It reapplies the approved cuts in `edits.py` and stops, naming the cut, if a rules edit broke one. Show any new or changed cut as a diff before writing.
+- Character sheets: headless Chrome reproduces the sheet exactly (`google-chrome --headless=new --no-sandbox --disable-gpu --no-pdf-header-footer --print-to-pdf`); WeasyPrint does not.
+
+---
+
+## Ending a chat
+
+Before the chat goes quiet, list anything left open and offer to add it to `claude/design-backlog.md` (with the date and which rules file it touches). Open items that stay only in a chat get lost.
```

## 2. Project doc  claude/design-backlog.md  (edit: header, new swept section, sheet/rulebook line)

```diff
--- claude/design-backlog.md (current)
+++ claude/design-backlog.md (proposed)
@@ -1,6 +1,33 @@
 # Design Backlog — Open Ideas for Next Session
 
-Ideas flagged mid-session for later work. Nothing here has been actioned unless marked. Pick up at the top of the next Arcane Magic session.
+**The single to-do list for Iron & Marrow.** Every chat that leaves something open adds it here before it ends; no other backlog exists (the old `design-backlog.md` in the rules folder was retired to a pointer on 2026-12-11). Nothing here has been actioned unless marked.
+
+---
+
+## Swept in 2026-12-11 — chat tails and the old rules-folder backlog
+
+Items left open at the end of individual chats, plus the two sections that existed only in the old rules-folder backlog. Each was re-checked against the rules files on 2026-12-11; anything already fixed was left out. None is actioned.
+
+### From the wound-frequency pass (2026-11-23)
+- **Iron Conviction (The Marrow) makes The Blood Price free every time.** The Blood Price now also softens a Major into a Minor, so the feat is stronger than when it was written. Needs a limit (e.g. once per scene) or a deliberate yes.
+- **The Devil's Mandate (Malaphar, Bestiary)** still reads "TN 8 Resolve check at -2" — a flat modifier left over from before the Advantage/Disadvantage conversion, and not one of the by-ruling exceptions.
+- **"Brace and Reload" (Crossbow Enforcer, Bestiary)** reuses "Brace" for an unrelated action; now that Brace can't answer a Shoot, the overlap reads worse. Rename.
+- **Carried overflow point** (2 Stress = 1 Wound, odd point carried) needs a box on the character sheet — added to the sheet rebuild item below.
+
+### From the Secus Pell build (2026-11-23) — still open in The Meat's Table Notes
+- **Tactical Horizon (Strategy Domain Tag)** doesn't say who receives the Momentum or what "personal benefit" it replaces. Recommendation already written in The Meat: "When you pass a Tithe of Will, you may give 1 Momentum to an ally who can hear you instead of the Prayer affecting yourself."
+- **Halfling Luck vs the Toll in Flesh.** Luck names only "the Stress penalty"; a Priest's Snake Eyes turns Locked Stress into direct Wounds and resets Encroachment. Unclear what Luck cancels. Recommendation already written in The Meat.
+- **Master Prayers at creation Faith.** The Faith 3+ gate does nothing at Green under the Golden Rule of 3 (Arcane Master spells share the Arcana 3+ gate); the TN 12 Tithe is the only brake.
+- **Shield values stacking.** The First Ward's SV 1 and a Buckler's SV 1 — neither entry says whether shield-type values stack.
+- **Mend Flesh rename straggler:** Manipulating the Void's Pure Martyrdom Domain Tag still says *Healing/Stabilize*.
+
+### From the old rules-folder backlog (raised 2026-09-14)
+**Permanent injuries and diseases.** *(Mutations resolved 2026-11-16 — Iron Core, Mutation (What the Wrack Leaves).)*
+- **Permanent injuries.** Anatomical Nihilism (The Marrow, Tier 3) "permanently disable[s] one of the target's limbs or sensory organs (GM's discretion)" and is still GM fiat. Nothing gives a PC a lasting injury short of death.
+- **Diseases.** Purify and its communal counterpart cure "disease", but no disease is defined anywhere. A disease system should key off those two prayers.
+- Quick Flesh — see *Healing redesign* below.
+
+**Per-turn Momentum-spend cap.** Raised reviewing The Red Mist (Berserker, Tier 2): nothing caps how many separate Momentum spends a character makes in one turn (Twin Strike, The Chain, a Riposte-style reaction, Red Mist's retaliatory Strike) as long as the Momentum is banked. Not necessarily broken, but worth a deliberate yes/no. Touches every Momentum-spend feat, so scope it as its own pass.
 
 ---
 
@@ -112,7 +139,7 @@
 - **Crossing crunch.** Ballast (black wrack down, pale wrack up), the anchor (a name held by others), and the two dangers of crossing — currently lore only, no procedure.
 - **Social Engine: the Hostile/Friendly touchpoint audit.** Check every rule that references NPC stances against the new Sway ladder (Messy/Clean/Massive, Leverage as Advantage, Deceive, Press).
 - **Arcana step 2.** Wands as disposable charges at Arcana 1+ (fold in the Sigil-Bound Wand); point-blank casting via a Sidearm item with Conduit; staves as unique items; a spellsword focus item; a home for the Vitrified Wand.
-- **Character sheet and rulebook rebuild** — both predate this session's changes (Grimoire study, In the Water, Social Engine, the Named, graveside Last Rites, the Greys rework). The sheet needs a **Greys** box next to the Bleed-Out / Death's Door area, and a **3-box Saturation track** (beside Encroachment's 3 slots). *Also predates the Nov 2026 corpus review (activation = move action + combat action, Village tier, Impervious, the flat-modifier conversions).*
+- **Character sheet and rulebook rebuild** — both predate this session's changes (Grimoire study, In the Water, Social Engine, the Named, graveside Last Rites, the Greys rework). The sheet needs a **Greys** box next to the Bleed-Out / Death's Door area, and a **3-box Saturation track** (beside Encroachment's 3 slots). *Also predates the Nov 2026 corpus review (activation = move action + combat action, Village tier, Impervious, the flat-modifier conversions).* **Added 2026-12-11:** the sheet also needs a box for the carried overflow point, and the book needs a rebuild to pick up the 2026-11-23 wound-pass edits (Blood Price, Brace, Halberd, overflow rate). Whether the 2026-11-23 pre-gen sheets and Appendix B were written to the Rulebook folder is unconfirmed — check next time that folder is connected.
 - **The old Domain Prices vault-sweep diff** — drafted, never approved.
 
 ### Lore (vault — TheTao's call)
```

## 3. Rules folder  aa_Master_rules/design-backlog.md  (retire to pointer — writes to your vault)

```diff
--- aa_Master_rules/design-backlog.md (current)
+++ aa_Master_rules/design-backlog.md (proposed)
@@ -1,38 +1,5 @@
-# Design Backlog — Open Ideas for Next Session
+# Design Backlog — moved
 
-Ideas flagged mid-session for later work. Nothing here has been actioned — no rules files touched. Pick up at the top of the next Arcane Magic session.
+This file is retired (2026-12-11). The live backlog is the Claude project doc `claude/design-backlog.md` in the Iron & Marrow project.
 
----
-
-## Cantrips redesign (raised 2026-09-10)
-
-**TheTao's proposal:** Rework Cantrips into very minor magic that is effectively free — no roll, no cast action required. A step below the current Novice tier's "roll Arcana vs a TN" structure entirely.
-
-**Current state, for context when this gets picked back up:**
-- Exactly **one** Cantrip exists in the whole corpus: **Elemental Manipulation** (Common Arcane Magic list). No Paradigm has any Cantrip-tier spells of its own — Cantrip only exists on the Common list; every Paradigm's own tier structure starts at Novice.
-- Elemental Manipulation's current implementation directly contradicts the "free, no cast" proposal: it's an **Activation**, resolved as **Unopposed Arcana vs. TN 6**, with a Margin Scaler (0–4 grants Advantage on one relevant check; 5+ sustains for the scene). It is a rolled, action-costed spell today, not a freebie.
-
-**Open questions to resolve when this is picked up:**
-1. Does "no cast required" mean no Action Type at all (a passive/flavor effect, not even a Free Action), or just no roll (auto-succeed, but still costs an Activation)?
-2. If Cantrips become truly free, does that risk stepping on Elemental Manipulation's current niche (a scene-long Advantage-granting utility effect) — does that effect get demoted to flavor-only, or does it need a replacement at Novice to keep that utility niche filled?
-3. Should Paradigms get their own flavor Cantrips (a Pyromancer can light a candle without rolling; a Necromancer can wilt a flower), or should Cantrip-tier stay Common-only, shared across all Arcanists regardless of Paradigm — consistent with how the Common list already works for Novice+ ("no Paradigm Mastery, standard DP cost")?
-4. If Cantrips stop costing DP or an Action, do they still belong on the Arcane Awakening / Advancement menus at all, or do they move to background flavor a character simply "can do" once they have Arcana 1+, with no DP cost and no listing needed?
-
-Not resolved. Do not implement without explicit confirmation of direction first — this note exists so the context isn't lost, not as a green light.
-
----
-
-## Permanent injuries/diseases system (raised 2026-09-14; mutations resolved 2026-11-16)
-
-**Mutations: resolved.** See Iron Core, *Mutation (What the Wrack Leaves)*: one list with three ways in (Hag's Work, Seep, Rewritten). Apex Chimera's Fumble now points there, and De Vonce's bread and Morgran are covered. Twelgorn's Blessing (a Reach-touched change) stays NPC-only for now.
-
-**Still open:**
-- **Permanent injuries.** Anatomical Nihilism (The Marrow, Tier 3) "permanently disable[s] one of the target's limbs or sensory organs (GM's discretion)" and is still GM fiat. Nothing gives a PC a lasting injury short of death.
-- **Diseases.** Purify and its communal counterpart cure "disease", but no disease is defined anywhere. A disease system should key off those two prayers.
-- **Quick Flesh** (Mutation Table) touches Tend to the Flesh; revisit it with the healing redesign.
-
-Not resolved. Do not implement without explicit confirmation of direction.
-
-## Per-turn Momentum-spend cap (raised 2026-09-14)
-
-Raised while reviewing The Red Mist (Berserker, Tier 2): should there be a hard limit on how many separate Momentum spends a character can make in one turn/activation? Nothing caps it today — a character with several Momentum-spend triggers live in the same round (Twin Strike, The Chain, a Riposte-style reaction, Red Mist's retaliatory Strike, etc.) could chain several in one turn as long as the Momentum is banked. Not necessarily broken, but worth a deliberate yes/no. Touches every Momentum-spend feat across multiple documents, so scope as its own pass rather than folding into a single-document edit.
+Its open sections — Cantrips redesign, Permanent injuries and diseases, and the Per-turn Momentum-spend cap — were merged there. The full earlier text is in this file's git history.
```

## 4. Project instructions  (you paste this in; I can't edit them)

```diff
--- instructions (current)
+++ instructions (proposed)
@@ -6,16 +6,16 @@
 Check in before large rewrites or structural changes that touch a lot of existing content; execute decisively and completely once direction is confirmed.
 Ground new content in what's already established (existing mechanics, named spells, NPCs, terminology) rather than inventing parallel systems that drift from canon.
 
-Working norm for this project (Iron & Marrow rules-design):
+Scope: this is the one project for all Iron & Marrow work — the rules chapters, the Austhal lore in the same vault, the compiled rulebook, and the website.
 
-- Read-only by default. Do not create, edit, or delete any file in this
-  folder until I explicitly approve that specific change.
-- Before writing anything, show me a diff first: which file, the exact
-  current text being replaced (or "new file" if it doesn't exist yet),
-  and the new text. Wait for my explicit yes before applying it.
-- This project is rules-design only. Do not touch, reference edits into,
-  or assume knowledge of the Austhal worldbuilding vault. If a rules
-  change has worldbuilding implications, flag it for me and stop —
-  don't carry it over yourself.
-- Batch related edits into a single diff for review rather than writing
-  file-by-file without pausing for approval.
+Start of every chat: read the project doc claude/working-manual.md (paths, access, edit workflow) and check claude/design-backlog.md for open items on the topic.
+
+Working norms:
+
+- Read-only by default. Do not create, edit, or delete any file until I explicitly approve that specific change.
+- Before writing anything, show me a diff first: which file, the exact current text being replaced (or "new file"), and the new text. Wait for my explicit yes.
+- Batch related edits into a single diff for review.
+- Rules and lore are separate batches. Never fold a lore change into a rules diff; each needs its own yes. If a rules change has lore implications, flag them and let me decide.
+- Label invention. Anything you make up that isn't already in the vault (a name, a place, a backstory detail) is marked as your invention, not canon, until I confirm it.
+- The vault files are the source of truth for rule and lore text. Quote from the files, not from project docs, memory or earlier chats.
+- End of every chat: list anything left open and offer to add it to claude/design-backlog.md.
```
