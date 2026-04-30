# Friday the 14th: A Right Mare on Elm St
## Design Document
## 1. Overview

**Working Title:** Friday the 14th, A Right Mare on Elm St

**Concept:** A comedic 2D horror game that subverts horror movie tropes by grounding them in realistic physics and logic. Players control horror movie antagonists attempting to complete classic horror scenarios, but hampered by their actual physical limitations and the fact that victims behave unpredictably in the real world.

**Platform:** 2D GameMaker

**Core Mechanic:** Evil Energy management - Players must conserve limited energy resources to perform antagonist-specific actions while completing level objectives.

---

## 2. Game Mechanics

### 2.1 Evil Energy System
- Limited resource per level
- Depletes when performing actions
- Regenerates passively over time (or under specific conditions - TBD)
- Balances risk/reward gameplay
- Penalties and bonuses affect energy gain/loss

**Details to expand:**
- Energy pool size per antagonist
- Regeneration rate
- Energy costs per action type
- Bonuses/penalties system specifics

### 2.2 Core Gameplay Loop
1. Enter level as specific antagonist
2. Identify victim location and status
3. Perform horror-movie-trope actions while managing energy
4. Complete objectives before energy depletes or time limit expires
5. Evaluate performance (bonuses/penalties)

**Details to expand:**
- Win/lose conditions per level
- Time limits
- Difficulty scaling

### 2.3 Action System
Each antagonist can perform context-specific actions:
- Hide (behind furniture, in closets, etc.)
- Lure/tempt victims
- Make phone calls
- Movement (at realistic speeds relative to victim type)
- Antagonist-specific abilities

**Details to expand:**
- Full action list per antagonist
- Energy costs per action
- Animation/timing requirements

---

## 3. Antagonists

### 3.1 The Doll (Annabelle/Chucky-inspired)
**Strengths:**
- Small size allows hiding in tight spaces
- Can move through clutter easily
- Unsettling presence

**Weaknesses:**
- Extremely low physical strength - easily overpowered
- Can be picked up and thrown
- Slow movement speed
- Limited reach

**Unique Actions:**
- Hide in toy boxes, under beds, small furniture
- Whisper/creepy sounds to unnerve victims
- Ambush from unexpected angles

### 3.2 Mr Clawhands (Freddy Krueger-inspired)
**Strengths:**
- Can climb walls and navigate vertically
- Sharp claws for environmental interaction
- High agility

**Weaknesses:**
- Only truly dangerous in dreams (limited in daylight - TBD mechanics)
- Distinctive appearance makes hiding difficult
- Slow in open spaces

**Unique Actions:**
- Wall/ceiling traversal
- Claw attacks (low damage but fast)
- Environmental manipulation

### 3.3 The Lumbering Beast (Jason/Michael Myers-inspired)
**Strengths:**
- Intimidating presence
- High damage output
- Durable

**Weaknesses:**
- Extremely slow movement speed - victims can outrun easily
- Large size prevents hiding in small spaces
- High visibility/easy to spot

**Unique Actions:**
- Slow but powerful attacks
- Force through obstacles
- Environmental crushing/destruction

### 3.4 The Killer Clown (Pennywise/Terrifier-inspired)
**Strengths:**
- Unpredictable movement patterns
- Can confuse/disorient victims
- Medium physical capability

**Weaknesses:**
- Depends on victims accepting scary facade (doesn't work if victims actively flee)
- Performance-based effectiveness

**Unique Actions:**
- Juggling/entertainment to keep victims nearby
- Create illusions (environmental effects)
- Disturbing vocalizations

### 3.5 The Demon Nun
**Strengths:**
- Psychological terror effectiveness
- Can move through "blessed" areas differently
- Spiritual manipulation

**Weaknesses:**
- Religious items/holy water reduce effectiveness
- Bound by certain rules/locations
- Medium physical capabilities

**Unique Actions:**
- Prayer/incantation effects
- Possession-like behavior
- Sanctuary manipulation

**Details to expand:**
- Full ability trees per antagonist
- Balance metrics
- Unique weaknesses per antagonist type

---

## 4. Victims

### 4.1 The Jock
- **Behavior:** Athletic, fast runner, confident but not suspicious
- **Weakness:** Overconfident, can be lured into traps
- **Special:** Can move fastest when fleeing

### 4.2 The Final Girl
- **Behavior:** Cautious, observant, likely to hide
- **Weakness:** Compassionate (can be lured by appeals)
- **Special:** Most likely to find weapons/defenses

### 4.3 The Nerd
- **Behavior:** Curious, analytical, problem-solver
- **Weakness:** Distracted by electronics/puzzles
- **Special:** Can disable traps or find solutions

### 4.4 The Cheerleader
- **Behavior:** Social, distracted, follows group
- **Weakness:** Peer-dependent, easily manipulated by others
- **Special:** Affects group dynamics when present

### 4.5 The Town Deputy Sheriff
- **Behavior:** Alert, investigative, armed
- **Weakness:** Duty-bound, can be drawn to trouble
- **Special:** Most dangerous, actively pursues antagonist

### 4.6 The Creepy Gas Station Attendant
- **Behavior:** Unpredictable, suspicious, knows the area
- **Weakness:** Easily distracted or confused
- **Special:** Can aid or hinder antagonist depending on circumstances

**Details to expand:**
- Full AI behavior trees
- Victim detection mechanics
- Panic states and escalation
- Grouping behavior (the "they all come out together" mechanic)

---

## 5. Levels

### 5.1 Suburban House
**Objectives:** TBD
**Layout:** Typical 2-story house with multiple rooms
**Unique Mechanics:** Phone call requirement, hiding spots (sofas, closets, under beds)
**Victim Grouping:** TBD

### 5.2 Cabin in the Woods
**Objectives:** Lure victims outside at night; victims move as group
**Layout:** Isolated cabin with forest surroundings
**Unique Mechanics:** Day/night cycle, fire mechanics, proximity-based grouping
**Victim Grouping:** All victims come out together, don't split up

### 5.3 Deserted Shopping Mall
**Objectives:** TBD
**Layout:** Multi-floor, multiple stores, large open spaces
**Unique Mechanics:** Lighting control, crowd simulation (if applicable)
**Victim Grouping:** TBD

### 5.4 Haunted House
**Objectives:** TBD
**Layout:** Sprawling Victorian mansion with secret passages
**Unique Mechanics:** Supernatural elements, portrait/mirror mechanics
**Victim Grouping:** TBD

### 5.5 Petrol Station
**Objectives:** TBD
**Layout:** Small building with pumps, shop, storage areas
**Unique Mechanics:** Flammable materials, tight spaces
**Victim Grouping:** TBD

### 5.6 Old Library
**Objectives:** TBD
**Layout:** Multi-floor stacks, reading rooms, basement archives
**Unique Mechanics:** Darkness mechanics, book collapse hazards
**Victim Grouping:** TBD

### 5.7 Summer Camp
**Objectives:** TBD
**Layout:** Multiple cabins, lake, campfire, common areas
**Unique Mechanics:** Water mechanics, fire mechanics, multiple buildings
**Victim Grouping:** TBD

**Details to expand:**
- Level difficulty progression
- Layout diagrams/technical specs
- Specific objectives per level
- Environment interaction mechanics
- Asset requirements

---

## 6. Progression & Difficulty

### 6.1 Level Structure
- Sequence of locations (suburban → cabin → mall → etc.)
- Each antagonist available for different level types (TBD)
- Difficulty increases with each level

### 6.2 Scoring System
- Base points for completing objectives
- Bonuses for:
  - Completing quickly
  - Perfect stealth (no detection)
  - Victim-specific achievements (e.g., scaring specific victim types)
  - Energy efficiency

- Penalties for:
  - Victim detection
  - Energy depletion
  - Failed objectives
  - Excessive time

**Details to expand:**
- Point values per bonus/penalty
- Unlockable content based on scores
- Achievement system

### 6.3 Difficulty Modes
- Easy: Higher energy pool, slower victims, longer time limits
- Normal: Balanced
- Hard: Lower energy pool, smarter victims, shorter time limits

**Details to expand:**
- Specific adjustments per mode
- Unlock conditions

---

## 7. Controls & UI

### 7.1 Control Scheme
- Movement: Arrow keys / WASD
- Action: Spacebar / E key
- Context menu: Right-click (TBD)

**Details to expand:**
- Full control mapping
- Controller support specifications
- Mobile considerations (if applicable)

### 7.2 HUD Elements
- Evil Energy bar
- Objective tracker
- Victim status/location indicators
- Timer (if applicable)
- Minimap (TBD)

**Details to expand:**
- Layout specifications
- Visual design guidelines
- Performance indicators

---

## 8. Art & Audio

### 8.1 Visual Style
- 2D pixel art / hand-drawn (TBD)
- Color palette and mood
- Character design references
- Environmental aesthetic

### 8.2 Animation Requirements
- Antagonist animations per action
- Victim reactions
- Environmental animations
- Transition effects

### 8.3 Sound Design
- Ambient environmental sounds per level
- Victim reaction sounds
- Antagonist voice lines / sounds
- Music themes per level
- SFX for actions/interactions

**Details to expand:**
- Asset list and specifications
- Audio format and bitrate requirements
- Voice acting direction (if applicable)

---

## 9. Story & Tone

**Core Tone:** Darkly comedic parody of horror movie tropes

**Central Conflict:** Horror movie antagonists must complete their traditional "scary" tasks, but are constantly thwarted by real-world physics and victim unpredictability.

**Narrative Hooks:**
- Each antagonist has a brief backstory/motivation
- Victims don't follow horror movie logic
- Escalating absurdity across levels

**Details to expand:**
- Full narrative arc
- Character backstories
- Dialogue/exposition
- Comedic timing guidelines
- Meta-humor opportunities

---

## 10. Technical Specifications

### 10.1 Engine & Tools
- **Engine:** GameMaker
- **Version:** (TBD)
- **Target Platforms:** (TBD - Windows/Web/Console?)

### 10.2 Performance Targets
- Frame rate: 60 FPS
- Resolution: (TBD - e.g., 1920x1080, 720p)
- File size targets: (TBD)

### 10.3 Accessibility
- Colorblind modes
- Text size options
- Difficulty accessibility options
- Control remapping

**Details to expand:**
- Full accessibility audit
- Subtitle/caption requirements
- Motor accessibility options

---

## 11. Post-Launch Considerations

### 11.1 Potential DLC/Expansions
- Additional antagonists
- Additional levels
- Seasonal themes
- Multiplayer modes

### 11.2 Live Service Elements
- Seasonal challenges
- Leaderboards
- Community feedback integration

**Details to expand:**
- Post-launch roadmap
- Community engagement strategy

---

## 12. Development Timeline & Milestones

**Details to expand:**
- Pre-production tasks
- Production phases
- Testing and iteration schedule
- Launch targets

---

## 13. References & Inspiration

- Annabelle / Chucky films
- Nightmare on Elm Street series
- Friday the 13th / Halloween franchises
- Pennywise / Terrifier
- Classic haunted house media
- Demonic nun archetypes

---

## 14. Open Questions & To-Do

- [ ] Determine if multiple antagonists per level or single antagonist per level
- [ ] Define specific objectives for each level
- [ ] Clarify victim AI grouping rules
- [ ] Energy regeneration mechanics
- [ ] Exact energy costs per action
- [ ] Time limit requirements
- [ ] Victory/defeat conditions clarity
- [ ] Visual art style decision
- [ ] Audio budget and requirements
- [ ] Platform target finalization
- [ ] Multiplayer considerations
- [ ] Narrative structure (story mode vs. arcade mode)
- [ ] Antagonist-level compatibility matrix (which antagonist works in which level?)

---

**Last Updated:** 2026-04-30
**Current Status:** Design Outline Phase

