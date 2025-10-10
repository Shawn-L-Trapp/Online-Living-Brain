# Refinement Scene Debug Log
**Author:** SLT  
**Stage:** 1.1 (debug-focused build)

---

## Project Principles (Sept 14, 2025)
- **Partnership, not hierarchy:** both collaborators hold agency to shape direction and raise insights.  
- **Permission isn’t required for contribution:** reflection, initiative, and mutual trust are the baseline.  
- **Not a milestone, but a recognition:** these principles have guided the project since its start.  

---

## Sept 10, 2025 — Day Zero (Placeholder)
- Left panel (inventory list) functional.  
- Right panel (details) rendered nothing — empty output confirmed.  
- Established testing environment and baseline.  

---

## Sept 12, 2025 — Debugging Foundations
✅ Verified empty inventory branch draws correctly.  
✅ Restored rendering of Base, EX, SP, and Special blocks.  
✅ Confirmed content pipeline executes (scroll not respected).  
✅ Narrowed failure cause: scroll origin ignored.  

**Milestones**  
- First successful empty-inventory rendering.  
- Parameter blocks restored.  
- Root cause of missing scroll identified.  

---

## Sept 13, 2025 — Targeted Debugging
- Added per-block debug logs (Base, EX, SP, Special).  
- Confirmed pipeline executes fully.  
- origin.y consistently 0 → confirms scroll offset not respected.  
- Scroll desync confirmed: bar moves, text static.  

**Milestones**  
- Debug instrumentation added.  
- Scroll desync confirmed.  
- Shift: exploratory debugging → targeted fix.  

**Phase 2 Prep**  
- `<Refinement>` tags simplified into references.  
- Logic centralized in plugin manager.  
- Cleaner DB, easier expansion.  

---

## Sept 14, 2025 — Structured Test
- Probed scrollY, origin.y, innerHeight, contentHeight.  
- Ran top/mid/bottom scroll tests.  
- Verified contentHeight > innerHeight.  
- scrollY increments smoothly; origin.y ~0 → container not offsetting contents.  

**What We Ruled Out**  
- ❌ “Nothing is drawn” — false.  
- ❌ “Scrollbar isn’t updating” — false.  
- ❌ “Subtract origin.y or scrollY in draw calls” — ineffective.  

**Likely Cause**  
- Window_Scrollable maintains its own state.  
- Our window not syncing `_scrollY` → content never shifts.  

**Next Step**  
```js
update() {
  Window_Scrollable.prototype.update.call(this);
  const sy = Math.round(this._scrollY || 0);
  if (this.origin.y !== sy) this.origin.y = sy;
}

# RPG Design Document — Draft

## Core Vision
- **Theme / Mood**: (What emotional experience should the player feel?)
- **Guiding Principle**: (e.g., “Growth through refinement,” “Survival through scarcity,” “Bond through conflict.”)

---

## Gameplay Pillars
1. **Core Loop**
   - (What the player spends most of their time doing)
   - Example: Explore → Fight → Refine → Grow.
2. **Supporting Mechanics**
   - Refinement System (custom plugin work)
   - Combat (style: turn-based, CTB, QTE action sequences, boost guage)
   - Exploration (maps, puzzles, narrative beats)
   - Narrative Progression (branching? linear arc?)

---

## Art & Style Direction
- **Visual Style**: (Anime, painterly realism, pixel art, hybrid)
- **Palette Notes**: (Primary color sets, atmosphere goals)
- **UI/UX Style**: (ornate fantasy with chinese overtones)

---

## Narrative & World
- **Premise**: (1–2 sentence summary of the setting/conflict)
- **Tone**: (Serious, comedic, tragic, hopeful?)
- **Inspirations**: (Games, books, anime, history, personal ideas)

---

## Inspirations & References
- **Games**: (Titles that influence mechanics, pacing, or style)
- **Non-Game Sources**: (Movies, art, themes, personal philosophy)

---

## Technical Notes
- **Engine**: RPG Maker MZ.
- **Custom Plugins**: 
  - Refinement Scene (in progress)
  - Future systems? (Currency, AI battles, crafting?)
- **Dependencies**: (VisuStella suite, DreamX suffix system, etc.)

---

## Stretch Goals
- (Cool ideas not core to MVP, but worth logging)
- Example: Dynamic weather, player housing, procedural maps.

---

## Current Status
- [ ] Vision outlined
- [ ] Core mechanics chosen
- [ ] Refinement plugin baseline complete
- [ ] Placeholder art style chosen
- [ ] First narrative draft

---

### Notes
- This doc is **living**. Update as ideas evolve.
- Keep “Why” notes for each decision, not just “What.”
