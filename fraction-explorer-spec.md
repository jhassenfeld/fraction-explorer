# Fraction Explorer — Development Spec

## Overview

A single-file React app (JSX) that helps kids explore fraction concepts through multiple synchronized visual models. iPad-first, clean Montessori-inspired design. Tool, not game.

The app has two screens:
1. **Landing Screen** — Choose which models to explore
2. **Explore Screen** — Selected models displayed together, fully synchronized

---

## Architecture

### State

- `screen`: "landing" | "explore"
- `selectedModels`: array of model IDs (from landing screen checkboxes)
- `numerator`: integer, 0–20 (shared across all synced models)
- `denominator`: integer, 1–16 (shared across all synced models)
- `compareNumerator`: integer, 0–20 (only used by Compare model, independent)
- `compareDenominator`: integer, 1–16 (only used by Compare model, independent)
- `partWholeShape`: "circle" | "square" | "hexagon"

All models read from the same numerator/denominator. When ANY model changes the fraction, it calls a shared `setFraction(num, den)` handler that updates the global state, and all models re-render with the new value. The Compare model's second fraction (B) is independent and only editable within the Compare card.

### Fraction Constraints

- Denominator: 1–16 (clamped)
- Numerator: 0 to denominator × 2 (allowing improper fractions up to 2 wholes — matching the number line range of 0–2)
- When denominator changes, clamp numerator to stay within 0..denominator×2

---

## Screen 1: Landing Screen

### Layout
- Centered content, max-width ~700px
- Title at top: "Fraction Explorer" in a clean, warm display font
- Subtitle: "Choose what you'd like to explore"
- Six model cards in a 2×3 grid (or 3×2 landscape)
- Each card is selectable (checkbox/toggle style) with:
  - An icon/emoji
  - The model name
  - A one-line description
- Cards have a subtle border; selected cards get a soft colored border/highlight matching that model's accent color
- A "Start Exploring →" button at bottom, enabled when at least 1 model is selected
- Smooth transition when navigating to explore screen

### The Six Models

| ID | Name | Icon | Accent Color | Description |
|----|------|------|--------------|-------------|
| partWhole | Part of a Whole | 🥧 | Warm terracotta (#D4836D) | A shape divided into equal parts |
| length | Number Line | 📏 | Soft blue (#6BA3D6) | Position on a line from 0 to 2 |
| area | Area Model | 🟦 | Sage green (#7BAF7B) | A rectangle shaded to show the fraction |
| set | Set Model | 🔵 | Soft purple (#9B8EC4) | Objects in a group, some highlighted |
| equivalent | Equivalent Fractions | ⚖️ | Dusty gold (#C4A863) | See different fractions that are equal |
| compare | Compare Fractions | 🔍 | Soft pink (#D4809E) | Which fraction is bigger? |

---

## Screen 2: Explore Screen

### Layout
- A small back button / "← Choose Models" link in the top-left corner
- The current fraction displayed subtly somewhere non-intrusive (top center), showing numerator/denominator in clean typography — this is read-only, just for reference. It updates as models are manipulated.
- Selected models displayed in a responsive grid:
  - 1 model: single centered card
  - 2 models: side by side
  - 3 models: 2 + 1, or 1 column on portrait
  - 4+ models: 2-column grid
- Each model lives in its own card with:
  - A small colored accent bar at the top (matching the model's accent color)
  - The model name in small text
  - The interactive visualization
  - Any model-specific controls (shape picker, sliders, etc.)
- Cards have generous padding, subtle rounded corners (16px), light shadow
- Background: warm off-white (#FAF6F1 or similar)

### Transitions / Animations
- When the fraction changes, all models should animate smoothly to the new value:
  - Pie/shape: slices animate their fill (CSS transition on fill opacity or clip-path)
  - Number line: the marker slides smoothly (CSS transition on left/transform)
  - Area model: the shaded region grows/shrinks smoothly (transition on width)
  - Set model: objects fade in/out of highlighted state (transition on opacity/color)
  - Equivalent fractions: grid lines animate in on cut; filled region stays fixed
  - Compare: both bars animate
- Transitions should be ~300–400ms, ease-out curve
- These transitions are critical to the pedagogy — kids need to SEE the change propagate

---

## Model Specifications

### 1. Part of a Whole

**Visual:** A shape (circle, square, or hexagon) divided into `denominator` equal parts, with `numerator` parts filled.

**Shape picker:** Three small shape icons (circle, square, hexagon) in a row below or beside the shape. The active one is highlighted with the model's accent color. Clicking switches the shape with a smooth crossfade.

**Circle mode:**
- SVG pie chart, divided into `denominator` equal wedges
- Wedges fill clockwise from 12 o'clock
- `numerator` wedges are filled with the accent color, rest are light gray/subtle
- White stroke between wedges for clarity

**Square mode:**
- SVG square divided into a grid
  - For denominators 1–4: a single row of `denominator` equal vertical strips
  - For denominators 5–9: arrange as close to square as possible (e.g., 6 = 2×3, 8 = 2×4)
  - For denominators 10–16: arrange in rows (e.g., 12 = 3×4)
- Fill left-to-right, top-to-bottom

**Hexagon mode:**
- SVG regular hexagon divided into `denominator` equal triangular wedges radiating from center (same logic as circle but hexagonal outline)

**Improper fractions (numerator > denominator):**
- Show multiple shapes: the first N-1 fully filled, plus one partially filled
- Arranged horizontally with a small "+" between them

**Interaction:**
- Click a part to toggle it filled/unfilled (sets numerator to that count)
- Small numerator/denominator input fields below the shape for direct entry
- The input fields are minimal — just two small number inputs stacked with a horizontal line between them (fraction notation)

### 2. Number Line (Length Model)

**Visual:** A horizontal number line from 0 to 2.

- Clean horizontal line with tick marks at each whole number (0, 1, 2)
- Smaller tick marks at each `1/denominator` interval
- Tick labels at 0, 1, and 2
- A draggable circular marker on the line at the position `numerator/denominator`
- A highlighted/colored segment from 0 to the marker position
- The current fraction value shown near the marker

**Interaction:**
- Drag the marker along the line — it snaps to the nearest `1/denominator` tick
- The marker position determines the numerator: position = numerator/denominator
- The line should be wide enough for comfortable touch targets on iPad
- Below the line: a small denominator control (stepper or small input) to change how many divisions. When denominator changes, the ticks update and the marker snaps to the nearest valid position.

**Implementation notes:**
- Use a horizontal div with pointer events for dragging
- Calculate position as percentage of line width
- Snap to nearest fraction: Math.round(rawPosition * denominator) gives numerator
- Animate marker position with CSS transition

### 3. Area Model

**Visual:** A rectangle divided into a grid, with cells shaded.

- A rectangle (roughly 3:2 aspect ratio) divided into a grid
- Grid layout: denominator cells arranged sensibly:
  - Try to make a rectangle close to square: find factor pair of denominator closest to sqrt(denominator)
  - e.g., 6 → 2×3, 8 → 2×4, 12 → 3×4, 7 → 1×7, 10 → 2×5
- `numerator` cells filled (left to right, top to bottom) with accent color
- Remaining cells are light/subtle
- Thin white grid lines between cells

**Improper fractions:**
- Show additional rectangles (same grid) for each full whole, plus partial
- Arranged horizontally

**Interaction:**
- Click a cell to fill/unfill up to that cell (like the pie — click cell 5 to set numerator to 5)
- Small fraction inputs below

### 4. Set Model

**Visual:** A collection of identical objects (circles/dots) arranged in a neat grid or pattern.

- Display `denominator` objects total (can go up to denominator × 2 for improper fractions)
- First group of `denominator` objects, then a second group if numerator > denominator
- Objects are dots/circles, ~30-40px, arranged in rows
- `numerator` objects are filled with accent color
- Remaining objects are just outlines (hollow)
- A subtle enclosing rounded rectangle around each group of `denominator` objects

**Interaction:**
- Click an object to toggle it (sets numerator to count of filled objects)
- Fraction inputs below

### 5. Equivalent Fractions

**Visual:** A horizontal fraction bar that can be interactively subdivided to discover equivalent fractions.

- The bar starts showing the current shared fraction (e.g., 2/3 — bar divided into 3 parts, 2 filled with accent color)
- The filled region's width represents the fraction's value and NEVER changes width during cuts — only the grid lines multiply
- The fraction label (e.g., "2/3") is shown beside or above the bar and updates as cuts are made (e.g., → "4/6")
- Below the bar: a vertical history stack of previous states. After each cut, the previous bar stays visible above, slightly faded/smaller, so the kid can visually confirm the filled width is identical across all stages. This builds a visual proof of equivalence.
- A thin vertical dashed line at the filled edge to help kids see alignment across the history stack

**"Cut each piece into ___ parts" control:**
- A small stepper input (values 2–6) next to a scissors ✂️ icon and a "Cut" button
- The stepper sets HOW MANY pieces each current piece will be subdivided into
- Tapping "Cut" triggers an animation where new dividing lines appear WITHIN each existing piece
- The numerator and denominator both multiply by the stepper value:
  - Starting with 2/3, "cut each piece into 2" → 4/6
  - Starting with 4/6, "cut each piece into 3" → 12/18
- Sequential cuts are allowed (cut, then cut again on the result)
- Max denominator cap: 48. If a cut would exceed this, the Cut button is disabled/grayed out with a subtle message like "Too many pieces!"
- A "Reset" button clears all cuts and returns to the base shared fraction

**Animation:**
- When cutting: new grid lines slide/fade in within each existing piece over ~400ms
- The filled region stays perfectly still — this is the key visual insight
- History bars fade in below with a subtle slide-down

**Sync behavior:**
- This model reads from the shared fraction as its BASE (starting point before any cuts)
- Cuts are LOCAL — they do not update the shared numerator/denominator
- When the shared fraction changes from another model, this model resets: clears cut history, shows the new base fraction
- The fraction input on this card DOES write to shared state (it changes the base fraction, which also clears cuts)

### 6. Compare Fractions

**Visual:** Two fraction bars side by side (or stacked) for visual comparison.

- Fraction A: the shared fraction (synced with all other models) — labeled "Fraction A"
- Fraction B: an independent fraction (its own numerator/denominator) — labeled "Fraction B"
- Each shown as a horizontal bar, same total width, divided and shaded
- Below the bars: a comparison statement:
  - "A < B", "A > B", or "A = B" with the actual fraction values
  - Use >, <, = symbols, large and clear
- The bar that is larger could have a subtle highlight or the comparison symbol could be animated

**Interaction:**
- Fraction A changes when other models change (read from shared state, but also has its own inputs that write to shared state)
- Fraction B has its own numerator/denominator inputs, independent
- Both have small fraction input controls

---

## Visual Design Details

### Typography
- Import a clean, slightly warm sans-serif from Google Fonts. Use "Nunito" — it's rounded, friendly, clean, and highly legible. Not overused in AI contexts.
- Headings: Nunito 700
- Body/labels: Nunito 400 or 600
- Fraction numbers: Nunito 700, slightly larger

### Color Palette
- Background: #FAF6F1 (warm off-white)
- Card background: #FFFFFF
- Card shadow: 0 2px 12px rgba(0,0,0,0.06)
- Text: #2C3E50 (dark blue-gray)
- Subtle/disabled: #D5CEC5
- Each model's accent color (listed above) — used for:
  - The top accent bar on the card
  - Filled portions of the visualization
  - Active state of that model's controls
  - The selection highlight on the landing screen

### Card Design
- Border-radius: 16px
- Padding: 24px
- Top accent bar: 4px tall, full width, model's accent color, inside the border-radius
- No visible border (rely on shadow for separation)
- Min-height to prevent layout jumps when content changes

### Spacing
- Gap between cards: 20px
- Page padding: 24px
- Internal card padding: 24px

### Animations
- All value-driven visual changes: `transition: all 350ms cubic-bezier(0.4, 0, 0.2, 1)`
- Specifically:
  - SVG fills: transition on `fill` and `opacity`
  - Positioned elements (number line marker): transition on `left` or `transform`
  - Bar widths (equivalent, compare): transition on `width`
  - Dot fills (set model): transition on `background-color` and `transform` (subtle scale pulse)
- Page transitions between landing and explore: a simple fade (opacity 0→1 over 300ms)

### Responsive (iPad focus)
- Optimize for 1024×768 (iPad landscape) and 768×1024 (portrait)
- Landscape: 2-column grid for models
- Portrait: single column, scrollable
- Touch targets: minimum 44px for all interactive elements
- Number inputs: large enough for finger tapping

---

## Interaction Flow

1. User arrives at Landing Screen
2. Taps model cards to select/deselect (at least 1 required)
3. Taps "Start Exploring →"
4. Explore Screen appears with selected models in a grid
5. User manipulates ANY model:
   - Changes fraction inputs → shared state updates → all models animate
   - Drags number line marker → snaps to fraction → shared state updates → all models animate
   - Clicks pie slice / area cell / set dot → numerator changes → shared state updates → all models animate
6. Compare model's Fraction B is independent — only changes within its own card
7. User can tap "← Choose Models" to return to landing and change selection

---

## Edge Cases to Handle

- **Numerator = 0:** All models show empty/zero state. Number line marker at 0. All shapes unfilled. Equivalent fractions show 0/n forms.
- **Numerator = denominator:** Exactly one whole. Pie fully filled. Number line at 1. Everything shaded.
- **Improper fractions (num > den):** Show multiple wholes where applicable (pie, area, set). Number line goes to 2 so this is fine up to 2×denominator.
- **Denominator = 1:** Pie is a single circle (filled or not). Number line has only whole number ticks. Area is a single cell.
- **Large denominators (12–16):** Visualizations may get dense. Ensure grid layouts remain readable. Pie slices get thin — that's fine and pedagogically useful.
- **Fraction simplification:** Equivalent fractions model should always simplify first, then show multiples of the simplified form.
- **When denominator changes:** Numerator must be clamped to stay valid (0 to denominator×2). If current numerator exceeds new max, clamp it.

---

## Technical Notes

- Single JSX file, no external dependencies beyond React and Google Fonts
- Use inline styles (style objects) — no CSS files
- SVG for circle/hexagon pie charts and any drawn visuals
- HTML divs for bar-based visuals (area grid, equivalent bars, compare bars)
- All state in the top-level App component, passed down as props
- Touch events: use `onPointerDown`, `onPointerMove`, `onPointerUp` for the number line drag (works for both touch and mouse)
- Import Nunito font via a style tag or link in the component
